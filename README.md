# OnDevice AI Models

This repository stores model metadata and release assets for on-device AI
experiments.

The goal is to test mobile apps that can download an AI model once, keep it on
the device, and run inference locally without depending on a server for every
request.

## Why

On-device AI is useful for exploring:

- offline usage after the model is downloaded
- user data staying on the device
- lower latency for small local AI tasks
- model versioning without shipping a new app build
- future custom or fine-tuned model distribution

## How It Is Used

Apps read `models.json` to discover available models. Large model binaries are
uploaded separately as GitHub Release assets instead of being committed directly
to git.

This keeps the repository lightweight while still allowing apps to download
specific model versions when needed.

Model binaries are treated as release artifacts, not source files.
