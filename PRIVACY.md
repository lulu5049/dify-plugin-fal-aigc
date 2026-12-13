# Privacy policy for Video Studio for fal.ai

This independent plugin runs in the Dify plugin environment. The maintainer operates no relay, analytics endpoint or separate user database for this plugin.

## Data flow and purpose

- Dify manages the fal API key as a provider credential. The runtime sends it in the Authorization header over HTTPS to queue.fal.run to submit jobs, check status and retrieve results. Saving credentials only checks their format locally.
- For the tools you run, fal receives the prompt, selected generation settings, and any supplied media URLs or image content required for inference or merging. Uploaded images may be encoded as data URIs. The fal service may fetch remote media from its host. A signed link may grant access to the file.
- Job lookups send the model route and request ID. Dify receives job identifiers, status, queue position when available, output links and optional image previews. Dify or the viewer may contact the media host. The plugin does not download video files.
- Prompts, images, videos and URLs may contain personal information. Use only content you have permission to share with fal. Do not include confidential information or credentials in media links or prompts.

## Storage, logs and control

The plugin does not persist a separate copy of your inputs or intentionally log API keys, prompts, media or provider response bodies. Dify workflow history, infrastructure logs, media hosts and fal may retain inputs, outputs, identifiers or errors under their own policies. The plugin does not set those retention periods. A workflow timeout does not delete a remote job.

Review the [fal privacy policy](https://fal.ai/legal/privacy-policy) and your Dify operator's policy before use. Remove credentials in Dify and revoke exposed keys in fal. Contact the respective service or workspace administrator for retention and deletion requests.

For plugin questions use [GitHub Issues](https://github.com/lulu5049/Dify-Plugin-Fal-Aigc/issues). Never post secrets, identifying media or private links in a public issue.
