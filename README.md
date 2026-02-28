# OpenClaw Expert Skill 🦞

Ein fortschrittlicher Agent-Skill für das Management, die Konfiguration und Fehlersuche von **OpenClaw** (ehemals Clawdbot / MoltBot) – dem selbst-gehosteten AI Agent Framework. 

Dieser Skill stattet deinen Agenten mit dem nötigen Wissen aus, um OpenClaw-Instanzen sicher zu warten, Probleme zu diagnostizieren und Best Practices bei Konfigurationen und Security anzuwenden.

## 🌟 Features

- **Docs-First & Backup-First:** Der Skill erzwingt das Lesen von Live-Dokumentationen und das Erstellen von Backups vor jeder Konfigurationsänderung.
- **Tiefgreifendes Architektur-Verständnis:** Kenntnisse über das Gateway, den Agent-Workspace (inklusive `AGENTS.md`, `SOUL.md`, `USER.md`, etc.), Messaging-Kanäle und externe Nodes.
- **Security by Default:** Strikte Regeln für Token-Sicherheit, Permissions (`chmod 600`), Sandbox-Executions und API-Spending-Limits.
- **Troubleshooting & Diagnose:** Sicheres Ausführen von `openclaw doctor`, Log-Analysen und Channel-Pairings.
- **Multi-Agent & Docker Support:** Unterstützung für komplexe Multi-Agent-Szenarien und Docker-Deployments.

## 📂 Enthaltene Referenzen

Der Skill bringt eine umfassende Sammlung an Referenzdokumenten im `references/`-Verzeichnis mit, auf die der Agent (wie OpenClaw) dynamisch zugreift:

- `installation.md` – Setup-Guides (npm, Docker, VPS)
- `config-reference.md` – Details zur `openclaw.json` (JSON5)
- `workspace-files.md` – Erstellung und Tuning von Workspace-Dateien (SOUL, MEMORY, etc.)
- `channels.md` – Einrichtung von Telegram, WhatsApp, Discord, Slack und weiteren
- `security-hardening.md` – Best Practices für dmPolicy, Tokens, Allowlists und Sandboxing
- `cli-reference.md` – Alle relevanten `openclaw`-CLI-Befehle
- `troubleshooting.md` – Häufige Fehler und Diagnose-Schritte
- *... und viele mehr!*

## 🚀 Nutzung

Dieser Skill wird automatisch für den KI-Agenten aktiviert (getriggert), wenn folgende Themen oder Begriffe in Prompts fallen:
`OpenClaw`, `Clawdbot`, `MoltBot`, `openclaw.json`, `openclaw doctor`, `ClawHub`, `openclaw workspace`, `multi-agent` oder allgemeine Fragen zu Bot-Management nach Konfigurationsänderungen.

**Beispiel-Prompts an den Agenten:**
- *"Mein OpenClaw Gateway startet nach dem letzten Update nicht mehr. Kannst du den Status prüfen?"*
- *"Bitte füge einen neuen Telegram-Kanal in meiner openclaw.json hinzu und rotiere die Tokens sicher."*
- *"Erstelle ein Backup meines Agent-Workspaces und hilf mir, die MEMORY.md zu optimieren."*

## 🛡️ Sicherheits-Grundregeln

Der Agent ist instruiert, bei der Arbeit mit OpenClaw zwingend folgende Regeln einzuhalten:
1. Das Gateway-Binding darf in Produktion niemals (`0.0.0.0`) ohne VPN/Tailscale nach außen offen sein.
2. Einsatz von `dmPolicy: allowlist` in Produktionsumgebungen.
3. Sicherstellen von Datei-Berechtigungen (`chmod 600` auf Credentials).
4. Jederzeitige Anfertigung von Backups (z. B. `openclaw.json.bak`) vor Modifikationen.

## 🛠️ Entwicklung & Wartung

Dieses Repository ist primär für die Nutzung innerhalb eines KI-Agenten (z. B. über das MCP oder native Tool-Aufrufe) gedacht. Bei Erweiterungen oder Patches des Skills bitte stets die `SKILL.md` sowie die entsprechenden Referenzdateien unter `references/` pflegen.

---
*Entwickelt für eine sichere, resiliente und automatisierte Verwaltung von OpenClaw.*
