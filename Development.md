# 🧪 Development

```bash
make quality
go test ./...
go test -race -coverprofile=coverage.out ./...
```

`make quality` runs `go vet` and `go test`. It does not rewrite files. `make check` also runs `gofmt`.

See [CONTRIBUTING.md](https://github.com/RumenDamyanov/go-chatbot/blob/master/CONTRIBUTING.md).
