# freetoken-freerun

WSH startup script for running **Qwen3.6-35B-A3B-NVFP4** on **FreeToken** hardware at sustained throughput.

## Target hardware

- **Alienware Area-51**
- **64 GB RAM** / **GeForce 5080**
- Sustained output: **~130 tokens/sec**

The script is designed to run continuously on this machine, with automatic login and crash-restart baked in so that any hang or crash is recovered without manual intervention — no downtime.

## Startup script

`startup-script.txt` is a Windows Script Host (WSH) file that launches the FreeToken inference server:

> **Note:** Windows Defender will flag `.vbs` files. Rename the file to `startup-script.vbs` yourself before deploying, or whitelist it in your AV settings.

```vbscript
Set WshShell = CreateObject("WScript.Shell")
WshShell.Run "C:\Users\leoni\AppData\Local\FreeToken\venv\Scripts\ft.exe serve --model C:\Users\leoni\.freetoken\models\Qwen3.6-35B-A3B-NVFP4 --host 0.0.0.0 --port 1919 --kv-reserve-tokens 177152 --moe-cache-size 3726 --memory-ratio 0.93", 1, False
```

### Flags

| Flag | Value | Purpose |
|---|---|---|
| `--model` | `Qwen3.6-35B-A3B-NVFP4` | The quantized 35B MoE model |
| `--host` | `0.0.0.0` | Bind to all interfaces |
| `--port` | `1919` | HTTP API port |
| `--kv-reserve-tokens` | `177152` | Pre-allocated KV-cache tokens (avoids fragmentation at scale) |
| `--moe-cache-size` | `3726` | Active MoE expert cache size |
| `--memory-ratio` | `0.93` | Dedicate 93 % of GPU memory to the model, leave headroom for the OS |

## Reliability

The server is intended to run **headless, unattended, 24/7**. In practice this means:

- **Automatic login** on boot so the WSH script starts without user interaction.
- **Crash-restart** — if `ft.exe` hangs or OOMs, a supervisor (e.g. Windows Task Scheduler / a simple watchdog loop) detects the failure and relaunches it, keeping the total downtime to seconds.
