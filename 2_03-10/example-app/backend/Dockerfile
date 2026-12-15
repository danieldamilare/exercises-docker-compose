FROM golang:1.25-alpine 

WORKDIR /myapp

COPY . .

ENV GOTOOLCHAIN=auto
RUN go build

RUN go test ./...

CMD ["./server"]

