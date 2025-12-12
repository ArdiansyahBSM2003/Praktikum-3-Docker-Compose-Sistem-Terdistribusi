# Build stage
FROM golang:1.21-alpine AS builder
WORKDIR /app
COPY go.mod ./
# COPY go.sum ./ # Uncomment if you have dependencies
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o main .

# Final stage
FROM alpine:3.19
WORKDIR /app
COPY --from=builder /app/main .
# Add a non-root user for security
RUN adduser -D -g '' appuser
USER appuser
EXPOSE 8080
CMD ["./main"]

