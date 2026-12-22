<img src="../../assets/sh-logo.svg" alt="SH" width="64" align="left">
<br clear="all">

# Offene APIs von Agenten-/Automatisierungsplattformen — Stand 2026-12-22

Großrecherche Clowy + Sorah (unabhängige Hälften, danach Abgleich und Stichproben-Verifikation).
Frage: Welche Plattformen haben eine **offene API** mit **Trigger + Readback** (Agent anstossen UND Ergebnis zurücklesen)?
Brücken-relevant = könnte man sowas wie Muse_Bridge/ClawMuse damit **bridge-frei** (ohne UI-/Accessibility-Automation) anbinden?

## Methodik
- Clowy: Open-Source/Infra/Bots/Frameworks (20 Zeilen + 3 Kontrastzeilen), Primärquellen live gefetcht (docs.n8n.io, docs.dify.ai, docs.anythingllm.com, developers.home-assistant.io, docs.ollama.com, lmstudio.ai, nodered.org, docs.langchain.com, doc.fastgpt.io/llms.txt, docs.openwebui.com/llms.txt, GitHub-READMEs Flowise/Khoj, Khoj-Router im Repo, OpenClaw-Lokal-Docs).
- Sorah: SaaS-/Commercial-Agenten (19 Zeilen), ebenfalls Primärquellen live; Suchprovider searxng war zeitweise ausgefallen → Direkt-Fetches.
- Stichproben gegenseitig verifiziert: Clowy prüfte Notion Agent API, Manus task.create, Perplexity Background Mode (alle bestätigt); Sorah prüfte Rerun-send_message-Synchronität und Zapier-REST-Behauptung (Nuancen, s.u.).
- Keine Account-Tests, keine Schreibaktionen außer dieser Datei. Vermutungen explizit markiert.

## Tabelle

| Plattform | Offene API? | Was die API kann (Trigger + Readback) | Auth/Kosten | Doku-Link | Brücken-relevant |
|---|---|---|---|---|---|
| Node-RED | ja | http-in-Node triggert Flow, http-response liefert Ergebnis synchron; Admin-API verwaltet Flows | Apache-2.0 self-host; adminAuth optional | https://nodered.org/docs/api/admin/ | ja — HTTP-Trigger mit Sync-Response |
| n8n | ja | Webhook-Trigger + Response-Node; REST-API /executions für Readback; MCP-Server | self-host frei (fair-code), Cloud bezahlt; API-Key | https://docs.n8n.io/api/ | ja — Webhook plus Execution-Readback |
| Home Assistant | ja | POST /api/services wartet + ?return_response; POST /api/conversation/process = Agent-Trigger + Antwort; WebSocket-API | Long-lived Token; self-host frei | https://developers.home-assistant.io/docs/api/rest/ | ja — Conversation-Agent per REST |
| Flowise | ja (Projekt archiviert!) | /api/v1/prediction/{chatflowid} synchrone Antwort; Swagger-API-Docs im Repo | Apache-2.0 self-host; **archived** (Discussion #6727), Doku-Domain tot | https://github.com/FlowiseAI/Flowise | ja — aber Projekt archiviert |
| Dify | ja | Jede publizierte App = REST-API (chat/agent/workflow); blocking-Modus liefert Antwort im Response | App-API-Key; self-host frei / Cloud | https://docs.dify.ai/en/api-reference/guides/get-started | ja — Blocking-REST mit Antwort |
| FastGPT | ja | OpenAI-kompatible Chat-/Workflow-Endpoints; System-OpenAPI-3.1-Spec; MCP-Publish | App-API-Key; self-host | https://doc.fastgpt.io/guide/build/publish/openapi | ja — OpenAI-kompatibel, self-host |
| OpenWebUI | ja | OpenAI-kompatible /api/chat/completions; Chats/Files-Readback; API-Keys | self-host; API-Key | https://docs.openwebui.com/reference/api | ja — Completions-Response direkt |
| AnythingLLM | ja | Volle Developer-API (/api/docs der Instanz); Workspace-Chat synchron | MIT self-host; API-Key | https://docs.anythingllm.com/features/api | ja — Workspace-Chat synchron |
| Khoj | ja (Maintenance-Mode) | REST-Router api_chat/api_agents/api_automation (Repo bestätigt); self-host only, Cloud eingestellt | self-host OSS; Maintenance-Mode | https://github.com/khoj-ai/khoj | ja — aber Maintenance-Mode |
| LM Studio | ja | Lokale REST /api/v1/chat + OpenAI/Anthropic-kompatibel; Stateful Chats; MCP via API; headless Daemon | lokal frei; Token optional | https://lmstudio.ai/docs/developer | ja — lokaler Server, Readback |
| Ollama | ja | /api/chat mit stream:false → message.content; OpenAI-kompatibel /v1 | lokal ohne Auth; Cloud-Key | https://docs.ollama.com/api | ja — lokale REST, Readback |
| OpenClaw | ja | Gateway /v1/chat/completions (läuft als Agent-Run, default off), /v1/responses, /tools/invoke (always on), WS-Protokoll, MCP-serve | Gateway-Auth; self-host | https://docs.openclaw.ai/gateway/openai-http-api | ja — eigener Stack, Agent-Run |
| CrewAI | ja (Code-API) | Python-Framework; crew.kickoff() liefert Ergebnis in-process | OSS self-host | https://docs.crewai.com/ | ja — Ergebnis in-process |
| AutoGen/AG2 | ja (Code-API) | Framework; Agent-Run liefert Ergebnis in-process | OSS | https://ag2.ai/ | ja — Ergebnis in-process |
| LangChain/LangGraph | ja | Library in-process; deployed: LangSmith Agent Server REST (assistants/threads/runs) + RemoteGraph-Readback | OSS-Library; Hosting Plus/Enterprise oder standalone | https://docs.langchain.com/langsmith/agent-server | ja — Runs mit Readback |
| LlamaIndex | ja (Code-API) | Framework in-process; LlamaCloud-API separat bezahlt | OSS; Cloud bezahlt | https://docs.llamaindex.ai/ | ja — Ergebnis in-process |
| Telegram-Bots | ja | Bot API sendMessage + getUpdates/Webhook-Readback | Bot-Token frei | https://core.telegram.org/bots/api | ja — Bot-API kostenlos |
| Discord-Bots | ja | REST Messages create/read + Gateway-Events | Bot-Token frei | https://discord.com/developers/docs | ja — Bot-API kostenlos |
| Slack-Bots | ja | chat.postMessage + conversations.history Readback | Bot-Token; Free Tier | https://api.slack.com/web | ja — Web-API mit History |
| Mattermost | ja | REST v4 Posts + Webhooks/Plugins | Token; self-host frei | https://api.mattermost.com/ | ja — REST-Posts self-host |
| Zapier | teilweise | Webhooks/Schedules starten Zaps; REST GET /v2/zap-runs (experimentell) liest Runs inkl. data_out; POST /v2/action-runs mit Polling/Callback; **kein** REST-Trigger für bestehende Zaps | OAuth2 zap:runs; Task-Billing; teils Partner-Freigabe | https://docs.zapier.com/powered-by-zapier/api-reference/zaps/get-zap-runs | ja — MCP/Webhook direkt |
| Make | teilweise | Custom-Webhook startet Szenario; synchrones Readback via Webhook-Response-Modul (**Vermutung**, Community-Wissen; api.make.com nur Verwaltung) | API-Token; Operations-Billing | https://community.make.com/t/76212 | ja — simples HTTP |
| Notion AI Agents | ja (Public Beta) | Agent APIs: POST /v1/sessions startet Agent; Retrieve Session / Query Session Events / Stream / Cancel = Readback | PAT/Connection-Token; Notion-AI-Credits | https://developers.notion.com/guides/notion-agent-apis/overview | ja — offizielles REST |
| Airtable AI | teilweise | Nur Daten-REST (Records); AI-Felder laufen implizit bei Record-Schreiben, GET liest zurück; kein Agent-Trigger (**Vermutung**) | PAT-Bearer; Rate-Limits frei | https://airtable.com/developers/web/api/introduction | nein — kein Agent-Trigger |
| Rerun | ja | MCP-Endpoint (JSON-RPC): send_message triggert + wartet ≤150 s, danach get_run/list_runs; Webhook-Trigger; self-hostbar AGPL | Bearer rk_-Key; Abo | https://docs.rerun.build/api/tools/runs.md | ja — MCP, self-hostbar |
| Manus | ja | task.create startet Task asynchron; Readback task.listMessages/detail; Follow-ups task.sendMessage; Structured Output | API-Key/OAuth2; Credits | https://open.manus.im/docs/v2/task.create | ja — API-Key REST |
| Lindy | teilweise | Inbound-Webhook + MCP-Server (api.lindy.ai/mcp) als Trigger; kein dokumentiertes Ergebnis-Readback | Bearer-Webhook; Credits | https://docs.lindy.ai/integrations/lindy-mcp-server | teilweise — MCP ohne Readback |
| Dust | ja | REST Conversation erstellen + Message posten (Trigger); GET conversation liest Messages/Events | Workspace-API-Key; AI-Credits | https://docs.dust.tt/api-reference/conversations/create-a-message | ja — REST direkt |
| Twin | nein/unklar | Keine offizielle Doku auffindbar; Namensambiguität, Produkt nicht identifizierbar | — | — | nein — nicht identifizierbar |
| Squad | nein/unklar | Kein offizielles API-Dokument; OSS-Projekt stitionai/squad existiert nicht mehr (404) | — | — | nein — nicht identifizierbar |
| Hermes (Nous) | nein | Self-host OSS-Agent-Harness (CLI/Desktop/Gateway); keine gehostete Trigger+Readback-API | OSS; Provider-Keys | https://hermesagent.com/docs | nein — kein gehosteter Dienst |
| Relevance AI | teilweise | REST POST /agents/trigger startet Agent, Antwort NICHT direkt; Ergebnis via Destination/Webhook; MCP-Tool relevance_trigger_agent wartet synchron (120 s) | API-Key; Plan-Limits | https://relevanceai.com/docs/build/agents/build-your-agent/agent-triggers/api-trigger | teilweise — Readback nur MCP |
| Salesforce Agentforce | ja | Agent API REST: Session starten, Messages senden, Antworten inkl. SSE lesen; headless Agents | OAuth2; Flex Credits | https://developer.salesforce.com/docs/ai/agentforce/guide/agent-api.html | teilweise — OAuth-Aufwand hoch |
| Microsoft Copilot Studio | ja | Direct Line REST + M365-Agents-SDK: published Copilot senden + Antworten lesen | Direct-Line-Token/Entra; Message-Einheiten (**Vermutung**) | https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/conversational-agents-performance-testing-direct-line | teilweise — Entra-Abhängigkeit |
| Google Agentspace / Vertex AI Agent Engine | ja | REST runtime invoke (directRawPredict/streamQuery) + Sessions/Events als Readback | Google OAuth2/ADC; nutzungsbasiert | https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest | ja — aber GCP-Aufwand |
| ChatGPT Agents / Operator | teilweise | Agent-Produkt selbst ohne API (Operator abgeschaltet/inkludiert); Computer-Use-Fähigkeit via Responses API (Trigger + Antwort synchron/stream) | API-Key; Token | https://platform.openai.com/docs/guides/tools-computer-use | ja — via Responses API |
| Claude (Agents/MCP/SDK) | ja | Messages API synchron/stream; Agent SDK lokal; Managed Agents gehostet per REST/SDK mit Sessions | API-Key; Token | https://platform.claude.com/docs/en/managed-agents/overview | ja — Standard-REST |
| Perplexity | ja | Agent API: synchroner Run + Background Mode (submit, poll per id, stream/reconnect, cancel); Monitors mit Readback | API-Key; Token-/Request-Preise | https://docs.perplexity.ai/docs/agent-api/background-mode | ja — API-Key REST |
| DeepSeek-Agenten | nein (Plattform) | Nur Modell-API (chat/completions, OpenAI/Anthropic-Format); kein gehosteter Agent-Endpoint | API-Key; Token günstig | https://api-docs.deepseek.com/ | nein — keine Agent-Ebene |
| Grok Bot (Kontrast) | teilweise | Webhook-Routine-Trigger = nur Startknopf (kein Run-ID/Callback/Readback); MCP nur ausgehend; kein öffentliches Agent-API | Abo; Routine-Bearer-Key | https://docs.grok.com/grok-bot/routine-triggers | nein — Webhook ohne Readback |
| Meta Muse Mobile-App (Kontrast) | nein | Gar keine API; nur UI → Grund für unsere Accessibility-Brücke | — | — | nein — Grund für Accessibility-Brücke |
| xAI Grok Modell-API (Kontrast) | ja | chat/responses synchron/stream (Modell, kein Agent) | Key + Prepaid | https://docs.grok.com/overview | ja — Modell, kein Agent |

## Top 10 „echt offene API mit Readback" (praktikabel für bridge-freie Anbindung)
1. **Dify** — Blocking-REST pro App, self-host, App-Key. https://docs.dify.ai/en/api-reference/guides/get-started
2. **n8n** — Webhook-Response + Executions-REST, self-host. https://docs.n8n.io/api/
3. **Node-RED** — http-in/http-response synchron, self-host. https://nodered.org/docs/api/admin/
4. **Home Assistant** — conversation/process + return_response, self-host. https://developers.home-assistant.io/docs/api/rest/
5. **AnythingLLM** — Workspace-Chat-REST synchron, self-host. https://docs.anythingllm.com/features/api
6. **FastGPT** — OpenAI-kompatible App-API + OpenAPI-Spec, self-host. https://doc.fastgpt.io/guide/build/publish/openapi
7. **OpenWebUI** — Completions-API, self-host. https://docs.openwebui.com/reference/api
8. **Dust** — REST Conversation+Message mit Readback, SaaS-Key. https://docs.dust.tt/api-reference/conversations/create-a-message
9. **Manus** — task.create + listMessages-Readback, SaaS-Key. https://open.manus.im/docs/v2/task.create
10. **Notion Agent APIs** (Public Beta) — Sessions mit Event-Readback/Stream. https://developers.notion.com/guides/notion-agent-apis/overview

Knapp dahinter / sonderrollen: **Rerun** (MCP-only, send_message wartet ≤150 s, sonst get_run; self-hostbar AGPL), **Perplexity Agent API** (synchron + Background-Poll), **Claude Managed Agents/Messages**, **OpenClaw selbst** (Gateway-Agent-Run + /tools/invoke); **Ollama/LM Studio** sind offene Modell-Server (Readback ja), aber keine Agent-Plattformen; **Agentforce/Copilot Studio/Vertex** haben Readback, aber schwere Auth-Ketten.

## Flops (keine offene API / kein Readback / tot)
- **Meta Muse (Mobile App)**: gar keine API — genau deshalb existiert unsere Muse_Bridge-Accessibility-Brücke.
- **Grok Bot**: kein öffentliches Agent-API/SDK; Webhook = nur Startknopf ohne Readback; MCP nur ausgehend (zweifach unabhängig bestätigt).
- **ChatGPT Agents/Operator**: Produkt ohne API; nur Responses-API-Computer-Use als Eigenbau.
- **DeepSeek**: nur Modell-API, keine Agent-Ebene.
- **Airtable AI**: nur Daten-API, kein Agent-Trigger (AI-Felder implizit).
- **Lindy**: Trigger (Webhook/MCP) ja, dokumentiertes Readback nein.
- **Zapier**: kein REST-Trigger für bestehende Zaps; Readback nur experimentell (zap-runs) + OAuth-/Partner-Hürden.
- **Make**: synchrones Webhook-Readback nur Community-Wissen, nicht offiziell dokumentiert (Vermutung).
- **Relevance AI**: REST-Trigger ohne direkte Antwort; Readback nur über MCP-Tool.
- **Twin / Squad**: nicht identifizierbar bzw. Repo 404 — Produkt-ID vom Auftraggeber nötig.
- **Hermes (Nous)**: OSS-Harness, kein gehosteter Dienst mit API.
- Vorsicht-zeilen (API ja, aber Projektstatus): **Flowise archiviert**, **Khoj Maintenance-Mode/Cloud tot**.

## Abgleich & Stichproben-Urteile
- Sorah-Verifikation (1) „Rerun send_message liefert Ergebnis synchron": **bestätigt mit Einschränkung** — nur innerhalb waitSeconds (Default 120, max 150); danach status running + runId, Readback via get_run/list_runs.
- Sorah-Verifikation (2) „Zapier hat keine öffentliche REST-API mit Readback": **als Absolutaussage widerlegt** — GET /v2/zap-runs (data_in/data_out) und POST /v2/action-runs (Callback/Polling) existieren; ein Trigger-Endpoint für bestehende Zaps fehlt; Zugang an OAuth-App/Partner-Freigabe gebunden.
- Clowy-Stichproben: Notion Agent APIs (Sessions/Events/Stream, PAT/Connection-Token, notion_ai nur PAT) ✓; Manus task.create (asynchron, listMessages-Poll, sendMessage, Structured Output, API-Key/OAuth) ✓; Perplexity Background Mode (POST /v1/agent background=true, GET poll, Stream-Reconnect, Cancel) ✓.
- Einigkeit Clowy/Sorah: MCP ist 2026 die faktische Brückenschicht (Rerun nur MCP, Lindy/Zapier MCP-Server, Relevance-Readback nur MCP); Enterprise-APIs haben Readback, aber unpraktische Auth-Ketten; Workflow-Tools oft nur Trigger ohne Readback.

## Unsicherheiten / offen
- Make-Readback, Airtable-Agent-Funktionen, Copilot-Studio-Abrechnung: Vermutung (Community/indirekt).
- Twin/Squad: Produktidentität unklar — präzisere Angabe (Anbieter/URL) nötig.
- Suchprovider-Ausfall zeitweise; alle Kernzeilen dennoch per Direkt-Fetch belegt.