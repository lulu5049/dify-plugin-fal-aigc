## 简介

fal.ai 视频工作室提供五个工具，可在 Dify 中生成图片和视频、拼接多个镜头，以及查询已有任务的进度和结果。

## 配置

1. 在 Dify 中安装 **fal.ai 视频工作室**。
2. 前往 [fal API Keys](https://fal.ai/dashboard/keys) 创建密钥，确认账户有相应的模型权限和足够的余额。
3. 打开「工具 → fal.ai 视频工作室」，在「Fal API 密钥」中粘贴密钥并保存。插件通过 HTTPS 连接到 `queue.fal.run`。

## 工具功能

### Z-Image Turbo 文生图

输入提示词，默认生成一张 16:9 图片。可调整图片尺寸、设置随机种子，并将输出的 `image_url` 用作视频参考帧。

### MiniMax H3 Max 文生视频

用文字描述场景和画面中的动作，可设置时长、分辨率和画幅比例。默认生成 5 秒、480P、16:9 的视频。

### MiniMax H3 Max 图生视频

上传首帧、尾帧或首尾两帧，也可以直接填写图片的 HTTPS 链接。用提示词描述画面如何变化，默认生成 5 秒、480P 的视频。

### FFmpeg 多视频拼接

按播放顺序将至少两段视频链接填入 `video_url_1` 至 `video_url_5`。超过五段时，将其余链接追加到 `video_urls`，每行一个或使用 JSON 数组。

### 查询 Fal 任务 / 获取结果

选择原模型并输入任务编号 `request_id`，即可查看进度。任务完成后通过 `url` 获取结果。生成超时时，先查询原任务，避免重复提交和计费。

## 使用方法

### Chatflow / Workflow 应用

1. 添加「Z-Image Turbo 文生图」节点，输入提示词。
2. 将输出的 `image_url` 分别接入两个「图生视频」节点，为两个镜头填写不同的动作提示词。
3. 将两段 `video_url` 按顺序接入「多视频拼接」节点，输出的 `video_url` 即为成片链接。

### Agent 应用

为 Agent 添加所需工具。例如，添加「文生视频」后，向 Agent 描述场景，让它生成一段短视频。

[插件源码](https://github.com/lulu5049/Dify-Plugin-Fal-Aigc)
