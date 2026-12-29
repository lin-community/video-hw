# video-hw

[English](README.md) | 简体中文

面向 Lin 的跨平台硬件视频编解码桥接库，基于 **`dynload 0.1.5`** 动态探测 **VideoToolbox**（macOS）、**VA-API / `libva`**（Linux）、**NVENC/NVDEC**（`libnvcuvid` / `nvEncodeAPI`）与 **MediaCodec**（`libmediandk`），完整实现 **`media_player.VideoCodec`**。

## 特性

- **完整实现 `media_player.VideoCodec`**：`VideoHwCodec` 可直接接入 `media_player.MediaPlayer`（`Name`、`DecodeFrame`、`Flush`），并支持 `Reset` 与 `Close`。
- **动态后端探测**：`ProbeBackend` / `ProbeAllBackends` 在缺少硬件库时优雅降级返回状态。
- **像素格式转换**：支持 `Nv12ToRgba8888Into`（复用 `media_player.Yuv420ToRgba8888Into` BT.709）与 `BgraToRgba8888Into`。
- **安全动态 ABI（`dynload 0.1.5`）**：标量/指针 C ABI（`LIN_VIDEO_HW_SHIM_LIB`），无硬链接 OS 库依赖。

## 安装

```toml
[dependencies]
"lin-community/video-hw" = "^0.1.0"
```

## 许可证

采用 Apache License 2.0 许可证，详见 [LICENSE](LICENSE)。
