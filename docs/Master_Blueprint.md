# Master Specification Document: Sync_ (v18.0)

- **Status:** Implementation Ready (V4 Foundation Compliant)
- **Architecture:** Hybrid (Next.js Frontend / Python FastAPI Backend)
- **Environment:** Anti-Gravity / Docker (Hardware Passthrough Mode)
- **AI Engine:** Local Gemma 4 (31B-IT)

---

## 1. Executive Summary
Sync_ is a professional meeting intelligence orchestrator designed for absolute data sovereignty. It captures, reconciles, and distills conversations into "Briefs" using a modular agent framework. It follows the "_" Ecosystem design standards for interoperability with **Strm_** and **Q_**.

## 2. The Chassis (Application Layer)
The Python-based core running in the Anti-Gravity backend.
- **The Controller:** Manages Playwright-Stealth for platform entry.
- **The Orchestrator:** Hardware-aware logic using `psutil` to broadcast Flow-State telemetry to the frontend.
- **Session Bridge:** Manages the transition from "Headful" MFA to backgrounded operation.

## 3. The Personnel (Agent Framework)
Modular entities with identities managed via the **V4 IconColorPicker**.

| Slot | Character | Role | Local Engine (Default) | Cloud Engine (Optional) |
| :--- | :--- | :--- | :--- | :--- |
| 0 | **The Wire** | Audio Ingest | `faster-whisper` | OpenAI Whisper API |
| 1 | **The Radar** | Visual Ingest | DOM Scraper | Google Cloud STT |
| 2 | **The Weaver** | Synthesis | `Llama 3` (8B) | GPT-4o / Claude 3.5 |
| 3 | **The Brief** | Summarization | `Gemma 2` (9B) | Gemini 1.5 Pro |

## 4. Operational Modes
- **Meeting Mode (The Guest):** Active bot entry. Bots join as `[Sync_] The Wire`.
- **Passive Mode (The Ghost):** Silent background capture of system-wide audio via hardware loopback (BlackHole 2ch).
- **Hybrid Routing:** Per-agent toggle between Local/Cloud engines.

## 5. Visual Identity & Telemetry (V4 UI)
Integration of the **Strm_ V4 design system**.
- **Flow-State Background:** Uses the `.lunch-break-pattern` diagonal background stripe during **Peak Flow**.
- **Interaction Engine:** Implements the `.font-emphasis` system (Weight shift on hover).
- **Icon Engine:** `GoogleSymbol` driven by CSS variables (`--global-icon-weight`, `--global-icon-grade`).

## 6. Compliance & The Kill-Switch
- **Transparency Shield:** UI icon glows **Green** (Local) or **Blue** (Cloud).
- **Instant Termination:** Regex-based monitoring for "STOP" or "END" in chat, bypassing AI latency for immediate shutdown.

## 7. Data Pipeline & Logic
- **The Ledger:** A linear, high-density list view for transcript history (replaces masonry).
- **Time-Anchoring:** Universal timestamping to align audio (The Wire) and visual (The Radar) packets.

## 8. Data Sovereignty & Security
- **The Vault:** Local session history stored with **AES-256** encryption.
- **Cold Buffers:** Data is held in encrypted RAM until processed.
- **Cryptographic Shredding:** Post-session wipe of all temporary caches and RAM.

## 9. The Output Layer (The Landing)
- **Compact Briefs:** Markdown/PDF generation via `CompactActionDialog`.
- **Sync-Link:** Automated JSON dispatch via Webhooks to the "_" Ecosystem.
- **Action-Buffer:** Automatic "Action Item" copy to clipboard.

## 10. Development Roadmap (Anti-Gravity Focus)
1. **Module 1 (The Chassis):** FastAPI-Next.js bridge, Power sensors, and MFA Stealth Launcher.
2. **Module 2 (The Senses):** Audio loopback ingestion and DOM-scraping logic.
3. **Module 3 (The Brain):** `llama.cpp` local inference and Cloud API connectors.
4. **Module 4 (The UI):** Porting the V4 Foundation (`UserProvider`, `index.css`, and Personnel cards).

---

> [!IMPORTANT]
> **Implementation Note: Anti-Gravity Passthrough**
> Because Sync_ lives in a container, The Wire requires access to the host's soundcard. Configure Docker/Anti-Gravity volume mounts to include device nodes and use PulseAudio/ALSA passthrough.