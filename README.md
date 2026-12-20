# 璐璐卡 · Luruka

[在 LangCore Studio 中打开](https://langcore-live2d-studio.togetherconsider.workers.dev/?pkg=yuehuabumie/luruka-live2d) · [7 秒动作演示](preview/luruka.mp4) · [下载分层 PSD](https://github.com/yuehuabumie/luruka-live2d/raw/refs/heads/main/art/luruka.psd)

<img src="art/master.png" alt="璐璐卡的半身正面母图" width="440">

璐璐卡的半身模型由 103 个运行时部件组成，支持转头、眨眼、视线跟随、口型和表情切换。每条辫子在原稿中分为 7 层，导出时合成一张贴图。发扣和辫节共用连续网格，转头时一起摆动。每只兽耳分为外廓、内耳底、耳尖高光、耳根投影、绒毛底和绒尖亮面。

## 导入与编辑

在 [LangCore Live2D Studio](https://github.com/Misakago/langcore-live2d-studio) 的 GitHub 扩展包入口输入 `yuehuabumie/luruka-live2d`，或使用上方的直达链接。运行时读取 [langcore.json](langcore.json) 和 [角色包](characters/luruka)。项目采用 LangCore 的 schema 2 格式，未包含 Cubism 工程或 moc3 文件。

- [分层原稿](art/luruka.psd) 包含 16 组、115 层，部分表情图层默认隐藏。
- [透明拆件](art/sheets) 与 [正面母图](art/master.png) 共用 1188 × 1584 画布。[坐标清单](art/manifest.json) 记录每层在画布上的矩形，单位为像素。左右以角色自身视角为准。
- [拆件总览](preview/parts.png) 和 [兽耳细节](preview/ears.png) 可用于核对图层。预览视频使用模拟面捕输入，无音频。

模型基于正面原画制作，结合 GPT 图像补绘、手工勾线和网格变形。大幅转头或抬臂时，发梢与尾根仍可能出现细小接缝。素材使用见[授权说明](characters/luruka/LICENSE.md)。
