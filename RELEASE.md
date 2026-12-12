## English

The December 12 update skips unused work in temporal face smoothing, reads SFX output once and removes a redundant speech WAV probe. Model and media hashes use streaming reads. Offline fixtures checked the changed paths. End-to-end generation speed is unmeasured.

## Русский

В обновлении от 12 декабря сокращены вычисления при сглаживании лиц и убрано повторное чтение звуковых эффектов. Длительность речи берётся из WAV без отдельного запуска FFmpeg. SHA-256 моделей и медиа рассчитывается поточно. Изменённые участки проверены на тестовых данных. Скорость генерации не измерялась.

[Native release / Релиз движка](https://github.com/aktalascloud/koboldcpp-avx2-vulkan-numa/releases/tag/v1.127-20261212-c6bf62bf)

[Checks and limits / Проверки и ограничения](https://github.com/aktalascloud/koboldcpp-avx2-vulkan-numa/blob/v1.127-20261212-c6bf62bf/results/mainstream-2026-12-12.md)
