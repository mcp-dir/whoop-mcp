# WHOOP MCP Server

### Connect your WHOOP to Claude, ChatGPT and Cursor with one link

A hosted **WHOOP MCP server**: ask your AI assistant about your recovery, HRV, sleep, strain and workouts. It reads your data through WHOOP's official developer API (v2) with WHOOP's own OAuth sign-in. Nothing to install, no server to run, no developer key.

**Website and setup guide: [mcp.ai/whoop](https://mcp.ai/whoop)**

- **7 read-only tools**: recovery, sleep, cycles (strain), workouts, body measurements, profile, accounts
- **One URL**: `https://api.mcp.ai/p_whoop`
- **Works in** Claude (web, desktop, mobile), ChatGPT (where your plan allows custom connectors), Cursor, VS Code and other MCP clients
- **REST API** on the same connection
- **US$4.90/month**, free trial for 24 hours or 10 calls

[Português](README.pt-BR.md) · [Docs](docs/) · [Agent skill](skills/)

---

## Connect in 1 minute

### Claude (web, desktop and mobile)

1. Open [claude.ai/customize/connectors](https://claude.ai/customize/connectors) → **+** → **Add custom connector**.
2. Name `WHOOP`, URL `https://api.mcp.ai/p_whoop`.
3. Sign in to mcp.ai, then on your first WHOOP question click the link Claude shows, sign in to WHOOP and click **Authorize**.

### ChatGPT

Add a custom connector (where your plan allows connectors) with the URL `https://api.mcp.ai/p_whoop` and OAuth sign-in.

### Cursor

[Install WHOOP in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=whoop&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF93aG9vcCJ9)

### VS Code (Copilot Chat)

[Install WHOOP in VS Code](vscode:mcp/install?name=whoop&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_whoop%22%7D)

### Any other MCP client (streamable HTTP)

```
https://api.mcp.ai/p_whoop
```

More per-client details: [INSTALL.md](INSTALL.md).

---

## What you can ask

```
What's my WHOOP recovery and HRV today, and how do they compare with my 30-day average?
How did I sleep this week? Hours, efficiency and time in REM and deep sleep per night.
Compare my strain over the last 7 days and list my workouts with sport, strain and max heart rate.
Over the last 30 days, were nights with more deep sleep followed by better recovery?
Based on today's recovery and last night's sleep, should I go for a hard workout or keep it light?
```

---

## Tools

| Tool | What it returns |
|---|---|
| `whoop_recovery` | Recovery score (0-100%), HRV (rMSSD), resting heart rate, SpO2 and skin temperature |
| `whoop_sleep` | Duration, efficiency, performance (%), stages (light, REM, deep) and respiratory rate |
| `whoop_cycles` | Daily strain (0-21), calories (kilojoules), average and max heart rate |
| `whoop_workouts` | Sport, strain, average and max heart rate, heart rate zones, distance and altitude when available |
| `whoop_body_measurement` | Height (m), weight (kg) and max heart rate |
| `whoop_profile` | Basic member profile (user_id, name, email) |
| `whoop_list_accounts` | WHOOP accounts linked to your install |

Listing tools accept `start`/`end` (ISO 8601 or a date), `limit` (up to 25) and `next_token`. Details: [docs/ferramentas.md](docs/ferramentas.md).

---

## Pricing

US$4.90 per month: 1 connected WHOOP account and 6,000 calls per month. Free trial for 24 hours or 10 calls, whichever comes first. Current price: [mcp.ai/whoop](https://mcp.ai/whoop).

---

## FAQ

**Is this the official WHOOP MCP?**
No. It's an independent connector by [MCP.AI](https://mcp.ai) that uses WHOOP's official developer API (v2) and WHOOP's OAuth sign-in. WHOOP is a trademark of WHOOP, Inc., with no affiliation, sponsorship or endorsement.

**Can the AI change anything in my WHOOP account?**
No. Every tool is read-only.

**How do I disconnect?**
In your mcp.ai dashboard, under connected accounts. That also revokes the app's access in WHOOP.

**Is my health data stored?**
What WHOOP returns passes through mcp.ai only to reach the assistant you chose and is not stored; the usage log keeps metadata only. Credentials are encrypted. Wearable data is not a substitute for medical advice.

**Is the server open source?**
The server is hosted at `api.mcp.ai/p_whoop`. This repository holds the public manifests, docs and agent skill, under MIT.

---

## Support

- [whoop@mcp.ai](mailto:whoop@mcp.ai)
- [GitHub Issues](https://github.com/mcp-dir/whoop-mcp/issues)

## License

MIT, see [LICENSE](LICENSE). The hosted server at `api.mcp.ai/p_whoop` is proprietary; this repository (manifests, docs, skills) is MIT.
