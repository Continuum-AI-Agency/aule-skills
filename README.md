# Aüle for Adobe

Let your agent work in your own Adobe apps — **After Effects, Photoshop, Illustrator and Premiere Pro** — then turn
the work into a Continuum template and render its variants at scale in the cloud.

[Aüle](https://aule.trycontinuum.ai/) is a desktop app, command line and MCP server for versioned design templates.
Read [what Aüle does](https://aule.trycontinuum.ai/docs) or [how to connect an agent](https://aule.trycontinuum.ai/docs/agents).

- **Edit in your app.** Your agent runs scripts in what you have open, through the Aüle panel. Every change is one
  step you can undo (Illustrator: a few steps per change).
- **See it.** Your agent saves a frame as a PNG and looks at its work before sending (not in Premiere yet).
- **Send to Aüle.** One call (or the panel's button) saves a copy with its media and fonts, uploads it, and starts the
  Forge, which makes it a template. Send again and it becomes the template's next revision. Photoshop, Illustrator
  and Premiere work is rebuilt as an After Effects template in the cloud (Premiere: effects, transitions and colour
  grading are not carried).
- **Render at scale.** Proof a few variants, then render up to 50 per batch in the Continuum cloud.

## Requirements

- macOS or Windows (where the Adobe apps run), with [Aüle](https://aule.trycontinuum.ai/docs/quickstart) installed
- Any of: After Effects 2024 or later, Illustrator 2024 or later, Photoshop 2024 (25.0) or later, Premiere Pro 25.6
  or later
- A Continuum account with a brand to render in
- An agent that runs local tools: Claude Code, Claude Desktop, Codex, or ChatGPT desktop. ChatGPT on the web and
  claude.ai cannot reach local tools.

## Install

Claude Code:

```sh
claude plugin marketplace add Continuum-AI-Agency/aule-skills
claude plugin install aule@aule
```

Enabling it asks for Aüle's binary: keep the macOS default, or give `%LOCALAPPDATA%\Aule\aule.exe` on Windows.

Codex or ChatGPT desktop:

```sh
codex plugin marketplace add Continuum-AI-Agency/aule-skills
```

then install **Aüle for Adobe** from the Plugins Directory. On Windows, point its MCP server at Aüle yourself:
`codex mcp add aule -- "%LOCALAPPDATA%\Aule\aule.exe" mcp`.

The skill alone, for any agent that reads skills (connect Aüle's MCP server yourself:
`<Aüle binary> mcp`, with the binary for your OS from
[connect.md](skills/aule-adobe/references/connect.md)):

```sh
npx skills add Continuum-AI-Agency/aule-skills
```

## First run

1. **Open Aüle.** Installed with its install command, it opens directly. From a downloaded `.dmg` on macOS (not
   notarized), open it once, then System Settings → Privacy & Security → **Open Anyway**.
2. **Sign in with Continuum** and pick the workspace (brand) to render in.
3. **Install the panels:** in Aüle's account menu, **Install Adobe panels** (or let your agent run `adobe_install`).
   The panels are unsigned for now: After Effects and Illustrator need Adobe's CEP debug mode, which this turns on;
   if Creative Cloud refuses the unsigned Photoshop or Premiere plugin, Aüle tells you how to load it with Adobe's
   UXP Developer Tool.
4. **In your app:** restart it and open the panel, with Aüle running: After Effects and Illustrator **Window →
   Extensions → Aüle** (After Effects also needs Settings → Scripting & Expressions → **Allow Scripts to Write Files
   and Access Network**); Photoshop **Plugins → Aüle**; Premiere **Window → UXP Plugins → Aüle**.
5. **Save your file** once: an untitled one can't be sent.

**Send to Aüle** in the panel (or **Send from** in Aüle's account menu) collects the media and fonts, uploads the
file, and starts the Forge. Adobe Fonts stay on your computer, because their licence keeps
them off servers: add a licensed copy in Aüle or pick a substitute there. Footage left linked to your computer
(After Effects: layered PSD/AI imports, image sequences) is listed when you send.

Something wrong? Aüle's logs are in `ai.trycontinuum.aule/logs/` under `~/Library/Application Support` (macOS),
`%APPDATA%` (Windows) or `~/.local/share` (Linux); send them with a note on what you did.

## Try it

> Build a 1080×1920 RENDER lower-third in After Effects with the name and title as fields, send it to Aüle, and
> render three proofs.

> In Photoshop, make a 1080×1350 artboard sale post with headline, price and product image layers, send it to Aüle,
> and render proofs for three products.

## How it works

```
agent ──MCP──▶ Aüle (desktop) ──local only──▶ Aüle panel in your Adobe app ──▶ your script in what you have open
                  │
                  └──▶ upload ▶ Forge ▶ template ▶ cloud renders
```

The panel talks only to the Aüle app on your computer (`127.0.0.1`, with a per-launch token). Nothing leaves your
computer until you or your agent send the project to Aüle, which uploads it to your Continuum brand.

## What's here

| Path | What |
| --- | --- |
| `skills/aule-adobe/` | The skill: connect, edit (per-app references), make Forge-ready, send and render |
| `mcp.json`, `.mcp.json` | Aüle's local MCP server, for Codex/ChatGPT and Claude Code |
| `plugin.json`, `.claude-plugin/`, `.agents/plugins/` | Plugin and marketplace manifests |

## License

MIT
