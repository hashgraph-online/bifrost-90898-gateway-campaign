# CVE-2026-90898: exposed Bifrost AI gateways leak every key they hold

**Product:** Bifrost AI gateway (maximhq/bifrost), transports releases before 2.1.0, including 2.0.0 and the whole 1.6.x line through 1.6.11
**Fix:** upgrade to **Bifrost transports v2.1.0** or later, turn management authentication on, and rotate every secret the gateway could read
**Full writeup:** [CVE-2026-90898: an exposed Bifrost gateway hands over every key it holds](https://hol.org/blog/bifrost-90898-gateway-campaign) on hol.org

This is a defensive companion to the HOL writeup. It covers the exposure check, the fix, hardening, detection notes and credential rotation. It contains no exploit code.

## Summary

Bifrost is an open-source AI gateway that routes requests to more than 20 LLM providers and keeps the provider keys, its own virtual keys and, in some deployments, cloud credentials in one config store. CVE-2026-90898 (scored 9.8 by JFrog, which found it) lets an unauthenticated caller run a program as the Bifrost process user when management authentication is off, which is the default setting (`governance.auth_config.is_enabled: false`). The official Docker image binds the management API to every interface, so a published port can put it on the internet.

On December 12, 2026, Brandefense reported a campaign that searches for exposed gateways with authentication off, runs commands through this flaw, copies the config database and prices the stolen LLM keys for resale. That campaign account has not been independently confirmed. VulnCheck added the CVE to its known exploited vulnerabilities list on October 23, 2026 after recording exploitation attempts. It is not in CISA's KEV catalog.

Maxim, the company behind Bifrost, disputes the critical rating, noting that the documented deployment keeps the management interface on a private network.

## Are you exposed?

All of these must hold:

1. The gateway runs a transports release **before 2.1.0**.
2. Its management API is reachable from an untrusted network (common with the official Docker image and a published port).
3. Management authentication is off.

Quick check from outside your network:

```sh
curl -s https://<your-gateway>/api/session/is-auth-enabled
```

A reply of `false` means authentication is off, which is the exact profile the reported campaign looks for.

## Fix

- Upgrade to **transports v2.1.0** or later. It refuses an unauthenticated stdio MCP client registration with a 403.
- Turn management authentication on with a long, unique admin password. A signed-in admin can still add stdio clients, and the campaign reportedly tries common default logins.
- Keep the management listener off untrusted networks.
- If the gateway ever ran exposed with authentication off, treat it as compromised and rotate every key it held.

v2.0.0 also fixes a sibling flaw, CVE-2026-86242 (unauthenticated custom plugin registration from a URL). The 1.6.x line contains neither fix.

See [MITIGATION.md](MITIGATION.md) and [DETECTION.md](DETECTION.md).

## HOL Guard

HOL Guard is free and open source. It watches what AI coding tools and local processes do on the machine where the work happens, so risky agent steps (registering new MCP servers, touching credential stores, running deploys) can be held for your approval instead of running silently.

- Install: <https://hol.org/guard/install> (macOS 13+ on Apple silicon, Windows x64, Linux x86_64, plus a one-command terminal install)
- After install, `hol-guard doctor` confirms the daemon is running and the intercept layer is active.
- HOL Guard record for this CVE: <https://hol.org/guard/security/cves/CVE-2026-90898-bifrost-unauthenticated-remote-code-execution-via>

## Sources

- HOL: <https://hol.org/blog/bifrost-90898-gateway-campaign>
- GitHub security advisory GHSA-86gf-xh3g-rvxq (maximhq/bifrost): <https://github.com/maximhq/bifrost/security/advisories/GHSA-86gf-xh3g-rvxq>
- CVE record: <https://www.cve.org/CVERecord?id=CVE-2026-90898>
