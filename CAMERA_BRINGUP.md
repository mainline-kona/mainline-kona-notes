# OnePlus 8T (`kebab`, SM8250) Stock CamX / CHI Camera Bring-Up on Mainline 6.18

This document records how the stock Qualcomm **CamX / CHI** camera stack and **Titan 480 ISP** were brought up on the **OnePlus 8T (`kebab`, SM8250 `kona`)** running **LineageOS 24.0 (Android 17, `CP2A`)** on the inline **ACK `android17-6.18-lts`** mainline kernel, alongside **Mesa 26.2.3 Turnip (Vulkan 1.3)**, **`drm_hwcomposer`**, and **`v4l2_codec2` (`qcom-venus`)**.

---

## 1. High-Level Architecture

Rather than using `libcamera` / mainline `camss` (which lacks 3A/ISP tuning, OIS, multi-sensor HDR/MFNR, and full Titan 480 feature parity), we run the **stock OnePlus 8T userspace camera HAL (`camera.qcom.so` + `com.qti.chi.override.so`)** over a forward-ported **out-of-tree CLO QCS8250 `camera-kernel` (`camera.ko`)** and **QTI `sm8850` Gralloc / IMapper 5**:

```text
Aperture / Camera2 Apps
        │
        ▼
android.hardware.camera.provider@2.4-service_64  (HIDL 2.4 legacy/0)
  ├── libcamhidl_shim        (HIDL mapper@2.x/3.x & camera.postproc@1.0 shim)
  ├── libOpenCL_cpu          (CPU OpenCL fallback for stock post-proc/algo blobs)
  ├── libcamera_metadata_shim + protobuf 3.9.1 vendorcompat
  └── Stock OnePlus 8T CamX / CHI / tuning / sensor / ArcSoft blobs
        │
        ├── Buffer Sharing: QTI sm8850 Gralloc + IMapper 5 (mapper.qti)
        │     ├── Shared with Mesa 26.2.3 Turnip (RGB UBWC + system-uncached)
        │     ├── Shared with drm_hwcomposer (/dev/dri/card2)
        │     └── Shared with mainline qcom-venus (v4l2_codec2 H.264/HEVC)
        │
        └── Kernel Driver: camera.ko (CLO QCS8250 camera-kernel + synx on ACK 6.18)
              ├── Titan 480 IFE / CSID / CSIPHY / CPAS / CDM / JPEG HW
              ├── ICP A5 coprocessor (CAMERA_ICP.elf) + BPS + IPE_0
              ├── CCI I2C + PM8008 camera PMIC (i2c2 @ 400 kHz)
              ├── OnSemi LC898124EP3 OIS firmware loader
              ├── PM8150L dual-LED flash (cam-flash-dev + white:flash)
              └── penguin,cam-gdsc-regulator bridge -> mainline camcc-sm8250 GDSCs
```

---

## 2. Hardware Inventory

| Camera ID | Sensor | Role | Resolution / Focal | Notes |
| :---: | :--- | :--- | :--- | :--- |
| `0` | Sony **IMX586** | Rear Wide (Main) | `4000×3000` (12 MP binned / 48 MP), `4.745 mm` | OnSemi `LC898124EP3` OIS, PDAF, 4K30, high-speed |
| `1` | Sony **IMX471** | Front | `2328×1748` (`2304×1728` JPEG), `3.74 mm` | 1080p30 |
| `2` | Sony **IMX481** | Rear Ultrawide (`0.6×`) | `4656×3496` (`4608×3456` JPEG), `1.94 mm` | 16 MP, 4K30 |
| `3` | GalaxyCore **GC5035** | Rear Macro | `2592×1944` (5 MP), `2.176 mm` | Fixed focus (~4 cm); omits `BACKWARD_COMPATIBLE` flag |
| `4` | GalaxyCore **GC02M1B** | Rear Mono | `1600×1200` (2 MP), `1.77 mm` | Monochrome filter sensor |
| `5–7` | Logical Multi-Cam | Combined Rear | Physical IDs `[2, 0]`, etc. | Ignored in Aperture via `config_ignoreLogicalAuxCameras` |

Additional camera hardware:
- **Camera PMIC**: `qcom,pm8008` on `&i2c2` (400 kHz, 8 mV LDO step granularity).
- **OIS**: OnSemi `LC898124EP3` on rear wide (IMX586).
- **Flash / Torch**: PM8150L LED flash (`white:flash` + 4 `cam-flash-dev` V4L2 subdevs).
- **ISP Coprocessor**: ICP A5 running stock `CAMERA_ICP.elf` over Titan 480 SMMU.

---

## 3. Repositories & What Each One Provides

| Repository | Branch | Purpose |
| :--- | :--- | :--- |
| `zenzer0s/mainline-kona` | `android17-6.18-lts-8t` | Mainline ACK 6.18 kernel, `sm8250-oneplus-kebab-camera.dtsi`, `i2c2` PM8008 node, `camcc-sm8250.c` GDSC cleanup |
| `mainline-kona/android_vendor_qcom_opensource_camera-kernel` | `kebab-6.18` | Out-of-tree CLO QCS8250 (`LA.VENDOR.13.2.2.c25-02000-QCS8250.0`) Titan 480 driver + `synx` + `LC898124EP3` OIS FW ported to ACK 6.18 |
| `mainline-kona/android_device_oneplus_kebab_mainline` | `main` | `camera.mk`, `libcamhidl_shim`, `libOpenCL_cpu`, `camxoverridesettings.txt`, `media_profiles_V1_0.xml`, `KebabMainlineApertureResTarget` RRO, init/ueventd/SELinux |
| `mainline-kona/android_device_oneplus_kebab_mainline-firmware` | `main` | Stock OnePlus 8T CamX/CHI libs, sensor/chromatix/tuning configs, ArcSoft/OPlus algo libs, `CAMERA_ICP.elf` |
| `mainline-kona/android_hardware_qcom_display` | `lineage-24.0-caf-sm8850` | QTI `sm8850` Gralloc / IMapper 5 (`mapper.qti`) adapted for mainline DMA-BUF heaps, Turnip RGB UBWC, SM8250 Venus NV12, and `PIXEL_FORMAT_REQUESTED` |
| `mainline-kona/android_vendor_qcom_opensource_display-commonsys-intf` | `lineage-24.0` | `MetaData_t::pixelFormatRequested` (ABI-preserving append) for IMapper 5 |
| `mainline-kona/android_external_v4l2_codec2` | `lineage-24.0` | Mainline `qcom-venus` Codec2 HAL with non-coherent DMA-BUF sync and encoder output buffer size fix |
| `mainline-kona/android_vendor_lineage` | `lineage-24.0` | 32-bit arm `asm/sigcontext.h` header clean fix |
| `mainline-kona/manifests` | `main` | Repo local manifest (`default.xml`) wiring all repositories together |

---

## 4. Major Components & Engineering Work

### 4.1 Unified Gralloc (`sm8850` QTI Gralloc + IMapper 5)
Stock `camera.qcom.so` expects Qualcomm `private_handle_t` and `libqdMetaData.so`, which `minigbm` does not provide. We replaced `minigbm` with `hardware/qcom-caf/sm8850/display/hal/gralloc` (`TARGET_GRAPHICS_ALLOCATOR_HAL := qti`):
- **Mainline DMA-BUF Heaps**: Symlinked `/dev/dma_heap/system` → `qcom,system`, `system-uncached` → `qcom,system-uncached`, and `system` → `qcom,display` in `init.kebab.rc`, and set `vendor.gralloc.use_dma_buf_heaps=1`.
- **120 Hz UI Smoothness & Turnip RGB UBWC**:
  - Initially switching from `minigbm` to QTI Gralloc caused a 120 Hz QS pull-down blur regression (`28.3%` jank, `21 ms` median) because all GPU/UI buffers were allocated from cached `system` without UBWC.
  - Updated `gr_dma_mgr.cpp`, `gr_dma_legacy_mgr.cpp`, `gr_adreno_info.cpp`, `gr_utils.cpp`, and `QtiMapper5.cpp` to allocate pure GPU/display/video/camera buffers from `system-uncached` and auto-enable RGB UBWC (`DRM_FORMAT_MOD_QCOM_COMPRESSED`) for Mesa Turnip swapchain/UI surfaces (`vendor.gralloc.disable_ubwc=0`, `vendor.gralloc.enable_fb_ubwc=1`).
  - **Result**: Verified live at **0.51% jank (5/976 frames)**, **6 ms median**, **0 missed vsyncs**, with UBWC active on all UI/blur/FB surfaces and `116/120` buffers on `system-uncached`.
- **IMapper 5 `PIXEL_FORMAT_REQUESTED` Fix (ABI-preserving)**:
  - Android 17 `Gralloc5::validateBufferSize` checks `StandardMetadataType::PIXEL_FORMAT_REQUESTED == requested_format`. QTI Gralloc resolved `YCBCR_420_888 (35)` to `NV21_ZSL (275)` and returned `275`, breaking `v4l2_codec2` (`Format didn't match, expected 35 got 275`).
  - Appended `int32_t pixelFormatRequested` to the end of `MetaData_t` (zero changes to `private_handle_t` or existing `MetaData_t` offsets), populated it in `BufferManager::AllocateBuffer`, and returned it for `PIXEL_FORMAT_REQUESTED` in `gr_buf_mgr.cpp` / `gr_utils.cpp`.

### 4.2 Mainline Kernel & Device Tree (`mainline-kona`)
- Added `sm8250-oneplus-kebab-camera.dtsi` describing Titan 480 subdevices, SMMU context banks, CCI buses, all 5 sensors/EEPROMs/actuators, OIS, and PM8150L flash subdevs.
- Enabled `&i2c2` at `400 kHz` so the `qcom,pm8008` camera PMIC probes.
- Aligned PM8008 LDO min/max voltages in DT to 8 mV steps (e.g., `2896000..2904000`, `1096000..1104000`) to eliminate regulator `-EINVAL` failures so all 5 sensors and EEPROMs probe cleanly.
- Removed the unused `sbi_gdsc` node, `gcc_ahb_clk` from `cam-cpas`, and `cam_cc_gdsc_clk` from `camcc-sm8250.c` so all 5 camera GDSCs (`titan_top`, `ife_0`, `ife_1`, `bps`, `ipe_0`) cleanly power-collapse to `disabled / users=0` when the camera closes.

### 4.3 Out-of-Tree `camera-kernel` + `synx` Port (`kona-camera-kernel`)
- Ported CLO QCS8250 `camera-kernel` + `synx` to ACK 6.18 (`TARGET_KERNEL_EXT_MODULES := camera-kernel`, loaded via `insmod /vendor/lib/modules/camera.ko` in `post-fs`, waiting for `/dev/v4l-subdev25` before starting `vendor.camera-provider-2-4`).
- Implemented `cam_gdsc_regulator.c` (`penguin,cam-gdsc-regulator`) to bridge CamX's regulator-based GDSC power/hw-mode control to mainline `genpd` domains.
- Ported the OnePlus 8T **OnSemi `LC898124EP3` OIS firmware loader** (`cam_ois_lc898124.{c,h}` + `onsemi_fw/LC898124/`) with DT parsing in `cam_ois_soc.c`; verified checksum parity (`VerifySUM=0xf02f9275 == Parity`) in ~140 ms per open.

### 4.4 Userspace Shims & Aperture / Media Configuration
- **`libcamhidl_shim`**: Bridges stock HIDL `mapper@2.0/3.0`, `mapperextensions@1.0/1.1`, and `camera.postproc@1.0` calls onto our `sm8850` QTI Gralloc / IMapper 5 stack.
- **`libOpenCL_cpu`**: Satisfies stock post-processing/algorithm blobs looking for `libOpenCL.so` when running on Mesa Turnip.
- **Aperture Aux Camera RRO (`KebabMainlineApertureResTarget`)**:
  - `config_enableAuxCameras = true`
  - `config_ignoreLogicalAuxCameras = true` (hides logical IDs `5..7`)
  - `config_backwardCompatibleCameraIds = ["3"]` (exposes GC5035 macro despite omitted `BACKWARD_COMPATIBLE` metadata capability)
  - `vendor.camera.aux.packagelist=org.lineageos.aperture` in `vendor.prop`.
- **Media Profiles (`media_profiles_kebab.xml`)**:
  - Overrides `device/mainline/qcom-common`'s placeholder 480p/AMRNB profile with OnePlus 8T profiles for `cameraId` `0..4` (up to 4K30 on wide/ultrawide, 1080p30 on front/macro, 720p30 on mono, AAC 48 kHz stereo).

---

## 5. Key Bugs Diagnosed & Fixed

1. **Kernel Panic #1 — TLMM `gpio_device` kref underflow (`__srcu_read_unlock+0x44`)**
   - *Cause*: On OIS power-up failure, `cam_ois_core.c` `pwr_dwn:` did not reset `cam_ois_state` to `CAM_OIS_ACQUIRE`, causing `CAM_RELEASE_DEV` to double-free GPIO 140 on every retry. In Linux 6.18 `gpiolib.c`, `gpiod_free()` unconditionally calls `gpio_device_put()`, underflowing TLMM's kref to 0 after ~26 retries.
   - *Fix*: Reset `cam_ois_state` and release `packet_handle` on `pwr_dwn:` in `cam_ois_core.c`, and added `bool gpio_requested` tracking + partial-failure unwind in `cam_sensor_util.c`.

2. **Kernel Panic #2 — `kmalloc-8` SLUB freelist corruption (`__kmalloc_noprof+0x510`)**
   - *Cause*: Upstream Qualcomm heap overflow in `cam_ife_hw_mgr.c:3046,3135` — `kzalloc(sizeof(struct cam_isp_in_port_generic_info *))` allocated only 8 bytes (`kmalloc-8`), so multi-port sensors (IMX586 PIX + RDI) overwrote the adjacent SLUB freelist pointer when writing `in_ports[1]`.
   - *Fix*: Replaced both allocations with `kcalloc(acquire_hw_info->num_inputs, sizeof(... *), GFP_KERNEL)` with NULL guards.

3. **Corrupted / Split-Frame Photos Across Lenses (Non-Coherent SMMU Cache Coherency)**
   - *Cause*: Under `CONFIG_DMABUF_HEAPS`, upstream `cam_mem_mgr_cache_ops()` in `cam_mem_mgr.c` called `dma_buf_begin_cpu_access(dmabuf, DMA_TO_DEVICE)` (a no-op on ARM64 `system_heap`) followed by `dma_buf_end_cpu_access(dmabuf, DMA_BIDIRECTIONAL)` even for `CAM_MEM_INV_CACHE`. Instead of invalidating the CPU cache before reading Titan 480 DMA output, it flushed stale dirty CPU cache lines from earlier frames over freshly captured photos in RAM.
   - *Fix*: Dispatched `CAM_MEM_CLEAN_CACHE` → `dma_buf_end_cpu_access(DMA_TO_DEVICE)`, `CAM_MEM_INV_CACHE` → `dma_buf_begin_cpu_access(DMA_FROM_DEVICE)`, and `CAM_MEM_CLEAN_INV_CACHE` → `end(DMA_BIDIRECTIONAL)` + `begin(DMA_FROM_DEVICE)`.

4. **Video Recording `VIDIOC_QBUF` Failure on `qcom-venus` (`[cap] __prepare_dmabuf: failed to attach dmabuf`)**
   - *Cause*: After `V4L2Encoder::configureOutputFormat()` negotiated a 2 MB `CAPTURE` buffer (`inst->output_buf_size = 2097152`), `configureInputFormat()` called `G_FMT(CAPTURE)`. Mainline `venus` `venc_g_fmt()` recomputes minimum `framesz` (`1382400` for 720p), shrinking `mOutputBufferSize`, while `venc_queue_setup()` (`REQBUFS`) kept `max(framesz, output_buf_size) = 2097152`. `vb2_dc_attach_dmabuf()` then rejected the smaller 1.3 MB DMA-BUF with `-EFAULT`.
   - *Fix*: Prevented `V4L2Encoder::configureInputFormat()` from shrinking `mOutputBufferSize` and sized `enqueueOutputBuffer()` allocations to `std::max(mOutputBufferSize, buffer->getPlaneSize(0))`.

5. **ICP A5 Firmware Data Abort (`FSR=0x5 FAR=0xff8xxxxx`) → Camera Provider Watchdog `SIGABRT`**
   - *Cause*: In DT, `msm_cam_smmu_icp` defines an IO window `[0x10c00000..0xfef00000)` split by a discard hole `[0xdff00000..0xe0200000)`, and `ife`/`jpeg`/`cpas-cdm0` end at `0xe0000000`. Mainline Linux 6.18 `dma-iommu` ignores downstream `qcom,iommu-dma-addr-pool` / discard-region hooks and allocates IOVAs top-down from `0xffffffff`, handing out `0xff8xxxxx` addresses above the ICP A5 internal MMU ceiling `0xfef00000`. Whenever ICP A5 dereferenced one of those buffers (commonly during lens/mode switching), the A5 took an ARMv7 Section Translation Fault (`FSR=0x5`), tripping its watchdog and hanging `cam_icp_process_stream_settings` (`-110`) until CamX aborted `vendor.camera-provider-2-4`.
   - *Fix*: In `cam_smmu_setup_cb()` (`cam_smmu_api.c`), capped `dev->bus_dma_limit` (which mainline `iommu_dma_alloc_iova()` honors via `min_not_zero(dma_limit, dev->bus_dma_limit)`) to `cb->discard_iova_start - 1` (`0xdfefffff` for `icp`, keeping all allocations inside the 3.24 GB hole-free `IO1` region) or `io_start + io_len - 1` (`0xdfffffff` for `ife`/`jpeg`/`cpas-cdm0`).

6. **CamX Dropping Every Video Frame (`#Drop Frame result error = 1`) Without `/dev/cvp`**
   - *Cause*: Disassembling `CamX::Session::HandleBufferCb()` (`camxsession.cpp:5089`) in stock `camera.qcom.so` revealed that for any `GRALLOC_USAGE_HW_VIDEO_ENCODER` stream, it unconditionally calls `SetPerFrameCVPMetadata()` (`camxsession.cpp:6491`) to attach `org.quic.camera.cvpMetaData` for Qualcomm's closed-source `msm_vidc` encoder. Because mainline has no `/dev/cvp` driver (`disableCVPDriver=TRUE`), `PreviewVideo_CVP0` produces `pCVPMetaData == NULL`; at `0x79f2d4`, `SetPerFrameCVPMetadata()` executed `mov w25, #0x1` (`CamxResultEFailed`), causing `HandleBufferCb()` to drop every video frame with `CAMERA3_MSG_ERROR_BUFFER` before it ever reached `c2.v4l2.avc.encoder`.
   - *Fix*: Patched 1 instruction in `camera.qcom.so` (`0x79f2d4`: `39 00 80 52` `mov w25, #0x1` → `f9 03 1f 2a` `mov w25, wzr`) so missing CVP metadata is treated as non-fatal (`CamxResultSuccess`).

---

## 6. Verification Status & Next Steps

### Verified Working
- All 5 physical sensors probed and enumerated; zero kernel panics and zero ICP A5 Data Aborts across repeated open/close, capture, and rapid lens/mode switches.
- **All 5 lenses producing crisp, glitch-free photos**:
  - Rear Wide (`IMX586` 12 MP + `LC898124EP3` OIS + flash on/off)
  - Rear Ultrawide (`IMX481` 16 MP)
  - Rear Macro (`GC5035` 5 MP)
  - Rear Mono (`GC02M1B` 2 MP — true crisp monochrome)
  - Front (`IMX471`)
- **Live Camera Video Recording (`PreviewVideo` → `c2.v4l2.avc.encoder` on `qcom-venus` + AAC audio)** verified working end-to-end in Aperture (including 4K30).
- QS Flashlight and Aperture flash photo both working natively.
- All 5 camera GDSCs (`titan_top`, `ife_0`, `ife_1`, `bps`, `ipe_0`) collapse cleanly to `disabled / users=0` when idle.
- 120 Hz UI smoothness verified at `0.51%` jank (`6 ms` median) with Turnip RGB UBWC.

### Next / Pending
- SELinux policy audit for Enforcing mode (`/mnt/vendor/persist/camera` `vendor_persist_camera_file` and `mediacodec` `/sys/devices/soc0/soc_id`).
- Post-camera UI smoothness polish (GPU devfreq `polling_interval`, `powerhint.json` audit).
- Optional future exploration: mainline `qcom-venus` HEVC encode / 4K60, or out-of-tree `msm_vidc` + QTI Codec2 for NV12 UBWC zero-copy, 240 fps slow-mo, 10-bit HDR10, and Widevine L1.
