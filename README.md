# 小猪出品 · 手势互动圣诞树 (v17.6)

Canvas 粒子圣诞树 + MediaPipe HandLandmarker 摄像头手势识别。

- 🖐️ 张开手掌：粒子散开成星云，左右移动控制旋转，上传的照片在星云中浮现
- ✊ 握拳：粒子重新聚集成圣诞树
- 📷 添加图片：右下角「＋ 添加图片」可从本机多选照片，仅存于浏览器本地（IndexedDB），不上传服务器；缩略图上的 × 可删除

## 在线体验

GitHub Pages 部署后访问：`https://<你的用户名>.github.io/christmas-tree-v17.6/`

> 摄像头 API 只在 HTTPS 或 localhost 下可用，所以必须通过 Pages 的 https 地址打开，直接双击本地 html 文件手势功能会被浏览器禁用。

## 手机使用

1. iPhone 用 Safari、安卓用 Chrome 打开上面的链接（不要用微信/QQ 内置浏览器）
2. 点「开启手势控制」→ 允许摄像头
3. 首次加载约 27MB（wasm + 模型已随仓库自托管），建议连 Wi-Fi

## 常见问题

- **模型加载失败**：页面会先尝试 GPU 代理，手机浏览器不支持 WebGL2 时自动回退 CPU；若仍失败，多为内置 WebView（微信/QQ/部分 App 内嵌）限制了 WebGL 或 WASM，请改用系统浏览器（Safari / Chrome）打开。
- 报错文案里的 `[Error名]` 可用于定位：`FetchError`/网络类多为连接不稳定，重试或换 Wi-Fi；`WebGL`/`GL` 类为显卡/上下文不支持，已自动走 CPU；`WebAssembly` 类为 wasm 实例化失败。

## 目录

```
index.html                 页面与逻辑
vendor/vision_bundle.mjs   MediaPipe tasks-vision
vendor/hand_landmarker.task 手部关键点模型
vendor/wasm/*              推理运行时
```

所有依赖均为相对路径自托管，国内网络不依赖 jsDelivr / googleapis。
