# Mugcupcafe — Android Builder

I build AI-native Android apps and motion-heavy UI on tablets and phones,
working with AI coding agents as my main development loop.
Most source code lives in private repositories; this page is a public
showcase of what I've shipped and what I'm building now.

## Bree — AI browser for Android (in active development)

A from-scratch Android browser (Kotlin / Jetpack Compose, arm64) built
around AI agents:

<p>
  <img src="assets/bree-mcp-panel.png" width="290" alt="Bree MCP server and HTTPS tunnel settings panel (URL and token hidden)">
  <img src="assets/bree-particle-vanish.gif" width="290" alt="Particle-vanish animation closing a panel in Bree">
</p>

*Left: built-in MCP server + HTTPS tunnel settings. Right: particle-vanish panel closing, captured on a real device.*

- **Multi-Space browsing** — isolated workspaces, each with its own tabs,
  with a pill-capsule tab UI and morphing transitions between states
- **Built-in MCP server** — Streamable HTTP MCP endpoint with OAuth 2.1 +
  Bearer auth, so AI agents (e.g. Muse) can drive the browser directly:
  open pages, read content, run research tasks in the real browser
- **Motion design first** — particle-vanish tab closing, optical particle
  progress bar, liquid-glass chrome, spring-based morph animations
  iterated hundreds of times against real-device captures
- Ad blocking, dark mode (including forced web darkening), in-page
  translation, crash logging, tablet docking / floating window modes
- 160+ source files, 360+ version iterations since Nov 2025

## FigCraft for Android (ARM64 port)

Ported [FigCraft](https://github.com/Mugcupcafe/figcraft-android), a
Rust-based design tool, to Android ARM64: AGP/compileSdk setup,
arm64-v8a-only build, an MCP server with 10 tools, OAuth 2.1 (PKCE + DCR)
alongside bearer-token auth, and a fixed-token flow that survives
restarts and network changes.

## Compose motion modules

- **Particle vanish module** — a reusable Jetpack Compose module for
  particle-disintegration transitions (GPU-accelerated, with a
  SurfaceView/TextureView rendering option for heat management)
- **Optical particle progress bar & slider** — Material 3 Expressive
  style progress component with optical particle effects

## More builds

- **YouTube liquid-glass patch (Morphe)** — a patch bundle adding a
  liquid-glass navigation bar, neon glow, tab-drag switching and
  fullscreen Shorts to YouTube, with 23 user-tunable settings
- **MagicGram** — a Telegram Android fork with a dynamic-island style
  music player, glass UI, and an Apple Music-style song page
- **GPS + compass relay** — phone-to-tablet mock-location sender/receiver
  (GPS + rotation-vector bearing over UDP) so a Wi-Fi-only tablet can
  navigate with correct heading in Naver Map
- **GeminiBootFix** — remaps a Honor tablet's power-button double-click
  to Circle to Search / Gemini, with boot-time service recovery

## How I work

- AI-agent-driven development: spec → agent implementation → my own
  static verification (syntax, imports, named arguments, method
  references, visibility) → device capture comparison → iterate
- HTML mockups verified in a real browser first, then replicated 1:1
  in native UI, animations included
- "No PASS without real-device proof" — every build is checked against
  screenshots and touch behavior on actual hardware

## Links

- GitHub: https://github.com/Mugcupcafe
- FigCraft Android port: https://github.com/Mugcupcafe/figcraft-android
