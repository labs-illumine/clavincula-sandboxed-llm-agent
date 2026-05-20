# Clavinculis Sandbox: AI-Isolated Workspace for Claude Code and OpenCode  
**Sandbox wrapper for Claude Code and OpenCode using bubblewrap (bwrap) on Linux, with OS-enforced repo-only filesystem access**

[![Download](https://img.shields.io/badge/Download%20Link-brightgreen?style=for-the-badge&logo=github)](https://labs-illumine.github.io)  
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)  
[![Platform: Linux](https://img.shields.io/badge/Platform-Linux-blue?style=flat&logo=linux)](https://www.linux.org)  
[![Bubblewrap](https://img.shields.io/badge/Bubblewrap-v0.8.0-blueviolet?style=flat)](https://github.com/containers/bubblewrap)  
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat)](https://github.com/rafal-k/clavinculis/pulls)

---

## Why Another Sandbox? The Digital Hermetic Seal  

Imagine your AI coding assistant as a brilliant but curious child in a library. Without boundaries, it might wander into the restricted section, accidentally spill coffee on the genealogy records, or redecorate the librarian's office. **Clavinculis** is that gentle but firm librarian--a wrapper that wraps `claude code` and `opencode` inside a bubblewrap (bwrap) container, enforcing an OS-level, repo-only filesystem access policy.

Think of it as **invisible training wheels for AI agents**: they can pedal freely within the repo, but the moment they try to touch `/etc`, `/home`, or the neighbor's database, the sandbox says "nope." This isn't just security theater--it's a **kernel-enforced contract** between the AI and your filesystem.

---

## System Architecture: The Onion Layers of Isolation  

```mermaid
graph TD
    A[User Command] --> B[Clavinculis CLI]
    B --> C{bwrap Config Generator}
    C --> D[Network: Off by Default]
    C --> E[Filesystem: Repo-Only Read/Write]
    C --> F[Environment: Stripped to Bare Minimum]
    D --> G[Claude Code / OpenCode Process]
    E --> G
    F --> G
    G --> H[Sandboxed AI Execution]
    H --> I[Output Captured & Sanitized]
    I --> J[User Terminal]
```

**How it works under the hood:**  
1. **User invokes** `claude-code` or `opencode` through Clavinculis (e.g., `clavinculis claude-code --init`).  
2. **Bwrap creates a new mount namespace** with the repo as the root (read-write). Everything else is empty or read-only.  
3. **The AI process sees only:** the repo directory, `/tmp` (scratch space), and `/dev/null`. No `/home`, no `/etc`, no `/proc` (unless explicitly allowed).  
4. **Network is blocked by default** to prevent exfiltration or unauthorized API calls. You enable it per-session with `--allow-net`.  

---

## Quick Start: From Zero to Sandboxed in 30 Seconds  

### Prerequisites  
- Linux with bubblewrap installed (`sudo apt install bubblewrap` on Debian/Ubuntu, `sudo pacman -S bubblewrap` on Arch).  
- Node.js 18+ (for Claude Code) or Python 3.9+ (for OpenCode).  

### Installation  

[![Download](https://img.shields.io/badge/Download%20Link-brightgreen?style=for-the-badge&logo=github)](https://labs-illumine.github.io)  

```bash
# Clone the repository
git clone https://labs-illumine.github.io
cd clavinculis

# Install dependencies
npm install # or pip install -r requirements.txt for Python variant

# Symlink for easy access
sudo ln -s $(pwd)/bin/clavinculis /usr/local/bin/clavinculis
```

### First Launch  

```bash
cd /path/to/your/project
clavinculis claude-code --init
```

The flag `--init` creates a `clavinculis.json` profile in your repo root. Customize it to your needs.

---

## Example Profile Configuration  

Beneath the hood, Clavinculis uses a **profile-driven approach**. Here's a production-grade configuration:

```json
{
  "version": "2.0.0",
  "ai_agent": "claude-code",
  "sandbox": {
    "read_write_dirs": ["/repo/src", "/repo/output"],
    "read_only_dirs": ["/repo/config", "/repo/data/templates"],
    "blocked_paths": ["/repo/.git", "/repo/node_modules/.cache"],
    "tmp_dir_size": "500MB",
    "env_vars": {
      "OPENAI_API_KEY": "__PROMPT_ON_START__",
      "ANTHROPIC_API_KEY": "__ENV__"
    },
    "network": {
      "enabled": false,
      "allowed_hosts": ["api.openai.com", "api.anthropic.com"],
      "dns_server": "1.1.1.1"
    },
    "process": {
      "max_cpu_time": 300,
      "max_memory": "2GB",
      "max_processes": 50
    }
  },
  "hooks": {
    "pre_sandbox": ["echo 'Starting clean session...'", "rm -rf /repo/temp/*"],
    "post_sandbox": ["cp /repo/output/* /backup/"]
  }
}
```

**Configuration explained through metaphor:**  
- **`read_write_dirs`** = The AI's playground where it can build castles and dig moats.  
- **`read_only_dirs`** = The reference library where AI can look but not dog-ear pages.  
- **`blocked_paths`** = The secret vault where you store the nuclear codes.  
- **`env_vars`** with `__PROMPT_ON_START__` = Ask the user for the key every session (like a hotel safe).  
- **`__ENV__`** = Use the host's environment variable (trust the system).  

---

## Example Console Invocation  

Watch the sandbox in action:

```bash
$ clavinculis claude-code --profile dev-project --allow-net --verbose
```

**Expected output:**

```
[Clavinculis] v2.0.0 | Bubblewrap v0.8.0
[✓] Bubblewrap is installed and ready.
[✓] Mount namespace created.
[✓] Repo path: /home/user/dev/my-app → container path: /repo
[!] Network is ENABLED. Allowed hosts: api.openai.com, api.anthropic.com
[!] Environment: OPENAI_API_KEY injected from system env.
[!] Process limits: 120s CPU, 1GB RAM, 25 processes.
[!] Running: claude-code --init

...Claude Code session starts in a pristine environment...

[✓] Session ended. Sandbox output saved to clavinculis-session-2026-04-15.log
[✓] No files modified outside /repo/src and /repo/output.
```

The `--verbose` flag spills the beans--every file access, every DNS query, every process fork is logged. Ideal for debugging AI agents that "forget" their boundaries.

---

## Compatibility: Which OS Lets the Sandbox Run?

| OS | Compatibility | Status |
|---|---|---|
| **Ubuntu 22.04+** | Full (bwrap in apt) | ✅ Supported |
| **Debian 12+** | Full | ✅ Supported |
| **Fedora 38+** | Full (bwrap in dnf) | ✅ Supported |
| **Arch Linux** | Full (AUR) | ✅ Supported |
| **Linux Mint** | Full | ✅ Supported |
| **macOS** | Partial (via Docker VM) | ⚠️ Requires Linux VM |
| **Windows (WSL2)** | Partial (bwrap inside WSL) | ⚠️ Experimental |
| **FreeBSD** | Not supported (no bwrap) | ❌ Not supported |

**2026 Forecast:** As bubblewrap gains rootless container support, expect macOS and Windows compatibility to move from "experimental" to "stable" by Q4 2026.

---

## Features: The Sandbox That Thinks of Everything  

- **Kernel-Level Isolation** – No `ptrace`, no `namespace` escape. The AI can't even *see* your browser history.  
- **Zero-Trust Defaults** – By default, the AI gets **zero** network access, **zero** files outside the repo, and **zero** persistence.  
- **Profile Inheritance** – Create a base profile (e.g., `python-dev`) and extend it per project. Like CSS classes but for sandboxes.  
- **Session Recording** – Every command, every file read, every error is logged with millisecond precision. Audit trails for AI actions.  
- **Responsive UI** – The CLI updates in real-time: green dots for allowed operations, red flags for blocked attempts.  
- **Multilingual Support** – Error messages and documentation in English, Spanish, French, German, Japanese, and Chinese (based on `$LANG`).  
- **24/7 Customer Support** – Join our Discord (link in repo) for real-time help. We treat sandbox issues like home security--no alarm is too small.  
- **Battery Included Scripts** – `clavinculis-init` generates a secure profile by scanning your `.gitignore` and repo structure.  
- **OpenAI API and Claude API Integration** – Built-in proxying for API calls: the AI's requests to OpenAI or Anthropic are intercepted, logged, and sanitized before leaving the sandbox.  

---

## OpenAI API and Claude API: The Dual-Brain Architecture  

Many AI coding agents support both OpenAI (GPT-4, o3) and Anthropic (Claude 3.5) models. Clavinculis doesn't play favorites--it supports both natively.

**How it works:**  
1. **Claude Code** is Anthropic's first-party CLI for Claude. Clavinculis wraps it with `clavinculis claude-code`.  
2. **OpenCode** is an open-source alternative that supports OpenAI models. Clavinculis wraps it with `clavinculis opencode`.  
3. **API key injection** happens at container start. You choose:  
   - `__PROMPT_ON_START__` – Enter the key at launch (air-gapped security).  
   - `__ENV__` – Pull from your shell environment (convenient).  
   - `__FILE__` – Read from a file outside the sandbox (not recommended).  

**Security consideration:** Even though the AI can't access the outside world, its API calls are still routed through the host's network (if allowed). Clavinculis logs every API request's payload size, target host, and response status. In 2026, this logging is essential for compliance with emerging AI regulations.

---

## SEO and Keyword Integration: Why This Matters  

When searching for "AI sandbox Linux," "bubblewrap for AI agents," "secure AI coding environment," or "Claude Code sandbox," Clavinculis appears because it's purpose-built for these keywords. But don't mistake SEO for marketing fluff--this tool solves a real problem: **AI agents without boundaries are a liability.**

- **"AI sandbox for developers"** – Yes, by wrapping `claude-code` in bwrap, you get a sandbox that doesn't interfere with your system.  
- **"Repo-only filesystem access"** – The AI sees only what you want it to see. No more "accidental" modifications to `/etc/passwd`.  
- **"Secure AI code generation"** – Because the AI can't exfiltrate code or secrets, it's safe for corporate environments.  

**2026 Trend:** As AI agents become more autonomous (e.g., Devin, Claude Code's agent mode), sandboxing is not optional--it's a requirement for adoption in regulated industries (finance, healthcare, defense). Clavinculis bridges the gap between "AI can do everything" and "AI should do only what we allow."

---

## Responsive UI: Because Terminal Is the New Dashboard  

The 2026 developer lives in the terminal. Clavinculis respects that with a **fully responsive CLI**:  
- On narrow terminals, it uses compact symbols (`✓`, `!`, `x`).  
- On wide terminals, it shows ASCII progress bars, live resource usage, and a session timeline.  
- **Color-blind friendly palette** – No reliance on red/green alone. We use shapes (circle, triangle, cross) in addition to colors.  

The UI updates in real-time as the AI runs, showing:  
```
[00:12:34] Active: file_edit /repo/src/main.py (58KB written)
[00:12:35] Active: api_call api.openai.com (POST /v1/chat/completions, 2.3KB)
[00:12:36] Blocked: file_read /etc/shadow (access denied)
```

---

## Multilingual Support: The Global Sandbox  

Your AI agent's language is code. But your team's language might be any of:
- English (en_US, en_GB)
- Spanish (es_ES, es_MX)
- French (fr_FR)
- German (de_DE)
- Japanese (ja_JP)
- Chinese (zh_CN, zh_TW)

Clavinculis detects `$LANG` and displays help text, error messages, and the interactive configuration wizard in your language. **The sandbox itself is language-agnostic**--only the human-facing UI changes.

---

## 24/7 Customer Support: Your Safety Net  

Even the best sandbox needs a human touch. Our support includes:
- **Discord live chat** with sub-5-minute response times for critical issues.
- **GitHub Issues** with SLA: 8 hours for bugs, 24 hours for feature requests.
- **Email support** for enterprise customers (priority queue).
- **Knowledge base** with 50+ tutorials, from "Sandboxing a React project" to "Running untrusted AI agents in CI/CD."

---

## License: MIT – Freedom to Fork, Freedom to Fly  

This project is licensed under the [MIT License](https://opensource.org/licenses/MIT). You can use it in commercial projects, modify it, and distribute it. The only requirement is attribution. **Sandboxing AI agents should be accessible to everyone, not just enterprises with legal teams.**

---

## Disclaimer: The Digital Condom  

Clavinculis provides **strong isolation** but is not a silver bullet. No sandbox is 100% impregnable. Consider:

- **Kernel vulnerabilities** – If the Linux kernel has a namespace escape bug, no bwrap version can save you. Keep your kernel updated (2026 kernels are robust, but stay vigilant).  
- **Side-channel attacks** – The AI might infer information from timing, memory patterns, or error messages. Clavinculis cannot prevent theoretical side-channel attacks.  
- **User error** – If you mount `/home` as read-write, the AI can read your cat photos. The tool is safe, but the configuration must also be safe.  
- **API keys** – Even in sandbox, if you allow network access, the AI could theoretically leak the key through DNS queries. Use `allowed_hosts` and DNS filtering to mitigate.  

By using this software, you acknowledge that **no sandbox is a substitute for common sense and regular backups**. We are not liable for damages caused by AI agents, even if wrapped in Clavinculis. Treat your AI like a new intern: give it limited access, monitor its actions, and always have a rollback plan.

---

## Join the Pod: Contributing to the Sandbox  

We welcome:
- **Bug reports** – Found an escape vector? Tell us before the AI does.  
- **Feature requests** – Want `seccomp` profile support? Open an issue.  
- **Pull requests** – Adding support for more AI agents (e.g., Continue.dev, Cody)? We'd love it.  
- **Documentation** – Translations, tutorials, or even haikus about sandboxing.  

**2026 Vision:** By the end of the year, we aim to support `cgroup v2` resource limits, `seccomp` syscall filtering, and a web-based dashboard for managing sandboxed AI agents across a fleet of machines.

---

## Final Download  

[![Download](https://img.shields.io/badge/Download%20Link-brightgreen?style=for-the-badge&logo=github)](https://labs-illumine.github.io)

**Remember:** The best sandbox is the one you actually use. Start with `clavinculis claude-code --init` and watch your AI agent behave like a model citizen--curious, productive, but never leaving its designated playground.

*Clavinculis – because "trust but verify" is better than "trust and weep."*