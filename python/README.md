# Muse Video Python SDK for RunAPI

Use `runapi-muse-video` to create Muse Video tasks from a prompt or a single image.

## Install

```bash
pip install runapi-muse-video
```

## Quick start

```python
from runapi.muse_video import MuseVideoClient

client = MuseVideoClient()  # reads RUNAPI_API_KEY, or pass api_key="sk-..."
task = client.text_to_video.create(model="muse-video-v1", prompt="A city at dawn")
result = client.text_to_video.get(task.id)
```

Use `create` and `get` for asynchronous workflows, or `run` to poll until completion. RunAPI-generated file URLs are temporary. Download and store generated videos in your own durable storage within 7 days; do not treat returned URLs as long-term assets.

## Links

- [Model reference](https://runapi.ai/models/muse-video)
- [API reference](https://runapi.ai/docs/api/muse-video/text-to-video)
- [SDK docs](https://runapi.ai/docs/resources/sdks)
- [Pricing and rate limits](https://runapi.ai/models/muse-video)
- [Repository](https://github.com/runapi-ai/muse-video-sdk)

## License

Licensed under the Apache License, Version 2.0.
