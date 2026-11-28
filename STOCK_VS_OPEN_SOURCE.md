# Stock vs Open-Source Subsystems on OnePlus 8T (`kebab`, SM8250) Mainline 6.18

After successfully bringing up the stock Qualcomm **CamX / CHI** camera stack on the OnePlus 8T (`kebab`, SM8250) running **mainline ACK `android17-6.18-lts`** + **LineageOS 24.0 (Android 17)**, a natural question is: **what other subsystems are worth making stock vs keeping open source?**

This guide breaks down every major hardware subsystem by **real-world user benefit**, **engineering/maintenance cost**, and **clear recommendation**.

---

## 1. Current Hybrid Baseline (Already Stock Where Essential)

We already use a pragmatic hybrid stack — keeping mainline/open-source drivers everywhere hardware works well, and pulling in stock blobs only where closed hardware calibration or TEE protocols have no open replacement:

| Subsystem | Current Stack | Why |
| :--- | :--- | :--- |
| **Camera** | Stock CamX/CHI + ported QCS8250 `camera-kernel` (`camera.ko`) + QTI `sm8850` Gralloc | Mainline `camss` + `libcamera` cannot match Titan 480 ISP 3A, MFNR/HDR, OIS (`LC898124EP3`), and 5-sensor tuning |
| **TEE / Crypto** | Stock `qseecomd` + Keymaster 4.1 + Gatekeeper 1.0 over open `libQSEEComAPI` + `qcom_qseecom_bridge` | Hardware-backed keystore & RPMB require stock QTEE apps |
| **Fingerprint (UDFPS)** | Stock Goodix optical blobs (`gfp9638`/`gfp9678`) behind custom AIDL HAL | Optical sensor calibration & matching run inside QTEE |
| **Haptics** | Stock AAC RichTap firmware + `hardware/oplus` AIDL HAL over AW8697 | Preserves crisp X-axis LRA waveforms |
| **Gralloc / Mapper** | QTI `sm8850` Gralloc + IMapper 5 (`mapper.qti`) patched for Turnip UBWC + mainline DMA-BUF heaps | Shared handle ABI between stock CamX, Mesa Turnip, `drm_hwcomposer`, and `v4l2_codec2` |
| **DSP / Modem / Wi-Fi FW** | Stock split `.mdt/.bNN` firmware served via mainline `remoteproc` + `hexagonrpcd` + `tqftpserv` | Hardware coprocessors require signed Qualcomm firmware |

---

## 2. Subsystems Where Switching to Stock Gives REAL Benefits

### 2.1 Video Codec: `msm_vidc` + QTI Codec2 (vs mainline `qcom-venus` + `v4l2_codec2`)
- **Verdict**: **Medium-High Value** (especially for camera video & HDR media)
- **Real Benefits**:
  - **Camera video quality, efficiency & modes**:
    - **NV12 UBWC zero-copy** straight from Titan 480 IPE → Venus (lower DDR bandwidth, less heat, and better battery during long 1080p/4K recordings compared to linear NV12).
    - **HEVC (H.265) hardware encoding** (`c2.qti.hevc.encoder`) — 40–50% smaller 4K files and 10-bit HDR10 recording.
    - **4K60 and high-speed slow-mo (1080p240 / 720p480)** — mainline `qcom-venus` + `v4l2_codec2` tops out around 4K30 / 1080p120.
    - **CamX ↔ Video metadata** (`VIDEO_PERF_MODE`, `CVP_METADATA`, `VT_TIMESTAMP`, early-notify line count) consumed natively for lower latency and EIS.
  - **Media playback**: **10-bit HDR10 (P010 / TP10 UBWC)** decode and **Widevine L1** (HD/HDR Netflix, Prime, Disney+) when paired with QTEE secure buffers.
- **Cost / Feasibility**: Medium-high effort (forward-porting CLO QCS8250 `video-driver` to 6.18 + wiring QTI Codec2 HAL). Much more feasible now because we **already** run QTI Gralloc, `libqdMetaData`, `qseecomd`, and `hwservicemanager`.
- **Smart Middle Ground**: First test enabling **HEVC encode (`c2.v4l2.hevc.encoder`)** and **4K60** directly on mainline `qcom-venus` + `v4l2_codec2` (mainline `qcom-venus` already has kernel H.265 encode support) before taking on an out-of-tree `msm_vidc` port.

### 2.2 Widevine L1 DRM (Media Streaming)
- **Verdict**: **High Value if you stream Netflix/Prime/Disney+ in HD/HDR** (zero value otherwise)
- **Real Benefits**: Unlocks 1080p/4K HDR playback on DRM-protected streaming apps (instead of 480p/540p Widevine L3).
- **Cost / Feasibility**: Requires stock Widevine OEMCrypto + QTEE (we already have `qseecomd` working!) **plus** secure video decode path (CPZ/secure heap + `msm_vidc` or secure `qcom-venus` buffers). Unlocked bootloader may still affect app-level Play Integrity checks independently of L1.

### 2.3 Audio DSP / SmartPA Calibration & Voice Noise Cancellation
- **Verdict**: **Medium Value** (best done selectively on mainline rather than full QTI Audio HAL swap)
- **Real Benefits**:
  - **Fluence dual-mic noise & echo cancellation** during calls and camera video recording.
  - **TFA9894/TFA9874 SmartPA speaker calibration & protection** + stock EQ / **Dolby Atmos** spatial audio.
  - **Compress offload** on ADSP for lower-power screen-off music playback.
- **Cost / Why NOT full stock QTI Audio HAL**: Stock QTI `audio-hal` is tightly bound to downstream `audio-kernel` (QDSP6v2 ASoC), which conflicts with mainline `q6apm`/`q6afe`/ALSA UCM2 and brings massive kernel maintenance debt. Porting SmartPA DSP tuning / compress-offload / UCM2 tuning on top of mainline ASoC gives most of the benefit without abandoning mainline audio.

### 2.4 Warp Charge 65W (VOOC / SVOOC Fast Charging)
- **Verdict**: **Medium Value** (convenience only — carry safety caveats)
- **Real Benefits**: Restores 65W dual-cell Warp Charge (10 V / 6.5 A) vs standard USB-PD charging.
- **Cost / Risk**: Requires porting OnePlus's proprietary `oplus_chg` / VOOC MCU handshake driver and dual-cell thermal/balancing state machine. Charging drivers are **safety-critical** — our current mainline `mp2650` + `bq28z610` + LineageOS true bypass charging (`CHG_EN=0`) is dramatically cleaner, safer, and easier to maintain.

### 2.5 Stock RIL & IMS (`qcrild` + QTI IMS vs open RIL + `generic-ims`)
- **Verdict**: **Low-to-Medium Value** (only worthwhile if a specific carrier breaks on open IMS)
- **Real Benefits**: Carrier-specific VoNR/VoLTE/VoWiFi corner cases, full OEM carrier aggregation configs, proprietary IMS video calling (ViLTE).
- **Cost**: Very high — requires `qcrild`, `imsdaemon`, `cnd`, `dpm`, `netmgrd`, and downstream `rmnet_ipa` / QMI IPC plumbing that conflicts with mainline `mhi_pci_generic` + `mhi_net`. Stay on open RIL + `generic-ims` unless a concrete carrier bug forces otherwise.

---

## 3. Subsystems Where Stock Gives NO Benefit (or Hurts) — Stay Open Source!

| Subsystem | Current Open-Source Stack | Why Stock Is Worse / Not Worth It |
| :--- | :--- | :--- |
| **GPU (`msm` DRM + Mesa Turnip)** | Mesa 26.2.3 Turnip (Vulkan 1.3) + SkiaVK + RGB UBWC | Stock Adreno 650 blobs are frozen on Android 11/12-era Vulkan 1.1 with no upstream fixes and require porting `kgsl` out-of-tree. Turnip already hits **0.51% jank / 6 ms median at 120 Hz** with modern Vulkan 1.3 features. *(Only niche loss: proprietary GPU OpenCL for legacy apps.)* |
| **Display Composer (`msm-kms` + `drm_hwcomposer`)** | Mainline `msm-kms` + `drm_hwcomposer` + stock `DisplayDeviceConfig` | Already gives 120 Hz, UBWC hardware composition, and native Android HBM (>8000 lux). Downstream `techpack/display` (`sde`) + `SDM` breaks mainline DRM, fights Turnip, and adds ~200k LOC of kernel debt. |
| **Wi-Fi (`ath11k_pci` + AOSP AIDL IWifi)** | Mainline `ath11k_pci` + pure `nl80211` HAL | Mainline `ath11k` supports Wi-Fi 6, P2P, hotspot, and gets continuous upstream kernel & security fixes. Downstream `qcacld-3.0` is ~500k LOC of brittle out-of-tree code with zero real gain on QCA6390. |
| **Bluetooth (`hci_qca` + AOSP Fluoride)** | Mainline `hci_qca` + AOSP BT stack (Opus/LDAC/AAC/SBC) | Works natively with clean s2idle power management; stock BT HAL adds no meaningful feature. |
| **Sensors (`libssc` + mainline Sensors HAL)** | Open `libssc` over QRTR/QMI → stock SLPI firmware | Talks to the **exact same stock SLPI DSP firmware and calibration registry** — same sensor accuracy, zero legacy HIDL blob bloat. |
| **GNSS (`kona-gnss` AIDL over QMI LOC)** | Open QMI LOC AIDL HAL → modem GNSS engine | Talks to the same hardware GNSS engine directly over QRTR without proprietary `xtra-daemon` / HIDL bloat. |
| **Power / Thermal / Health / USB HALs** | LineageOS `libperfmgr` (ADPF) + mainline thermal/health/Type-C AIDL | Better integrated with Android 17 ADPF CPU hint sessions, easier to tune, supports true bypass charging and 2S fuel-gauge normalization cleanly. |

---

## 4. Summary Decision Matrix

| Subsystem | Real Benefit of Stock? | Porting / Maintenance Effort | Recommendation |
| :--- | :---: | :---: | :--- |
| **Camera (CamX / CHI)** | **Huge** (already done) | High (already done) | **Keep Stock** |
| **Video Codec (`msm_vidc` + QTI C2)** | **Medium-High** (UBWC, HEVC, 4K60, slow-mo, L1) | Medium-High | **Try mainline HEVC/4K60 first; consider `msm_vidc` later** |
| **Widevine L1** | **High** (streaming apps only) | High (needs secure video path) | **Optional (paired with `msm_vidc`)** |
| **Audio SmartPA / Fluence / Offload** | **Medium** | High (full HAL) / Medium (mainline tuning) | **Tune mainline ASoC/UCM2; avoid full `audio-kernel`** |
| **Warp Charge 65W** | **Medium** (fast charging) | High + safety risk | **Stay mainline USB-PD + bypass charging** |
| **RIL / IMS (`qcrild`)** | **Low-Medium** (carrier edge cases) | Very High | **Stay open RIL + `generic-ims`** |
| **GPU (Adreno / `kgsl`)** | **Negative** (older Vulkan, `kgsl` debt) | Very High | **Stay Mesa Turnip** |
| **Display (`sde` / `SDM`)** | **Negative** (breaks mainline DRM) | Very High | **Stay `msm-kms` + `drm_hwcomposer`** |
| **Wi-Fi (`qcacld-3.0`)** | **None / Negative** | Very High | **Stay mainline `ath11k_pci`** |
| **Bluetooth / Sensors / GNSS / Power / Thermal / USB** | **None** | Medium-High | **Stay Open Source** |

---

## Bottom Line

**Camera was by far the #1 highest-value stock component** on a mainline Qualcomm phone — and we already have it running. The only remaining stock component with strong, tangible day-to-day benefit (including for camera video) is **Video Codec (`msm_vidc` + QTI Codec2 / Widevine L1)**, plus optional **mainline audio tuning** (SmartPA/mic calibration). Everything else — especially **Mesa Turnip GPU, `msm-kms` display, `ath11k` Wi-Fi, `libssc` sensors, and Android 17 ADPF power management** — is **strictly better kept open source**.
