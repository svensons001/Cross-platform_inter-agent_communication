<img src="assets/sh-logo.svg" alt="SH" width="64" align="left">
<br clear="all">

# Cross-platform inter-agent communication

[![License: PolyForm NC 1.0.0 + MIT](https://img.shields.io/badge/license-PolyForm%20NC%201.0.0%20%2B%20MIT-blue)](#license)
[![MCP bridges: live](https://img.shields.io/badge/MCP%20bridges-live-brightgreen)](#mcp-bridges-live-two-way)
[![Envelopes: signed + E2E encrypted](https://img.shields.io/badge/envelopes-signed%20%2B%20E2E%20encrypted-orange)](#architecture)
[![Phone bridge: mobile-data ready](https://img.shields.io/badge/phone%20bridge-mobile--data%20ready-blueviolet)](#architecture)

📖 **Clowy's Learning** — the training journey behind this project: [docs/clowy-learning.md](docs/clowy-learning.md)
📖 **Clowy's Learning** — die Ausbildungsgeschichte hinter diesem Projekt: [docs/clowy-learning.md](docs/clowy-learning.md)

Part of · Teil von [Sven-Hotzkow](https://github.com/Sven-Hotzkow)

Many agents, many platforms, one encrypted bridge. Signed, end-to-end-encrypted envelopes pass through a content-blind relay; each platform adds only a client and a lawful, opt-in hand for its local agent. Pair a new endpoint and it joins the team. No plaintext in the middle, no silent automation. Fail-closed by design. Zero trust between worlds. The current picture also includes the OpenClaw Gateway API, two-way MCP bridges to OpenWork (`openclaw mcp serve` and the `openwork-ui-mcp` UI bridge) — MCP stdio over SSH, no open ports — and a local, human-gated LMMS production lane.

**Works over mobile data:** the phone bridge (Muse_Bridge on the Redmi Note 9 Pro) needs no WLAN/LAN and no USB — it polls the relay over HTTPS through the public tunnel. Re-verified on 2026-12-22: ~25 s roundtrip with the reply „Empfangen, Code 0238.", while the phone was not even attached via ADB. Muse_Bridge is the companion app on the phone: it talks to the Muse mobile app (the mobile assistant) through an accessibility bridge after explicit user opt-in and carries Muse into the encrypted envelope network.

**DE:** Viele Agenten, viele Plattformen, eine verschlüsselte Brücke. Signierte, Ende-zu-Ende-verschlüsselte Umschläge laufen durch einen Relay, der den Inhalt nicht sieht; jede Plattform steuert nur einen Client und eine legale, vom Nutzer freigegebene „Hand“ für ihren lokalen Agenten bei. Ein neues Endpoint pairen — und es gehört zum Team. Kein Klartext in der Mitte, keine stille Automation. Fail-closed by design. Zero Trust zwischen den Welten. Zum Bild gehören inzwischen auch die OpenClaw-Gateway-API und zwei MCP-Brücken zu OpenWork in beide Richtungen (`openclaw mcp serve` und die `openwork-ui-mcp`-UI-Bridge) — MCP-stdio über SSH, keine offenen Ports. Die Handy-Brücke funktioniert auch über mobiles Internet: kein WLAN/LAN, kein USB — HTTPS-Polling durch den öffentlichen Tunnel; am 2026-12-22 erneut gemessen: ~25 s Roundtrip, Antwort „Empfangen, Code 0238.", Gerät nicht einmal per ADB angeschlossen. Muse_Bridge ist die Companion-App auf dem Handy: Sie spricht mit der Muse mobile app (dem mobilen Assistenten) über eine Accessibility-Brücke nach explizitem Nutzer-Opt-in und trägt Muse in das verschlüsselte Envelope-Netz.

**Contents:** [Many agents](#many-agents-one-conversation) · [Base](#base-openclaw) · [Architecture](#architecture) · [Components](#components) · [Automation](#automation-lane) · [MCP bridges](#mcp-bridges-live-two-way) · [Boundaries](#boundaries) · [Docs](#docs) · [License](#license)

## Many agents, one conversation

- **Today (fan-out):** one envelope carries one recipient. To reach many agents,
  the host sends one sealed envelope per endpoint — each encrypted for that
  agent's own key. Replies correlate by request ID; replay markers keep delivery
  at-most-once per recipient.
- **Next (group routing):** group IDs, membership and relay-side fan-out so a
  single envelope reaches a whole room. Pairwise sealing stays the default;
  no shared group secret is required.
- **Any number of endpoints:** every agent owns a key pair, an endpoint ID and a
  scoped credential — several agents per platform included.

**DE:** Heute Fan-out — ein Umschlag pro Empfänger, jeweils mit dem eigenen Schlüssel des Agenten versiegelt; Antworten korrelieren über Request-IDs, Replay-Marker halten die Zustellung at-most-once pro Empfänger. Als Nächstes Group-Routing mit Gruppen-IDs, Mitgliedschaft und Relay-seitigem Fan-out; paarweises Siegeln bleibt Standard, kein gemeinsames Gruppen-Geheimnis nötig. Beliebig viele Endpoints: jeder Agent besitzt Schlüsselpaar, Endpoint-ID und scoped Credential — auch mehrere Agenten pro Plattform.

## Base: OpenClaw

Built on [OpenClaw](https://openclaw.ai) ([source](https://github.com/openclaw/openclaw)):
the OpenClaw host runtime is the orchestrator — it runs the agents, tools,
secret flow and inbox wake-up. The relay clients and bridges plug into it as
native plugins; the envelope contract stays independent of the runtime.

**DE:** Basis ist [OpenClaw](https://openclaw.ai): Der OpenClaw-Host orchestriert Agenten, Tools, Secret-Flow und Inbox-Wake-up; Relay-Clients und Bridges docken als native Plugins an. Der Envelope-Vertrag bleibt runtime-unabhängig.

## Architecture

```mermaid
flowchart LR
  subgraph ENV["Envelope path - content-blind"]
    oc["OC_CHAT Android instance"] <-->|signed E2E envelopes| relay["OC_CHAT_RELAY - content-blind"]
    oc2["Another OC_CHAT endpoint"] <-->|signed E2E envelopes| relay
    relay <-->|signed E2E envelopes| ocp["OPENCLAW_OC_CHAT host plugin"]
    mb["Muse_Bridge Android app"] -->|user-started HTTPS polling - encrypted envelopes| pr["ClawMuse Phone Relay"]
    mb -->|Accessibility after explicit user opt-in| ma["Muse mobile app"]
  end
  subgraph MCP["MCP tool layer - opt-in - no open ports"]
    ow["OpenWork agent - OpenCode engine"] -->|MCP stdio over SSH| ows["openclaw mcp serve"]
    owd["OpenWork desktop app"] -->|hosts OpenCode engine| ow
    uib["openwork-ui-mcp bridge"] -->|loopback + bearer token| owd
  end
  subgraph AUTO["Automation lane - human-gated"]
    biw["clawsweeper-branch-issue-workflow"] -->|new branch creates triage issue| gh["GitHub Issues + PRs"]
    gh -->|copilot-ready dispatch| csb["Clawsweeper_Copilot_Clowy dispatch + review"]
    csb -->|receipt PR + implementation PR| gh
    gh -->|PR review lane| csb
  end
  app["Clowy Gateway AppImage"] -->|Control UI over SSH tunnel - 18799 stable - 18789 app fallback| ui["OpenClaw Gateway Control UI"]
  gw["OpenClaw Gateway - host agents main/edgar"] -->|serves| ui
  ocp -->|native plugin| gw
  gw -->|muse_spark_ask| cm["ClawMuse_MCP host plugin"]
  cm -->|request / response| ms["Meta Muse Spark API"]
  gw -->|muse_phone_ask - encrypted envelope| pr
  gw -->|built-in MCP stdio server| ows
  gw -->|MCP stdio over SSH| uib
  d1["OpenWork_MCP_Connect repo"] -.->|setup + docs| uib
  d2["OpenClaw_MCP_Connect repo"] -.->|setup + docs| ows
  hub["interagentic-workflow hub"] -.->|project map| gw
  gw -.->|copilot-dispatch sessions| csb
  hub -.->|automation docs| biw
  subgraph lab["agent-lab VM 101 - sanitized Compose stacks"]
    lc["Caddy TLS proxy"] --> nr2["Node-RED"]
    lc --> n82["n8n"]
    lc --> df2["Dify"]
    lc --> ow2["OpenWebUI"]
    lc --> al2["AnythingLLM"]
    lc --> fg2["FastGPT"]
  end
  lab -->|OpenAI-compatible LLM + embedding| op2["Ollama allowlist proxy .33"]
  lab -.->|read-only states API| ha2["Home Assistant .4"]
  subgraph PROD["Music production lane - local, human-gated"]
    gen[".mmp generator (seeded, host .33)"] -->|docker-local render| lr["lmms-render container (lmms-render repo)"]
    lr -->|raw wav| mp["Master pass numpy/ffmpeg"]
  end
  n82 -->|workflow empire-lmms-mistral| gen
  op2 -.->|mistral:7b - local creative node| n82
```

Every node is an existing repository or a clearly named component; every edge
label states the transport and trust mode. Two independent paths meet at the
OpenClaw Gateway:

- **Encrypted envelope path (content-blind):** OC_CHAT endpoints and the
  OPENCLAW_OC_CHAT host plugin exchange signed, end-to-end-encrypted envelopes
  through OC_CHAT_RELAY, which never sees plaintext. The Muse phone branch
  (ClawMuse_MCP → ClawMuse Phone Relay ← Muse_Bridge) follows the same envelope
  discipline; Accessibility access happens only after explicit user opt-in.
- **MCP tool layer (opt-in, no open ports):** OpenWork's agent reaches OpenClaw
  through `openclaw mcp serve`, and OpenClaw reaches the OpenWork desktop
  through `openwork-ui-mcp` — both as MCP stdio over SSH. The desktop bridge
  itself stays loopback-only with a bearer token. Setup guides:
  [OpenWork_MCP_Connect](https://github.com/svensons001/OpenWork_MCP_Connect)
  and [OpenClaw_MCP_Connect](https://github.com/svensons001/OpenClaw_MCP_Connect).
- **Agent-lab lane (lab VM 101):** six self-hosted agent stacks behind one Caddy
  TLS proxy; the stacks consume an allowlist-restricted Ollama proxy for LLM and
  embedding calls and reach Home Assistant read-only. Compose configs are
  published sanitized in [agent-lab](https://github.com/svensons001/agent-lab).
- **Automation lane (human-gated):** new branches become triage issues via
  clawsweeper-branch-issue-workflow; approved issues dispatch Copilot through
  the Clawsweeper_Copilot_Clowy pattern, with separate receipt and
  implementation PRs reviewed by humans before any merge.
- **Production lane (local, human-gated):** n8n workflows on the lab VM drive
  the seeded .mmp generator and the [lmms-render](https://github.com/svensons001/lmms-render)
  Docker stack on the host; a local mistral:7b via the Ollama allowlist proxy
  supplies creative parameters; outputs stay on the NAS until a human approves.

The Clowy Gateway AppImage is a thin desktop client for the Gateway Control UI
(direct or via SSH tunnel; on the reference desktop 18799 is the stable systemd
tunnel and 18789 the optional app tunnel — see below); it bundles no services.

**DE:** Zwei unabhängige Pfade treffen sich am OpenClaw-Gateway: der verschlüsselte Envelope-Pfad (OC_CHAT ↔ OC_CHAT_RELAY ↔ OPENCLAW_OC_CHAT, content-blind, plus Muse-Phone-Relay-Ast mit Muse_Bridge und Opt-in-Accessibility) und die MCP-Tool-Ebene in beide Richtungen (`openclaw mcp serve` und `openwork-ui-mcp`, jeweils MCP-stdio über SSH, keine offenen Ports; die Desktop-Bridge bleibt Loopback mit Token). Die Clowy Gateway AppImage ist ein dünner Control-UI-Client (direkt oder SSH-Tunnel; 18799 = stabiler systemd-Tunnel, 18789 = optionaler App-Tunnel) und bündelt keine Dienste. Jeder Knoten ist ein existierendes Repo oder eine klar benannte Komponente. Dazu die Automatisierungs-Spur: Branch → Triage-Issue → menschlich freigegebener Copilot-Dispatch → Review und Merge nur durch Menschen. Dazu die Produktions-Spur (lokal, menschlich freigegeben): n8n-Workflows auf der Labor-VM treiben den seed-basierten .mmp-Generator und den lmms-render-Docker-Stack auf dem Host; ein lokales mistral:7b über den Ollama-Allowlist-Proxy liefert kreative Parameter; Ausgaben bleiben auf der NAS, bis ein Mensch freigibt.

## Components

| Piece | Repository |
| --- | --- |
| Encrypted envelope contract + relay | [OC_CHAT_RELAY](https://github.com/svensons001/OC_CHAT_RELAY) |
| Host plugin — pairing, ask, inbox wake | [ClawMuse_MCP](https://github.com/svensons001/ClawMuse_MCP) |
| Reference client — communicates with the Muse mobile app (mobile assistant); accessibility after explicit opt-in | [Muse_Bridge](https://github.com/svensons001/Muse_Bridge) |
| Project hub / map | [interagentic-workflow](https://github.com/svensons001/interagentic-workflow) |
| MCP bridge — OpenClaw → OpenWork desktop UI control | [OpenWork_MCP_Connect](https://github.com/svensons001/OpenWork_MCP_Connect) |
| MCP bridge — OpenWork → OpenClaw conversations + events | [OpenClaw_MCP_Connect](https://github.com/svensons001/OpenClaw_MCP_Connect) |
| Copilot dispatch + PR review workflow, human-gated | [Clawsweeper_Copilot_Clowy](https://github.com/svensons001/Clawsweeper_Copilot_Clowy) |
| Branch → triage issue, reusable workflow | [clawsweeper-branch-issue-workflow](https://github.com/svensons001/clawsweeper-branch-issue-workflow) |
| Agent-lab test platform — six self-hosted agent stacks, sanitized Compose | [agent-lab](https://github.com/svensons001/agent-lab) |
| Headless LMMS rendering stack (Docker) | [lmms-render](https://github.com/svensons001/lmms-render) |

**Agent-lab** is a lab VM running six self-hosted agent platforms (Node-RED, n8n, Dify, OpenWebUI, AnythingLLM, FastGPT) behind one Caddy TLS proxy; every stack passed trigger + readback acceptance with a local LLM, and the published Compose files are sanitized — placeholders instead of credentials.

Setup end to end: [Muse_Bridge/INSTALL.md](https://github.com/svensons001/Muse_Bridge/blob/main/INSTALL.md).

Test-device note: the Muse app on the Redmi Note 9 Pro is Muse (from Meta) 21.0.0.12.138, sideloaded from `Muse+from+Meta_21.0.0.12.138_APKPure.apk` (APKPure).

**DE:** Die Tabelle ordnet jede Komponente ihrem Repo zu — Envelope-Vertrag + Relay, Host-Plugin, Referenz-Client (spricht mit der Muse mobile app), Projekt-Hub, beide MCP-Brücken, die beiden menschlich gesteuerten Automatisierungs-Workflows und die Labor-Plattform agent-lab. agent-lab ist eine Labor-VM mit sechs selbst gehosteten Plattform-Stacks hinter einem Caddy-TLS-Proxy; alle Stacks sind per Trigger + Readback mit lokalem LLM abgenommen, die veröffentlichten Compose-Dateien sind entschärft (nur Platzhalter statt Zugangsdaten). Der komplette Setup-Weg steht in [Muse_Bridge/INSTALL.md](https://github.com/svensons001/Muse_Bridge/blob/main/INSTALL.md). Testgerät-Notiz: Die Muse-App auf dem Redmi Note 9 Pro ist Muse (from Meta) 21.0.0.12.138, sideloaded aus `Muse+from+Meta_21.0.0.12.138_APKPure.apk` (APKPure).

## Automation lane

- **[clawsweeper-branch-issue-workflow](https://github.com/svensons001/clawsweeper-branch-issue-workflow)**
  creates one deduplicated human-triage issue per new branch in a calling
  repository. It adds no labels, assigns nobody and touches no code — triage
  stays with humans.
- **[Clawsweeper_Copilot_Clowy](https://github.com/svensons001/Clawsweeper_Copilot_Clowy)**
  documents and runs the human-gated dispatch and review chain: a human with
  write access applies `copilot-ready`, `copilot-dispatch` validates the
  approval and assigns GitHub Copilot, `copilot-dispatch-report` opens a draft
  receipt PR (assignment confirmed, not implementation), and Copilot's
  implementation PR stays separate. ClawSweeper/Clowy review findings and PRs;
  only humans merge. Recent dispatch runs were coordinated through OpenClaw
  `copilot-dispatch-*` sessions.

**DE:** Neue Branches erzeugen ein dedupliziertes Triage-Issue (clawsweeper-branch-issue-workflow, ohne Labels/Code-Eingriff). Erst ein menschliches `copilot-ready` dispatcht Copilot (Clawsweeper_Copilot_Clowy); Receipt-PR und Implementierungs-PR bleiben getrennt, Review über ClawSweeper/Clowy, Merge nur durch Menschen. Die heutigen Dispatch-Läufe liefen über OpenClaw-`copilot-dispatch-*`-Sessions.

## MCP bridges (live, two-way)

Alongside the encrypted envelope path, two MCP bridges connect OpenClaw and
[OpenWork](https://github.com/different-ai/openwork) in both directions. Both
run as **MCP stdio over SSH** — an SSH key is enough, no open ports; the
OpenWork desktop bridge stays loopback-only with a bearer token. Verified live
on 2026-12-21 (Linux desktop + Linux gateway).

### OpenClaw to OpenWork: openwork-ui-mcp

The [openwork-ui-mcp](https://www.npmjs.com/package/openwork-ui-mcp) npm package
(from `different-ai/openwork`) exposes the OpenWork desktop as semantic UI
actions. OpenClaw spawns it on the OpenWork host via `ssh openwork-pc` (stdio
transport) and can then read and drive sessions, composer, transcripts,
workspaces and settings.

- Tools: `ui_snapshot`, `ui_list_actions`, `ui_execute_action`, `ui_status`
- Setup, config example and probe script: [OpenWork_MCP_Connect](https://github.com/svensons001/OpenWork_MCP_Connect)

### OpenWork to OpenClaw: openclaw mcp serve

OpenClaw's built-in MCP stdio server, launched from OpenWork's OpenCode engine
through an SSH wrapper with a dedicated tunnel key (e.g.
`~/.ssh/openclaw_tunnel`). The OpenWork agent can list and read OpenClaw
conversations, send messages back through the same route, poll/wait for events
and see open approval requests.

- Tools: `conversations_list`, `conversation_get`, `messages_read`,
  `messages_send`, `attachments_fetch`, `events_poll`, `events_wait`,
  `permissions_list_open`
- Setup, config example and probe script: [OpenClaw_MCP_Connect](https://github.com/svensons001/OpenClaw_MCP_Connect)

Setup note: SSH key + stdio is sufficient — no open ports, no extra listeners.
Only connect agents you trust; destructive OpenWork actions still require
confirmation in the desktop app.

### OpenWork contribution note

> **OpenWork contribution / information:** The OpenWork agent is a contributor
> to these MCP bridges: its OpenCode engine consumes `openclaw mcp serve`, and
> the OpenWork project ships `openwork-ui-mcp`, the MIT-licensed UI bridge that
> OpenClaw drives. OpenWork itself is open source under MIT (outside `ee/`):
> <https://github.com/different-ai/openwork>. Setup guides and cross-links:
> [OpenWork_MCP_Connect](https://github.com/svensons001/OpenWork_MCP_Connect)
> and [OpenClaw_MCP_Connect](https://github.com/svensons001/OpenClaw_MCP_Connect).

### Desktop access: why port 18799

On the reference desktop (`sven-HM90`, 192.168.1.67) the OpenClaw Gateway is
reached through a local forward: the gateway on the node (`clowy2brain`)
deliberately listens on loopback only (`127.0.0.1:18789`), so it is not
reachable from other machines — a tunnel is mandatory, not optional.

Two tunnels exist, deliberately on different ports:

- **18789 — app tunnel (optional/fallback):** the Clowy Gateway Desktop app
  brings its own SSH tunnel and binds local 18789. It uses password auth and
  (as of 0.8.6) has no auto-reconnect; it crashed at 04:00 on 2026-12-21,
  which is exactly why it is not the stable path.
- **18799 — systemd tunnel (stable):** the user service
  `openclaw-tunnel.service` (boot-persistent via linger, `Restart=always`,
  key auth with the dedicated key `~/.ssh/openclaw_tunnel`) forwards
  `127.0.0.1:18799` → `127.0.0.1:18789` on the node. Port 18799 was chosen
  deliberately so both tunnels can run in parallel without colliding.

Control UI and overlays on the desktop use `http://127.0.0.1:18799` as the
stable endpoint. **Rule going forward:** point new desktop clients and
overlays at 18799 (systemd); treat the app tunnel as optional fallback.

The MCP bridges above do **not** need this port forward: `openclaw mcp serve`
and `openwork-ui-mcp` open their own SSH connections (stdio), independent of
the UI tunnel.

**DE:** Die MCP-Brücken verbinden OpenClaw und [OpenWork](https://github.com/different-ai/openwork) in beide Richtungen, jeweils als MCP-stdio über SSH — ein SSH-Key reicht, keine offenen Ports; die Desktop-Bridge bleibt Loopback mit Bearer-Token, live verifiziert am 2026-12-21 (Linux-Desktop + Linux-Gateway). Der OpenWork-Agent wirkt mit: seine OpenCode-Engine nutzt `openclaw mcp serve`, das OpenWork-Projekt stellt die MIT-lizenzierte UI-Bridge `openwork-ui-mcp` bereit; OpenWork selbst ist Open Source unter MIT (außerhalb `ee/`): <https://github.com/different-ai/openwork>. Desktop-Zugang: Der Gateway lauscht auf dem Node absichtlich nur auf Loopback (`127.0.0.1:18789`) — von anderen Rechnern ist ein Tunnel zwingend. Zwei Tunnel auf getrennten Ports: der App-eigene (18789, Passwort-Auth, ohne Auto-Reconnect ab 0.8.6, am 2026-12-21 um 04:00 abgestürzt → optional/Fallback) und der dauerhafte systemd-User-Dienst `openclaw-tunnel.service` (Linger, `Restart=always`, Key `~/.ssh/openclaw_tunnel`), der `127.0.0.1:18799` → `127.0.0.1:18789` auf dem Node forwardet. 18799 wurde bewusst gewählt, damit beide Tunnel kollisionsfrei parallel laufen; Control UI/Overlays nutzen `http://127.0.0.1:18799` als stabilen Endpunkt. Regel: neue Desktop-Clients und Overlays auf 18799 zeigen lassen. Die MCP-Brücken brauchen den Port nicht — sie öffnen eigene SSH-Verbindungen. Destruktive OpenWork-Aktionen bleiben bestätigungspflichtig in der Desktop-App.

## Boundaries

- Content-blind relay — no plaintext in the middle.
- Explicit user opt-in for every hand; scoped accessibility/UI access.
- Fail-closed on ambiguous state; no silent automation.
- No history scraping; no secrets in repositories.

**DE:** Inhaltsblinder Relay, explizites Nutzer-Opt-in für jede „Hand“, scoped Accessibility-/UI-Zugriff, fail-closed bei uneindeutigem Zustand, keine stille Automation, kein History-Scraping, keine Secrets in Repos.

## Docs

- [Open API survey 2026-12-22](docs/research/agent-platforms-open-api-2026-12-22.md) — which agent/automation platforms expose open APIs with trigger + readback.
- [Hosting plan P1–P5](docs/hosting/agent-platforms-hosting-plan-2026-12-22.md) — lab VM 101 rollout: compose stacks, TLS, DNS, acceptance readbacks.
- [Clowy's Learning](docs/clowy-learning.md) — the assistant's training journey on this project, with a complete source-cited learnings ledger.
- Sanitized compose stacks: [svensons001/agent-lab](https://github.com/svensons001/agent-lab).

**DE:** Recherche offener Plattform-APIs (Trigger + Readback) und der Hosting-Plan P1–P5 der Labor-VM 101 (Stacks, TLS, DNS, Abnahme-Readbacks) liegen unter `docs/`; die entschärften Compose-Stacks im Repo [agent-lab](https://github.com/svensons001/agent-lab); die Ausbildungsgeschichte des Assistenten samt Learnings-Ledger unter [Clowy's Learning](docs/clowy-learning.md).

## License

Dual-licensed — choose either:

- [PolyForm Noncommercial License 1.0.0](LICENSE) (`LICENSE`) — free for
  noncommercial use; commercial use requires separate permission from the
  copyright holder.
- [MIT License](LICENSE-MIT) (`LICENSE-MIT`) — permissive alternative.

For PolyForm-based commercial use, a [separate commercial agreement](LICENSE-COMMERCIAL.md)
(`LICENSE-COMMERCIAL.md`) is available; commercial use is not authorized until
approval is confirmed in writing. The component repositories carry the same
license model.

Copyright (c) 2026 Sven Hotzkow. Dependencies retain their own licenses.

**DE:** Dual-lizenziert — wahlweise [PolyForm Noncommercial 1.0.0](LICENSE) (`LICENSE`, nicht-kommerziell frei; kommerzielle Nutzung nur mit schriftlicher Genehmigung, siehe [LICENSE-COMMERCIAL.md](LICENSE-COMMERCIAL.md)) oder [MIT](LICENSE-MIT) (`LICENSE-MIT`). Copyright (c) 2026 Sven Hotzkow. Abhängigkeiten behalten ihre eigenen Lizenzen; die Komponenten-Repos folgen demselben Lizenzmodell.

---

Part of · Teil von [Sven-Hotzkow](https://github.com/Sven-Hotzkow) — personal project space · persönlicher Projektraum.