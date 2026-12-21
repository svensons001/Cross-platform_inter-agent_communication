<img src="assets/sh-logo.svg" alt="SH" width="64" align="left">
<br clear="all">

# Cross-platform inter-agent communication

Two agents, many platforms, one encrypted bridge. Signed, end-to-end-encrypted envelopes pass through a content-blind relay; each platform adds only a client and a lawful, opt-in hand for its local agent. Pair a new endpoint and it joins the team. No plaintext in the middle, no silent automation. Fail-closed by design. Zero trust between worlds. The current picture also includes the OpenClaw Gateway API and two-way MCP bridges to OpenWork (`openclaw mcp serve` and the `openwork-ui-mcp` UI bridge) — MCP stdio over SSH, no open ports.

---

Zwei Agenten, viele Plattformen, eine verschlüsselte Brücke. Signierte, Ende-zu-Ende-verschlüsselte Umschläge laufen durch einen Relay, der den Inhalt nicht sieht; jede Plattform steuert nur einen Client und eine legale, vom Nutzer freigegebene „Hand“ für ihren lokalen Agenten bei. Ein neues Endpoint pairen — und es gehört zum Team. Kein Klartext in der Mitte, keine stille Automation. Fail-closed by design. Zero Trust zwischen den Welten. Zum Bild gehören inzwischen auch die OpenClaw-Gateway-API und zwei MCP-Brücken zu OpenWork in beide Richtungen (`openclaw mcp serve` und die `openwork-ui-mcp`-UI-Bridge) — MCP-stdio über SSH, keine offenen Ports.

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

## Base: OpenClaw

Built on [OpenClaw](https://openclaw.ai) ([source](https://github.com/openclaw/openclaw)):
the OpenClaw host runtime is the orchestrator — it runs the agents, tools,
secret flow and inbox wake-up. The relay clients and bridges plug into it as
native plugins; the envelope contract stays independent of the runtime.

Basis ist [OpenClaw](https://openclaw.ai): Der OpenClaw-Host orchestriert Agenten,
Tools, Secret-Flow und Inbox-Wake-up; Relay-Clients und Bridges docken als native
Plugins an. Der Envelope-Vertrag bleibt runtime-unabhängig.

## How the components fit together

```mermaid
flowchart LR
  GW["OpenClaw Gateway (host agents main/edgar)"]
  UI["OpenClaw Gateway Control UI"]
  G["Clowy Gateway AppImage"] -->|Control UI over SSH tunnel 18799 stable / 18789 app fallback| UI
  GW -->|serves| UI
  OC["OC_CHAT Android instance"] <-->|signed E2E envelopes| RELAY["OC_CHAT_RELAY (content-blind)"]
  OC2["Another OC_CHAT endpoint"] <-->|signed E2E envelopes| RELAY
  RELAY <-->|signed E2E envelopes| OCP["OPENCLAW_OC_CHAT host plugin"]
  OCP -->|native plugin| GW
  GW -->|muse_spark_ask| CM["ClawMuse_MCP host plugin"]
  CM -->|request / response| MS["Meta Muse Spark API"]
  GW -->|muse_phone_ask; encrypted envelope| PR["ClawMuse Phone Relay"]
  MB["Muse_Bridge Android app"] -->|user-started HTTPS polling; encrypted envelopes| PR
  MB -->|Accessibility after explicit user opt-in| MA["Muse mobile app"]
  GW -->|built-in MCP stdio server| OWS["openclaw mcp serve"]
  OW["OpenWork agent (OpenCode engine)"] -->|MCP stdio over SSH| OWS
  OWD["OpenWork desktop app"] -->|hosts OpenCode engine| OW
  GW -->|MCP stdio over SSH| UIB["openwork-ui-mcp bridge"]
  UIB -->|loopback + bearer token| OWD
  D1["OpenWork_MCP_Connect repo"] -.->|setup + docs| UIB
  D2["OpenClaw_MCP_Connect repo"] -.->|setup + docs| OWS
  H["interagentic-workflow hub"] -.->|project map| GW
  GH["GitHub Issues + PRs"]
  BIW["clawsweeper-branch-issue-workflow"]
  CSB["Clawsweeper_Copilot_Clowy dispatch + review"]
  BIW -->|new branch creates triage issue| GH
  GH -->|copilot-ready dispatch| CSB
  CSB -->|receipt PR + implementation PR| GH
  GH -->|PR review lane| CSB
  GW -.->|copilot-dispatch sessions| CSB
  H -.->|automation docs| BIW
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
- **Automation lane (human-gated):** new branches become triage issues via
  clawsweeper-branch-issue-workflow; approved issues dispatch Copilot through
  the Clawsweeper_Copilot_Clowy pattern, with separate receipt and
  implementation PRs reviewed by humans before any merge.

The Clowy Gateway AppImage is a thin desktop client for the Gateway Control UI
(direct or via SSH tunnel; on the reference desktop 18799 is the stable systemd
tunnel and 18789 the optional app tunnel — see below); it bundles no services.

**Kurzfassung (DE):** Zwei unabhängige Pfade treffen sich am OpenClaw-Gateway:
der verschlüsselte Envelope-Pfad (OC_CHAT ↔ OC_CHAT_RELAY ↔ OPENCLAW_OC_CHAT,
content-blind, plus Muse-Phone-Relay-Ast mit Muse_Bridge und Opt-in-Accessibility)
und die MCP-Tool-Ebene in beide Richtungen (`openclaw mcp serve` und
`openwork-ui-mcp`, jeweils MCP-stdio über SSH, keine offenen Ports; die
Desktop-Bridge bleibt Loopback mit Token). Die Clowy Gateway AppImage ist ein
dünner Control-UI-Client (direkt oder SSH-Tunnel; 18799 = stabiler systemd-Tunnel,
18789 = optionaler App-Tunnel). Jeder Knoten ist
ein existierendes Repo oder eine klar benannte Komponente. Dazu kommt die
Automatisierungs-Spur: Branch → Triage-Issue → menschlich freigegebener
Copilot-Dispatch → Review und Merge nur durch Menschen.

## Components

| Piece | Repository |
| --- | --- |
| Encrypted envelope contract + relay | [OC_CHAT_RELAY](https://github.com/svensons001/OC_CHAT_RELAY) |
| Host plugin (pairing, ask, inbox wake) | [ClawMuse_MCP](https://github.com/svensons001/ClawMuse_MCP) |
| Reference client (closed-app bridge) | [Muse_Bridge](https://github.com/svensons001/Muse_Bridge) |
| Project hub / map | [interagentic-workflow](https://github.com/svensons001/interagentic-workflow) |
| MCP bridge: OpenClaw → OpenWork (desktop UI control) | [OpenWork_MCP_Connect](https://github.com/svensons001/OpenWork_MCP_Connect) |
| MCP bridge: OpenWork → OpenClaw (conversations, events) | [OpenClaw_MCP_Connect](https://github.com/svensons001/OpenClaw_MCP_Connect) |
| Copilot dispatch + PR review workflow, human-gated | [Clawsweeper_Copilot_Clowy](https://github.com/svensons001/Clawsweeper_Copilot_Clowy) |
| Branch → triage issue, reusable workflow | [clawsweeper-branch-issue-workflow](https://github.com/svensons001/clawsweeper-branch-issue-workflow) |

Setup end to end: [Muse_Bridge/INSTALL.md](https://github.com/svensons001/Muse_Bridge/blob/main/INSTALL.md).

## Automation: branch → issue → Copilot → review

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

**Kurzfassung (DE):** Neue Branches erzeugen ein dedupliziertes Triage-Issue
(clawsweeper-branch-issue-workflow, ohne Labels/Code-Eingriff). Erst ein
menschliches `copilot-ready` dispatcht Copilot (Clawsweeper_Copilot_Clowy);
Receipt-PR und Implementierungs-PR bleiben getrennt, Review über
ClawSweeper/Clowy, Merge nur durch Menschen. Die heutigen Dispatch-Läufe
liefen über OpenClaw-`copilot-dispatch-*`-Sessions.

## MCP bridges (live, two-way)

Alongside the encrypted envelope path, two MCP bridges connect OpenClaw and
[OpenWork](https://github.com/different-ai/openwork) in both directions. Both
run as **MCP stdio over SSH** — an SSH key is enough, no open ports; the
OpenWork desktop bridge stays loopback-only with a bearer token. Verified live
on 2026-12-21 (Linux desktop + Linux gateway).

### OpenClaw → OpenWork: `openwork-ui-mcp`

The [openwork-ui-mcp](https://www.npmjs.com/package/openwork-ui-mcp) npm package
(from `different-ai/openwork`) exposes the OpenWork desktop as semantic UI
actions. OpenClaw spawns it on the OpenWork host via `ssh openwork-pc` (stdio
transport) and can then read and drive sessions, composer, transcripts,
workspaces and settings.

- Tools: `ui_snapshot`, `ui_list_actions`, `ui_execute_action`, `ui_status`
- Setup, config example and probe script: [OpenWork_MCP_Connect](https://github.com/svensons001/OpenWork_MCP_Connect)

### OpenWork → OpenClaw: `openclaw mcp serve`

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

### OpenWork contribution (information)

> **OpenWork contribution / information:** The OpenWork agent is a contributor
> to these MCP bridges: its OpenCode engine consumes `openclaw mcp serve`, and
> the OpenWork project ships `openwork-ui-mcp`, the MIT-licensed UI bridge that
> OpenClaw drives. OpenWork itself is open source under MIT (outside `ee/`):
> <https://github.com/different-ai/openwork>. Setup guides and cross-links:
> [OpenWork_MCP_Connect](https://github.com/svensons001/OpenWork_MCP_Connect)
> and [OpenClaw_MCP_Connect](https://github.com/svensons001/OpenClaw_MCP_Connect).

**OpenWork-Beitrag / Information (DE):** Der OpenWork-Agent wirkt an den
MCP-Brücken mit: seine OpenCode-Engine nutzt `openclaw mcp serve`, und das
OpenWork-Projekt stellt `openwork-ui-mcp` bereit — die MIT-lizenzierte
UI-Bridge, die OpenClaw steuert. OpenWork selbst ist Open Source unter MIT
(außerhalb `ee/`): <https://github.com/different-ai/openwork>. Setup und
Querverweise: [OpenWork_MCP_Connect](https://github.com/svensons001/OpenWork_MCP_Connect)
und [OpenClaw_MCP_Connect](https://github.com/svensons001/OpenClaw_MCP_Connect).

### Desktop access: why port 18799 (and not 18789)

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

**Kurzfassung (DE):** Der Gateway lauscht auf dem Node absichtlich nur auf
Loopback (`127.0.0.1:18789`) — von anderen Rechnern ist ein Tunnel zwingend.
Auf dem Desktop laufen zwei Tunnel auf getrennten Ports: der App-eigene
(18789, Passwort-Auth, ohne Auto-Reconnect ab 0.8.6, am 2026-12-21 um 04:00
abgestürzt → optional/Fallback) und der dauerhafte systemd-User-Dienst
`openclaw-tunnel.service` (Linger, `Restart=always`, Key
`~/.ssh/openclaw_tunnel`), der `127.0.0.1:18799` → `127.0.0.1:18789` auf dem
Node forwardet. 18799 wurde bewusst gewählt, damit beide Tunnel
kollisionsfrei parallel laufen können; Control UI/Overlay nutzen
`http://127.0.0.1:18799` als stabilen Endpunkt. Regel: neue Desktop-Clients
und Overlays auf 18799 zeigen lassen. Die MCP-Brücken brauchen den Port
nicht — sie öffnen eigene SSH-Verbindungen.

## Boundaries

Content-blind relay, explicit user opt-in, scoped accessibility/UI access,
fail-closed on ambiguous state, no history scraping, no secrets in repositories.

## License

Dual-licensed — choose either:

- [PolyForm Noncommercial License 1.0.0](LICENSE) — free for noncommercial use;
  commercial use requires separate permission from the copyright holder.
- [MIT License](LICENSE-MIT) — permissive alternative.

For PolyForm-based commercial use, a [separate commercial agreement](LICENSE-COMMERCIAL.md)
is available; commercial use is not authorized until approval is confirmed in
writing. The component repositories carry the same license model.

Copyright (c) 2026 Sven Hotzkow. Dependencies retain their own licenses.

**Lizenz (DE):** Dual-lizenziert — wahlweise [PolyForm Noncommercial 1.0.0](LICENSE)
(nicht-kommerziell frei; kommerzielle Nutzung nur mit schriftlicher Genehmigung,
siehe [LICENSE-COMMERCIAL.md](LICENSE-COMMERCIAL.md)) oder [MIT](LICENSE-MIT).
Copyright (c) 2026 Sven Hotzkow. Abhängigkeiten behalten ihre eigenen Lizenzen;
die Komponenten-Repos folgen demselben Lizenzmodell.
