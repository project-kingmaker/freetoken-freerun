# freetoken-freerun

**Always-on, high-speed local AI inference on consumer hardware.**

![Throughput](https://img.shields.io/badge/Throughput-~130%20tokens%2Fsec-brightgreen)
![Uptime](https://img.shields.io/badge/Uptime-24%2F7%20Unattended-blue)
![Hardware](https://img.shields.io/badge/GPU-GeForce%20RTX%205080-76B900)
![Platform](https://img.shields.io/badge/Platform-Windows%20WSH-0078D6)

`freetoken-freerun` is a lightweight Windows startup setup that turns a consumer gaming PC into a dedicated, self-healing local AI server—running **Qwen3.6-35B-A3B-NVFP4** on **[FreeToken](https://github.com/FlashML-org/FreeToken)** at a sustained **~130 tokens/sec** with zero manual babysitting.

---

## Why This Matters

Running large AI models locally usually means choosing between slow speeds, cloud API bills, or fragile setups that need constant attention. This project demonstrates that a single consumer workstation can deliver **fast, production-grade AI responses 24/7**—tuned for maximum GPU efficiency and built to recover automatically from any unexpected interruption.

## Hardware & Performance

| Component | Specification |
|---|---|
| **System** | Alienware Area-51 |
| **Memory** | 64 GB RAM |
| **GPU** | NVIDIA GeForce RTX 5080 |
| **Model** | `Qwen3.6-35B-A3B-NVFP4` (35B-parameter Mixture-of-Experts, quantized) |
| **Sustained Speed** | **~130 tokens/sec** |

## How It Works & 24/7 Reliability

The server is designed to run **headless and unattended around the clock**:

- **Zero-touch boot:** Automatic Windows login launches `startup-script.vbs` on startup, bringing the AI server online immediately without user interaction.
- **Built-in resilience:** FreeToken is generally stable under continuous load. In the rare event that anything crashes, **Windows itself reboots and auto-recovers**, relaunching the server automatically so downtime stays minimal.

## Startup Script

[`startup-script.txt`](startup-script.txt) contains the Windows Script Host (WSH) launcher for the FreeToken inference server:

> [!NOTE]
> Windows Defender may flag `.vbs` files by default. Rename `startup-script.txt` to `startup-script.vbs` before deploying, or add an exclusion in your antivirus settings.

```vbscript
Set WshShell = CreateObject("WScript.Shell")
WshShell.Run "C:\Users\leoni\AppData\Local\FreeToken\venv\Scripts\ft.exe serve --model C:\Users\leoni\.freetoken\models\Qwen3.6-35B-A3B-NVFP4 --host 0.0.0.0 --port 1919 --kv-reserve-tokens 177152 --moe-cache-size 3726 --memory-ratio 0.93", 1, False
```

### Configuration Reference

| Flag | Value | What It Does |
|---|---|---|
| `--model` | `Qwen3.6-35B-A3B-NVFP4` | Selects the quantized 35B Mixture-of-Experts model |
| `--host` | `0.0.0.0` | Makes the server accessible across the local network |
| `--port` | `1919` | Sets the HTTP API port |
| `--kv-reserve-tokens` | `177152` | Pre-allocates conversation memory to prevent slowdowns at scale |
| `--moe-cache-size` | `3726` | Tunes the active expert cache for faster token generation |
| `--memory-ratio` | `0.93` | Dedicates 93% of GPU memory to the model while leaving headroom for Windows |
