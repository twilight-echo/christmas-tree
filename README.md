# 🎄 Grand Luxury Tree v17.6.5

手势控制的 3D 粒子圣诞树，Three.js + MediaPipe Hands 实现，纯前端、无构建步骤。

## 来源

页面源码来自 [Hwescon/christmas-tree-v17.6](https://github.com/Hwescon/christmas-tree-v17.6)（原版为单文件、依赖 jsDelivr CDN）。本仓库只做了一件事：把 three.js、MediaPipe 与手势模型文件下载到同目录自托管，其余代码未改动，因此**不依赖任何第三方 CDN，断网也能跑**。

## 文件说明

| 文件 | 作用 |
| --- | --- |
| `index.html` | 页面主体（含全部样式与逻辑） |
| `three.module.js` | three.js r160 核心 |
| `EffectComposer.js` / `RenderPass.js` / `UnrealBloomPass.js` / `ShaderPass.js` / `MaskPass.js` / `Pass.js` / `CopyShader.js` / `LuminosityHighPassShader.js` / `RoomEnvironment.js` | three.js 后处理与环境模块 |
| `vision_bundle.mjs` + `vision_wasm_*` | MediaPipe Tasks Vision（手势识别） |
| `hand_landmarker.task` | 手部关键点模型 |

## 用法

- 直接用浏览器打开本页即可看到圣诞树；点右上角「全屏显示」进入沉浸模式。
- 摄像头手势需要 **HTTPS 或 localhost** 才能授权（GitHub Pages 自带 HTTPS，可直接用）。摄像头画面只在本地处理，不会上传。
- 快捷键：`Space` 聚合、`Z` 散开、`X` 抓取照片。

## 版权

页面代码版权归原作者所有，本仓库仅作静态托管与依赖本地化。如需商用请先联系原作者确认授权（上游仓库未声明开源许可证）。