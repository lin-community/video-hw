# video-hw

[English](README.md) | 简体中文

面向 Lin（`>=0.22.0-rc.1`）的跨平台硬件视频编解码桥接库，基于 **`dynload`** 动态探测 **VideoToolbox**（macOS）、**VA-API / `libva`**（Linux）、**NVENC/NVDEC**（`libnvcuvid` / `nvEncodeAPI`）与 **MediaCodec**（`libmediandk`），完整实现 **`player.VideoCodec`**。

## 特性

- **完整实现 `player.VideoCodec`**：`VideoHwCodec` 可直接接入 `player.MediaPlayer`（`Name`、`DecodeFrame`、`Flush`），并支持 `Reset` 与 `Close`。
- **动态后端探测**：`ProbeBackend` / `ProbeAllBackends` 在缺少硬件库时优雅降级返回状态。
- **像素格式转换**：支持零分配融合 BT.709 `Nv12ToRgba8888Into` 与 `BgraToRgba8888Into`。
- **安全动态 ABI（`dynload`）**：标量/指针 C ABI（`LIN_VIDEO_HW_SHIM_LIB`），无硬链接 OS 库依赖。

## 安装

```toml
[dependencies]
"lin-community/video-hw" = "^0.1.2"
```

## 性能基准

在 `lin bench --opt speed --samples 5 --time 200ms .`（`Lin 0.22.0-rc.1`，`aarch64-macos`）下实测：

| 基准测试 | 优化前（`0.1.1`） | 优化后（`0.1.2`） | 加速比 | B/op | allocs/op |
| --- | ---: | ---: | ---: | ---: | ---: |
| `BenchBgraToRgba64x64` | 5.9 us (0a) | 6.2 us (0a) | ~持平 | 0 B | 0 |
| `BenchNv12ToRgba32x32` | 11.0 us (4a) | 4.9 us (0a) | 2.24x | 0 B | 0 |

## 许可证

采用 Apache License 2.0 许可证，详见 [LICENSE](LICENSE)。
