FROM golang:1.27

EXPOSE 8080

WORKDIR /usr/src/app

COPY . .

RUN go build
CMD ["./server"]

