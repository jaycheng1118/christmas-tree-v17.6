# 🎄 christmas-tree-v17.6

会发光的卡通圣诞树，纯 **HTML + CSS + Canvas** 单文件实现，是桌面版
`ChristmasTree/christmas_tree.py`（Python + Pillow 分层窗口）的网页移植。

## 在线预览

**https://jaycheng1118.github.io/christmas-tree-v17.6/**

## 特点

- 三层树冠、厚重描边、下摆积雪与霜点
- 彩灯呼吸闪烁，带彩色柔光晕
- 星星呼吸发光，周围有飘动星屑
- 前后两层雪花，纵深飘落
- 两只小雪地礼物、树后薄荷色光晕
- 无任何依赖，单文件，离线也能打开
- 响应式布局，适配手机与桌面
- 支持 `prefers-reduced-motion`（系统开启“减少动态效果”时显示静态画面）

## 本地运行

直接双击 `index.html` 即可。

或者起一个本地服务器：

```bash
python -m http.server 8000
```

然后访问 <http://localhost:8000>。

## 部署

仓库已通过 GitHub Pages 发布，入口为 `index.html`。

如需自行部署：仓库 **Settings → Pages → Source** 选择
`Deploy from a branch`，分支选 `main`，目录选 `/ (root)`，保存即可。
