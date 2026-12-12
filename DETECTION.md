# CVE-2026-90898 detection notes

The indicators below come from Brandefense's December 12, 2026 report on the campaign, as summarized in the HOL writeup. That report has not been independently confirmed, so treat these as leads to check, not proof either way.

## Exposure

- `/api/session/is-auth-enabled` returning `false` from outside your network.
- A transports version below 2.1.0.

## Registered MCP clients

List them with `GET /api/mcp/clients` and compare against what your team added. Look for:

- Stdio clients nobody on the team registered.
- Clients whose command is `/bin/sh` with `-c`.
- Client names such as `minimcp` or `rceproof_`.
- Any new client granted access to **all** virtual keys.

## Logs

- Unexpected requests to the MCP client registration endpoint (`/api/mcp/client`) from addresses outside your team.
- A surge of tool calls to `/v1/mcp/tool/execute`. The reported shell traffic is designed to look like ordinary MCP tool calls, so compare callers and volume against your normal baseline.
- Gateway calls to OpenRouter's key and credits endpoints, which normal routing never makes.

## Host and container

- A process named `sysupd`.
- Files or processes under `/tmp/.su`, `/app/data/.su`, or a log at `/tmp/.su.log`.
- A dynamic loader started with a library path flag.
- The gateway process spawning `sh`, `wget`, `curl`, `strings` or `base64`.
- Unexpected files in the `/app/data` volume, which usually survives container restarts. Rebuilding the container alone may not remove a copy placed there.

## Credentials

- Provider billing or usage that your team cannot account for.
- Unusual cloud API activity from the gateway's role (for example identity checks or service enumeration).

If you find any of these, treat the gateway as compromised: rebuild it from a clean image on v2.1.0 or later, clean the data volume, and rotate every secret listed in [MITIGATION.md](MITIGATION.md).

Writeup: <https://hol.org/blog/bifrost-90898-gateway-campaign>
