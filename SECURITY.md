# Security policy

The Honeyb MCP server is hosted at `https://platform.honeyb.ai/mcp` and operated by Honeyb. This repository holds its setup guide and registry entry.

## Reporting a vulnerability

Email hello@honeyb.ai with the subject "Security report". Please include the steps to reproduce, the affected endpoint or tool, and the impact you observed. Do not open a public issue for a security report.

We acknowledge reports within two business days and keep you updated until the issue is resolved.

## Handling API keys

Honeyb API keys start with `hb_live_`. Keep them in an environment variable or your MCP client's private settings, never in a repository. If a key is exposed, sign in through https://app.honeyb.ai/auth/developer, revoke it in the developer console and create a new one.
