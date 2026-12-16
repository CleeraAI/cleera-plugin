# Cleera Plugin

Official Cleera plugin for AI coding agents: storefront integration skills and OAuth-authenticated Cleera MCP connectivity (`https://mcp.cleera.app/mcp`).

Works across **Cursor**, **Codex**, **Claude Code**, **Antigravity (AGY)**, and **OpenCode** from one package.

## Install

### Universal — Skills + MCP (Cursor, Codex, Claude Code, VS Code, AGY)
```bash
npx -y plugins add CleeraAI/cleera-plugin
```
*(Or skills-only via `npx skills add CleeraAI/cleera-plugin` or `gh skill`.)*

### Codex
```bash
codex plugin marketplace add CleeraAI/cleera-plugin
codex plugin add cleera@cleera
```

### Claude Code
```bash
claude plugin install cleera --marketplace CleeraAI/cleera-plugin
```

### Cursor
Includes native `.cursor-plugin/` and Agent Plugins 1.0.0 (`plugin.json` + `mcp.json`) manifests, or add `CleeraAI/cleera-plugin` via **Settings > Rules > Remote Rule (GitHub)**.

### VS Code / GitHub Copilot
Enable `chat.plugins.enabled`, run **Chat: Install Plugin From Source**, and enter `https://github.com/CleeraAI/cleera-plugin`.

### Antigravity (AGY)
```bash
agy plugin install github:CleeraAI/cleera-plugin
```

## Included

- **MCP Server (`https://mcp.cleera.app/mcp`):** OAuth-scoped to your Cleera organization (works across all Cleera stores).
- **Skill `storefront` (`skills/storefront/SKILL.md`):** Detects your storefront stack and guides installation, wiring, and production-build verification (currently ships with the Next.js App Router guide for `@cleera/nextjs`; additional framework guides will be added in this same plugin).
