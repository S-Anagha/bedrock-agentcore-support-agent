# Bedrock AgentCore Support Agent

Three agent implementations on Amazon Bedrock AgentCore, built around an e-commerce customer support scenario. The repo covers the path from a single deployed agent to a governed, evaluated, multi-variant setup: MCP tool federation, JWT and OAuth auth on both the inbound and outbound legs, session-scoped memory, human-in-the-loop approval, and A/B testing driven by runtime config bundles.

Built during the AWS BeSA program (Batch 10) and extended afterward.

## Architecture

```text
Browser (Cognito-authenticated UI)
        |  Bearer JWT
        v
AgentCore Runtime  --->  Strands Agent  --->  Bedrock (Claude Sonnet 4.6)
        |                      |
        |                      +-- local tools: return policy, product lookup
        |                      +-- MCP: Exa AI web search (streamable HTTP)
        |                      +-- MCP: AgentCore Gateway
        |                               |  OAuth client_credentials (Token Vault)
        |                               v
        |                          Lambda targets: refund, warranty
        |
        +-- AgentCore Memory (session_id + user_id scoped)
        +-- OpenTelemetry traces ---> continuous evaluation
```

## What's in here

### `app/CustomerSupport/` — primary agent

The main deployment. A Strands agent on AgentCore Runtime serving an e-commerce support desk.

- **Tool federation.** Two local Python tools (return policy by category, product lookup by ID or keyword) alongside two MCP clients — Exa AI for web search over a streamable HTTP transport, and an AgentCore Gateway that exposes Lambda-backed refund and warranty operations as discoverable MCP tools. Tool schemas live in `tool/`.
- **Inbound auth.** Every invocation requires an `Authorization: Bearer` header. `extract_user_id` pulls the `username` claim from the Cognito JWT to scope the session; requests without a bearer token are rejected at the entrypoint rather than downstream.
- **Outbound auth.** Gateway egress uses an OAuth2 client-credentials provider held in the AgentCore Token Vault, so the agent never handles a long-lived secret directly.
- **Memory.** `memory/session.py` wires an AgentCore Memory session manager keyed on both `session_id` and `user_id`, so conversation state persists across turns without leaking between users.
- **Skill loading.** `skills/fetcher.py` resolves skills from `s3://` prefixes or git repos into a writable temp cache. Includes path-traversal guards on both S3 keys and git subpaths, a 1 GB size ceiling, and git HTTP auth passed via `GIT_CONFIG_*` env vars rather than CLI args so credentials don't land in `/proc/*/cmdline`.
- **Frontend.** `frontend/` serves a Cognito-authenticated web UI that streams agent responses.

### `app/CustomerSupportAB/` — A/B variant

Same tool surface, different control plane. Instead of a hardcoded system prompt, a `BeforeModelCallEvent` hook reads the active config bundle from `BedrockAgentCoreContext` before every model call and swaps the prompt at runtime. That makes prompt variants deployable as config rather than code, and the resulting traces attributable to a variant. Uses IAM auth rather than JWT.

### `app/OrderResearchAgent/` — declarative agent with HITL

Defined entirely in `harness.json` rather than Python — model, tools, and memory mode as configuration.

- **Code interpreter** tool for producing structured analysis reports.
- **Gateway** target with OAuth client-credentials egress and a scoped read-only permission (`default-m2m-resource-server/read`).
- **`approve_exception`** inline function: refunds above the automated limit can't be issued by the agent. It has to call out for manager approval and gets back an approved/denied decision with an approver name. `test_hitl.py` exercises that path.
- Memory disabled by design — research runs are stateless.

This is the governance piece. The agent's authority is bounded by what the harness grants it, and the expensive action requires a human in the loop.

## Stack

| Layer | Choice |
| --- | --- |
| Runtime | Amazon Bedrock AgentCore Runtime |
| Agent framework | Strands Agents SDK |
| Model | Claude Sonnet 4.6 (Bedrock) |
| Tools | MCP (AgentCore Gateway, Exa AI), local Python tools, inline functions |
| Identity | Amazon Cognito (inbound JWT), AgentCore Token Vault + OAuth2 (outbound) |
| Authorization | Cedar policies on gateway tools |
| State | AgentCore Memory |
| Observability | OpenTelemetry traces, continuous evaluation |
| Infrastructure | AWS CDK (`agentcore/cdk/`) |
| Packaging | `uv`, CodeZip runtime |

## Repo layout

```text
agentcore/              AgentCore project config, deployment targets, CDK stack
app/CustomerSupport/    Primary agent - JWT auth, memory, MCP federation, web UI
app/CustomerSupportAB/  A/B variant - config-bundle-driven prompts, IAM auth
app/OrderResearchAgent/ Declarative harness - code interpreter, HITL approval
AGENTS.md               Context file for AI coding assistants
```

## Running it

Prerequisites: Node.js 20+, Python 3.10+ with [uv], AWS credentials configured, and Bedrock model access for Claude Sonnet in your region.

```bash
cd app/CustomerSupport
uv sync
source .venv/bin/activate

agentcore dev                          # local server on :8080
agentcore invoke --dev "What's the return policy on headphones?"
```

Deploy:

```bash
agentcore deploy
agentcore status
agentcore invoke --session-id <id> --user-id <id> "Look up PROD-002"
agentcore traces
agentcore eval
```

Set `LOCAL_DEV=1` to read credentials from `.env.local` instead of AgentCore Identity. `.env.local` is gitignored and should stay that way.

## Notes

The product catalog and return policies are in-memory fixtures — the point of the project is the agent architecture, not a real inventory backend. Swapping those for a DynamoDB or RDS lookup behind the existing Gateway targets is the natural next step.

[uv]: https://docs.astral.sh/uv/
