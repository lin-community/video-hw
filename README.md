# video-hw

English | [简体中文](README.zh-CN.md)

Cross-platform hardware video codec bridge for Lin (`>=0.22.0-rc.1`) implementing **`player.VideoCodec`** via **`dynload`**, with dynamic runtime probing for **VideoToolbox** (macOS), **VA-API / `libva`** (Linux), **NVENC/NVDEC** (`libnvcuvid` / `nvEncodeAPI`), and **MediaCodec** (`libmediandk`).

## Features

- **Exact `player.VideoCodec` implementation**: `VideoHwCodec` plugs directly into `player.MediaPlayer` (`Name`, `DecodeFrame`, `Flush`), plus `Reset` and `Close`.
- **Dynamic backend probing**: `ProbeBackend` / `ProbeAllBackends` check OS hardware libraries gracefully without failing when unavailable.
- **Pixel format conversion**: Zero-alloc fused BT.709 `Nv12ToRgba8888Into` and `BgraToRgba8888Into`.
- **Safe dynamic ABI (`dynload`)**: Scalar/pointer-only C ABI shim (`LIN_VIDEO_HW_SHIM_LIB`) with zero hard-linked OS libraries.

## Installation

```toml
[dependencies]
"lin-community/video-hw" = "^0.1.2"
```

## Benchmarks

Measured with `lin bench --opt speed --samples 5 --time 200ms .` (`Lin 0.22.0-rc.1`, `aarch64-macos`):

| Benchmark | Before (`0.1.1`) | After (`0.1.2`) | Speedup | B/op | allocs/op |
| --- | ---: | ---: | ---: | ---: | ---: |
| `BenchBgraToRgba64x64` | 5.9 us (0a) | 6.2 us (0a) | ~parity | 0 B | 0 |
| `BenchNv12ToRgba32x32` | 11.0 us (4a) | 4.9 us (0a) | 2.24x | 0 B | 0 |

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE).
