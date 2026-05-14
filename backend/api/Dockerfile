FROM golang:1.26.2-alpine3.23 AS builder

WORKDIR /app

# Copy source files first, then tidy and build in one step
COPY . .
# Generate go.sum and download dependencies, then build
RUN go mod tidy && go build -o main .

FROM alpine:3.23
WORKDIR /app
COPY --from=builder /app/main .
EXPOSE 8080
CMD ["./main"]
