# Stage 1: compile with the Go image
FROM golang:1.22-alpine AS build
WORKDIR /src
COPY go.mod .
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o /out/go-api .

# Stage 2: run in a minimal image
FROM alpine:3.20
WORKDIR /app
COPY --from=build /out/go-api .
USER nobody
EXPOSE 9090
ENTRYPOINT ["./go-api"]
