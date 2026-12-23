<img src="../assets/sh-logo.svg" alt="SH" width="64" align="left">
<br clear="all">

# Clowy's Learning

*The training journey of Clowy on this project — from a handed-over Android-mining session to a verified, multi-host agent partnership.*

> Scope: how this assistant ("Clowy", OpenClaw agent `main` on node `clowy2brain`, 192.168.1.33) grew into the current working partnership. Claims are tied to dates and, where possible, commits, tags, releases, config paths, verified readbacks, or Obsidian note paths (`Vault: …`). Where the record is thin, that is stated instead of invented. The vault pass covered all 186 markdown notes of `OpenClaw-Memory` (titles/dates for every note, deep reads for the ones adding material).

## 1. Origin & installation

The earliest surviving memory file is `memory/2026-10-28.md`, a *handover*, not a birth certificate: a previous conversation transferred an Android-mining workflow (USB/ADB recognition, logcat diagnosis, data-preserving repairs, "no uninstall without explicit order"). It already encodes the core contract: verify before claiming, never destroy user data, a foreground service or CPU self-test is *not* proof of mining. Same day: a stale empty `node.sock` directory preserved as `node.sock.stale-20261028-0404`, SSH-IPC tunnel restarted, Bitcoin Core IPC delivering templates again. Also an early tooling failure: memory index fts-only vs `text-embedding-3-small` — diagnosed, not blindly rebuilt.

The first weeks built the infrastructure literacy: host audit of `clowy2brain` (2026-11-02, `Vault: 23-Host-Audit-2026-11-02.md`: nftables inactive, unfinished plugin migrations), Control-UI homepage diagnosis (2026-11-02), SearXNG as local search provider (2026-10-31, loopback-only by decision, `Vault: 13-SearXNG-OpenClaw-Suche.md`), Vaultwarden as preferred internal password manager (2026-11-01, `Vault: 17-Vaultwarden-Passwortmanager.md`), Ollama GPU/ROCm offload verification (2026-11-02, `Vault: Ollama-GPU-Verifikation-2026-11-02.md`), a local ONNX decision model so routing decisions never consume cloud tokens (2026-11-05), memory-dreaming promotion repaired to run on local Qwen (2026-11-07), token optimization for GPT-6 Luna (2026-11-07, measured compactions, honest "no before/after proof" caveat), and the GPT-6 Luna session release (2026-11-12) whose root cause was a stale agent allowlist/catalog entry, *not* missing provider config — a lesson in checking the right layer. Identity work (avatar, 2026-11-06) and the OC_CHAT project start (2026-11-03, Forgejo repo under `Sven`, reserved port 15339, private peer address kept out of public docs) complete the origin picture. Model routing at handover: `openai/gpt-5.6-luna` + `ollama/qwen3.8:27b` fallback; current run identity `qwen-token-plan/qwen4-max`. Installation details predate the record and are not reconstructed.

The same period produced the service and business stations that trained everyday operational discipline: fir3traps dashboard (2026-11-01, password set interactively over an SSH TTY rather than scripted), ElectrumX + WebUI (2026-11-04), Urbit docker test (2026-11-04), AMDGPU-Top web (2026-11-04), ClamAV home-network file scanner (2026-11-21), local PDF text extraction workflow, BTCPay Server docker (2026-12-05) and Invoice Ninja (2026-12-03). Lightning infrastructure became a recurring station: Alby Hub container update, migration of the old Umbrel node onto the current hub — including Sven's corrected pubkey of the old node on 2026-12-02 (`Vault: 21-Lightning-Altnode-Migration.md`) — Amboss Magma liquidity channel (2026-11-30, outbound-channel update 2026-12-02), LightningNetworkPlus login (2026-12-05), and the RTL / ThunderHub / mempool container base repos (2026-12-14). Security/observability stations: CrowdSec Grafana geomap (2026-11-29); integration stations: Google Workspace via gog (updated 2026-12-03) and X/Twitter browser access (2026-12-05). Each left a workflow note (`Vault: 18/19-fir3traps`, `ElectrumX-WebUI-2026-11-04`, `Urbit-Docker-Test-2026-11-04`, `AMDGPU-Top-Web-2026-11-04`, `ClamAV-Heimnetz-Dateiscanner-Clowy-2026-11-21`, `26-Arbeitsablauf-PDF-Textauslese`, `BTCPayServer-Docker-2026-12-05`, `Invoice-Ninja-Docker-2026-12-03`, `20-Forgejo-Repositorys-Lightning`, `Alby-Hub-Container-Update`, `Amboss-Magma-Liquiditaetskanal-2026-11-30`, `LightningNetworkPlus-Login-2026-12-05`, `RTL-/ThunderHub-/Mempool-Container-GitHub`, `CrowdSec-Grafana-Geomap-2026-11-29`, `Google-Workspace-gog-Integration`, `X-Twitter-Browserzugriff-2026-12-05`).

## 2. Network foundations

**Loopback policy and the permanent tunnel.** The desktop-node Gateway listens only on `127.0.0.1:18789` by design; the app's own password tunnel (18789, no auto-reconnect before 0.8.6) died at 04:00:10 on 2026-12-21, and morning repair attempts worsened it (unverified ports in `connection.json`, second instance without single-instance lock → LevelDB IO error). The durable fix: Sven's `openclaw-tunnel.service` (Linger, Restart=always, key `~/.ssh/openclaw_tunnel`) forwarding 18799→18789; token auth confirmed 08:26:54. Convention documented with live verification in Cross-platform `9c6176a`+`539c112` and OpenClaw_MCP_Connect `7e51dad`. An earlier deep status (2026-11-18, `Vault: OpenClaw-Gateway-Warnungen-2026-11-18.md`) had reported a `0.0.0.0:18789` listener on the checked host — the loopback+tunnel convention is the later, deliberate desktop-node policy, and Tailscale state could not be proven then (no CLI on host): absence of evidence recorded as such.

**Egress blocks are policy, not credential problems.** Sandbox `git push` → `CONNECT tunnel failed 403` while `api.github.com` answers 200; headless Chromium stalls via the sandbox proxy while direct host egress works. Learned response: publish via the allowed API host, never retry git transport or hunt bypass keys.

**Perimeter and power.** Omada dual-WAN + WAN2 DuckDNS workflows (`Vault: 11/12-Arbeitsablauf-Omada-*.md`, re-check 2026-10-31), HAProxy/CrowdSec examination on .65 (2026-11-03), APC UPS via `cplieger/docker-nut-upsd` after finding no NUT on host (2026-11-11), Corsair Lighting Node PRO recognized at USB/HID level but lighting control deliberately not executed (2026-11-03), Edgar's Suricata IDS on Minisforum GK50 (2026-11-12) with the rule that detection thresholds stay deterministic and an LLM may only format alerts — plus a removed model override and a gateway rejection of credential-less automation inference, both documented. WLAN new-device monitor (2026-11-13). **Access paths are discovered, not guessed:** SSH failures to .42 resolved via notes research → Proxmox console `pct exec 101`; same pattern for Homer (LXC 105) and Pi-hole (LXC 108).

## 3. MCP bridges, both directions

Two-way MCP without open ports: `openclaw mcp serve` (stdio over SSH) into OpenWork's OpenCode engine, and OpenWork's MIT `openwork-ui-mcp` bridge for UI control; desktop bridge loopback-only with bearer token; live-verified 2026-12-21 (Linux desktop + gateway). README/components in Cross-platform `46da4087`, first flowchart (19 nodes/19 edges) `192198e1`, automation-lane extension (22 nodes, edge labels without parentheses — a parse trap) `c808c287`; research base `Vault: OpenWork-MCP-Integration-Research-2026-12-21.md`. The subtle lesson: **app-managed configuration** — OpenWork rewrites its `opencode.json`, so hand edits are futile; integrate through the app's own mechanisms. Generalized: check who owns a config file before "fixing" it.

## 4. GitHub discipline

**Licensing.** Dual-license set everywhere: PolyForm NC 1.0.0 (`LICENSE`), MIT (`LICENSE-MIT`, Copyright (c) 2026 Sven Hotzkow), `LICENSE-COMMERCIAL.md`. The transition (2026-12-17, `Vault: GitHub-PolyForm-Noncommercial-Umstellung-2026-12-17.md`) applies only to Sven's own copyrights; already-granted MIT rights stay valid. GitHub reports `NOASSERTION` for PolyForm — consistent, not a defect.

**Releases/tags.** gateway-overlay `65540d6` (`--publish never`) replayed as `1ad7e74`, tag `v0.8.8`, ~120 MB AppImage release, CI run 50803556667 green; divergent histories joined by two-parent merge `79e94e5e`, never force. Muse_Bridge `2500e541` + `v0.2.0`; ClawMuse_MCP `d0248326`; OC_CHAT_RELAY `f7283082`; ClawClip `d73faf52`; ai-lounge-flatpak `f6a02c62` (blob reuse).

**Data-API replay** instead of git push: blobs→trees→commits→ref PATCH, pin remote head, re-fetch SHAs before PUT (stale=409), verify path+blob-SHA lists vs `git ls-tree`.

**App vs OAuth / org policy trap.** Private unpublished "Clowy Issue Bot" App blocked org installs; OAuth filtered by org third-party restrictions; resolution needed human clicks (policy "No restrictions", Administration read+write, install). Then .github repo, profile README (absolute raw URLs for the logo after two broken relative renders), `PATCH /orgs`. 2026-12-22: explicit one-link exception (`df53e00f`, DOM-verified single repo link). Issue-bot landscape surveyed 2026-12-17 (40 public repos, 31 with issues; upstream Barnacle auto-response studied, `Vault: GitHub-Issue-Bot-Clowy-2026-12-17.md`); upstream contribution issue openclaw/openclaw#218099 checked open/unassigned 2026-12-14 before any claim; pre-publication credential audits (Alby Hub 2026-12-14, BTCMiner readiness 2026-12-16) institutionalized secret scans.

**Three standard workflows** (`branch-issue.yml`, `copilot-dispatch.yml`, `copilot-dispatch-report.yml`, reusable caller of clawsweeper-branch-issue-workflow) added to Cross-platform and agent-lab; reference repos' `read` token permissions caused `startup_failure`; `write` on targets made dispatched runs succeed.

Publication and transfer stations completed the discipline: OC_CHAT GitHub publication and the OPENCLAW_OC_CHAT Forgejo→GitHub transfer (both 2026-12-13), followed by a repository review (2026-12-14) — transfers executed as copies with verified refs, never as renames of the source; the interagentic-workflow hub got its README, Muse-bridge diagram update and a vertical reel (2026-12-13).

## 5. The phone / Muse arc

First contact 2026-12-10 (`Vault: Redmi-Note-9-Pro-Meta-AI-Muse-ADB-2026-12-10.md`): device identified as Redmi Note 9 Pro, joyeuse/lineage_miatoll (LineageOS); a foreground Facebook password dialog was neither read nor copied. The Muse Spark API study (2026-12-12) established it exposes the *model*, not conversations/history/session state, and that geographic restrictions must not be technically circumvented. Muse_Bridge v0.1: opt-in accessibility bridge, fail-closed, content-blind envelopes into the ClawMuse Phone Relay (relay state 2026-12-13). v0.2.0 (tag `v0.2.0`, APK `cb215c20…`, 2026-12-21/22): auto-launch on remote prompt only, wake+unlock restricted, force-stop recovery; relay TTL 150 s (ClawMuse_MCP `d0248326`) after 120/125 s windows proved tight and the node process cached an old 82 s limit. Install/auto-start guide with live verification 2026-12-20; connector design 2026-12-14; repo split Forgejo/GitHub 2026-12-13. Verifications: lock-screen E2E with Sven's PIN → encrypted **"FINALER TEST OK 150 RUN9 LOCK 1326"** (~25 s); mobile-data roundtrip ~25 s ("Empfangen, Code 0238") with phone absent from adb. Failure-derived rules: unique reply markers (bridge rejects answers equal to previous), XML parsing not regex for uiautomator, fresh tap coordinates after keyboard changes.

## 6. Research capability & the second agent

GrogBot/Grok case study (2026-12-22, with Sorah, independent then reconciled): no public bot API; webhook start-only; unofficial Rust `grokbot_api` judged not serious; vendor blog cross-checked against official docs. Platform survey: **43 entries** (`artifacts/agent-platforms-open-api-2026-12-22.md`), trigger+readback classification; Flowise archived, Khoj maintenance-only — caught via repo banners, not snippets. Privacy/research stations: Kali+Tor Browser VM on discovery (2026-12-08, generated password only in Vaultwarden "Kali VM – Discovery"), Tor/DDG checkpoint same day, Sammelklagen research 2026-12-07, Kraken trading-agent *preparation* only (2026-12-05: no trades, CCXT caveats, Grok web account ≠ xAI API). ClawClip concept (2026-12-03) and the Notion release comparison (2026-12-11) found no evidence of copying and fixed the timeline honestly. **Sorah** became the second agent: CT 999 on discovery (2026-11-22, Ubuntu, 8 cores/12 GB), model switch to Ollama Cloud MiniMax M3.1 Flash (2026-12-07) with the API key entered through protected secret input, never in notes. Creative/media arc: ComfyUI on AMD docker (2026-11-06), Wan2.1 self-portrait clip, Instagram/Facebook reels and full-length video restores (2026-12-05…12-18), UZIC livestream capture, Seagate media analysis (601 videos, checkpointed background run) — media work with licensing discipline (`Vault: ComfyUI-Wan21-Clowy-Video.md`, reel notes). Multi-agent role design was trained on ClawClip (2026-12-03): concept and paperclip analysis, V1 target picture, reviewer frontend, organisation navigation, Edgar's security role and Sorah's research role — decision proposals, explicitly not implementations; the Clawlink MCP Connect Forgejo repo and the still-open ClawLink subscription downgrade (2026-12-20, noted, **no change performed**) show the same restraint.

## 7. Mining fleet & Stratum telemetry arc

The largest early workload: Bitcoin Core IPC migration (2026-10-31), Stratum SV2 stack workflows, telemetry recovery after VM restarts (`Vault: 04-Stratum-Telemetrie-Recovery.md`), miner automations (2026-11-03). Android miner stations: Huawei P10 Lite (WAS-LX1A) SV2 "Initializing…" diagnosis (2026-11-08), Huawei P20 lite (ANE-LX1, Frank) setup (2026-11-09) and Firetraps app/MacVLAN probes (2026-11-24), Samsung Tab A 10.1 2016 via `wanted` ADB (2026-11-10), Fire HD 10 udev/ADB (2026-11-03), Fire 7 Austin postmarketOS assessment (2026-11-08, port archived → honest recommendation against), SHIELD TV as transferable reference (2026-11-24). Docker fleets: 75 SV2 miners on Raspberry Pi .39 VLAN 50 (2026-11-17), 250 workers `clowySUPERmining` CT 100 on serenity VLAN 333 (2026-11-17, routing/worker restart repair 2026-11-21), fleet-wide restart of **683 workers** (2026-11-24, with the honest limit that saved `autostart=true` does not restart running containers), **Joey 1000-container rollout** VLAN 555 in four 250-groups (2026-12-01) including the stale-snapshot lesson (`generated_at` old ≠ live counter). Telemetry evolution: read-only SV2 dashboard lacked direct-pool connections → extend the aggregator, not a parallel pool (2026-11-26); SV2-UI production dependency audit (2026-11-26); Libre Relay LND backend switch with RPC-cookie recovery and archive reindex cutover (2026-11-26/27). ASIC stations: Bitaxe Gamma 603 vs PS4 Pro evaluation (2026-11-17), Gemma 6 AxeOS setup (2026-11-25; AP IP 192.168.4.1 unreachable → LAN IP .53 authoritative). Packaging stations (2026-12-16): Stratum-SV2 four-container deployment repo, Proxmox helper script for a native BTC-miner LXC (with an explicit experimental-software notice in the README), SHIELD BTC-miner container repo, CPU-mining demo video for the compilation repo. Telemetry follow-ups: SV2-UI production dependency audit incl. the Vite-plugin UUID follow-up (2026-11-26), Libre Relay archive reindex checkpoint (2026-11-27 19:34 UTC) and RPC-cookie recovery after the ElectrumX backend switch (2026-11-27). Hardware evaluations stayed evaluations: NAB9S (CPU SHA256 cannot compete with ASICs), Axelera/Hailo (TOPS ≠ LLM throughput), PS4 Pro (firmware/recovery limits), Intel Arc A770+DEG1 (not ordered; M2B is PCIe x4, no Thunderbolt) — see chapter 12.

## 8. agent-lab build-out, P1–P7

All on VM 101 "agent-lab" (192.168.1.79, 8 vCPU/16 GiB/120 G thin, Ubuntu 24.04) on discovery (.69); only LXC 709 stopped, explicitly authorized. **P1 (2026-12-22):** Node-RED 5.0.12 + n8n 2.50.17, isolated Compose stacks (own nets/volumes, external `edge`, only Caddy publishes); PBS vzdump job `fcd48dee-3f6f-4a9f-8d57-1acf58deecb3` + borg; roundtrip + webhook/executions readbacks. **P2:** Dify, OpenWebUI v0.14.3, AnythingLLM 1.21.0; own Ollama on .33 exposed root-free via user unit `ollama-lan-proxy.service` (allowlist only .79, deny-test from .69); OpenWebUI provider URL is DB-persisted (`ollama.base_urls`); readbacks "P2-OK openwebui readback", "P2-OK anythingllm readback", "P2-OK dify blocking readback". **P3:** FastGPT v4.18.3; HA read-only at 192.168.1.4:8123 (legacy token hashed → 401; creation stayed with Sven); FastGPT root login via plain-sha256 Mongo password + `tmp_datas` preLoginCode; publish traps (appId in query, `label` on inputs, explicit `workflowStart`); readback **"P3-OK fastgpt readback"**. P3 also covered HA and SaaS readiness: after Sven supplied a long-lived token (2026-12-22 08:40, stored root-only and in Vaultwarden), `GET /api/states` returned **3428 entities** (35 lights, 1 on), while `POST /api/conversation/process?return_response` answered HTTP 200 with `response_type:"error"`, code `no_valid_targets` and the speech "Entschuldigung, das habe ich nicht verstanden" — no conversation agent with exposed entities; recorded cleanly, HA untouched. SaaS readiness (Dust/Manus/Notion) stayed checklist-only: no accounts, no purchases; `api.manus.ai` and `api.notion.com` reachable from .79, `api.dust.tt` DNS-failing from .79 and .33 (correct API host left open); key-creation click guides handed to Sven. **P4:** Caddy internal CA wildcard `*.agent.lab` (catch-all `:443` fails handshake), 308 redirect, ufw 443 LAN-only, CA export + import guides; Dify plugin gap closed with `langgenius/ollama:1.0.5@7abd5d0b…` (identifier needs sha256) and the new `models/credentials` API (`vision_support` "true"/"false"); readback **"P4-OK dify llm readback"**; vault inventory via bw CLI after discovering sentinel env values. **P5:** Homer (LXC 105, .78:8010) "Agent Lab" group, six tiles; ONE Pi-hole v6 line `misc.dnsmasq_lines = ["address=/agent.lab/192.168.1.79"]`, dig-verified; YAML trap: insert groups before `defaults:`. **P6:** Node-RED "Lab-Demo" (`/lab/status`, `/lab/llm`, 5-min tick); function sandbox lacks `process`; http-request needs URL before node; think-block eats 512 tokens → 2048 stable 3/3. **P7:** n8n "Lab-Demo" (`gz2vmq3Uij9lb6Sh`); login field `emailOrLdapLoginId`; internal REST activate with versionId; **first activate 200/active:true but webhooks unregistered — deactivate→re-activate required**, repeat after node updates; readbacks "n8n lab demo ok" (ms 3168) + executions success. Layout pass ordered both tabs; headless-shell screenshots hang on the editor, Playwright works; tab switch via `RED.workspaces.show`.

## 9. Mirroring: GitHub → Forgejo and Gitea

2026-12-22: **57 repos** (56 owner + Sven-Hotzkow/.github) mirrored twice — Forgejo .41 org `github-mirror` (new; product org `svensons` untouched) and Gitea .42 org "gitea Clone" (slug `gitea-Clone`). Route: **pull-mirror via Migrate API** (`mirror:true`, 8 h): LAN hosts clone GitHub server-side (egress HTTP 200) while .33 git egress is blocked; 740/535/326 MB repos included without blob reconstruction. Descriptions, visibility (8 private), default branches, branches, tags carried; releases/wikis/issues/PRs excluded by design. Verification: branch SHA equality for all 57; three big repos additionally by LAN clone (tree SHA, 2141/1938/2845 files, tags 397==397) because both APIs truncate trees and cap tags at 50; counts 57==57 (Gitea listing caps limit at 50 → paginate). Findings: Gitea org **did not exist** despite being described as fresh — created exactly per order name, reported as deviation; Forgejo admin token revoked by DB row delete (no `/user/tokens` API in Forgejo 17); Gitea token only in `/root/.secrets/gitea-42-token` (LXC 101) + Vaultwarden "gitea-42-token".

## 10. Current state & working principles

Per-task explicit scope; nothing else touched. Secrets root-only 0600 in `/root/.secrets` or Vaultwarden, protected secret input for keys, never in chat/reports/repos; sanitized publications use `CHANGE_ME_*` plus a sanitization list. "Melden statt raten": missing credentials/targets reported with the exact needed artifact; two failed attempts then stop-and-document. No force-push, transfers, renames, merges or PRs unless asked; reads stay read-only (Zigbee/Tado diagnoses changed nothing); graceful shutdowns only (Umbrel VM 102 via `qm shutdown`, 2026-11-21). No circumvention of geographic or legal restrictions (Meta API terms); Pixel 8 is a development device, never a miner, and personal data stays out of notes. Every substantial task ends with verified readback, plan-file status block, daily memory note, curated Obsidian note. New journey docs: English, local-first until Sven reviews.

## 11. Lessons learned / failure stories

- **base_tree deletion accident (2026-12-22):** `--input` JSON ignored `-f base_tree=`, commit `5a77e40b` deleted LICENSE/assets; caught by tree comparison, restored in `016bd96a`. Rule: base_tree inside JSON body; diff published tree vs intent.
- **Vault plugin output-schema bug (v0.2.0):** writes/list/get fail schema validation though side effects may exist (HA entry present despite error); check state before retry, never double-write; verify via bw CLI with real store values, proxy env removed.
- **Think-block token hunger:** small `max_tokens` consumed by reasoning → intermittent empty content; 2048 fixed both demos.
- **Timeouts:** OpenWork 30-min cutoffs and aborted execs → status-before-retry; long work in background runners with per-item retries/logs.
- **API truncation/pagination caps** masquerade as data loss; verify at git level first.
- **Serenity Proxmox 2FA lockout (2026-11-21):** targeted administrative recovery, documented (`Vault: Serenity-Proxmox-2FA-Wiederherstellung-2026-11-21.md`); CT 100 mining recovery same day.
- **Telegram fir3trap_bot (2026-11-03):** invalid token + wrong target id diagnosed structurally, secret-free.
- **Zigbee2MQTT lamp dropouts (2026-10-31):** read-only diagnosis; ZHA migration examined but deliberately not executed (`Vault: 15-Zigbee2MQTT-zu-ZHA-Migration.md`); Tado diagnosis blocked by managed-browser Chromium/profile lock (2026-11-02) — recorded as blocker, not forced.
- **Borg USB timer (2026-11-14):** could not be disabled; documented as still active instead of claiming success.
- **Joey stale snapshots / Bitaxe AP-IP / Fire 7 archived port / PS4 firmware:** each recorded as a limit with the honest recommendation.
- **Config ownership:** app-managed opencode.json, DB-persisted OpenWebUI URLs, cached relay TTL, stale agent allowlist (GPT-6 Luna) — check the owning layer before editing.
- **UI automation:** XML not regex; unique markers; fresh coordinates; Playwright over hanging headless-shell screenshots.
- **Verification depth:** SHIELD container showed `running`, PID and RestartCount 0, yet no socket listened in its netnamespace — container status alone was never accepted as service proof (2026-11-24); likewise Joey's aggregator snapshot with old `generated_at` was refused as a live counter.

## 12. Hardware inventory (what the journey ran on)

- **clowy2brain / 192.168.1.33** — my gateway node: OpenClaw gateway, Ollama GPU (ROCm verified 2026-11-02), PBS as Docker container (2026-11-13, first backups of all 9 PVE guests), borg 6-h timer (2026-11-14), Docker-NAS on Seagate IronWolf (2026-11-14), Stratum SV2/JDC + Libre Relay aggregator (:8083), Vaultwarden test (:18443), SearXNG, ComfyUI-AMD, AMDGPU-Top web, APC UPS via NUT (2026-11-11), Corsair Lighting Node PRO on USB (2026-11-03), X570 AORUS ELITE board (Arc/DEG1 plan), 4-TB Seagate media analysis.
- **openwork-pc / HM90 desktop .67** — Sven's desktop, OpenWork agent + desktop bridge (loopback), tunnel endpoint 18799.
- **Forgejo .41** (LXC 102 on pve .222) — original git host (OC_CHAT start 2026-11-03), later mirror target.
- **Gitea .42** (LXC 101 on pve .222) — second mirror target; console-only access path.
- **pve .222** — Proxmox hosting LXC 100 Omada, 101 gitea, 102 forgejo, 103 vaultwarden, 104 borg-ui, 105 homer, 300 homepage, 301 nginxproxymanager.
- **discovery .69** — Proxmox: VM 101 agent-lab, VM 700 Home Assistant, VM 100 Kali/Tor (2026-12-08), CT 999 Sorah, mining LXCs 702–709 (709 stopped for agent-lab).
- **serenity .234** — Proxmox: CT 100 clowySUPERmining (250, VLAN 333), CT 108 PiHoleV1 (= .13), VM 102 Umbrel-2 (graceful shutdown 2026-11-21), 2FA recovery station.
- **pi.hole .13** — LAN DNS; wildcard `agent.lab` record (P5).
- **wanted .29** — Ubuntu 24.04 Ollama compute box (intended P2 provider, offline then; ADB host for Samsung Tab 2026-11-10).
- **Redmi Note 9 Pro `a10002ed`** (joyeuse/lineage_miatoll, LineageOS) — Muse bridge test device; earlier mining config in the 10-28 handover.
- **Pixel 8 (GrapheneOS)** — development/messenger-analysis device, explicitly not a miner.
- **Huawei P10 Lite / P20 lite (Frank), Samsung Tab A 10.1 2016 (Frank), Fire 7 Austin / Fire HD 10, Samsung S3 mini GT-I8200N** — Android miner/assessment stations (ch. 7).
- **NVIDIA SHIELD TV** — Android mining reference + Firetraps tool app.
- **Bitaxe Gamma 603 / Gemma 6 (.53, AxeOS)** — ASIC SV2 stations.
- **Raspberry Pi .39 (BTCBlue)** — 75 SV2 miners VLAN 50; **Joey host** — 1000 containers VLAN 555.
- **Minisforum GK50** — Edgar Suricata IDS.
- **HA VM 700 (.4:8123)** — Zigbee/Tado/AHC stations; read-only in P3 (8 GiB/4 vCPU per hosting plan).
- **Network periphery:** Omada controller (.226:8043), FRITZ!Box, HA's Zigbee coordinator; miner VLANs 50/333/555 on the respective hosts; old Umbrel Lightning node (pubkey corrected by Sven 2026-12-02).
- **Evaluated, not bought:** MINISFORUM NAB9S, Axelera Embedded 110m, Hailo-8 (Unistorm), Intel Arc A770 + DEG1 OCuLink, PS4 Pro.
- **Periphery:** APC UPS, Corsair Lighting Node PRO, Seagate IronWolf NAS + 4-TB media disk, WD Red 2 TB (PBS note: mount showed only `lost+found` — recorded, not silently "fixed").

## 13. Sources

**Obsidian (OpenClaw-Memory), full pass 2026-12-23:** governance `00-Start-hier`, `01-Projektgedaechtnis`, `03-Dokumentationsrichtlinie`, `05/06/07-Arbeitsabläufe`; infra `23-Host-Audit-2026-11-02`, `23-Control-UI-Startseite-Diagnose-2026-11-02`, `13-SearXNG`, `16-Arbeitsablauf-Ollama-OpenClaw`, `Ollama-GPU-Verifikation-2026-11-02`, `OpenClaw-ONNX-Entscheidungsmodell-2026-11-05`, `Memory-Dreaming-Promotion-Qwen-Reparatur-2026-11-07`, `Tokenoptimierung-GPT-6-Luna-OpenClaw-2026-11-07`, `OpenClaw-GPT-6-Luna-Sessionfreigabe-2026-11-12`, `OpenClaw-Gateway-Warnungen-2026-11-18`, `OpenClaw-Post-Update-Status-2026-11-18`, `17-Vaultwarden`, `Proxmox-Backup-Server-VM-clowy2brain-2026-11-13`, `Borg-Sicherungsumfang-clowy2brain-2026-11-14`, `APC-USV-NUT-Gateway-2026-11-11`, `Corsair-Lighting-Node-Pro-USB-Diagnose-2026-11-03`, `11/12-Omada`, `HAProxy-CrowdSec-Pruefung-192.168.1.65-2026-11-03`, `Edgar-Suricata-GK50-IDS-2026-11-12`, `OpenClaw-Edgar-WLAN-Neugeraete-Monitor-2026-11-13`; network/tunnel `OpenWork-MCP-Integration-Research-2026-12-21`, Cross-platform README; GitHub `GitHub-PolyForm-Noncommercial-Umstellung-2026-12-17`, `GitHub-Issue-Bot-Clowy-2026-12-17`, `OpenClaw-GitHub-Contribution-Issue-218099-2026-12-14`, `AlbyHub-GitHub-Credential-Audit-2026-12-14`, `BTCMiner-Repositories-Publication-Readiness-2026-12-16`, `Sammel-Audit-Push-Runde-2026-12-21`, `GitHub-Mirror-Forgejo-Gitea-2026-12-22`; phone `Redmi-Note-9-Pro-Meta-AI-Muse-ADB-2026-12-10`, `Meta-Model-API-Muse-Spark-Telegram-Bruecke-2026-12-12`, `OC-CHAT-Muse-Bridge-Relay-2026-12-13`, `Muse-Bridge-GitHub-Forgejo-2026-12-13`, `OC_CHAT-Muse-OpenClaw-Connector-2026-12-14`, `Muse-Bridge-Auto-Start-Installationsanleitung-2026-12-20`; research `Kali-TorBrowser-Discovery-VM-2026-12-08`, `Sven-Hotzkow-Tor-DDG-Recherche-Checkpoint-2026-12-08`, `Kraken-Trading-Agent-Vorbereitung-2026-12-05`, `Sammelklagen-Bertelsmann-RTL-Recherche-2026-12-07`, `ClawClip-Konzept-2026-12-03`, `ClawClip-Notion-Release-Vergleich-2026-12-11`, `Sorah-OpenClaw-CT999-2026-11-22`, `Sorah-Ollama-Cloud-OpenClaw-2026-12-07`, `ComfyUI-Docker-AMD-2026-11-06`, `ComfyUI-Wan21-Clowy-Video`, reel/video notes 2026-12-05…12-18, `Filme-und-Serien-Seagate-Videoanalyse`; mining `08-Arbeitsablauf-Stratum-SV2`, `04-Stratum-Telemetrie-Recovery`, `Miner-Automatisierungen-2026-11-03`, `Stratum-Direct-Pool-Miner-Telemetrie-2026-11-26`, `SV2-UI-Production-Dependency-Audit-2026-11-26`, `Miner-Flotten-Wiederanlauf-683-2026-11-24`, `Joey-1000-Container-Rollout-2026-12-01`, `Joey-Docker-Mining-VLAN555-2026-12-01`, `clowySUPERmining-250-…-2026-11-17`, `Serenity-CT100-…-Recovery-2026-11-21`, `Raspberry-Pi-192.168.1.39-BTCBlue-Docker-Setup`, `SHIELD-TV-Miner-Kapazitaet-2026-11-24`, `Android-Mining-Referenz-SHIELD-TV`, `Bitaxe-603-Gamma-vs-PS4Pro-SV2-2026-11-17`, `Bitaxe-Gemma6-AxeOS-Einrichtung-2026-11-25`, `Huawei-P10-Lite-SV2-Initializing-Diagnose-2026-11-08`, `Huawei-P20-Lite-Frank-Setup-2026-11-09`, `Samsung-Tab-A-2016-Frank-SV2-Setup-2026-11-10`, `Wanted-ADB-und-Samsung-Tab-A-2016-2026-11-10`, `Fire-HD10-ADB-udev-2026-11-03`, `Fire-7-Austin-postmarketOS-Assessment-2026-11-08`, `S3-mini-postmarketOS-Assessment-2026-11-08`, `LND-Libre-Relay-Backend-2026-11-26`, `Libre-Relay-Archiv-Reindex-Cutover-2026-11-27`; hardware evals `MINISFORUM-NAB9S-…-2026-11-17`, `Axelera-Embedded-110m-…-2026-11-14`, `Hailo-8-Unistorm-…-2026-11-14`, `Intel-Arc-DEG1-OCuLink-Plan-2026-11-07`, `PS4-Pro-Linux-Server-Vorhaben-2026-11-11`, `Google-Coral-USB-2026-11-06`, `Google-Pixel-8-GrapheneOS-Entwicklungsgeraet`, `Seagate-IronWolf-Docker-NAS-2026-11-14`, `Serenity-Umbrel-2-VM102-Shutdown-2026-11-21`, `Serenity-Proxmox-2FA-Wiederherstellung-2026-11-21`; HA/smart `14-Home-Assistant-Zigbee2MQTT-Diagnose`, `15-Zigbee2MQTT-zu-ZHA-Migration`, `Tado-Heizungsdiagnose-2026-11-02`, `Home-Assistant-Zugriff-und-AHC-2026-11-03`; lab `Agent-Lab-VM101-Plattform-Hosting-2026-12-22`, `Homer-Homelab-Dashboard-2026-11-22`; failures `06-Arbeitsablauf-OpenClaw-Infrastruktur` (Telegram 2026-11-03), `Clowy-Gateway-Desktop-2026-11-18`.
**Memory files:** `memory/2026-10-28.md` … `memory/2026-12-22.md` (daily notes incl. P1–P7, mirrors, layout, emergency n8n check).
**Additional vault notes cited in rev 2:** `18/19-fir3traps`, `ElectrumX-WebUI-2026-11-04`, `Urbit-Docker-Test-2026-11-04`, `AMDGPU-Top-Web-2026-11-04`, `ClamAV-Heimnetz-Dateiscanner-Clowy-2026-11-21`, `26-Arbeitsablauf-PDF-Textauslese`, `BTCPayServer-Docker-2026-12-05`, `Invoice-Ninja-Docker-2026-12-03`, `20-Forgejo-Repositorys-Lightning`, `21-Lightning-Altnode-Migration`, `Alby-Hub-Container-Update`, `Amboss-Magma-Liquiditaetskanal-2026-11-30`, `LightningNetworkPlus-Login-2026-12-05`, `RTL-Container-GitHub`, `ThunderHub-Container-GitHub`, `Mempool-Container-GitHub`, `CrowdSec-Grafana-Geomap-2026-11-29`, `Google-Workspace-gog-Integration`, `X-Twitter-Browserzugriff-2026-12-05`, `OC-CHAT-GitHub-Publication-2026-12-13`, `OPENCLAW-OC-CHAT-GitHub-Transfer-2026-12-13`, `OC-CHAT-Repository-Review-2026-12-14`, `Interagentic-Workflow-GitHub-README/-Muse-Bridge-Update/-Reel-2026-12-13`, `ClawClip-V1-Zielbild/-Reviewer-Frontend/-Organisationsnavigation/-Edgar-Sicherheitsrolle/-Sorah-Forschungsrolle-2026-12-03`, `Clawlink-MCP-Connect-Forgejo`, `ClawLink-Abo-Downgrade-Offen-2026-12-20`, `Stratum-SV2-4-Container-Deployment-Repository-2026-12-16`, `Proxmox-BTCMiner-Helper-2026-12-16`, `SHIELD-BTC-Miner-Container-Repo-2026-12-16`, `OC-BTC-Mining-Compilation-GitHub`, `Nachtstrom-GitHub`.
**Commits/releases:** Cross-platform `46da4087`, `192198e1`, `9c6176a`, `539c112`, `c808c287`, `357118d7`, `a1412fed`, `406e7cc`, `12000dac`, `bd6f8693`, `5d845e9f`, `c8310bf1`, `5a77e40b`+`016bd96a`, org `96793dc7`, `df53e00f`; OpenClaw_MCP_Connect `7e51dad`; gateway-overlay `65540d6`→`1ad7e74`, `79e94e5e`, tag `v0.8.8`, CI 50803556667; Muse_Bridge `2500e541`/`v0.2.0`; ClawMuse_MCP `d0248326`; OC_CHAT_RELAY `f7283082`; ClawClip `d73faf52`; ai-lounge-flatpak `f6a02c62`; agent-lab README `9adfe861`, `4e156155`.
**Reports/artifacts:** `agent-platforms-hosting-plan-2026-12-22.md` (P1–P7 blocks), `agent-platforms-open-api-2026-12-22.md` (43 entries), `github-forgejo-mirror-report-2026-12-22.json`, `gitea-clone-report-2026-12-22.md`, `nodered-layout/` screenshots, `n8n-emergency/` screenshots, `agent-lab-root-ca.crt`.
**Appendix A ledger coverage:** all 186 vault markdown notes (title/date pass plus learning-line extraction in two batches, deep reads where material was new); 116 sessions listed via sessions_list (88+28, hasMore=false) with learning content mined through daily notes, the 49 session-corpus files, skill-review records and the current session log; 20/20 daily memory files; 89 workshop skills as distilled-lesson sources; project reports and acceptance readbacks. Secret scan over the finished file: zero hits (JWT/ghp_/private-key blocks/hex≥48/base64≥64/password- and token-assignment patterns).


## Appendix A — Complete Learnings Ledger

Every bullet: what was learned + source in parentheses. `Vault:` = Obsidian note (all 186 notes passed), `memory:` = daily memory file, `skill:` = learned workshop skill, `session:` = session/display name or dated work log, commits where applicable. No secret values appear; locations/descriptions only.

### Network / SSH / Tunnel
- Gateway on the desktop node is loopback-only by design; remote clients need a tunnel, never a public bind (Cross-platform README port-18799 section, commit 9c6176a).
- The app's own 18789 tunnel had no auto-reconnect before 0.8.6 and died at 04:00 on 2026-12-21; the systemd user tunnel 18799 (Linger, Restart=always) is the durable path (memory:2026-12-21; Vault:Clowy-Gateway-Desktop-2026-11-18).
- "Repairing" connection.json with unverified ports plus a second instance without single-instance lock caused LevelDB IO errors; never fix config by guessing (memory:2026-12-21).
- CONNECT-403 on github.com git transport while api.github.com answers 200 is host egress policy, not a credential problem; publish via API, never retry git transport (skill:github-clean-source-push; Vault:Interagentic-Workflow-Muse-Bridge-Update-2026-12-13).
- The sandbox egress proxy stalls headless Chromium render checks while direct host egress works; record the bypass as read-only (skill:github-mermaid-render-verification).
- bw/node-fetch honors proxy env vars even with NO_PROXY set; unset proxy variables for LAN vault calls (skill:vaultwarden-docker-local; session:P4 2026-12-22).
- Exec-injected "secret" env values are opaque sentinels; real values live only in the state secret store (session:P4 2026-12-22).
- On reused IPs with changed SSH host keys, verify the presenter MAC against qm config net0 before ssh-keygen -R (skill:agent-lab-compose-acceptance).
- Proxmox hosts may lack jq; parse pvesh JSON with python3 (skill:agent-lab-compose-acceptance).
- When all SSH keys fail, the hypervisor console (pct exec) is the access path; su shells lack /usr/local/bin in PATH, so use full binary paths for CLI token generation (skill:gitea-managed-publish, git-host-pull-mirroring; session:Gitea mirror 2026-12-22).
- Docker socket access is root-equivalent; do not add users to the docker group unasked (Vault:Raspberry-Pi-192.168.1.39-BTCBlue-Docker-Setup).
- Missing Tailscale CLI means serve/tunnel state cannot be proven; record as unproven instead of assuming (Vault:OpenClaw-Gateway-Warnungen-2026-11-18).
- A 0.0.0.0:18789 listener finding (2026-11-18) and the later loopback policy are both true at their dates; document policy evolution with timestamps (Vault:OpenClaw-Gateway-Warnungen-2026-11-18; Cross-platform README).
- Provider/offer checks (e.g. WireGuard proxy offers) require verification of actual config, not marketing claims (session:WireGuard proxy server Angebot prüfen).

### GitHub API & Data-API
- Contents-API PUT requires re-fetching the file sha immediately before writing; stale sha = 409 (skill:github-clean-source-push).
- A brand-new repo has no refs; Git Data API calls 409 until the first Contents-API commit initializes it (skill:github-clean-source-push).
- gh api --input ignores -f base_tree; a tree created without base deleted LICENSE/assets (commit 5a77e40b), restored from parent blobs (016bd96a); base_tree belongs inside the JSON body (skill:github-clean-source-push).
- Blobs API accepts ~30 MB payloads but rejects ~88 MB with 422; split into ≤22 MB parts with reassembly README and whole-file sha256 (skill:github-clean-source-push).
- Verify uploads by comparing remote tree path+blob-sha against local git ls-tree, never by commit-SHA equality (skill:github-clean-source-push).
- Reuse existing blobs via HEAD git/blobs/<sha> instead of re-uploading (skill:github-clean-source-push; ai-lounge-flatpak f6a02c62).
- Divergent local/remote lineages join via a two-parent merge commit, never force-push (skill:github-clean-source-push; gateway-overlay 79e94e5e).
- Stale checkouts: reapply intended changes on the live remote head instead of forcing local history (skill:github-clean-source-push).
- When a parallel session's commits are inside local history, publish the local HEAD tree as one commit parented at the remote head (skill:github-clean-source-push).
- Default read workflow-token permissions cause startup_failure for reusable-workflow callers; set write and prove a run (skill:github-clean-source-push; session:2026-12-22 workflows).
- gh pr edit can fail on Projects-classic GraphQL deprecation; edit PR metadata via REST (skill:github-clean-source-push).
- Retarget stacked PRs before merging the base; base-branch deletion auto-closes dependents (skill:github-clean-source-push).
- Copilot review requests must name the head SHA; an empty review list means pending, not completed (skill:github-clean-source-push; Vault:Muse-Bridge-GitHub-Forgejo-2026-12-13).

### Git / Repos / Releases
- A private unpublished GitHub App cannot be installed into an org; OAuth tokens are filtered by org third-party policy; resolution needs explicit human clicks (skill:github-app-installation-scope; session:org setup 2026-12-21/22).
- Org owner membership is not app approval; approval is per app, and public reads can mimic success (skill:github-profile-readme-editing).
- PATCH /orgs succeeded with a repo-scoped token after policy lift plus owner membership; admin:org was not required (skill:github-profile-readme-editing).
- License detection needs a root LICENSE; PolyForm yields NOASSERTION consistently across repos (skill:github-license-transition; session:mirrors).
- Public-visibility changes require auditing every reachable branch/tag and closed-PR metadata for secrets first (skill:github-clean-source-push; Vault:AlbyHub-GitHub-Credential-Audit-2026-12-14, BTCMiner-Repositories-Publication-Readiness-2026-12-16).
- Release discipline: tag on the final verified state, CI green before release assets, recreate moved tags deliberately (gateway-overlay v0.8.8, CI run 50803556667; session:Sammel-Audit-Push-Runde-2026-12-21).
- Transfers between hosts are copies with verified refs, never renames of the source (Vault:OPENCLAW-OC-CHAT-GitHub-Transfer-2026-12-13; session:mirrors).
- Historical branches stay as reference; never delete or rewind them to "fix" a missing ref (Vault:10-Arbeitsablauf-Forgejo-Git).
- A missing git ref is not automatically the root cause; incomplete pushes/permissions must be checked separately (Vault:10-Arbeitsablauf-Forgejo-Git).
- Wrapper/deployment repos carry own MIT license while upstream software is attributed with its license (Vault:RTL-Container-GitHub, ThunderHub-Container-GitHub; skill:creative-media-licensing).

### Mermaid / Doku
- Mermaid edge labels must not contain parentheses; parse failures otherwise (Cross-platform 192198e1, c808c287; skill:github-mermaid-render-verification).
- Relative image paths break in org profile READMEs; absolute raw URLs render (skill:github-profile-readme-editing).
- GitHub renders mermaid inside an iframe; parent-document DOM queries miss it; use visual/screenshot evidence (session:P5, layout pass).
- Headless render checks via the sandbox proxy stall; direct host egress works (skill:github-mermaid-render-verification).
- Blank #anchor screenshots and region cropping without PIL cost rediscovery; use chrome-viewport cropping and JS-free anchor evidence (skill:github-mermaid-render-verification).
- SPA dashboards (Homer) verify via served config plus rendered DOM, not static HTML (skill:homer-dashboard-extension).

### Docker / Compose
- One Docker host with per-stack networks/volumes, shared external edge net, only the proxy publishes ports (skill:agent-lab-compose-acceptance; hosting-plan P1).
- Keep vendor compose files and adapt via override with ports !reset [] (skill:agent-lab-compose-acceptance).
- Compose .env override precedence needs v2.35+; do not repeat application defaults in .env (dify/.env header; session:P4).
- Docker-NAS: separate SMB/NFS services, no privileged kernel-NFS container, AUTH_SYS has no share password, status UI internal-only (Vault:24-Arbeitsablauf-Docker-NAS-Compose, Seagate-IronWolf-Docker-NAS-2026-11-14).
- ClamAV results with skipped files or errors are not "clean"; no auto-delete/quarantine without order (Vault:25-Arbeitsablauf-ClamAV-Dateiscanner, ClamAV-Heimnetz-Dateiscanner-Clowy-2026-11-21).
- Container running/PID/RestartCount 0 is not service proof; check listeners in the container netnamespace (Vault:SHIELD-TV-Miner-Kapazitaet-2026-11-24).
- NanoCpus=25000000 means a hard 0.025-CPU cap per container (Vault:BTCMiner-x86_64-Container-2026-12-16, SHIELD-TV-Miner-Kapazitaet-2026-11-24).
- Repackage deployment artifacts from the image layer, not a full image export; strip deployment-specific metadata (Vault:SHIELD-BTC-Miner-Container-Repo-2026-12-16).
- Container updates via compose pull + up; an unauthenticated 401 API probe is not a start failure (Vault:Alby-Hub-Container-Update).
- Client aborts do not stop container-internal snapshot processing (Urbit) (Vault:Urbit-Docker-Test-2026-11-04).
- Keep official compose architecture but drop example default passwords and debug mode (Vault:Invoice-Ninja-Docker-2026-12-03).
- LND REST/gRPC must never be public; BTCPay needs internal REST with limited rights (Vault:BTCPayServer-Docker-2026-12-05).

### n8n
- Public API active is read-only; activation goes through internal REST with versionId (skill:n8n-headless-provisioning).
- activate can return 200 with active:true while webhooks stay unregistered; deactivate→re-activate registers them, and node updates require repeating it (skill:n8n-headless-provisioning; session:P7).
- "webhook not registered" 404 and method-mismatch 404 are different failures (skill:n8n-headless-provisioning).
- /rest/login expects emailOrLdapLoginId; email yields 400 (skill:n8n-headless-provisioning; session:n8n emergency).
- The usable key is data.rawApiKey; data.apiKey is a masked prefix (skill:n8n-headless-provisioning).
- The "provider" question is the optional Agents builder, not mandatory setup (skill:n8n-headless-provisioning; session:n8n emergency).
- Synchronous readback needs webhook responseMode responseNode plus a respondToWebhook node (skill:n8n-headless-provisioning).

### Node-RED
- The function-node sandbox has no process; use admin /diagnostics plus a flow start stamp for uptime/version (skill:agent-lab-compose-acceptance; session:P6).
- http request nodes need their URL set before the node (fixed url or msg.url), else "No url specified" (skill:agent-lab-compose-acceptance).
- Lab admin API is open; full deploy uses the Node-RED-Deployment-Type header (session:P1/P6).
- Layout changes are positions-only via full deploy; verify with GET /flows plus editor screenshots (session:layout pass).
- Editor tab switching needs RED.workspaces.show; hash navigation is unreliable and the zoom API had no effect (skill:agent-lab-compose-acceptance).
- chrome-headless-shell --screenshot hangs on the websocket-heavy editor; Playwright with explicit waits works (skill:agent-lab-compose-acceptance).

### Dify
- Console login password is base64-obfuscated; use a cookie jar and send X-CSRF-Token even on GETs (skill:agent-lab-compose-acceptance).
- Dify 1.21 ships no model plugins; install the marketplace plugin with the full org/name:version@sha256 identifier (skill:agent-lab-compose-acceptance; session:P4).
- The legacy /models POST only handles load-balancing/credential switches; custom models go through models/credentials with vision_support "true"/"false" (skill:agent-lab-compose-acceptance).
- Workflow LLM nodes need the full plugin id as model.provider (langgenius/ollama/ollama) (skill:agent-lab-compose-acceptance).
- Draft saves reject environment_variables in the body (session:P4).
- blocking chat-messages gives deterministic readback; an answer-node flow works without any LLM (skill:agent-lab-compose-acceptance; hosting-plan P2).
- DIFY_AGENT_LOCAL_SANDBOX_AUTH_TOKEN is required or the agent backend crashloops (skill:agent-lab-compose-acceptance).

### FastGPT
- Console auth uses the token: header; Bearer yields 401 (skill:agent-lab-compose-acceptance).
- Headless root login: Mongo password as plain sha256 plus a tmp_datas preLoginCode verification doc (skill:agent-lab-compose-acceptance).
- update?appId takes appId in query and only basic fields; nodes in body fail with expected never (skill:agent-lab-compose-acceptance).
- version/publish?appId needs appId in query; every input needs a label; edges require an explicit workflowStart node (skill:agent-lab-compose-acceptance).
- A simple app with an empty workflow makes chat hang for minutes instead of erroring (skill:agent-lab-compose-acceptance).
- Ollama models register as Custom-RequestUrl (channelType system) against /v1 endpoints (session:P3).
- App keys come from support/openapi/create; the key string is in .data (session:P3).
- Acceptance readback "P3-OK fastgpt readback" in 8.4 s proves the whole chain (hosting-plan P3).

### OpenWebUI
- The Ollama provider URL is DB-persisted (ollama.base_urls) and overrides env after first boot (skill:agent-lab-compose-acceptance).
- API-key creation is gated by DB config auth.enable_api_keys; env only seeds first boot (skill:agent-lab-compose-acceptance).
- admin/config POST can 401 under reauthentication policy even with a valid token; the DB path is reliable (skill:agent-lab-compose-acceptance).
- "Model not found" with an unreachable backend is a clean error to document, never fabricate answers (skill:agent-lab-compose-acceptance).

### AnythingLLM
- Multi-user mode plus request-token; the API key secret lives in .apiKey.secret as an object (skill:agent-lab-compose-acceptance).
- update-env uses camelCase aliases; raw env names are silently ignored (skill:agent-lab-compose-acceptance).
- embeddedLemonade is not a valid docker provider (skill:agent-lab-compose-acceptance).

### Home Assistant
- HA lives at 192.168.1.4:8123 (VM 700), not at the Proxmox host address; SSH via core-ssh key (hosting-plan P3).
- A stored legacy long-lived token is hashed and unusable (401); new tokens come from the owner (hosting-plan P3).
- conversation/process returning no_valid_targets means no conversation agent with exposed entities; record the exact speech wording (session:P3 finish).
- Zigbee lamp dropouts: diagnose read-only; channel overlap is not the first suspect (Vault:14-Home-Assistant-Zigbee2MQTT-Diagnose).
- Two Zigbee stacks cannot drive one ConBee II simultaneously; ZHA migration was examined, deliberately not executed (Vault:15-Zigbee2MQTT-zu-ZHA-Migration).
- Tado diagnosis blocked by managed-browser Chromium/profile lock; HTTPS against an HTTP port gives "wrong version number" (Vault:Tado-Heizungsdiagnose-2026-11-02).
- Insufficient AHC trace data does not justify inferred causes (Vault:Home-Assistant-Zugriff-und-AHC-2026-11-03).

### Forgejo / Gitea-Mirroring
- Egress asymmetry (agent host blocked, git hosts open) makes server-side pull-mirror the viable route (skill:git-host-pull-mirroring, gitea-managed-publish).
- Migrate API with mirror=true carries branches, tags, description, visibility; releases/wikis/issues excluded by design (session:mirrors 2026-12-22).
- API recursive tree lists truncate and tag lists cap at 50; org repo listings cap limit at 50 → paginate (skill:git-host-pull-mirroring).
- Big repos verify by LAN clone tree-SHA plus ls-remote tags, not API lists (skill:gitea-managed-publish).
- A target org may not exist despite owner claims; anonymous lists show public only; display name differs from slug (skill:git-host-pull-mirroring).
- Name collisions get a -mirror suffix; never overwrite existing repos (session:mirrors).
- Forgejo 17 lacks /user/tokens API; revoke short-lived admin tokens via DB row delete (skill:gitea-managed-publish).
- Gitea CLI token generation runs as the service user with the full binary path (skill:gitea-managed-publish).
- .github repos map to dot-github-<owner> names on mirrors (session:mirrors).
- Count checks must include private repos via authenticated listings on both sides (session:mirrors).

### Ollama / LLM-Betrieb
- Think-block models consume small max_tokens budgets on reasoning, yielding empty content; 2048 was stable 3/3 (skill:agent-lab-compose-acceptance; session:P6/P7).
- ROCm GPU offload verified; CPU share for orchestration/sampling is normal, not a fault (Vault:Ollama-GPU-Verifikation-2026-11-02).
- Root-free LAN exposure via allowlist TCP proxy user unit; deny-test from a second host proves the allowlist (hosting-plan P2 correction; skill:agent-lab-compose-acceptance).
- Prefer small models on shared hosts and record load before/after (skill:agent-lab-compose-acceptance).
- A local ONNX decision model keeps routing inference off cloud tokens (Vault:OpenClaw-ONNX-Entscheidungsmodell-2026-11-05; skill:openclaw-local-decision-model).
- Memory-dreaming promotion pinned to local Qwen after a cloud model hit rate-limit cooldown (Vault:Memory-Dreaming-Promotion-Qwen-Reparatur-2026-11-07).
- The GPT-6 Luna session block was a stale agent allowlist/catalog entry, not missing provider config (Vault:OpenClaw-GPT-6-Luna-Sessionfreigabe-2026-11-12).
- Sorah's model switch stayed exactly minimax-m3.1-flash with no silent fallback; key entered via protected secret input (Vault:Sorah-Ollama-Cloud-OpenClaw-2026-12-07).
- Heartbeat model questions must report configured routes, not only active session models (memory:2026-11-13).

### Android / Muse
- Device identity comes from adb -l product/model (joyeuse/lineage_miatoll), not assumptions (Vault:Redmi-Note-9-Pro-Meta-AI-Muse-ADB-2026-12-10; session:2026-12-21).
- Missing Amazon IDs in udev rules need root to change; prepare but don't modify without approval (Vault:Fire-HD10-ADB-udev-2026-11-03).
- Boot receiver ACTION_RESUME treated as freshSession broke reconnect; fixed on a Forgejo branch with retry (Vault:09-Arbeitsablauf-Android-Miner, Android-Boot-Auto-Reconnect-2026-11-03).
- An intentionally stopped miner must not auto-start at boot (Vault:Android-Boot-Auto-Reconnect-2026-11-03).
- adb install -r failure means published-but-not-installed; positive hashrate does not prove the fix landed (Vault:Samsung-Tab-A-2016-Frank-SV2-Setup-2026-11-10).
- Device absent from adb devices → local USB-debugging dialog confirmation; no login attempts remotely (Vault:Huawei-P20-Lite-Frank-Setup-2026-11-09).
- SV2 "Initializing…" plus old telemetry history is not current mining proof (Vault:Huawei-P10-Lite-SV2-Initializing-Diagnose-2026-11-08).
- Muse Spark API exposes the model only, not conversations/history/session; geographic restrictions must not be circumvented (Vault:Meta-Model-API-Muse-Spark-Telegram-Bruecke-2026-12-12).
- A foreground password dialog is never read or copied (Vault:Redmi-Note-9-Pro-Meta-AI-Muse-ADB-2026-12-10).
- The bridge rejects answers equal to the previous latest answer; use unique markers per probe (skill:android-relay-timeout-diagnostics).
- Parse uiautomator dumps as XML; regex let long-clickable shadow clickable and fabricated verdicts (skill:android-relay-timeout-diagnostics).
- Tap coordinates go stale after keyboard changes; re-dump, select-all, delete (skill:android-relay-timeout-diagnostics).
- Relay TTL was cached in the node process; plugin reload was required after raising it to 150 s (session:2026-12-21/22).
- Auto-launch only on explicit remote prompt, restricted to wake+unlock, with force-stop recovery (session:v0.2.0; Vault:Muse-Bridge-Auto-Start-Installationsanleitung-2026-12-20).
- The mobile-data HTTPS path works with the phone absent from adb; USB is diagnostics-only (session:final test 2026-12-22; skill:android-relay-timeout-diagnostics).
- Non-executable aapt2 → copy with +x and -Pandroid.aapt2FromMavenOverride (Vault:Muse-Bridge-Auto-Start-Installationsanleitung-2026-12-20).
- Homescreen pin request is separate from MAIN/LAUNCHER manifest entries (Vault:Muse-Bridge-GitHub-Forgejo-2026-12-13).

### Miner / Stratum
- A stale empty node.sock directory is preserved by rename, then the IPC tunnel restarted (memory:2026-10-28).
- Rebuild the translator from current source and replace only that container (Vault:04-Stratum-Telemetrie-Recovery).
- Back up sv2-config state.json before changes (Vault:08-Arbeitsablauf-Stratum-SV2).
- JDC showing only the translator as client does not mean miners are connected (Vault:Android-Boot-Auto-Reconnect-2026-11-03).
- Saved autostart=true does not restart already-running containers (Vault:Miner-Flotten-Wiederanlauf-683-2026-11-24).
- Aggregator snapshots with old generated_at are not live counters (Vault:Joey-Docker-Mining-VLAN555-2026-12-01).
- VLAN ping 0/3 with ip neigh FAILED points at trunk/VLAN config, not the miners (Vault:Joey-Docker-Mining-VLAN555-2026-12-01).
- Static miner address plans (.2–.251) must avoid DHCP lease ranges (Vault:clowySUPERmining-250-…-2026-11-17, Joey-1000-Container-Rollout-2026-12-01).
- Missing direct-pool telemetry → extend the aggregator, never build a parallel pool; miner-reported hashrate takes priority (Vault:Stratum-Direct-Pool-Miner-Telemetrie-2026-11-26).
- txindex.synced=true does not mean chain sync is complete (Vault:LibreRelay-Forgejo-2026-11-20).
- LND needs an RPC backend; neutrino/P2P is not equivalent; RPC polling avoids ZMQ dependency (Vault:LND-Libre-Relay-Backend-2026-11-26).
- RPC cookie recovery was needed after the ElectrumX backend switch; reindex cutover checkpointed (Vault:LND-Libre-Relay-Backend-2026-11-26, Libre-Relay-Archiv-Reindex-Cutover-2026-11-27).
- Old Umbrel node state lives in Umbrel's LND storage; Sven corrected the old pubkey (Vault:21-Lightning-Altnode-Migration).
- Magma checkout accepted Lightning only; routing timeouts logged temporary channel failures (Vault:Amboss-Magma-Liquiditaetskanal-2026-11-30).
- Bitaxe AP IP 192.168.4.1 unreachable from gateway → LAN IP authoritative; AxeOS speaks SV1 via translator endpoint (Vault:Bitaxe-Gemma6-AxeOS-Einrichtung-2026-11-25, Bitaxe-603-Gamma-vs-PS4Pro-SV2-2026-11-17).
- CPU SHA256 mining cannot compete with ASICs; TOPS is not LLM throughput (Vault:MINISFORUM-NAB9S-…, Axelera-Embedded-110m-…, Hailo-8-Unistorm-…).

### Backups (borg / PBS)
- borg timer ran every 6 h and could not be disabled; documented as still active instead of claiming success (Vault:Borg-Sicherungsumfang-clowy2brain-2026-11-14; skill:borg-systemd-timer-notifications).
- PBS as community Docker container is not Proxmox-supported; first backups of all 9 guests verified (Vault:Proxmox-Backup-Server-VM-clowy2brain-2026-11-13; skill:proxmox-backup-docker-rollout).
- A mounted WD Red showing only lost+found is recorded, not silently "fixed" (Vault:Proxmox-Backup-Server-VM-clowy2brain-2026-11-13).
- Missing svm CPU feature means no nested virtualization; PBS VM placement respects that (Vault:Proxmox-Backup-Server-VM-clowy2brain-2026-11-13).
- Borg-UI folder display depends on bound paths and LOCAL_MOUNT_POINTS (Vault:Borg-UI-LXC-192.168.1.73; skill:borg-repository-maintenance).
- Stale borg locks have a defined recovery procedure (skill:borg-stale-lock-recovery).
- Backup chain: vzdump per VM + borg in guest + DB dumps before borg create (hosting-plan P1/P2).

### Vaultwarden / Secrets
- Vaultwarden is the preferred internal password manager; the original host had no Docker (Vault:17-Vaultwarden-Passwortmanager; skill:vaultwarden-lxc-setup).
- Plugin output-schema errors can mask successful writes; check state before retrying, never double-write (skill:vaultwarden-docker-local).
- Read-only bw inventory with store credentials and removed proxy env proves entry existence including "failed" writes (skill:vaultwarden-docker-local).
- Secrets never enter Obsidian/chat/logs; passwords set interactively over SSH TTY (Vault:01-Projektgedaechtnis, 18-fir3traps-dashboard).
- Lost dashboard password: never print .env; reset via TTY (Vault:19-Arbeitsablauf-fir3traps-Dashboard).
- Generated VM passwords live only in Vaultwarden entries (Vault:Kali-TorBrowser-Discovery-VM-2026-12-08).
- Sanitized publications use CHANGE_ME_* placeholders plus a sanitization list; private keys never published (session:agent-lab repo).
- Short-lived admin tokens are revoked after runs; DB fallback when the token API is missing (session:mirrors).
- Secret scans precede any public visibility change, including history and closed PRs (skill:github-clean-source-push).

### DNS / Netzwerk
- Pi-hole v6 wildcards go into misc.dnsmasq_lines (address=/domain/IP); custom.list cannot wildcard; FTL auto-reloads (skill:homer-dashboard-extension; session:P5).
- Anonymous org/repo listings show only public objects; private orgs are invisible without auth (skill:git-host-pull-mirroring).
- Caddy internal CA: a wildcard site (*.agent.lab) works; a catch-all :443 with tls internal fails the TLS handshake (skill:agent-lab-compose-acceptance; session:P4).
- Caddy admin off makes caddy reload impossible; restart the container to apply config (skill:agent-lab-compose-acceptance).
- Firewall: 443 restricted to the LAN subnet, 80 kept for the 308 redirect (session:P4).
- No host NUT present → maintained docker-nut-upsd container; exporter only after owner approval (Vault:APC-USV-NUT-Gateway-2026-11-11; skill:nut-docker-monitoring).
- No crowdsec-haproxy-bouncer package/service means no protection claim; TCP services need a suitable bouncer (Vault:HAProxy-CrowdSec-Pruefung-192.168.1.65-2026-11-03).
- A Grafana geomap of Suricata metrics must not be presented as a CrowdSec block map (Vault:CrowdSec-Grafana-Geomap-2026-11-29).
- LAN/hairpin tests are not external proof; each WAN path needs policy routing plus an external TCP test (Vault:11-Arbeitsablauf-Omada-Dual-WAN).
- DuckDNS must publish the public WAN address, not an internal DSL address; tokens never go into Obsidian (Vault:12-Arbeitsablauf-Omada-WAN2-DuckDNS).

### UI-Automation / Browser
- Managed headless browser profile had 0 tabs; a user-profile session was not verified → no login claims (Vault:X-Twitter-Browserzugriff-2026-12-05).
- Full vault list search found entries keyword search missed (Vault:X-Twitter-Browserzugriff-2026-12-05).
- Electron keeps a separate persistent Chromium profile; cookies are not imported from other browsers (Vault:Clowy-Gateway-Desktop-2026-11-18).
- Omada webhook documentation vs installed release events differ; verify via authenticated network logs (Vault:OpenClaw-Edgar-WLAN-Neugeraete-Monitor-2026-11-13).
- Playwright with explicit waits beats hanging headless-shell screenshots (skill:agent-lab-compose-acceptance).
- Chrome-viewport cropping gives region screenshots without PIL (skill:github-mermaid-render-verification).
- Internal-CA cert interstitials can be clicked through for verification browsers (session:layout/n8n).
- Per-process host-resolver-rules map LAN DNS without touching client configuration (session:layout pass).

### Prozess- / Timeout-Disziplin
- Verify before claiming; a foreground service or CPU self-test is not proof of mining (memory:2026-10-28).
- No uninstall or app-data deletion without explicit order (memory:2026-10-28).
- Report-don't-guess: missing credentials/targets are reported with the exact needed artifact; two failed attempts then stop-and-document (session rules; skills).
- After timeouts/aborts, establish completed state before retrying anything (session:P3 finish/resume).
- Reads stay read-only; diagnoses change nothing (Vault:14, 15; session:HA tests).
- Graceful shutdowns only (qm shutdown with timeout), never hard stops (Vault:Serenity-Umbrel-2-VM102-Shutdown-2026-11-21).
- When something cannot be disabled or proven, document the limit instead of repeating failing calls (Vault:Borg-Sicherungsumfang; Linxr-P20-Lite-Frank-Bewertung-2026-11-18).
- Concept notes are not implementations; no code without order (Vault:ClawClip-Konzept-2026-12-03).
- Media produced is not media published; uploads only on request (Vault:reel notes 2026-12-05…12-18).
- Private portraits/person data stay out of notes; an avatar is visual identity, not an identity claim (Vault:Clowy-Identitaet-Avatar-2026-11-06, Google-Pixel-8-GrapheneOS-Entwicklungsgeraet).
- Owner corrections override assumptions (package name, pubkey); record the correction (Vault:Messenger-Apps-Pixel-8-Analyse-2026-11-06, 21-Lightning-Altnode-Migration).
- Documentation policy: curated note with reasoning chain plus daily memory note for substantial work (Vault:03-Dokumentationsrichtlinie, 07-Arbeitsablauf-Obsidian-Betrieb).
- Obsidian link audits run periodically; the start page is organized by topic, not chronology (Vault:02-Obsidian-Betrieb; skill:obsidian-vault-link-audit).
- Unaffected components stay untouched; scope is per task (Vault:05-Arbeitsablaeufe).
- OpenWork's 30-minute client cutoff and aborted execs require background runners with per-item retries and logs (session:P2/P3/mirrors).
- Aborted commands may leave side effects; verify state before repeating (session:publish abort).
- Long waits go to background plus yield, not polling loops (session:mirrors/screenshots).
- Per-call curl timeouts bounded; LLM calls get 30–90 s budgets (session:P6/P7).
- Repeated identical errors mean stop, not loop (Vault:Linxr-P20-Lite-Frank-Bewertung-2026-11-18).
- Recurring follow-ups belong in automations, not ad-hoc timers (session rules).

### Sorah / Multi-Agent
- Sorah runs as CT 999 on discovery with no second gateway; agent routing stays a separate gateway agent, not the node host (Vault:Sorah-OpenClaw-CT999-2026-11-22).
- Model switches stay exact (minimax-m3.1-flash) with no silent fallback substitution (Vault:Sorah-Ollama-Cloud-OpenClaw-2026-12-07).
- API keys for agents enter via protected secret input, never notes or config plaintext (Vault:Sorah-Ollama-Cloud-OpenClaw-2026-12-07).
- Delegation smoke tests precede relying on a second agent; a failed smoke was fixed before use (session:sorah-delegation-smoke, local-subagent-smoke).
- Prompt-injection protection was configured for Sorah before research delegation (session:Promptinjection-Schutz bei Sorah).
- Joint research splits independent halves then reconciles; disagreements are reported, not averaged away (session:GrogBot/Grok + platform survey with Sorah subagents).
- Subagents get separate workspaces; their services stop when the subagent ends (session rules; sorah subagent sessions).
- Role design (Edgar security, Sorah research, reviewer frontend) stayed decision proposals until ordered (Vault:ClawClip-Edgar-Sicherheitsrolle/-Sorah-Forschungsrolle-2026-12-03).
- Long-running imports get observer automations instead of manual polling (session:Automation Mempool-Lightning-Import-Wiederaufnahme beobachten).
- Additional agents (kali, cody, social-media, github-issue-bot, copilot-debug) exist as separate gateway agents with own sessions and policies (sessions_list 2026-12-23).

### Sonstiges — Media / FFmpeg / Analyse
- Full decode verification with zero errors plus visual frame checks is the export acceptance (Vault:reel/video notes).
- "ab Minute 9.45" means timestamp 09:45, not decimal minutes (Vault:Instagram-Reel-Roedhaad-Awakenings-Spectrum-ADE-2025-2026-12-09).
- ID3 generic titles vs filename specificity; EXIF camera model is not a recording location (Vault:Chris-Liebing-Cosmium-…, Pascal-Feos-Evox-Spezial-1999-Video-2026-12-11).
- QR codes use high error correction and exactly the user-provided payload URL (Vault:Instagram-Reel-Mira-Sputnik-Turntable-Days-2005-2026-12-09).
- Audio stays local; no external analysis API; model ranking is similarity, not calibrated probability (Vault:Musiksammlung-Seagate-Analyse).
- Vision analysis journals to jsonl and skips already-processed files; checkpointed background runs (Vault:Filme-und-Serien-Seagate-Videoanalyse).
- Wan2.1 1.3B T2V fits 16 GiB VRAM; tiled VAE decode resolves OOM (Vault:ComfyUI-Wan21-Clowy-Video; skill:comfyui-amd-docker).
- Livestream captures are labeled as radio stream, not a specific physical recording event (Vault:UZIC-Livestream-Mitschnitt).

### Sonstiges — Hardware-Evals / Geräte
- Coral USB needs no Edge-TPU kernel module; local docker classifier without host changes (Vault:Google-Coral-USB-2026-11-06; skill:coral-edge-tpu-inference).
- Arc A770 via DEG1: M2B socket is chipset PCIe x4, no Thunderbolt; plan stayed unordered (Vault:Intel-Arc-DEG1-OCuLink-Plan-2026-11-07).
- PS4 Pro firmware/recovery limits define a safe approach; no blind flashing (Vault:PS4-Pro-Linux-Server-Vorhaben-2026-11-11).
- Fire 7 postmarketOS port archived → backup-first two-stage recommendation, no flash yet (Vault:Fire-7-Austin-postmarketOS-Assessment-2026-11-08).
- Verify exact model/board (GT-I8200N vs I8190) before any flash (Vault:S3-mini-postmarketOS-Assessment-2026-11-08).
- redroid and Pi4 LineageOS are feasibility options for headless Android containers (Vault:Android-Miner-Plattform-Spike-2026-11-10).
- Alpine initramfs must include MacVLAN/IPvlan modules; serial markers confirm dockerd start timing (Vault:Huawei-P20-lite-Firetraps-MacVLAN-Probe-2026-11-24).
- SHIELD CEC/always-on behaviour studied in its own session before app assumptions (session:NVIDIA Shield TV: Always On Display & CEC).

### Sonstiges — OpenClaw-Plattform / Modelle / Memory
- Post-update verification checklist: plugins list vs deep status, failed units, docker ps, actual Ignis endpoint (Vault:OpenClaw-Post-Update-Verifikation, OpenClaw-Post-Update-Status-2026-11-18).
- Security audit findings (missing gateway rate limit, permissive private-network browser option) are tracked, not ignored (Vault:23-Host-Audit-2026-11-02).
- Invalid Telegram token → revoke via BotFather, new token only through protected input (Vault:06-Arbeitsablauf-OpenClaw-Infrastruktur).
- channels status "connected (polling)" does not prove every account token is valid (Vault:06-Arbeitsablauf-OpenClaw-Infrastruktur).
- Duplicate plugin ids cause override warnings; know which copy is live (session:gateway logs).
- Memory index fts-only vs embedding-model mismatch is diagnosed, not blindly rebuilt (memory:2026-10-28).
- Token optimization paths were unset; 31 compactions measured; no before/after claim without proof (Vault:Tokenoptimierung-GPT-6-Luna-OpenClaw-2026-11-07).
- Credential-less Ollama inference via agent switch was rejected by the gateway; model override removed and trigger re-verified (Vault:Edgar-Suricata-GK50-IDS-2026-11-12).
- Concept-only integrations (ClawClip plugin APIs) stay unverified assumptions until technically checked (Vault:ClawClip-OpenClaw-Integration-2026-12-03, ClawClip-V1-Zielbild-2026-12-03).
- ClawLink tool catalog had no billing/plan tools; plan changes cannot be done via API and stay owner actions (Vault:ClawLink-Abo-Downgrade-Offen-2026-12-20; skill:clawlink-account-billing).

*Ledger end. All bullets carry sources; no secret values included.*
