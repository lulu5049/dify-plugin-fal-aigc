# Video Studio for fal.ai 0.3.4 release checklist

The package ID remains `lulu5049/fal_aigc`. This release updates the display name and keeps all five tool IDs and workflow fields.

## Build and verify

Run the Build Dify Plugin workflow on the release branch. It runs offline tests, checks the real SDK in a separate interpreter, packages via the checksum-verified Dify CLI, and runs the Marketplace Toolkit validator. Download the validation report even if the gate fails. A successful push to main can create a public GitHub release. Marketplace publication is a separate action.

For a local check, use Python 3.12, Dify CLI 0.6.10, Mike Farah yq v4 and the toolkit revision pinned in the workflow. From the repository root run the following with the toolkit checked out at ../dify-marketplace-toolkit.

```bash
python -m pip install -r requirements.txt pytest pyyaml
python -m pytest -q tests
dify-plugin plugin package . -o ../fal_aigc_0.3.4.difypkg
python ../dify-marketplace-toolkit/validator/validate-difypkg.py ../fal_aigc_0.3.4.difypkg --output-dir ../validation-report
```

## Before requesting Marketplace review

1. Run all five tools in a test workspace with an authorized fal account. Generation and merging may incur costs. Record the Dify version and sanitized results. Verify recovery of an existing job, ordering of merged clips, and behavior after a timeout.
2. Fork [dify-plugins](https://github.com/langgenius/dify-plugins). Place the single package at `lulu5049/fal_aigc/fal_aigc-0.3.4.difypkg`. Retain the upstream PR template and check current requirements before submitting.
3. Provide the public source URL, monitored contact email from the manifest, validation summary and actual test evidence. Explain that this tool combines storyboard images, paired keyframes, clip merging and recovery across video jobs.
4. Disclose medium risk for user-supplied images and media URLs sent to fal. The plugin uses provider credentials for queue.fal.run, disallows redirects on authenticated requests and uses 25-second status and 45-second submission/result timeouts. See PRIVACY.md. The plugin performs no local video processing or shell execution.
5. Run the validator again with `--pr-body-file` and the actual draft PR text to check capability disclosures. Automated checks do not replace maintainer approval.
