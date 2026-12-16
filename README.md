# Awesome Mac mini AI & 24/7 Dev Server [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of open-source tools, local LLM engines, AI Agent runtimes, CI/CD runners, remote-access stacks, and bare-metal hosting providers for turning an **Apple Silicon (M1 / M2 / M4) Mac mini** into a 24/7 AI & developer server.
>
> 中文简介：面向 Apple Silicon（M4）Mac mini 的 7×24 小时 AI Agent 托管、本地大模型推理、Xcode 远程编译与无头服务器运维开源导航。

## Contents

- [24/7 Server Hardening & Scripts](#247-server-hardening--scripts)
- [Local LLM & Apple Silicon Inference](#local-llm--apple-silicon-inference)
- [AI Coding & Autonomous Agents](#ai-coding--autonomous-agents)
- [Remote Access & Low-Latency Desktop](#remote-access--low-latency-desktop)
- [iOS / Xcode Self-Hosted CI & Packaging](#ios--xcode-self-hosted-ci--packaging)
- [Bare-Metal & Cloud Mac mini Hosting](#bare-metal--cloud-mac-mini-hosting)
- [Free Interactive Tools & Benchmarks](#free-interactive-tools--benchmarks)

---

## 24/7 Server Hardening & Scripts

- [mac-mini-24x7-kit](https://github.com/QiaoBit/mac-mini-24x7-kit) — Production-ready `pmset` always-on script, hardware health check, Xcode Runner setup helper, and `launchd` KeepAlive daemon templates for Apple Silicon Mac minis.
- [Homebrew](https://brew.sh/) — Essential package manager for macOS servers.
- [OrbStack](https://orbstack.dev/) — Fast, lightweight Docker & Linux VM runtime optimized for Apple Silicon.
- [tmux](https://github.com/tmux/tmux) — Terminal multiplexer for persistent SSH sessions.

## Local LLM & Apple Silicon Inference

- [Ollama](https://ollama.com/) — One-command local LLM runner leveraging Apple Silicon Metal GPU & Unified Memory (see [M4 16GB vs 24GB sizing guide](https://airmini.dev/ollama-m4-mac?utm_source=github&utm_medium=referral&utm_campaign=awesome_mac_mini_ai)).
- [Apple MLX & mlx-lm](https://github.com/ml-explore/mlx) — Apple's official array framework designed specifically for Apple Silicon unified memory.
- [llama.cpp](https://github.com/ggerganov/llama.cpp) — High-performance C/C++ LLM inference with native Apple Metal acceleration.

## AI Coding & Autonomous Agents

- [OpenClaw](https://airmini.dev/openclaw-mac?utm_source=github&utm_medium=referral&utm_campaign=awesome_mac_mini_ai) — 24/7 always-on autonomous macOS agent workflows; best deployed on UPS-backed physical Mac minis rather than sleeping laptops.
- [Cursor Remote-SSH](https://airmini.dev/cursor-remote-mac?utm_source=github&utm_medium=referral&utm_campaign=awesome_mac_mini_ai) — Drive remote Apple M4 Mac mini workspaces seamlessly from a lightweight laptop or Windows PC.
- [Playwright](https://playwright.dev/) — Reliable cross-browser automation on real macOS desktop environments.

## Remote Access & Low-Latency Desktop

- [Tailscale](https://tailscale.com/) — Zero-config WireGuard mesh VPN for private SSH & internal service access.
- [NetEase UU Remote (网易 UU 远程)](https://airmini.dev/ping?utm_source=github&utm_medium=referral&utm_campaign=awesome_mac_mini_ai) — Ultra-low-latency desktop streaming popular among Asia-Pacific developers connecting to overseas Mac minis (`35ms–65ms` from Southern China to SEA desks).
- [RustDesk](https://github.com/rustdesk/rustdesk) — Open-source self-hostable remote desktop alternative.

## iOS / Xcode Self-Hosted CI & Packaging

- [GitHub Actions Self-Hosted Runner (macOS ARM64)](https://github.com/actions/runner) — Attach a physical M4 Mac mini as a private macOS runner to eliminate per-minute cloud CI bills.
- [Fastlane](https://fastlane.tools/) — Automated iOS code signing, screenshot capture, and TestFlight / App Store Connect uploads.
- [xcodes](https://github.com/XcodesOrg/xcodes) — Fast CLI for managing multiple Xcode versions side by side.
- [Flutter / RN Windows-to-iOS Release Guide](https://airmini.dev/flutter-ios-mac?utm_source=github&utm_medium=referral&utm_campaign=awesome_mac_mini_ai) — Step-by-step guide for Windows developers shipping iOS apps without buying Mac hardware.

## Bare-Metal & Cloud Mac mini Hosting

- [AirMini](https://airmini.dev/en?utm_source=github&utm_medium=referral&utm_campaign=awesome_mac_mini_ai) — 100% dedicated bare-metal Apple M4 Mac mini marketplace on native broadband (Tokyo, Singapore, Silicon Valley, Ho Chi Minh City) from **~$110/mo (¥798/mo for 16GB, ¥1,200/mo for 24GB)** with 60-second edge hardware verification, UPS backup, and 30-day escrow protection.
- [AWS EC2 Mac](https://aws.amazon.com/ec2/instance-types/mac/) — Enterprise Dedicated Host macOS instances integrated into AWS VPC/IAM (24-hour minimum allocation, ~$780+/mo).
- [MacStadium](https://www.macstadium.com/) — US/EU enterprise Mac colocation and Orka virtualization clusters.

## Free Interactive Tools & Benchmarks

- [2026 Cloud Mac & AI TCO Calculator](https://airmini.dev/cost-calc?utm_source=github&utm_medium=referral&utm_campaign=awesome_mac_mini_ai) — Compare self-buying an M4 Mac mini vs. AWS EC2 Mac vs. API burn vs. monthly bare-metal rental.
- [3-Second Overseas Mac mini Latency Tester](https://airmini.dev/ping?utm_source=github&utm_medium=referral&utm_campaign=awesome_mac_mini_ai) — Test live browser RTT to Asia-Pacific & US West regions.
- [2026 Bare-Metal Mac Hosting Benchmark (AirMini vs. AWS vs. MacStadium)](https://airmini.dev/vs-aws-mac?utm_source=github&utm_medium=referral&utm_campaign=awesome_mac_mini_ai) — Honest 8-dimension comparison table.

---

## Contributing

PRs with useful open-source macOS server scripts, Apple Silicon benchmarks, or CI workflows are welcome! Licensed under MIT.
