# TicketFlow — CLI + MCP (binarios)

Binarios standalone del CLI (`ticketflow`) y del servidor MCP (`ticketflow-mcp`) de TicketFlow, para usuarios finales. No necesitas Node, npm ni cuenta de GitHub.

## Instalación

No descargues los binarios a mano: usa el instalador de tu servidor TicketFlow, que verifica los checksums y configura el PATH automáticamente.

**Windows (PowerShell):**

```powershell
irm https://<servidor-ticketflow>/install.ps1 | iex
```

**Linux / macOS:**

```bash
curl -fsSL https://<servidor-ticketflow>/install.sh | sh
```

Reemplaza `<servidor-ticketflow>` por la URL de tu servidor (por ejemplo `testtickets.caen.edu.pe`).

## Primeros pasos

```bash
ticketflow login --base-url https://<servidor-ticketflow>   # abre el navegador
ticketflow ticket list
```

**MCP en Claude Code** (reutiliza la sesión del CLI, sin segundo login):

```bash
claude mcp add ticketflow -- ticketflow-mcp
```

## Contenido de cada release

- `ticketflow-<os>-<arch>[.exe]` — CLI
- `ticketflow-mcp-<os>-<arch>[.exe]` — servidor MCP
- `*.sha256` — checksum de cada binario
- `manifest.json` — versiones, checksums y tamaños

Este repositorio solo aloja releases; el código fuente vive en un repositorio privado.
