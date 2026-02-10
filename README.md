# GitHub Actions CI/CD — Agent Skill

Build, test, and deploy with GitHub Actions. This skill gives AI agents expert-level knowledge of workflow authoring, security hardening, performance optimization, and deployment strategies.

**Follows the open [Agent Skills](https://agentskills.io) standard** — works across Claude Code, Cursor, GitHub Copilot, Codex, Kiro, Gemini CLI, Windsurf, and any compatible agent.

## What's Included

| Component | Description |
|-----------|-------------|
| `SKILL.md` | Core skill with principles, quick-start templates, and security/performance essentials |
| `references/` | 6 detailed reference guides loaded on-demand by the agent |

### Reference Files

| File | Covers |
|------|--------|
| `workflow-authoring.md` | Triggers, jobs, matrix strategies, expressions, services, artifacts |
| `security-hardening.md` | Permissions, secrets, OIDC, supply chain, script injection prevention |
| `performance-optimization.md` | Caching, concurrency, parallelization, reducing billable minutes |
| `deployment-patterns.md` | Environments, staged rollouts, platform-specific deploys, rollback |
| `reusable-actions.md` | Reusable workflows, composite actions, JavaScript/Docker actions |
| `troubleshooting.md` | Common errors with fixes, debugging techniques, validation |

## Installation

### Claude Code

```bash
# Personal (available in all projects)
cp -r github-actions/ ~/.claude/skills/github-actions/

# Or project-only
cp -r github-actions/ .claude/skills/github-actions/

# Or via plugins (if published to a marketplace)
/plugin add <repo-url>
```

### Kiro (as a skill)

```bash
# Global
cp -r github-actions/ ~/.kiro/skills/github-actions/

# Or workspace-only
cp -r github-actions/ .kiro/skills/github-actions/

# Or via npx
npx skills add <your-username>/github-actions-agent-skill
```

### GitHub Copilot (VS Code)

```bash
cp -r github-actions/ .github/skills/github-actions/
```

### Cursor

```bash
cp -r github-actions/ .cursor/skills/github-actions/
```

### Codex (OpenAI)

```bash
cp -r github-actions/ .codex/skills/github-actions/
```

### Gemini CLI

```bash
cp -r github-actions/ .gemini/skills/github-actions/
```

## Usage

Just mention GitHub Actions in your prompt — the agent activates the skill automatically:

- *"Create a CI workflow for my Node.js project"*
- *"Add Docker build and push to GHCR"*
- *"Set up a staging → production deployment pipeline"*
- *"Help me debug why my workflow isn't triggering"*
- *"Harden the security of my existing workflow"*
- *"Create a reusable workflow for our org"*

## Validation

```bash
npx skills-ref validate ./github-actions
```

## Also Available As

Need GitHub API access (repos, PRs, workflow runs) alongside the best practices? A **Kiro Power** version with MCP server integration is available at: [github-actions-kiro-power](https://github.com/<your-username>/github-actions-kiro-power)

## Contributing

Contributions welcome! Please open an issue or PR to suggest improvements, add new templates, or fix errors.

## License

MIT
