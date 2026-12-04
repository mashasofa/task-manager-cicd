/*
 * CI-конвейер проекта task-manager-cicd (ЛР № 4, вариант 5).
 *
 * База — Jenkinsfile из методического пособия (часть 1), адаптированный к macOS:
 * шаг sh вместо bat, сборка на встроенном узле с меткой built-in.
 *
 * Индивидуальное задание из части 1 (вариант 5):
 *   при неуспешной сборке собрать и заархивировать дополнительные
 *   диагностические файлы (каталог diagnostics/ и ZIP-архив).
 *
 * Индивидуальное задание из части 2 (вариант 5), отлаженное локально:
 *   дополнительный этап Main Only: Smoke Test выполняется только для ветки main.
 */
pipeline {
    agent {
        label 'built-in'
    }

    options {
        timestamps()
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '20'))
    }

    tools {
        jdk 'jdk21'
        maven 'maven3'
    }

    environment {
        JAR_NAME  = 'task-manager-cicd-1.0.0.jar'
        DIAG_DIR  = 'diagnostics'
        BUILD_LOG = 'maven-build.log'
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Получение исходного кода из Git'
                checkout scm
                // Остатки диагностики прошлой сборки не должны попасть в новую
                sh 'rm -rf "$DIAG_DIR" "$BUILD_LOG" diagnostics-build-*.zip smoke-app.log'
                echo "Ветка: ${env.GIT_BRANCH}, коммит: ${env.GIT_COMMIT}"
            }
        }

        stage('Toolchain') {
            steps {
                sh 'java -version'
                sh 'mvn -version'
                sh 'git --version'
            }
        }

        stage('Build and Verify') {
            steps {
                echo 'Запуск полной проверки проекта'
                // Вывод Maven дублируется в файл, чтобы при ошибке его можно было
                // заархивировать; pipefail сохраняет код возврата Maven.
                sh '''#!/bin/bash
                    set -o pipefail
                    mvn -B -ntp clean verify 2>&1 | tee "$BUILD_LOG"
                '''
            }
        }

        stage('Generate Reports') {
            steps {
                sh 'mvn -B -ntp surefire-report:report-only'
                sh 'mvn -B -ntp jacoco:report'
            }
        }

        stage('Main Only: Smoke Test') {
            // Этап выполняется только для ветки main (задание из части 2)
            when {
                expression { env.GIT_BRANCH == 'origin/main' || env.GIT_BRANCH == 'main' }
            }
            steps {
                echo 'Ветка main: запуск JAR и проверка REST API'
                sh '''#!/bin/bash
                    set -e
                    java -jar "target/$JAR_NAME" --server.port=18081 > smoke-app.log 2>&1 &
                    APP_PID=$!
                    trap 'kill $APP_PID 2>/dev/null || true' EXIT
                    for i in $(seq 1 30); do
                        if curl -s -o /dev/null http://localhost:18081/api/tasks; then break; fi
                        sleep 1
                    done
                    curl -s -f -X POST http://localhost:18081/api/tasks \
                         -H 'Content-Type: application/json' \
                         -d '{"title":"Smoke test","priority":"HIGH"}'
                    echo
                    CODE=$(curl -s -o /dev/null -w '%{http_code}' "http://localhost:18081/api/tasks?priority=HIGH")
                    echo "GET /api/tasks?priority=HIGH -> HTTP $CODE"
                    test "$CODE" = "200"
                    echo 'Smoke test passed'
                '''
            }
        }
    }

    post {
        always {
            junit(
                allowEmptyResults: true,
                testResults: 'target/surefire-reports/TEST-*.xml,target/failsafe-reports/TEST-*.xml'
            )
            archiveArtifacts(
                artifacts: 'target/surefire-reports/**,target/failsafe-reports/**,target/reports/**,target/site/**',
                allowEmptyArchive: true
            )
        }

        success {
            archiveArtifacts(
                artifacts: "target/${env.JAR_NAME}",
                fingerprint: true
            )
        }

        /*
         * Вариант 5 (часть 1): дополнительные диагностические файлы при ошибке.
         * Собираются сведения, которых нет в обычных отчётах: полный журнал Maven,
         * окружение агента, состояние Git, список упавших тестов, дампы JVM.
         */
        failure {
            echo 'Pipeline завершился с ошибкой: сбор диагностических файлов'
            sh '''#!/bin/bash
                mkdir -p "$DIAG_DIR"

                # 1. Сведения о сборке и окружении агента
                {
                    echo "Job:      $JOB_NAME"
                    echo "Build:    #$BUILD_NUMBER ($BUILD_URL)"
                    echo "Node:     $NODE_NAME"
                    echo "Branch:   $GIT_BRANCH"
                    echo "Commit:   $GIT_COMMIT"
                    echo "Date:     $(date '+%Y-%m-%d %H:%M:%S %Z')"
                    echo "OS:       $(uname -a)"
                    echo; echo '--- java -version ---'; java -version 2>&1
                    echo; echo '--- mvn -version ---';  mvn -version 2>&1
                    echo; echo '--- disk usage ---';    df -h . 2>&1
                } > "$DIAG_DIR/build-info.txt"

                # 2. Переменные окружения без секретов
                env | sort | grep -viE 'token|secret|password|passwd|key' > "$DIAG_DIR/environment.txt"

                # 3. Состояние Git
                {
                    echo '--- git log -5 ---';  git log -5 --oneline 2>&1
                    echo; echo '--- git status ---'; git status 2>&1
                    echo; echo '--- last commit diff (stat) ---'; git show --stat HEAD 2>&1
                } > "$DIAG_DIR/git-info.txt"

                # 4. Полный журнал Maven
                [ -f "$BUILD_LOG" ] && cp "$BUILD_LOG" "$DIAG_DIR/"

                # 5. Краткая сводка упавших тестов
                grep -hE 'Tests run:.*(Failures: [1-9]|Errors: [1-9])|FAILURE!|ERROR!|expected:' \
                     target/surefire-reports/*.txt target/failsafe-reports/*.txt \
                     > "$DIAG_DIR/failed-tests.txt" 2>/dev/null || true

                # 6. Дампы потоков тестов и аварийные журналы JVM
                cp target/surefire-reports/*.dumpstream target/failsafe-reports/*.dumpstream \
                   "$DIAG_DIR/" 2>/dev/null || true
                cp hs_err_pid*.log target/hs_err_pid*.log "$DIAG_DIR/" 2>/dev/null || true

                # 7. Единый архив для скачивания
                zip -qr "diagnostics-build-$BUILD_NUMBER.zip" "$DIAG_DIR"
                echo 'Собраны диагностические файлы:'
                ls -la "$DIAG_DIR"
            '''
            archiveArtifacts(
                artifacts: "${env.DIAG_DIR}/**,diagnostics-build-*.zip",
                allowEmptyArchive: true
            )
            echo 'Изучите Console Output и артефакты diagnostics/.'
        }

        unstable {
            echo 'Pipeline имеет статус UNSTABLE: проверьте результаты тестирования.'
        }
    }
}
