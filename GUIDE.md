# Step-by-Step Guide

## Part 1 — ControlledFS-MCP

A minimal MCP server that lets an LLM read/write files, but only inside a locked-down `sandbox/` folder.

### Setup

```bash
cd ControlledFS-MCP
pip install -r requirements.txt
python server.py
```

This starts the FastMCP server over stdio — it isn't meant to be run standalone in a terminal for long, it's meant to be launched by an MCP client.

### Connect it to Claude Desktop

1. Open Claude Desktop's config file (Settings → Developer → Edit Config, or find `claude_desktop_config.json` directly).
2. Copy the block from `claude_desktop_config.example.json` into your config's `"mcpServers"` object.
3. Replace `/full/path/to/ControlledFS-MCP/server.py` with the actual absolute path on your machine.
4. Restart Claude Desktop. You should see `oco-ai-mcp` (or whatever you named it) listed as an available MCP tool source.

### Using it

Ask Claude things like "list the files in the sandbox" or "write a file called notes.txt with X inside the sandbox" — it will call `list_files`, `read_file`, or `write_file`. Any attempt to path-traverse outside `sandbox/` (e.g. `../../etc/passwd`) is rejected by `safe_path()`.

## Part 2 — Mythic_C2 MCP

An MCP server that wraps the Mythic C2 API so an LLM can task real Mythic agents.

### Prerequisites

- A running Mythic C2 instance (see [its-a-feature/Mythic](https://github.com/its-a-feature/Mythic)) with at least one checked-in agent.
- [uv](https://github.com/astral-sh/uv) installed.

### Setup

```bash
cd "Mythic_C2 MCP"
uv sync
```

### Connect it to Claude Desktop

Add this to your `claude_desktop_config.json`:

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

Replace the four positional args with your Mythic admin username, password, host (IP/DNS), and HTTP port (Mythic's default is `7443`).

Restart Claude Desktop after saving the config.

### Using it

Once connected, Claude has access to tools like:

- `get_all_agents` — list active Mythic agents
- `run_shell_command` / `execute_powershell` — run commands on an agent
- `run_as_user` — authenticate as another network user
- `execute_mimikatz` — run Mimikatz with given arguments
- `ad_recon` / `enum_domain_users` — collect AD recon data
- `run_kerberoast` — upload & run Rubeus for Kerberoasting
- `privilege_escalation_peas` — upload & run linPEAS/winPEAS
- `run_sharphound` — run SharpHound (BloodHound collector)
- `upload_file` / `read_file` — move files to/from an agent

There are also two built-in prompts (`start_pentest`, `start_recon`) you can invoke from Claude to kick off a themed engagement, e.g. "start a pentest emulating APT31 with the objective of reading C:\win.txt on DC01."

## ⚠️ Authorization

Only point these tools at Mythic infrastructure and targets you are explicitly authorized to test. Every tool here can execute commands, dump credentials, or exfiltrate data on a real host.
