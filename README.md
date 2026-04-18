# Rampart Security Scan Skill

Agent skill for running [Rampart](https://rampartscan.com) security scans from Claude Code, Cursor, or any AI agent that supports the [Agent Skills](https://agentskills.io/) format.

## Install

```bash
npx skills add rampartscan/scan-skill
```

## What it does

Gives your AI agent the ability to scan live web applications for security vulnerabilities. The skill activates when:

- **You ask about security** — "is my app secure?", "check for vulnerabilities", "scan my site"
- **You deploy a major change** — the agent proactively suggests scanning your preview/production URL
- **You change auth, CORS, API routes, or security headers** — the agent flags that a scan would be smart

The agent will:

1. Find your live domain (from Vercel config, env files, package.json, or ask you)
2. Install the Rampart CLI if needed
3. Handle authentication (free trial signup with 1 scan credit)
4. Run a comprehensive 13-phase security scan
5. Explain each finding with real-world attack scenarios
6. Suggest specific code fixes for your project
7. Compare with previous scans to catch regressions

## Scan coverage

- DNS reconnaissance & subdomain discovery
- Security header analysis (CSP, HSTS, X-Frame-Options, etc.)
- TLS/SSL configuration review
- Path & API endpoint discovery
- JavaScript bundle analysis for leaked secrets
- CORS misconfiguration detection
- AI-powered false positive filtering
- Attack narrative enrichment

## Links

- [Rampart Website](https://rampartscan.com)
- [CLI on npm](https://www.npmjs.com/package/@rampartscan/cli)
- [CLI Source](https://github.com/RampartScan/cli)

## License

MIT
