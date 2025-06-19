This page shows how you can build and run a custom monstache docker container image with an embedded go plugin.

Given a folder with contents...
```
Dockerfile  plugin.go
```

plugin.go as...
```golang
package main
import (
	"github.com/rwynn/monstache/v6/monstachemap"
	"strings"
)
// a plugin to convert document values to uppercase
func Map(input *monstachemap.MapperPluginInput) (output *monstachemap.MapperPluginOutput, err error) {
	doc := input.Document
	for k, v := range doc {
		switch v.(type) {
		case string:
			doc[k] = strings.ToUpper(v.(string))
		}
	}
	output = &monstachemap.MapperPluginOutput{Document: doc}
	return
}
```

Dockerfile as...
```Dockerfile

FROM golang:1.24.4-alpine3.21 AS build
WORKDIR /src
RUN --mount=target=. \
    --mount=type=cache,target=/root/.cache/go-build \
    --mount=type=cache,target=/go/pkg \
	go mod download; \
    go build -buildmode=plugin -o out/plugin.so plugin.go

FROM rwynn/monstache:6.7.22
COPY --from=build out/plugin.so /bin
```

Generate a go.mod
```bash
go mod init github.com/rwynn/monstache/v6
```

Build the image...
```bash
docker build -t monstache .
```

Run the container with the plugin...
```bash
docker run --rm --net=host monstache:latest -mapper-plugin-path /bin/plugin.so
```