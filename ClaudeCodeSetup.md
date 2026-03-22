# 💻 Claude Code Setup (Custom API Endpoints)

Set up Claude Code to use Coding Plan models via Anthropic API-compatible endpoints.

*Note: The `npm` installation method is now deprecated. The native installer is faster, requires no Node.js dependency, and auto-updates in the background.*

---

## 🍎 macOS & 🐧 Linux Setup

### 1. Install Claude Code
Run the following command in your terminal:
```bash
curl -fsSL https://claude.ai/install.sh | bash
```

Verify installation (successful if version number appears):
```bash
claude --version
```

### 2. Connection Settings
Create and open `~/.claude/settings.json`:
```bash
# Create .claude folder if needed:
mkdir -p ~/.claude

# Open in editor
nano ~/.claude/settings.json
```

Add the following complete configuration:
```json
{
  "env": {
    "ANTHROPIC_AUTH_TOKEN": "YOUR_API_KEY",
    "ANTHROPIC_BASE_URL": "https://coding-intl.dashscope.aliyuncs.com/apps/anthropic",
    "ANTHROPIC_MODEL": "qwen3.5-plus"
  },
  "model": "qwen3.5-plus",
  "availableModels": [
    "qwen3.5-plus",
    "qwen3-max-2026-01-23",
    "qwen3-coder-next",
    "qwen3-coder-plus",
    "glm-5",
    "glm-4.7",
    "kimi-k2.5",
    "MiniMax-M2.5"
  ],
  "enabledPlugins": {
    "context7@claude-plugins-official": true,
    "security-guidance@claude-plugins-official": true,
    "ralph-loop@claude-plugins-official": true,
    "code-review@claude-plugins-official": true,
    "playwright@claude-plugins-official": true,
    "frontend-design@claude-plugins-official": true
  },
  "extraKnownMarketplaces": {
    "claude-code-plugins": {
      "source": {
        "source": "github",
        "repo": "anthropics/claude-code"
      }
    }
  },
  "skipDangerousModePermissionPrompt": true
}
```
*Save and restart your terminal to apply settings.*

### 3. Important Fix for Connection Errors
To prevent the "Unable to connect to Anthropic services" error on startup, you must set `hasCompletedOnboarding` to `true`. 

Simply copy and paste this command into your terminal to create the file directly:
```bash
echo '{"hasCompletedOnboarding": true}' > ~/.claude.json
```
*(Alternatively, you can manually run `nano ~/.claude.json` and paste the JSON inside).*

---

## 🪟 Windows Setup

*Requirement: Claude Code on native Windows requires Git for Windows. If you are using WSL, follow the macOS/Linux guide above.*

### 1. Install Claude Code
Open PowerShell or CMD and run the installer.

**Using PowerShell:**
```powershell
irm https://claude.ai/install.ps1 | iex
```

**Using CMD:**
```cmd
curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd
```

Verify Installation:
```bash
claude --version
```

### 2. Connection Settings
Open CMD or PowerShell and create the folder:
```cmd
if not exist "%USERPROFILE%\.claude" mkdir "%USERPROFILE%\.claude"
```

Create and open the file:
```cmd
notepad "%USERPROFILE%\.claude\settings.json"
```

Add the following complete configuration:
```json
{
  "env": {
    "ANTHROPIC_AUTH_TOKEN": "YOUR_API_KEY",
    "ANTHROPIC_BASE_URL": "https://coding-intl.dashscope.aliyuncs.com/apps/anthropic",
    "ANTHROPIC_MODEL": "qwen3.5-plus"
  },
  "model": "qwen3.5-plus",
  "availableModels": [
    "qwen3.5-plus",
    "qwen3-max-2026-01-23",
    "qwen3-coder-next",
    "qwen3-coder-plus",
    "glm-5",
    "glm-4.7",
    "kimi-k2.5",
    "MiniMax-M2.5"
  ],
  "enabledPlugins": {
    "context7@claude-plugins-official": true,
    "security-guidance@claude-plugins-official": true,
    "ralph-loop@claude-plugins-official": true,
    "code-review@claude-plugins-official": true,
    "playwright@claude-plugins-official": true,
    "frontend-design@claude-plugins-official": true
  },
  "extraKnownMarketplaces": {
    "claude-code-plugins": {
      "source": {
        "source": "github",
        "repo": "anthropics/claude-code"
      }
    }
  },
  "skipDangerousModePermissionPrompt": true
}
```
*Save and restart your terminal to apply settings.*

### 3. Important Fix for Connection Errors
To prevent the "Unable to connect to Anthropic services" error on startup, you must set `hasCompletedOnboarding` to `true`.

Simply copy and paste this command into CMD or PowerShell to create the file directly:
```cmd
echo {"hasCompletedOnboarding": true} > "%USERPROFILE%\.claude.json"
```
*(Alternatively, you can manually run `notepad "%USERPROFILE%\.claude.json"` and paste the JSON inside).*

---

## 🚀 General Usage (All Platforms)

### Get Started
Navigate to your project and start Claude Code:
```bash
cd path/to/your_project
claude
```
* Grant file execution permission after startup.
* Run `/status` to verify configuration (model, Base URL, API key).
* Start a conversation in Claude Code.

### Switch Models
* **At startup:** `claude --model <model_name>` (e.g., `claude --model qwen3-coder-next`)
* **During session:** `/model <model_name>` (e.g., `/model qwen3-coder-next`)

### Common Commands

| Command | Description | Example |
| :--- | :--- | :--- |
| `/init` | Generate a CLAUDE.md file in project root for instructions. | `/init` |
| `/status` | View configuration (model, API key, Base URL). | `/status` |
| `/model` | Switch models. | `/model qwen3-coder-next` |
| `/clear` | Clear conversation history. | `/clear` |
| `/plan` | Enter planning mode to analyze solutions. | `/plan` |
| `/compact` | Compress conversation history to free space. | `/compact` |
| `/config` | Open configuration menu. | `/config` |

### Install and use IDE extension
Claude Code IDE extension supports VS Code, VS Code-based IDEs (Cursor, Trae), and JetBrains IDEs (IntelliJ IDEA, PyCharm).

**VS Code:**
1. Complete connection settings above. (Windows: install WSL or Git for Windows).
2. Open VS Code, search for **Claude Code for VS Code** in marketplace, and install.
3. Restart VS Code and click the upper-right icon to open Claude Code.
4. *If Anthropic login appears, complete CLI connection settings first.*
5. **Switch models:** Type `/` → General config → set supported model in Selected Model → start new conversation.

### Best Practices
* **Manage context:** Use `/clear` to reset conversations and `/compact` to compress them. Specify files with `@` (e.g., *write a test for @auth.py*). Large tasks? Let sub-agents run.
* **Plan first:** Use `/plan` to analyze solutions before complex tasks.
* **Write `CLAUDE.md`:** Auto-loads context on project start.
* **Capabilities:** Use MCP for external tools (web search) and Skills for workflow knowledge.
* **Hooks:** Setup guardrails that run scripts automatically `/hooks`.
* **Self-check:** After code changes, always verify compilations and tests.
