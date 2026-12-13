# Video Studio for fal.ai

Build a multi-shot video from a prompt, a storyboard image, or existing clips. This independent Dify tool plugin uses your fal account. It is maintained by lulu5049 and is not affiliated with fal or MiniMax.

[Source repository](https://github.com/lulu5049/Dify-Plugin-Fal-Aigc) · [Support and bug reports](https://github.com/lulu5049/Dify-Plugin-Fal-Aigc/issues) · [Privacy](PRIVACY.md)

Maintainer contact: oneera.lulu@gmail.com

## Installation and credentials

1. Use a Dify workspace that permits plugin installation. If your administrator permits local packages, choose Plugins, Install Plugin, Local File and select the release's .difypkg file. For GitHub installation, use the source repository above and select the matching release asset.
2. Sign in to [fal](https://fal.ai/dashboard/keys), create an API key with inference access, and confirm your account has access to the selected models. Check [pricing](https://fal.ai/pricing) first. Generation and merging can incur costs.
3. Open the plugin's provider settings. Paste the key alone into **Fal API Key** and save. Saving checks the key format locally. Only an actual API request verifies access. Never put the key in a prompt, exported workflow, screenshot, or issue.
4. In Dify Studio, add a tool node and select a tool below. The runtime needs outbound HTTPS access to queue.fal.run. Media supplied by URL must be accessible to fal without a browser login. Your browser or Dify may need access to the returned media host to display previews.

## Tools and outputs

| Tool | Inputs and defaults | Output |
| --- | --- | --- |
| Z-Image Turbo | Prompt, optional size and seed. One 16:9 JPEG, 8 steps. Disable return_file to omit the preview. | image_url |
| MiniMax H3 Max Text to Video | Prompt, duration, resolution, aspect ratio. Defaults to 5 seconds, 480P, 16:9. | video_url |
| MiniMax H3 Max Image to Video | Prompt and at least one first or last frame. Choose a Dify upload or an HTTPS link for each. Defaults to 5 seconds, 480P. | video_url |
| FFmpeg Merge Videos | Set video_url_1 and video_url_2. Slots 3 through 5 are optional. Append more using video_urls as a JSON array or one URL per line. Optional target_fps. | video_url |
| Check Fal Job | Original model and request_id, using the same fal account. One status check per run. | url when completed |

Use JPEG, PNG or WebP frames up to 15 MiB each. An uploaded frame takes precedence over a URL for the same position. Dify and model limits may be lower. Videos are returned by link. Save the finished media before the links expire.

## Example workflow

1. Generate an image with the prompt "A blue ceramic cup on a light oak table in morning sunlight."
2. Connect image_url to the first frame of two Image to Video nodes. Give the first the prompt "Slow push toward the cup" and the second "Camera moves to the right as steam rises."
3. Connect each video_url to a separate numbered input on Merge Videos, in playback order. Expose its video_url at the workflow end. This example submits four potentially billable jobs.

## Recover an existing job

Generation nodes return a URL only after completion. Their JSON includes model, request_id, status and the media URL. The default polling window is 540 seconds, with a maximum of 840. An outer Dify timeout may interrupt the node earlier. A timeout does not cancel a fal job.

Copy the request ID from the error, the node JSON, or fal request history. Run **Check Fal Job** with the original model. For IN_QUEUE or IN_PROGRESS check again later. For COMPLETED read url. On failure check your fal history, account access and media URLs before submitting again. If submission was interrupted before an ID arrived, check history first.

## Version 0.3.4

Existing provider and tool identifiers are unchanged. Job recovery and missing-link fallbacks now use the fal owner/app queue routes. The legacy logs field on pending checks is empty to avoid copying provider logs into workflows. See the [fal queue reference](https://fal.ai/docs/documentation/model-apis/inference/queue).
