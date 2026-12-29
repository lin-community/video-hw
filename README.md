# video-hw

English | [简体中文](README.zh-CN.md)

Cross-platform hardware video codec bridge for Lin implementing **`media_player.VideoCodec`** via **`dynload 0.1.5`**, with dynamic runtime probing for **VideoToolbox** (macOS), **VA-API / `libva`** (Linux), **NVENC/NVDEC** (`libnvcuvid` / `nvEncodeAPI`), and **MediaCodec** (`libmediandk`).

## Features

- **Exact `media_player.VideoCodec` implementation**: `VideoHwCodec` plugs directly into `media_player.MediaPlayer` (`Name`, `DecodeFrame`, `Flush`), plus `Reset` and `Close`.
- **Dynamic backend probing**: `ProbeBackend` / `ProbeAllBackends` check OS hardware libraries gracefully without failing when unavailable.
- **Pixel format conversion**: `Nv12ToRgba8888Into` (reusing `media_player.Yuv420ToRgba8888Into` BT.709) and `BgraToRgba8888Into`.
- **Safe dynamic ABI (`dynload 0.1.5`)**: Scalar/pointer-only C ABI shim (`LIN_VIDEO_HW_SHIM_LIB`) with zero hard-linked OS libraries.

## Installation

```toml
[dependencies]
"lin-community/video-hw" = "^0.1.0"
```

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE).
