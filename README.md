# 圣诞树 · Christmas Tree

基于 [Hwescon/christmas-tree-v17.6](https://github.com/Hwescon/christmas-tree-v17.6)（v17.6.5）定制的照片圣诞树页面：

- 72 张个人照片已压缩后嵌入页面，组成圣诞树并随树旋转。
- 背景音乐已嵌入页面（实际容器为 MP4/AAC，页面按 `audio/mp4` 解码）。
- Three.js 0.160.0、MediaPipe Tasks Vision 0.10.3、手势模型与所用字体均已本地化到 `vendor/`，页面运行时不依赖 jsDelivr / Google CDN。
- 支持小键盘 `Space` / `Z` / `X`、拖拽闪光星星、鼠标/触摸旋转、摄像头手势与照片上传管理。

## 本地预览

在仓库根目录运行：

```powershell
python -m http.server 8123 --bind 127.0.0.1
```

然后访问 `http://127.0.0.1:8123/`。摄像头手势需要 `localhost` 或 HTTPS，本地直接用 `file://` 打开时只有部分功能可用。

## 目录

- `index.html`：完整页面（照片、音乐内嵌）。
- `vendor/`：本地化的 Three.js、MediaPipe、手势模型与字体。

## 说明

- 页面标题与文字可在左侧“场景定制”里修改。
- 摄像头权限被拒绝时，树和照片功能仍可正常使用。
- 所有依赖保留各自原始许可：Three.js（MIT）、MediaPipe（Apache-2.0），字体来自 Google Fonts（SIL Open Font License）。
