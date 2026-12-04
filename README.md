# task-manager-cicd

Учебное REST-приложение Task Manager (Spring Boot 3, Java 21) для лабораторной работы
по CI: Jenkins Pipeline (`Jenkinsfile`) и GitHub Actions (`.github/workflows/ci.yml`).

Индивидуальный вариант 5:
- Jenkins: архивирование дополнительных диагностических файлов при неуспешной сборке;
- GitHub Actions: дополнительный Job `main-smoke-test`, выполняемый только для ветки `main`.

Локальная проверка: `mvn -B -ntp clean verify` (14 модульных + 11 интеграционных тестов).
