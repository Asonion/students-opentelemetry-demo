Склонировать проект: git clone https://github.com/Asonion/students-opentelemetry-demo/tree/main

Запуск проекта: sudo docker compose --env-file .env -f students-demo.yaml up -d

Запуск только лоад генератора: sudo docker compose -f compose.loadgen.yaml up -d

Для удобства, чтобы не копаться в .env файле, loadgen использует переменные внутри compose файла.
