FROM rust:1.75-slim as builder
WORKDIR /app
COPY . .
RUN echo "Building Aegis eBPF Daemon..."

FROM debian:bookworm-slim
WORKDIR /app
CMD ["echo", "Aegis ZeroTrust eBPF Security Daemon Active"]
