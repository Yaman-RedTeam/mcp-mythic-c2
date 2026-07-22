<div align="center">

# 🛡️ MCP & Mythic C2

### AI-driven offensive tooling — MCP servers for sandboxed file access and Mythic C2 automation

[![MCP](https://img.shields.io/badge/protocol-MCP-6E56CF?style=for-the-badge)](https://modelcontextprotocol.io/)
[![Mythic C2](https://img.shields.io/badge/C2-Mythic-D6336C?style=for-the-badge)](https://github.com/its-a-feature/Mythic)
[![Python](https://img.shields.io/badge/python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![License](https://img.shields.io/badge/license-Educational%20Use-blue?style=for-the-badge)](#disclaimer)

![GitHub repo size](https://img.shields.io/github/repo-size/Yaman-RedTeam/mcp-mythic-c2?style=flat-square&color=orange)
![GitHub last commit](https://img.shields.io/github/last-commit/Yaman-RedTeam/mcp-mythic-c2?style=flat-square&color=blueviolet)
![GitHub stars](https://img.shields.io/github/stars/Yaman-RedTeam/mcp-mythic-c2?style=flat-square&color=yellow)

</div>

---

## 📖 Overview

Two **Model Context Protocol (MCP)** servers that let an LLM (e.g. Claude Desktop) act as an operator:

1. **ControlledFS-MCP** — a minimal sandboxed file read/write MCP server, useful for demonstrating safe tool-calling boundaries.
2. **Mythic_C2 MCP** — a full MCP server that wraps the [Mythic C2](https://github.com/its-a-feature/Mythic) API, exposing agent tasking (shell execution, Mimikatz, AD recon, Kerberoasting, SharpHound, file upload/download) as LLM-callable tools.

## 🧩 Projects

| Project | Description |
|---|---|
| **ControlledFS-MCP** | Sandboxed file system MCP server — `list_files`, `read_file`, `write_file`, all confined to a `sandbox/` directory |
| **Mythic_C2 MCP** | MCP server for Mythic C2 — exposes agent tasking, AD recon, credential attacks, and privilege escalation helpers as MCP tools |

## ⚙️ Prerequisites

- Python 3.11+
- [uv](https://github.com/astral-sh/uv) (for `Mythic_C2 MCP`)
- Claude Desktop or another MCP client
- A running [Mythic C2](https://github.com/its-a-feature/Mythic) instance (for `Mythic_C2 MCP`)

## 🚀 Setup

> 📘 New here? See the full walkthrough in [GUIDE.md](./GUIDE.md).

### ControlledFS-MCP

```bash
cd ControlledFS-MCP
pip install -r requirements.txt
python server.py
```

Add it to your MCP client config (see `claude_desktop_config.example.json`), pointing `args` at the full path of `server.py` on your machine.

### Mythic_C2 MCP

```bash
cd "Mythic_C2 MCP"
uv sync
```

Add it to your `claude_desktop_config.json`:

```json
{
    "mcpServers": {
        "mythic_mcp": {
            "command": "/full/path/to/uv",
            "args": [
                "--directory",
                "/full/path/to/Mythic_C2 MCP/",
                "run",
                "main.py",
                "<mythic_username>",
                "<mythic_password>",
                "<mythic_host>",
                "<mythic_port>"
            ]
        }
    }
}
```

See [`Mythic_C2 MCP/README.md`](./Mythic_C2%20MCP/README.md) for the full tool list and sample prompts.

## 📁 Structure

```
mcp-mythic-c2/
├── ControlledFS-MCP/
│   ├── server.py
│   ├── requirements.txt
│   └── claude_desktop_config.example.json
└── Mythic_C2 MCP/
    ├── main.py
    ├── lib/
    │   ├── __init__.py
    │   └── mythic_api.py
    ├── pyproject.toml
    ├── uv.lock
    └── README.md
```

## ⚠️ Disclaimer

> These tools can execute commands, dump credentials, and perform intrusive Active Directory actions on remote hosts. For **authorized security research, red-teaming, and educational use only** — use only against systems you have explicit written authorization to test.

---

<div align="center">

Made with 🧠 + 🤖 for offensive security automation

</div>
