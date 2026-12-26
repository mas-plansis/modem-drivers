# Драйверы модемов для Orbit

Здесь собраны готовые драйверы для голосовых вызовов через мобильную сеть. Выберите модель модема и скачайте файл для архитектуры роутера.

| Модем | Версия | Сборки для Linux |
|---|---|---|
| [Fibocom L850-GL / Dell DW5820e](https://github.com/mas-plansis/modem-drivers/tree/drivers/fibocom/l850-gl) | [1.0.0-rc.6](https://github.com/mas-plansis/modem-drivers/releases/tag/fibocom-l850-gl-v1.0.0-rc.6) | [ARM64](https://github.com/mas-plansis/modem-drivers/releases/download/fibocom-l850-gl-v1.0.0-rc.6/modemd-l850-gl-linux-arm64) · [MIPSLE softfloat](https://github.com/mas-plansis/modem-drivers/releases/download/fibocom-l850-gl-v1.0.0-rc.6/modemd-l850-gl-linux-mipsel) |

**Версия 1.0.0-rc.6 предназначена для тестирования.** Проверка на реальном модеме не завершена.

## Перед установкой

1. Сверьте модель модема и архитектуру роутера. Для Dell DW5820e ожидается USB ID `8087:095a`.
2. Скачайте бинарный файл и `SHA256SUMS` из одного выпуска.
3. Вычислите SHA-256 файла и сравните с указанным значением. Если они различаются, не устанавливайте драйвер.

Для голосовых вызовов нужны регистрация в LTE и IMS и доступная услуга VoLTE.

[Все выпуски](https://github.com/mas-plansis/modem-drivers/releases) · [Каталог для Orbit](./catalog.json)
