---
title: "AgentCore Gateway KT briefing"
saved: 2026-12-16
tags: [aws, agentcore, mcp, auth, kt]
author: "Andy"
requested_via: "AWS re:Invent 2026 notes plus a live discussion with Grok Voice on Dec 16, 2026"
---

# AgentCore Gateway KT briefing

Knowledge-transfer briefing for the Dec 17, 2026 meeting with the team building the Central Dispatch MCP server.

## 1. Core pattern

- AgentCore Gateway turns Lambda functions and OpenAPI specs into MCP tools without writing protocol code.
- Inbound auth uses a Cognito JWT for end users, or IAM for service workloads.
- Outbound uses three-legged OAuth (3LO), so the agent acts as the user, not as a shared key.
- VPC Lattice egress reaches private resources.
- Pricing:
  - $0.005 per 1,000 API invocations (ListTools, InvokeTool, Ping)
  - $0.025 per 1,000 search calls
  - $0.02 per 100 tools indexed per month
  - Identity is free when used through Gateway
  - No upfront costs or minimums
- Example: 1,000 users x 100 calls/day = 3M invocations/month = $15/month gateway cost.

## 2. Identity layer

- AWS IAM for agents (preview) gives each agent its own cryptographically verifiable identity, built on existing IAM roles, with short-lived credentials and a CloudTrail audit trail per agent.
- IAM Credential Broker (public preview, free during preview) vaults and refreshes OAuth tokens and API keys for non-AWS backends.

## 3. Governance

- AWS Greenlight (preview, 7 regions) converts plain-language rules into mathematically provable constraints. They're enforced outside the agent, at the gateway or sandbox.
- It suggests rules from SOPs and agent traces, and checks them for contradictions.
- Key insight: prompt injection can't be fully prevented inside the model, so the safety net sits at the tool-call boundary.
- Strands Box on AgentCore Runtime checks every file path, command, HTTP request and MCP tool call against policy, in its own microVM per session.

## 4. Runtime and isolation

- Next-gen AgentCore Runtime runs each session in its own Firecracker microVM.
- It starts in under 2 seconds and scales to 8 vCPUs and 32 GB.
- It scales idle agents to zero, for up to 68% memory savings.
- Nitro Sandboxes run agent-generated code in hardware-isolated VMs at no extra charge.

## 5. Ecosystem

- AgentCore Connections (public preview) lets admins approve tools once, either from a catalog (GitHub, Atlassian, Stripe, PagerDuty, Linear, Zapier) or from any compatible public MCP endpoint.
- Agent Registry is a control plane to register and quarantine AI assets.
- AWS Context (GA in 3 regions) is a context graph over S3, Redshift, Aurora, SharePoint, Confluence and Salesforce, queryable via MCP.
- Amazon Bedrock Gateway (gated preview) is the model-side counterpart: identity-aware access, per-user and per-group dollar budgets, and smart routing.

## 6. Cost visibility

- AgentCore Observability breaks down estimated cost per agent, session, trace and span, across model, compute, memory, gateway and tools.
- Evaluations pricing dropped 10x for built-in evaluators and 3x for custom ones.

## 7. Auth flow specifics (from the Dec 16 discussion)

- Inbound:
  - The client is responsible for refreshing the inbound Cognito/JWT token in mcp.json.
  - The gateway's JWT authorizer only validates the token (issuer, signature, client ID, scopes, expiry) and rejects expired tokens.
- Outbound:
  - AgentCore Identity's token vault proactively refreshes 3LO tokens using the refresh token, and re-runs 2LO client credentials grants before expiry.
  - If a 3LO refresh token is missing, the next call surfaces a new authorization URL.
- Duende IdentityServer can serve as the OIDC issuer: point the gateway's JWT authorizer discovery URL at IdentityServer's `/.well-known/openid-configuration`.
- User login flow, the same pattern as the existing web app:
  - The user activates on their system and gets redirected to IdentityServer.
  - They log in and receive a token.
  - The client stores it (for example, in local storage) and fetches or refreshes it as needed.
- On-behalf-of (OBO) token exchange (RFC 8693) is the recommended production pattern, over token passthrough, for propagating user identity to downstream targets.

## 8. Key decision for the KT

- If Claude Desktop or Claude Code is the client and the team exposes its own MCP server directly, AgentCore Gateway is not required.
- It earns its keep when the team needs managed aggregation, 3LO token exchange or VPC Lattice egress, or wants to avoid operating the MCP server itself.
- It also sets up future agents (custom AgentCore Runtime agents, third-party agents) to share one governed endpoint.
