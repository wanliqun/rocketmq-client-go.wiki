Statically build rocketmq go executable:

CGO_ENABLED=1 GOOS=linux GOARCH=amd64 \
CGO_CFLAGS="-I/usr/include" CGO_LDFLAGS="-L/usr/lib -L/lib -lstdc++ -lz" \
go build -a -tags netgo -ldflags '-w -extldflags "-static"'  -o rmqclient .