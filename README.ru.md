# KoboldCpp Media Pipeline

[English](README.md) · [Скачать](https://github.com/aktalascloud/koboldcpp-media-pipeline/releases/latest) · [API](docs/UNIFIED-API.md) · [Core](https://github.com/aktalascloud/koboldcpp-avx2-vulkan-numa/releases/tag/v1.127-20261212-c6bf62bf)

Единый API для Windows. MOSS остаётся в памяти для фото, Wan и YuE2 загружаются по запросу, SA3 создаёт звуковые эффекты на CPU.

**Запуск**. Распакуйте `media-pipeline-code.zip`, выполните `Setup.ps1` по [инструкции](docs/BUILD.md) и откройте `KoboldCpp.exe`. Для соседней установки используйте `Start-Local.cmd`. [Зависимости и SHA-256](release-assets.json) · [Модели](https://huggingface.co/TalasCloud)

**12 декабря 2026**. Убраны повторное чтение эффектов, лишний запуск FFmpeg для речи и лишние вычисления при сглаживании лиц. Проверены тестовые данные и запуск с Core `c6bf62bf`. [Проверки и ограничения](https://github.com/aktalascloud/koboldcpp-avx2-vulkan-numa/blob/v1.127-20261212-c6bf62bf/results/mainstream-2026-12-12.md)

**Замер от 18 ноября**. Медиана для 17 кадров Wan в LightVAE-Pro составила 33,04 с при хранении состояния на CPU и 30,53 с на GPU. По два прогона, RGB совпал. [Данные](docs/evidence/lowlevel-media-20261118.json) · [Примеры и замеры](docs/evidence/) · [Патчи](patches/)
