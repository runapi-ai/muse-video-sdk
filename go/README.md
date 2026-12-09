# Muse Video Go SDK for RunAPI

Use `github.com/runapi-ai/muse-video-sdk/go` to create Muse Video tasks from a prompt or a single image.

## Install

```bash
go get github.com/runapi-ai/muse-video-sdk/go@latest
```

## Quick start

```go
import (
	"context"
	"fmt"
	"log"
	"os"

	"github.com/runapi-ai/core-sdk/go/option"
	"github.com/runapi-ai/muse-video-sdk/go/musevideo"
)

client, err := musevideo.NewClient(option.WithAPIKey(os.Getenv("RUNAPI_API_KEY")))
if err != nil {
	log.Fatal(err)
}

task, err := client.TextToVideo.Create(context.Background(), musevideo.TextToVideoParams{
	Model:  musevideo.ModelMuseVideoV1,
	Prompt: "A city at dawn",
})
if err != nil {
	log.Fatal(err)
}
fmt.Println(task.ID)
```

Use `Create` and `Get` for asynchronous workflows, or `Run` to poll until completion. RunAPI-generated file URLs are temporary. Download and store generated videos in your own durable storage within 7 days; do not treat returned URLs as long-term assets.

## Links

- [Model reference](https://runapi.ai/models/muse-video)
- [API reference](https://runapi.ai/docs/api/muse-video/text-to-video)
- [SDK docs](https://runapi.ai/docs/resources/sdks)
- [Pricing and rate limits](https://runapi.ai/models/muse-video)
- [Repository](https://github.com/runapi-ai/muse-video-sdk)

## License

Licensed under the Apache License, Version 2.0.
