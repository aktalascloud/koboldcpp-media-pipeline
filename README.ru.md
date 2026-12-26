# KoboldCpp Media Pipeline

> **Репозиторий архивирован.** Обновлений и новых релизов здесь больше не будет. Разработка продолжается в [Nekko Polaris](https://github.com/aktalascloud/nekko-agent).

[English](README.md) · [Скачать](https://github.com/aktalascloud/koboldcpp-media-pipeline/releases/latest) · [API](docs/UNIFIED-API.md) · [Core](https://github.com/aktalascloud/koboldcpp-avx2-vulkan-numa/releases/tag/v1.127.1-20261223-157887c2)

Единый API для Windows. MOSS остаётся в памяти для фото, Wan и YuE2 загружаются по запросу, SA3 создаёт звуковые эффекты на CPU.

**Запуск**. Распакуйте `media-pipeline-code.zip`, выполните `Setup.ps1` по [инструкции](docs/BUILD.md) и откройте `KoboldCpp.exe`. Для соседней установки используйте `Start-Local.cmd`. [Зависимости и SHA-256](release-assets.json) · [Модели](https://huggingface.co/TalasCloud)

**23 декабря 2026**. Установщик загружает Core 1.127.1 `157887c2` с поддержкой ACE-Step 1.5. Музыкальный профиль сохранён. [Проверки и ограничения](https://github.com/aktalascloud/koboldcpp-avx2-vulkan-numa/blob/v1.127.1-20261223-157887c2/results/mainstream-2026-12-23.md)

[Сравнение MOSS](docs/evidence/moss-2026-12-14.md) · 28 кадров на двух моделях с шестью вариантами LoRA и отдельная проверка Normal через API.

**Замер от 18 ноября**. Медиана для 17 кадров Wan в LightVAE-Pro составила 33,04 с при хранении состояния на CPU и 30,53 с на GPU. По два прогона, RGB совпал. [Данные](docs/evidence/lowlevel-media-20261118.json) · [Примеры и замеры](docs/evidence/) · [Патчи](patches/)
