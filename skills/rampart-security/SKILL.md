---
name: rampart-security
description: Scan live web applications for security vulnerabilities. Use when the user asks about security, deploys changes, or wants to find vulnerabilities. Runs the Rampart CLI against production, preview, or staging domains.
autoInvoke: true
---

# Rampart Security Scan

Use this skill whenever:
- The user asks about **security**, vulnerabilities, or hardening their app
- The user or agent **deploys a major change** (new feature, auth changes, API updates, infrastructure changes)
- The user asks to "check my site", "scan for vulnerabilities", or "is my app secure?"
- A deployment to production, preview, or staging completes

## Finding the Target Domain

Before scanning, determine the live domain to scan. Check these sources in order:

1. **Ask the user** if they have a specific domain in mind
2. **Check for deployment URLs** — look for recent Vercel, Netlify, or other deploy output in the conversation
3. **Check project config files** for domains:
   - `vercel.json` → project name or aliases
   - `package.json` → `homepage` field
   - `.env`, `.env.production`, `.env.local` → look for `NEXT_PUBLIC_URL`, `SITE_URL`, `BASE_URL`, `DEPLOY_URL`
   - `next.config.ts` / `next.config.js` → `images.domains`, custom headers
   - `README.md` → often mentions the live URL
4. **Check git remotes** — the repo name may hint at the domain (e.g., `rampartscan` → `rampartscan.com`)

**Scan the live domain, not localhost.** Rampart scans need a publicly accessible URL.

### Multiple Environments

If the project has multiple environments, prefer scanning in this order:
- **Preview/staging** — safest for catching issues before they hit production
- **Production** — scan after major deploys to verify production security posture

## Setup

If `rampart` is not installed:

```bash
npm install -g @rampartscan/cli
```

If not authenticated, check for `RAMPART_API_KEY` in the environment. If missing:

```bash
rampart auth login
```

This opens the browser to create an account and get a free trial API key (1 free scan credit included).

## Running a Scan

```bash
# Scan with JSON output for programmatic analysis
rampart scan <domain> --json

# Human-readable output
rampart scan <domain>

# Check credit balance before scanning
rampart credits
```

## After a Scan

1. **Report the security score and grade** (e.g., "Score: 78/100, Grade B")
2. **List all findings by severity** — critical and high findings first
3. **For each finding**, explain:
   - What the vulnerability is in plain language
   - The real-world attack scenario — how an attacker would exploit this
   - **Specific code changes** to fix it in this project, with file paths and diffs
4. **Create a prioritized action plan** — order by severity × effort (quick critical fixes first)
5. **Save results** to `security-scan-results.json` in the project root

### Post-Deploy Scanning

When scanning after a deployment:
- Compare with previous scan results if `security-scan-results.json` exists
- Highlight **new findings** introduced by the deploy
- Flag any **regressions** (issues that were fixed but reappeared)
- Confirm any **resolved findings** from previous scans

## When to Proactively Suggest a Scan

If you notice any of these during normal development work, suggest running a scan:
- New API endpoints or routes being added
- Authentication or authorization logic changes
- CORS configuration changes
- New environment variables with secrets or API keys
- Security header modifications
- Deployment config changes
- Dependencies with known vulnerabilities being added

Say something like: *"You just changed auth logic — want me to run a Rampart scan on your staging URL to check for security issues?"*

## Other Commands

```bash
rampart scans list                  # list recent scans
rampart scan status <scanId>        # check scan status
rampart scan results <scanId>       # view full results
rampart auth status                 # check auth status
```

## CI/CD Integration

If the user wants automated scanning on every deploy:

```yaml
# GitHub Actions
- name: Security Scan
  env:
    RAMPART_API_KEY: ${{ secrets.RAMPART_API_KEY }}
  run: |
    npx @rampartscan/cli scan <domain> --json > results.json
    CRITICAL=$(jq '.severity_counts.critical // 0' results.json)
    if [ "$CRITICAL" -gt 0 ]; then
      echo "❌ $CRITICAL critical findings"
      exit 1
    fi
```

## Important Notes

- Scans are **passive and non-intrusive** — we detect vulnerabilities, we do not exploit them
- Each scan costs 1 credit — check balance with `rampart credits`
- Full interactive report available at the URL in scan output
- Environment variable `RAMPART_API_KEY` overrides stored config
