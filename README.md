# Awesome MCP Gateways

A list of awesome MCP Gateway Products. [Open a pull request](https://github.com/e2b-dev/awesome-mcp-gateways/pulls) to contribute.

> [!NOTE]  
> We're not accepting any crypto or finance-related entries at the time.

## Open-source MCP Gateways

200 stars and 2 contributors or more.

- [agentgateway](https://github.com/agentgateway/agentgateway) - Next Generation Agentic Proxy for AI Agents and MCP servers that provides drop-in security, observability, and governance for agent-to-agent and agent-to-tool communication.
- [Bifrost](https://github.com/maximhq/bifrost) - Open-source AI gateway with MCP support, provider routing, automatic failover, load balancing, and observability.
- [Docker MCP Gateway](https://github.com/docker/mcp-gateway) - Docker MCP CLI plugin / MCP Gateway.
- [FLUJO](https://github.com/mario-andreschak/FLUJO) - Local-first MCP client and visual agent builder that re-exposes configured MCP servers to other clients over Streamable HTTP, with centralized server configuration, encrypted credentials, and a web UI for inspecting tools, resources, and prompts.
- [Klavis](https://github.com/Klavis-AI/klavis) - MCP integration platforms that let AI agents use tools reliably at any scale.
- [Lasso MCP Gateway](https://github.com/lasso-security/mcp-gateway) - A plugin-based gateway that orchestrates other MCPs and allows developers to build upon it enterprise-grade agents.
- [MCP Context Forge](https://github.com/IBM/mcp-context-forge) - Model Context Protocol gateway & proxy - unify REST, MCP, and A2A with federation, virtual servers, retries, security, and an optional admin UI.
- [MCP Gateway & Registry](https://github.com/agentic-community/mcp-gateway-registry) - Enterprise-ready MCP Gateway & Registry that centralizes AI development tools with secure OAuth authentication, dynamic tool discovery, and unified access for both autonomous AI agents and AI coding assistants. Transform scattered MCP server chaos into governed, auditable tool access with Keycloak/Entra integration.
- [MCP Mesh](https://github.com/decocms/studio) - Open-source MCP control plane that routes all MCP traffic through one governed endpoint. Features RBAC (OAuth 2.1 + API keys), encrypted token vault, runtime strategies as gateways for smart tool selection, Virtual MCPs for composing toolsets, and full OpenTelemetry observability. Multi-tenant with org scoping.
- [MCPHub](https://github.com/samanhappy/mcphub) - Self-hosted MCP gateway and control plane with stdio, SSE, Streamable HTTP, bidirectional OpenAPI integration, server aliases and group/per-server endpoints, semantic Smart Routing, sandboxed JavaScript Code Mode, Agent Skills publishing and sharing, MCP Apps proxying, file staging, tool-result compression, granular tool/prompt/resource exposure and tool policies, OAuth client/server modes, scoped bearer keys, passkeys, social login, encrypted per-user credentials, isolated runtimes, stateful execution, hot-swappable configuration, on-demand stdio servers, logs, activity tracking, health checks and Prometheus metrics, web dashboard, CLI, REST API, Docker, and PostgreSQL-backed multi-replica deployment.
- [mcpproxy-go](https://github.com/smart-mcp-proxy/mcpproxy-go) - Open-source local MCP proxy server. Routes multiple MCP servers through a single endpoint with BM25 tool filtering, activity logging, quarantine security, and web UI.
- [MetaMCP](https://github.com/metatool-ai/metamcp) - MCP Aggregator, Orchestrator, Middleware, Gateway.
- [Microsoft MCP Gateway](https://github.com/microsoft/mcp-gateway) - MCP Gateway is a reverse proxy and management layer for Model Context Protocol (MCP) servers, enabling scalable, session-aware routing and lifecycle management of MCP servers in Kubernetes environments.
- [Nexus](https://github.com/Nexus-Router/nexus) - Plug in all your MCP servers and LLMs.
- [Obot](https://github.com/obot-platform/obot) - Open-source MCP Gateway and AI Platform.
- [Pomerium](https://github.com/pomerium/pomerium) - Open-source MCP gateway that secures access to your MCP servers with authentication and access policies, including per-tool controls.
- [Unla](https://github.com/AmoyLab/Unla) - MCP Gateway - A lightweight gateway service that instantly transforms existing MCP Servers and APIs into MCP servers with zero code changes.

## Commercial MCP Gateways

- [Alpic](https://alpic.ai) - Alpic's all-in-one cloud platform provides the infrastructure and tools to turn your product into an AI-native experience.
- [Arcade](https://www.arcade.dev) - Securely connect your AI to MCPs, APIs, data, and more.
- [Composio MCP Gateway](https://composio.dev/mcp-gateway) - The MCP gateway built for enterprise AI adoption. 1,500+ managed integrations, production-grade execution, and the governance to roll AI out to every team safely.
- [E2B](https://e2b.dev/docs/mcp?utm_source=github&utm_medium=referral&utm_campaign=readme&utm_content=awesome-mcp-gateways) - Connect to 200+ tools through the Model Context Protocol.
- [Golf](https://golf.dev) - Deploy production-ready, official MCP servers for your company.
- [KYDE Gateway](https://kyde.com) - OpenAI-compatible LLM and MCP gateway with Ed25519-signed audit ledger, DLP enforcement, and per-tool MCP policies.
- [MCP Boss](https://www.mcp-boss.com) - The MCP Management Platform for Individuals and Teams.
- [MCP Manager](https://www.mcpmanager.ai) - The central control layer for MCP at scale, with granular access controls, end-to-end audit trails, and security guardrails.
- [mcp-use Cloud](https://mcp-use.com) - Spin-up and aggregate MCP servers through a single endpoint and zero friction.
- [mcpgate](https://mcpgate.de) - Self-hosted MCP gateway with PII pseudonymization, two-layer policy hooks (company + user, YAML), and 22 first-party integrations plus OpenAPI / MCP-server-URL import for anything else. BSL 1.1, free for ≤5 users.
- [Metorial](https://metorial.com) - Connect AI agents to external tools and data via MCP. Get enterprise-grade observability and scaling out of the box.
- [MintMCP](https://mintmcp.com) - Enterprise MCP gateway with one-click deploys, OAuth/SSO, monitoring, and real-time security guardrails.
- [OpenWork](https://openworklabs.com/connect) - Manage your team's MCPs, skills, and AI models all in one place. One OAuth URL brings them into Claude Code, Codex, Cursor, OpenCode, and any MCP client, with per-team access and tool controls.
- [Peta](https://peta.io) - 1Password for AI Agents : a self-hosted MCP vault + gateway (with HITL approvals)
- [Runlayer](https://www.runlayer.com) - The Simpler, Safer Way to Connect MCPs.
- [Scalekit](https://www.scalekit.com/agentkit) - Scalekit AgentKit gives each user a per-user OAuth login and stores the tokens in a token vault, so agents call tools as that user.
- [Smithery](https://smithery.ai) - Your Agent's Gateway to the World.
- [Speakeasy](https://www.speakeasy.com/product/ai-control-plane) - Enterprise AI control plane governing access, policy, and auditability across agents, MCP servers, and Skills.
- [Toolport](https://toolport.app) - Local-first MCP gateway that gives every AI client one shared, governed set of servers: lazy discovery for ~90% fewer tool tokens, tool-integrity checks against rug pulls and prompt-injection, and secrets kept in your OS keychain. Team plan adds shared config and org controls.
- [ToolRouter](https://toolrouter.com) - Give your AI agent superpowers with access to 150+ tools on demand with just one account. Competitor research, video production, web search, image generation, security scanning, flight search, and more. One API key replaces managing dozens of provider accounts.
- [TrueFoundry](https://www.truefoundry.com/mcp-gateway) - MCP Gateway – Secure Access to MCP Servers for Unified Integration.
- [TurboMCP](https://turbomcp.ai) - Connect your apps to AI on your terms.
- [Tyk MCP Gateway](https://tyk.io/docs/ai-management/mcp-gateway/overview) - Enterprise API and MCP gateway that proxies remote MCP servers and turns existing REST APIs into MCP tools without building a new server. Enforces OAuth 2.1, per-tool access policies and rate limits, filters tool discovery so each agent sees only what it is allowed to call, and exports MCP analytics through the Tyk Dashboard and OpenTelemetry.
- [Unified Context Layer](https://ucl.dev/) - Unified Context Layer (UCL) is a multi-tenant Model Context Protocol (MCP) server that enables AI agents, automation platforms, and applications to connect to over 1,000 SaaS tools—such as Slack, Jira, Gmail, Shopify, Notion, and more—via a single standardized /command endpoint with little to no glue code needed.
- [Willow](https://withwillow.ai) - The secure Basecamp for enterprise AI. One MCP gateway for every agent in the company (Claude, Claude Code, ChatGPT, Codex, Cursor, Copilot, Gemini). Turn any internal API into an MCP in minutes, give each agent the user's own identity and scoped access, govern skills and plugins, run background agents, catch shadow AI, and audit every tool call. Formerly Webrix.
- [Zuplo](https://zuplo.com/features/ai-gateway) - Zuplo's AI gateway is designed with federated self-serve for engineers, with hierarchical cost controls, guard rails, semantic caching, and more.
