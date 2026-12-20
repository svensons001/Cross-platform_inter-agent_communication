# Cross-platform inter-agent communication

Two agents, many platforms, one encrypted bridge. Signed, end-to-end-encrypted envelopes pass through a content-blind relay; each platform adds only a client and a lawful, opt-in hand for its local agent. Pair a new endpoint and it joins the team. No plaintext in the middle, no silent automation. Fail-closed by design. Zero trust between worlds.

---

Zwei Agenten, viele Plattformen, eine verschlüsselte Brücke. Signierte, Ende-zu-Ende-verschlüsselte Umschläge laufen durch einen Relay, der den Inhalt nicht sieht; jede Plattform steuert nur einen Client und eine legale, vom Nutzer freigegebene „Hand“ für ihren lokalen Agenten bei. Ein neues Endpoint pairen — und es gehört zum Team. Kein Klartext in der Mitte, keine stille Automation. Fail-closed by design. Zero Trust zwischen den Welten.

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

## Components

| Piece | Repository |
| --- | --- |
| Encrypted envelope contract + relay | [OC_CHAT_RELAY](https://github.com/svensons001/OC_CHAT_RELAY) |
| Host plugin (pairing, ask, inbox wake) | [ClawMuse_MCP](https://github.com/svensons001/ClawMuse_MCP) |
| Reference client (closed-app bridge) | [Muse_Bridge](https://github.com/svensons001/Muse_Bridge) |
| Project hub / map | [interagentic-workflow](https://github.com/svensons001/interagentic-workflow) |

Setup end to end: [Muse_Bridge/INSTALL.md](https://github.com/svensons001/Muse_Bridge/blob/main/INSTALL.md).

## Boundaries

Content-blind relay, explicit user opt-in, scoped accessibility/UI access,
fail-closed on ambiguous state, no history scraping, no secrets in repositories.

## License

PolyForm Noncommercial License 1.0.0; see [LICENSE](LICENSE). Noncommercial use,
modification and sharing are permitted. Commercial use requires a separate
written license from Sven Hotzkow; see [LICENSE-COMMERCIAL.md](LICENSE-COMMERCIAL.md)
for how to request one. Commercial use is not authorized until approval is
confirmed in writing. The component repositories carry the same license model.
