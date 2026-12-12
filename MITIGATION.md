# CVE-2026-90898 mitigation

1. **Upgrade Bifrost to transports v2.1.0 or later.** This is the fix. Every release before 2.1.0 accepts the unauthenticated registration, including 2.0.0 and all of 1.6.x.
2. **Turn management authentication on** (`governance.auth_config.is_enabled: true`) with a long, unique admin password. Do not leave default or common credentials in place.
3. **Keep the management API private.** The stock binary binds it to localhost, but the official Docker image binds it to every interface. Do not publish that port to untrusted networks; put it behind a private network, VPN or allowlist.
4. **Review registered MCP clients** (`GET /api/mcp/clients`) and remove any stdio client your team did not add.
5. **Rotate every secret the gateway could read** if it ever ran exposed with authentication off: provider keys (OpenRouter, OpenAI, Anthropic, AWS Bedrock and others), Bifrost virtual keys (`sk-bf-`), cloud credentials and database passwords. Patching does not make a copied key secret again.
6. **Review provider billing and usage** for calls your team did not make, since stolen keys are reportedly priced and resold.
7. **Limit the gateway's cloud role.** In the reported campaign, the attached cloud role's narrow permissions were what capped the loss. Give the gateway only the access it needs.

Until the upgrade lands, JFrog's interim advice: enable authentication with strong credentials, keep the management listener off untrusted networks, and treat any instance that ran exposed with authentication off as compromised.

Writeup: <https://hol.org/blog/bifrost-90898-gateway-campaign>
