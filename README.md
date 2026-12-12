# KoboldCpp Media Pipeline

[Русский](README.ru.md) · [Download](https://github.com/aktalascloud/koboldcpp-media-pipeline/releases/latest) · [API](docs/UNIFIED-API.md) · [Core](https://github.com/aktalascloud/koboldcpp-avx2-vulkan-numa/releases/tag/v1.127-20261212-c6bf62bf)

One Windows API for images, video, music and effects. MOSS stays resident for photos. Wan and YuE2 load on demand. SA3 runs on the CPU.

**Start**. Extract `media-pipeline-code.zip`, follow the [setup guide](docs/BUILD.md) to run `Setup.ps1`, then launch `KoboldCpp.exe`. For an adjacent installation, use `Start-Local.cmd`. [Dependencies and hashes](release-assets.json) · [Models](https://huggingface.co/TalasCloud)

**December 12, 2026**. The pipeline skips a duplicate effects read, an FFmpeg speech probe and redundant work in face smoothing. Offline fixtures and startup with Core `c6bf62bf` passed. [Checks and limits](https://github.com/aktalascloud/koboldcpp-avx2-vulkan-numa/blob/v1.127-20261212-c6bf62bf/results/mainstream-2026-12-12.md)

**November 18 test**. LightVAE-Pro decoded 17 Wan frames in a median 33.04 s with CPU state and 30.53 s with GPU state. RGB matched across two runs per variant. [Data](docs/evidence/lowlevel-media-20261118.json) · [Examples and measurements](docs/evidence/) · [Patches](patches/)
