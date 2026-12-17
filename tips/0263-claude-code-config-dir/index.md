# Separate Claude Code Environments with CLAUDE_CONFIG_DIR

Did you know?

If you use Claude Code for both work and personal projects, a single ~/.claude folder quickly fills up with MCPs, skills, and permissions you don't always need.

Set CLAUDE_CONFIG_DIR in a shell alias to keep accounts separate and /context lean.

![](263.png)

<!--
Separate Claude Code Environments

Add aliases to ~/.zshrc using CLAUDE_CONFIG_DIR:

alias claude-p='CLAUDE_CONFIG_DIR=~/.claude-personal claude'
alias claude-w='CLAUDE_CONFIG_DIR=~/.claude-work claude'

Each profile isolates its own:
- settings.json & permissions
- MCP servers & skills (leaner /context)
- Auth credentials & session history

Run like this:
$ claude-p # personal
$ claude-w # work

💡 Or split by stack instead: claude-flutter, claude-web, etc.
-->

---

Repo-level .claude/ and CLAUDE.md still load as usual — CLAUDE_CONFIG_DIR only swaps the global ~/.claude directory.

Each profile signs in once, and /resume only lists sessions from that profile.

| Previous | Next |
| -------- | ---- |
| [The 5-Layer Agent Trust Stack](../0262-five-layer-agent-trust-stack/index.md) | |

<!-- TWITTER|https://x.com/biz84/status/2133492116223304173 -->
<!-- LINKEDIN|https://www.linkedin.com/feed/update/urn:li:activity:7539258060284944384/ -->
