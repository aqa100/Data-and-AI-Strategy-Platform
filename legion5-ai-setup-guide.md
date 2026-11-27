# Lenovo Legion 5 16IRX9: Claude Code, Gemini CLI, Copilot CLI, Ollama

Assumes Windows 11 + PowerShell. Version numbers, package names and install URLs change often. Verify against each vendor's docs if a command fails.

## 0. Check your hardware first (determines Ollama viability)

The 16IRX9 ships in several configs (i7-14650HX / i9-14900HX, RTX 4050 / 4060 / 4070, 16–32 GB RAM). I can't tell which you have, so check:

```powershell
nvidia-smi                      # GPU name + VRAM
systeminfo | findstr /C:"Total Physical Memory"
Get-CimInstance Win32_Processor | Select Name
winget --version; node -v; git --version
```

## 1. Prerequisites

```powershell
winget install Git.Git
winget install OpenJS.NodeJS.LTS      # Node 20+ (Copilot CLI may require 22+; check docs)
# Update NVIDIA driver via NVIDIA App / Lenovo Vantage (needed for Ollama GPU use)
```
Close and reopen PowerShell afterwards.

## 2. Claude Code

```powershell
irm https://claude.ai/install.ps1 | iex      # native installer (verify on code.claude.com/docs)
# fallback: npm install -g @anthropic-ai/claude-code
```
Confirm:
```powershell
claude --version
claude doctor
cd C:\some\project; claude          # opens login (browser) on first run
```
Requires a Claude Pro/Max/Team subscription or an API key. A free claude.ai account does not include Claude Code.

## 3. Gemini CLI

```powershell
npm install -g @google/gemini-cli
```
Confirm:
```powershell
gemini --version
gemini                              # choose "Login with Google" (free tier has limits)
# In the prompt: say "hello" and expect a reply
```
API-key alternative: `$env:GEMINI_API_KEY="..."` (key from Google AI Studio).

## 4. GitHub Copilot CLI

Requires a Copilot plan (Free tier exists but is limited; Pro/Business/Enterprise for more). Org admins can disable CLI access.

```powershell
npm install -g @github/copilot
# or: winget install GitHub.Copilot
```
Confirm:
```powershell
copilot --version
copilot                              # then type /login and follow device-code flow
```
If you just want Copilot in the editor: install VS Code, then the "GitHub Copilot" + "Copilot Chat" extensions, sign in, open chat and ask a question.

## 5. Can Ollama run on this laptop?

**Yes.** RTX 40-series mobile GPUs are supported. The limit is VRAM, not the CPU.

Realistic expectations (assuming 8 GB VRAM, i.e. 4060/4070; a 4050 has 6 GB):

| Model size | Fits in 8 GB VRAM? | Experience |
|---|---|---|
| 3B–8B, Q4 (llama3.1:8b, qwen2.5-coder:7b, qwen3:8b, gemma3 4B) | Yes | Fast (tens of tokens/sec) |
| 12B–14B, Q4 | Partly, spills to RAM | Usable on 32 GB RAM, noticeably slower |
| 30B+ | No | Very slow or fails; 16 GB RAM will struggle |

Be honest with yourself: local 7–8B models are far weaker than Claude, Gemini or Copilot. They're good for private/offline use, summarising and light code help, not for agentic coding at the same quality.

```powershell
winget install Ollama.Ollama
ollama --version
ollama pull llama3.2:3b        # small test
ollama run llama3.2:3b "say hi"
ollama ps                      # PROCESSOR column should say "100% GPU"
ollama pull qwen2.5-coder:7b   # coding model that fits 8 GB
```
If `ollama ps` shows CPU, update the NVIDIA driver and confirm `nvidia-smi` works. Laptop tip: set Legion to Performance mode and plug in power. Hybrid graphics can leave it on the iGPU.

## 6. Final verification checklist

```powershell
claude --version;  gemini --version;  copilot --version;  ollama --version
nvidia-smi
ollama ps
```
Then run a one-line prompt in each tool and confirm a response.

## Common failures
- `command not found` after npm install: reopen the terminal, then check `npm config get prefix` is on PATH.
- Corporate/managed laptop: proxy or policy may block installs, logins or Copilot. Check with IT.
- Login loops in the browser: sign out of other Google/GitHub accounts or use a private window.
- PowerShell blocks scripts: `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`.

## Confirmed config (from box label)

i7-14650HX, 16 GB RAM, 1 TB SSD, RTX 4060 (8 GB VRAM, verify with `nvidia-smi`), 16" WQXGA, Windows 11 Home.

- Stick to 3B–8B Q4 models that fit fully in VRAM: `qwen2.5-coder:7b`, `llama3.1:8b`, `qwen3:8b`, `gemma3:4b`.
- Avoid 12B+ models: with 16 GB RAM, spill-over is slow and risks swapping.
- Keep context modest (about 8k). The KV cache uses VRAM and can push a 7B model onto CPU. Check `ollama ps` after loading.
- Run Ollama natively on Windows; Home edition is fine.
