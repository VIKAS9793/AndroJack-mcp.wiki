# AndroJack MCP — Official Wiki

> **The Jack of All Android Trades.**  
> A 22-tool Model Context Protocol (MCP) server providing documentation-grounded verification for AI-assisted Android development.
---

![Version](https://img.shields.io/badge/version-1.7.0-0052CC?style=flat-square)
![Tools](https://img.shields.io/badge/tools-22_verified-00875A?style=flat-square)
![Protocol](https://img.shields.io/badge/protocol-MCP_stdio-6554C0?style=flat-square)
![Auth](https://img.shields.io/badge/auth-none_required-00875A?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-0052CC?style=flat-square)
![Android](https://img.shields.io/badge/target-Android_16_%2F_API_36-34A853?style=flat-square)

---

## Table of Contents

- [What is AndroJack?](#what-is-androjack)
- [The Gatekeeper Philosophy](#the-gatekeeper-philosophy)
- [Installation & Setup](#installation--setup)
- [Core Capabilities — The 22 Tools](#core-capabilities--the-21-tools)
- [Open Analytics & Traction](#open-analytics--traction)
- [Security & Privacy](#security--privacy)

---

## What is AndroJack?

AI coding assistants are capable, but their Android knowledge is often frozen at a training cutoff or skewed toward legacy patterns — `AsyncTask`, Java, XML layouts — that have since been deprecated or removed.

**AndroJack closes that gap.** It connects Claude or any MCP-compatible AI client to a live, documentation-grounded verification layer. Every tool call is backed by official Android documentation. The AI is required to verify before it generates — not after.

The result: modern, deprecated-free, Android 16 (API 36) compliant Kotlin and Jetpack Compose code, every time.

---

## The Gatekeeper Philosophy

When using AI for Android development, two things are required: **information** and **enforcement**. Most tools provide one. AndroJack provides both.

| | Google's Android MCP | AndroJack MCP |
|---|---|---|
| **Role** | The Librarian | The Gatekeeper |
| **Core function** | Feeds the AI documentation so it knows what exists | Acts as a strict pre-build verification layer to enforce modern architectural rules |
| **Scope** | Generalist — Firebase, Cloud, Maps, and more | Android specialist — zero hallucination drift |
| **Setup** | Requires a Google Cloud project, API key, and `gcloud` CLI | No auth. No cloud project. Instant start via `npx`. |
| **Enforcement model** | Passive — the AI decides when to retrieve | Active — tool descriptions mandate verification calls before code generation |

> Google tells the AI the rules. AndroJack requires the AI to follow them.
---

## Installation & Setup

AndroJack v1.7.0 is available across two verified distribution channels.

### Option A — VS Code Extension (Recommended for IDE users)

Best for developers who want Marketplace installation, automatic updates, and IDE-native discovery.

```bash
code --install-extension VIKAS9793.androjack-vscode@1.6.4
```

Or search **"AndroJack"** directly in the VS Code Extensions panel.

---

### Option B — Core MCP Server via npm

Best for Claude Desktop, Cursor, Windsurf, Kiro, and direct MCP configuration.

```bash
npx androjack-mcp@1.7.0 install
```

**Manual configuration** — add to your MCP client config file:

```json
{
  "mcpServers": {
    "androjack": {
      "command": "npx",
      "args": ["-y", "androjack-mcp@1.7.0"]
    }
  }
}
```

<details>
<summary><strong>Client config file locations</strong></summary>

| Client | Config path |
|--------|-------------|
| Claude Desktop (macOS) | `~/Library/Application Support/Claude/claude_desktop_config.json` |
| Claude Desktop (Windows) | `%APPDATA%\Claude\claude_desktop_config.json` |
| Cursor | `~/.cursor/mcp.json` |
| Windsurf | `~/.windsurf/mcp.json` |
| Codex CLI | `codex mcp add androjack -- npx -y androjack-mcp` |

</details>

---

### Option C — OpenAI Codex CLI

```bash
codex mcp add androjack -- npx -y androjack-mcp
```

---

## Core Capabilities — The 22 Tools

AndroJack provides 22 specialised tools that verify AI-generated Android code against official documentation before it reaches the developer.

<details>
<summary><strong>API Compliance & Deprecation</strong></summary>

| Tool | What it verifies |
|------|-----------------|
| `android_component_status` | Whether an API, class, or library is stable, deprecated, or removed — with replacement guidance |
| `android_api_level_check` | minSdk / targetSdk compatibility against official API level requirements |
| `android_api36_compliance` | Android 16 / API 36 Play Store targeting requirements |

</details>

<details>
<summary><strong>Architecture & Code Quality</strong></summary>

| Tool | What it verifies |
|------|-----------------|
| `architecture_reference` | Modern Android Development (MAD) patterns — MVVM, Clean Architecture, Jetpack standards |
| `kotlin_best_practices` | Idiomatic coroutine, Flow, and Compose patterns from official Kotlin documentation |
| `android_code_validator` | 31-rule static analysis engine — validates snippets locally before output |
| `android_scalability_guide` | Pagination, modularisation, and performance architecture patterns |

</details>

<details>
<summary><strong>UI & Material Design</strong></summary>

| Tool | What it verifies |
|------|-----------------|
| `material3_expressive` | Material 3 Expressive components, MotionScheme, and MaterialShapes (material3:1.4.x) |
| `android_navigation3_guide` | Navigation 3 architecture, NavController, and back stack management |
| `android_large_screen_guide` | Adaptive layouts, foldable support, and WindowSizeClass patterns |

</details>

<details>
<summary><strong>Dependencies & Build</strong></summary>

| Tool | What it verifies |
|------|-----------------|
| `gradle_dependency_checker` | Live dependency versions from Google Maven — no hallucinated coordinates |
| `android_build_and_publish` | R8/ProGuard, AAB signing, Version Catalogs, KSP migration, Baseline Profiles |

</details>

<details>
<summary><strong>Platform & Distribution</strong></summary>

| Tool | What it verifies |
|------|-----------------|
| `android_permission_advisor` | Runtime permission patterns, Play Store restrictions, `ActivityResultContracts` |
| `android_play_policy_advisor` | Play Store policy compliance and data safety requirements |
| `android_testing_guide` | Unit, Compose UI, Espresso, Hilt, and ViewModel testing patterns |

</details>

<details>
<summary><strong>Emerging Platforms</strong></summary>

| Tool | What it verifies |
|------|-----------------|
| `android_kmp_guide` | Kotlin Multiplatform patterns — shared ViewModels, expect/actual |
| `android_ondevice_ai` | MediaPipe, ML Kit, and on-device AI integration |
| `android_xr_guide` | Android XR session management and spatial UI |
| `android_wearos_guide` | Wear OS complications, tiles, and health services |

</details>

<details>
<summary><strong>Search & Debug</strong></summary>

| Tool | What it verifies |
|------|-----------------|
| `android_official_search` | Live search across `developer.android.com`, `kotlinlang.org`, and `source.android.com` |
| `android_debugger` | Official Android Issue Tracker — verified bugs and known platform issues |

</details>

---

## Open Analytics & Traction

AndroJack is built and measured in public. These figures are verifiable through official platform dashboards.

> **Snapshot:** March 27, 2026 — 18:50 PM IST · Current version: v1.7.0
---

### Total Active Installs — 299

| Channel | Installs | Source |
|---------|----------|--------|
| npm Registry | 240 | Official 7-day total downloads |
| VS Code Marketplace | 59 | Official total installs |

---

### GitHub Developer Intent — Last 14 Days

| Signal | Count | What it indicates |
|--------|-------|-------------------|
| Repository clones | 653 from 249 unique cloners | 1.4× visitor-to-cloner ratio — high intent |
| Repository views | 725 from 177 unique visitors | Active developer evaluation |
| Reddit referral traffic | 122 views · 74 unique visitors | Primary external growth channel |

> A 1.4× cloner-to-visitor ratio indicates developers are not browsing — they are evaluating for active use.
---

### Web & Ecosystem Health

| Metric | Value |
|--------|-------|
| Average session duration | > 3 minutes on landing page |
| Total tracked events | 167 across 28 sessions |
| PageSpeed SEO score | 100 / 100 |
| PageSpeed Accessibility | 100 / 100 |
| PageSpeed Best Practices | 100 / 100 |
| Desktop Performance | 97 / 100 |
| Schema.org markup | `SoftwareApplication` — validated |

**Traffic sources:** PulseMCP, YouTube, GitHub referrals, Reddit. Distribution is actively diversified across discovery channels.

---

## Security & Privacy

AndroJack is designed to be read-only, stateless, and verifiably safe.

| Property | Implementation |
|----------|---------------|
| **Execution model** | Runs locally inside your MCP client or terminal — no cloud dependency |
| **Authentication** | None required — no API keys, no Google Cloud projects, no tokens |
| **Data persistence** | Zero — prompts, source code, and tool outputs are not stored beyond the process lifetime |
| **Tool permissions** | All 21 tools are annotated `readOnlyHint: true` — no write privileges, no side effects |
| **Network scope** | Outbound requests restricted to a strict domain allowlist: `developer.android.com`, `kotlinlang.org`, `source.android.com`, `maven.google.com`, `plugins.gradle.org`, `issuetracker.google.com` |
| **Rate limiting** | 30 requests per domain per minute per session |
| **Response caching** | In-memory TTL cache — 1 hour for documentation, 15 minutes for Maven — reduces redundant upstream calls |
| **User-Agent** | All requests identify as `AndroJack-MCP/1.7.0` — server operators can identify and rate-limit the client |

> AndroJack does not generate answers. It returns documentation references and static validation results only.
---

<details>
<summary><strong>What AndroJack Is Not</strong></summary>

Being explicit about scope is part of responsible tool design.

AndroJack is **not**:
- A code generator
- An Android AI assistant
- A replacement for reading official documentation
- A learning platform or tutorial system
- An automation tool or task executor
- A tool that modifies your project files

AndroJack **is** a verification layer — a read-only, documentation-grounded gate between AI-generated code and your codebase.

</details>

---

<details>
<summary><strong>Responsible Infrastructure</strong></summary>

**On scale and upstream load:**  
All documentation queries go to public official sources. AndroJack is designed to be a responsible consumer of that infrastructure:

- Identical queries are served from an in-memory cache — repeated requests for the same documentation page do not generate additional network calls
- Per-session rate limiting caps outbound requests at 30 per domain per minute
- All requests carry a `User-Agent` identifying AndroJack so server operators can act if needed
- No background indexing, no bulk crawling, no pre-fetching — requests are triggered only by tool calls

A persistent SQLite-backed cache with nightly snapshot refresh is planned for v2.0

</details>

---

*AndroJack MCP is maintained by [Vikas Sahani](https://github.com/VIKAS9793) · MIT License*  
*Verified distribution: [npm](https://www.npmjs.com/package/androjack-mcp) · [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=VIKAS9793.androjack-vscode) · [androjack-web.netlify.app](https://androjack-web.netlify.app)*
Footer
