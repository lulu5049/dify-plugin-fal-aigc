## Overview

Video Studio for fal.ai lets you generate images and video clips, merge clips into a single video, and retrieve results from earlier jobs in Dify.

## Configuration

1. Install **Video Studio for fal.ai** in Dify.
2. Create a key on the [fal API Keys page](https://fal.ai/dashboard/keys). Check that your account has model access and sufficient credit.
3. Open **Tools → Video Studio for fal.ai** and paste the key into **Fal API Key**. The plugin connects to `queue.fal.run` over HTTPS.

## Tool Features

### Z-Image Turbo — Generate Image

Enter a prompt to generate a 16:9 image by default. Choose a different size or set a seed as needed. Use `image_url` as a reference frame for video generation.

### MiniMax H3 Max — Text to Video

Describe a scene and its motion. Choose the duration, resolution and aspect ratio. The default is a 5-second, 480P clip in 16:9.

### MiniMax H3 Max — Image to Video

Upload a first frame, a last frame or both, or supply HTTPS image URLs. Describe how the scene should move. The default is a 5-second, 480P clip.

### FFmpeg — Merge Videos

Connect at least two clips in playback order using `video_url_1` through `video_url_5`. For more clips, append their URLs in `video_urls`, one per line or as a JSON array.

### Check Fal Job / Fetch Result

Select the original model and enter the `request_id` to check progress or retrieve the finished media via `url`. After a timeout, use this tool to avoid submitting the same job twice.

## Usage

### Chatflow / Workflow Apps

1. Add **Z-Image Turbo** and enter a prompt.
2. Connect its `image_url` to two **Image to Video** nodes. Give each a different motion prompt.
3. Pass both `video_url` outputs to **Merge Videos** and use the resulting `video_url` as the final video.

### Agent Apps

Add the tools your agent needs. For example, enable **Text to Video** and ask the agent to generate a short clip from a scene description.

[Source code](https://github.com/lulu5049/Dify-Plugin-Fal-Aigc)
