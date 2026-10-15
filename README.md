# MANTIS

<img width="1983" height="793" alt="MANTIS" src="https://github.com/user-attachments/assets/c07b23b9-d41f-483d-8b5d-e8d2cc1f97c0" />


# MANTIS

> **Patient. Precise. Permissioned.**

MANTIS is a capability-based plugin runtime for AI agents. Plugins declare what they need, the host grants only that, and every call is audited. Nothing runs with ambient authority.

**Status:** design / RFC. This repository currently contains the architecture only. No implementation yet.

---

## Why

AI agents are getting tools through plugins, but most plugin systems share the same problems:

- Plugins run with the full privileges of the host process.
- Permissions are implicit: install means trust.
- There is no reliable record of what a plugin did on the agent's behalf.
- Each model vendor defines its own tool format, so plugins get rewritten per vendor.

MANTIS fixes this with one rule: **deny by default, grant per capability, log everything.**

## Principles

1. **Deny by default.** A plugin has zero access until a capability is granted.
2. **Least capability.** Grants are narrow (`net:api.example.com`, not `net:*`).
3. **Sandboxed execution.** Plugins never share the host's address space or credentials.
4. **Model-agnostic.** One plugin format works with any LLM adapter.
5. **Auditable.** Every tool call produces a tamper-evident log entry.

## Architecture

```
                 ┌──────────────────────────────────────────────┐
                 │                 MANTIS HOST                  │
                 │                                              │
 ┌─────────┐     │  ┌────────────┐   ┌──────────┐   ┌────────┐  │
 │  Agent  │────▶│  │ Dispatcher │──▶│  Policy  │──▶│Sandbox │  │   ┌──────────┐
 │ (LLM +  │     │  │  (router)  │   │  Engine  │   │Runtime │──┼──▶│  Plugin  │
 │ adapter)│◀────│  └─────┬──────┘   └────┬─────┘   └────────┘  │   │ (WASM /  │
 └─────────┘     │        │               │                     │   │ process) │
                 │  ┌─────▼──────┐   ┌────▼─────┐               │   └──────────┘
                 │  │  Registry  │   │ Capability│               │
                 │  │ (manifests)│   │  Broker   │               │
                 │  └────────────┘   └────┬──────┘               │
                 │                   ┌────▼──────┐               │
                 │                   │ Audit Log │               │
                 │                   │(hash-chain)│              │
                 │                   └───────────┘               │
                 └──────────────────────────────────────────────┘
```

### Components

| Component | Responsibility |
|---|---|
| **Adapter** | Translates between a model vendor's tool-call format and MANTIS's internal call format. One adapter per vendor (Anthropic, OpenAI, local models). An MCP-compatibility adapter is planned. |
| **Registry** | Loads and validates plugin manifests. Rejects unsigned or malformed plugins. |
| **Dispatcher** | Resolves a tool call to a plugin, validates arguments against the tool's JSON Schema, and enforces timeouts. |
| **Policy Engine** | Decides allow / deny / ask-user for each call using the plugin's requested capabilities and the user's policy file. |
| **Capability Broker** | Hands the plugin short-lived, scoped handles (network, filesystem, secrets). Plugins never see raw credentials. |
| **Sandbox Runtime** | Runs plugin code isolated. Default: WASM. Fallback: subprocess with OS-level restrictions (seccomp / job objects). |
| **Audit Log** | Append-only, hash-chained record of every call: who, what, arguments hash, capabilities used, result status. |

### Call flow

1. The model emits a tool call.
2. The **Adapter** normalizes it into a MANTIS call.
3. The **Dispatcher** finds the plugin and validates arguments against the schema.
4. The **Policy Engine** checks requested capabilities against the user's policy. The outcome is allow, deny, or ask.
5. The **Capability Broker** issues scoped handles for the call's duration.
6. The **Sandbox** executes the plugin with only those handles.
7. The result returns through the Dispatcher to the Adapter, and the model sees it.
8. The **Audit Log** records the call, whatever the outcome.

## Plugin manifest

```toml
# mantis.toml
[plugin]
name        = "weather"
version     = "0.1.0"
entrypoint  = "weather.wasm"
runtime     = "wasm"

[[tools]]
name        = "get_forecast"
description = "Get a 3-day forecast for a city."
input_schema = "schemas/get_forecast.json"

[capabilities]
net = ["api.open-meteo.com"]   # only this host
fs  = []                       # no filesystem
env = []                       # no environment variables
exec = false                   # cannot spawn processes
```

## User policy

```toml
# policy.toml
default = "deny"

[[rule]]
plugin = "weather"
allow  = ["net:api.open-meteo.com"]

[[rule]]
plugin = "*"
capability = "fs:write"
action = "ask"        # prompt the user every time
```

## Protocol

- Host ↔ plugin: JSON-RPC 2.0 over stdio or a Unix socket (WASM plugins use host imports).
- Every message carries a call ID that is also written to the audit log.

## Threat model

| Threat | Mitigation |
|---|---|
| Malicious plugin reads secrets | No ambient env/fs; secrets only via broker handles |
| Plugin exfiltrates data over network | Network allow-list per plugin, enforced by the host, not the plugin |
| Prompt injection makes the agent call a dangerous tool | Policy engine gates by capability, not by model intent; `ask` mode for sensitive scopes |
| Plugin tampered after install | Manifest + artifact hash verified at load; optional signatures |
| Log tampering to hide activity | Hash-chained entries; periodic checkpoint export |
| Runaway plugin | CPU, memory, and wall-clock limits per call |

**Out of scope:** defending against a compromised host OS, and judging whether a granted capability is wise.

## Non-goals

- Not an agent framework. MANTIS runs tools; it does not plan or prompt.
- Not a model host.
- Not a plugin marketplace.

## Roadmap

- **v0.1** Spec: manifest format, call format, capability list, policy format.
- **v0.2** Reference host in Rust: registry, dispatcher, policy engine, audit log.
- **v0.3** WASM sandbox runtime and two sample plugins.
- **v0.4** Anthropic and OpenAI adapters, MCP compatibility adapter.

## License

GPL-3.0. See [LICENSE](LICENSE).
