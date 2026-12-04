# 🎄 christmas-tree-v17.6

**Grand Luxury Tree v17.6.5** —— 单文件 Three.js 粒子圣诞树，支持 MediaPipe 手势控制。

## 在线预览

**https://jaycheng1118.github.io/christmas-tree-v17.6/**

## 功能

- 金色粒子聚合成的圣诞树，UnrealBloom 泛光
- 聚合 / 散开形态切换（`SPACE` / `Z` / `X`）
- MediaPipe 手势控制（需要摄像头；HTTPS 下可用）
- 场景定制：祝福语、字体、颜色、背景音乐、粒子密度、雪花
- 照片上传与管理、全屏、隐藏界面
- 单 HTML 文件，界面与逻辑全部内联

## 本地运行

直接双击 `index.html` 即可。

摄像头 / 手势功能需要 HTTPS 或 localhost，建议起一个本地服务器：

```bash
python -m http.server 8000
```

然后访问 <http://localhost:8000>。

## 外部依赖

首次打开需要联网加载：

- Three.js 0.160.0 — jsDelivr
- MediaPipe Tasks Vision 0.10.3 — jsDelivr
- Google Fonts

手势识别模型按需从 Google 存储加载；没有摄像头时会自动降级为鼠标/按钮控制。
