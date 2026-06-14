# AI Polish

A desktop app for AI-driven design system polish.

Open a project folder. Paste your Anthropic API key. Hand the agent a Figma frame. Every `Write` or `Edit` is held for your Apply / Reject review before it touches a file.

The original version was built into a specific Electron product (the in-app Cmd+K drawer in BXI Studio). This is the productized cousin: BYO project, BYO keys, packaged for any team.

## Quick start

```bash
git clone https://github.com/vineethpawar/ai-polish-desktop
cd ai-polish-desktop
npm install
npm run start
```

The first launch lands on the Project tab. Pick a folder that contains an `omniui.config.json` (or `ai-polish.config.json`) at its root. Drop your Anthropic key on the Settings tab. Send a task from Chat.

## Mac download

Released builds are at [Releases](https://github.com/vineethpawar/ai-polish-desktop/releases). The DMG is unsigned during alpha; on first launch:

1. Drag the app to Applications.
2. Right-click the app in Finder, choose **Open**, then click **Open** in the prompt. (Or run `xattr -d com.apple.quarantine /Applications/AI\ Polish.app` once.)

## Project config

The desktop app is framework-agnostic. What makes it work for any repo is the config file at the project's root.

Minimum:

```json
{
  "name": "My App",
  "writePaths": ["src/components", "src/screens"],
  "screens": [
    {
      "path": "/",
      "name": "Home",
      "sourceFile": "src/screens/Home.tsx"
    }
  ]
}
```

Fuller example:

```json
{
  "name": "My App",
  "readPaths": ["src", "design"],
  "writePaths": ["src/components", "src/screens", "design/tokens"],
  "screens": [
    {
      "path": "/",
      "name": "Home",
      "group": "App",
      "sourceFile": "src/screens/Home.tsx",
      "figma": {
        "light": "https://www.figma.com/design/.../?node-id=...",
        "dark":  "https://www.figma.com/design/.../?node-id=..."
      },
      "description": "Hero, three feature cards, recent activity table."
    }
  ],
  "figmaDumpsDir": "design/figma-dumps",
  "systemPromptAppend": "All text must use the Inter font family. The brand accent is #6D5BFF."
}
```

| Field | Required | What |
|---|---|---|
| `name` | yes | Display name. |
| `writePaths` | yes | Repo-relative paths the agent may write to. Everything else is hard-denied. |
| `screens` | yes | Per-route manifest. Each entry maps a route or page to a source file. |
| `readPaths` | no | Repo-relative paths the agent may read. If omitted, reads anywhere inside the project root. |
| `figmaDumpsDir` | no | Repo-relative folder of pre-downloaded Figma YAML/JSON. Default `design-system/figma-dumps`. |
| `systemPromptAppend` | no | Text appended to the agent's system prompt. Use it to encode project conventions. |

See [`examples/omniui.config.example.json`](examples/omniui.config.example.json) for a populated config.

## Architecture

- **Main process** (`src/main/`) owns settings persistence, project loading, and the agent subprocess. Spawns the agent CLI per chat turn.
- **Preload** (`src/preload.ts`) exposes a typed bridge to the renderer. Secrets never round-trip through the renderer in full.
- **Renderer** (`src/renderer/`) is three views (Chat, Project, Settings) with a sidebar.
- **Agent CLI** (`src/agent/`) is the spawned subprocess. Uses the Claude Agent SDK with a PreToolUse hook that emits `>>OAE write_pending` and awaits a `<<DEC` decision on stdin.

## Why a subprocess

The agent SDK is happiest with Node, and Electron's main process is sharing that runtime with a bunch of GUI concerns; isolating the agent lets us SIGTERM it cleanly without taking down the window. And once the desktop work matures, swapping the agent runtime (e.g. for a local model server) is one entry path away.

## CI

`.github/workflows/build-mac.yml` builds the macOS DMG + ZIP on every push to main that touches `src/`, on every `v*` tag, and on manual dispatch. Public-repo macOS runners are free + unlimited, so the loop is essentially zero-cost.

## Open questions

- Conversation persistence across runs.
- Project-scoped MCP server registration (so projects can plug in their own tools).
- Code signing + notarization for Mac.
- Windows + Linux builds.
- A first-party trigger UX inside any host: right-click any DOM element to ask the agent about it.

## License

MIT.
