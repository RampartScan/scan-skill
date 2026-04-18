# Rampart Security Scan Skill

Agent skill for running [Rampart](https://rampartscan.com) security scans from Claude Code, Cursor, or any AI agent that supports the [Agent Skills](https://agentskills.io/) format.

## Install

```bash
npx skills add rampartscan/scan-skill
```

## What it does

Gives your AI agent the ability to scan web applications for security vulnerabilities using the Rampart CLI. The agent will:

1. Install the CLI if needed (`npm install -g @rampartscan/cli`)
2. Handle authentication (opens browser for free trial signup)
3. Run a comprehensive 13-phase security scan
4. Interpret findings and suggest project-specific code fixes
5. Create a prioritized remediation plan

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
