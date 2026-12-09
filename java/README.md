# Muse Video Java SDK for RunAPI

Use `ai.runapi:runapi-muse-video` to create Muse Video tasks from a prompt or a single image.

## Install

Gradle:

```kotlin
dependencies {
  implementation("ai.runapi:runapi-muse-video:0.3.0")
}
```

Maven:

```xml
<dependency>
  <groupId>ai.runapi</groupId>
  <artifactId>runapi-muse-video</artifactId>
  <version>0.3.0</version>
</dependency>
```

Use the BOM when multiple RunAPI Java modules are installed:

```kotlin
dependencies {
  implementation(platform("ai.runapi:runapi-bom:0.12.2"))
  implementation("ai.runapi:runapi-muse-video")
}
```

## Quick start

```java
import ai.runapi.musevideo.MuseVideoClient;
import ai.runapi.musevideo.types.CompletedImageToVideoResponse;
import ai.runapi.musevideo.types.ImageToVideoModel;
import ai.runapi.musevideo.types.ImageToVideoParams;
import ai.runapi.musevideo.types.TextToVideoModel;
import ai.runapi.musevideo.types.TextToVideoParams;
import ai.runapi.core.polling.TaskCreateResponse;

try (MuseVideoClient client = MuseVideoClient.builder()
    .apiKey(System.getenv("RUNAPI_API_KEY"))
    .build()) {
  TaskCreateResponse task = client.textToVideo().create(
      TextToVideoParams.builder()
          .model(TextToVideoModel.MUSE_VIDEO_V1)
          .prompt("A city at dawn")
          .build()
  );

  CompletedImageToVideoResponse completed = client.imageToVideo().run(
      ImageToVideoParams.builder()
          .model(ImageToVideoModel.MUSE_VIDEO_V1)
          .prompt("Animate this scene")
          .imageUrl("https://cdn.runapi.ai/public/samples/image.jpg")
          .build()
  );
}
```

Use `create()` and `get()` for asynchronous workflows, or `run()` to poll until completion. RunAPI-generated file URLs are temporary. Download and store generated videos in your own durable storage within 7 days; do not treat returned URLs as long-term assets.

## Links

- [Model reference](https://runapi.ai/models/muse-video)
- [API reference](https://runapi.ai/docs/api/muse-video/text-to-video)
- [SDK docs](https://runapi.ai/docs/resources/sdks)
- [Pricing and rate limits](https://runapi.ai/models/muse-video)
- [Repository](https://github.com/runapi-ai/muse-video-sdk)

## License

Licensed under the Apache License, Version 2.0.
