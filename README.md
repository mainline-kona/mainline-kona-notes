# mainline-kona-notes

Technical bring-up notes, architecture documentation, and debugging post-mortems for **OnePlus 8T (`kebab`, Qualcomm SM8250 / `kona`)** running **LineageOS 24.0 (Android 17)** on the **mainline ACK `android17-6.18-lts` kernel**.

## Documents

- [CAMERA_BRINGUP.md](CAMERA_BRINGUP.md) — Stock Qualcomm CamX / CHI + Titan 480 ISP camera stack bring-up on mainline 6.18 with Mesa Turnip, QTI `sm8850` Gralloc / IMapper 5, OnSemi `LC898124EP3` OIS, and `v4l2_codec2` (`qcom-venus`) video recording.
- [STOCK_VS_OPEN_SOURCE.md](STOCK_VS_OPEN_SOURCE.md) — Evaluation of which remaining OnePlus 8T (`kebab`) subsystems gain real benefits from stock components vs which are better kept open source on mainline 6.18.
