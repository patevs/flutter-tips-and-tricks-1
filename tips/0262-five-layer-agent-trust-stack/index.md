# The 5-Layer Agent Trust Stack

If you rely on human code review to catch every mistake your coding agent makes, review will always be your bottleneck.

Building on a framework from Lauren Tan (creator of pstack), I've been thinking about agent trust as a stack of five layers, ordered by where to put most of your effort:

1. Codebase architecture. Clear module boundaries, strong types, and one consistent way to structure features and state. Agents copy what already exists and take the shortest path, so make the easiest path the right one.

2. Static analysis and tests. Deterministic checks that catch mistakes before a human looks at the code. When an agent repeats a mistake, turn the fix into a lint rule or a test.

3. Runtime verification and PR evidence. For Flutter apps, this has been my biggest unlock. On an app I'm building, a feature passed 85 widget tests and static analysis, yet a fresh agent session running the app on a simulator still caught a real keyboard bug and five smaller UI issues.

4. Prose (AGENTS.md and skills). Short, clear instructions for conventions that a linter cannot enforce.

5. Human review. Put this last, because it is the one layer that doesn't scale.

The more autonomy you give an agent, the less you can rely on it to check its own work. Let your compiler, lints, tests, and simulator checks enforce the rules instead.

Where are you spending most of your time right now: at the top of the stack, or stuck in layer 5?

![](262.png)

<!--
The 5-Layer Agent Trust Stack

Higher leverage ↑ / Higher cost ↓

1. Codebase architecture: clear module boundaries, strong types, consistent structure
2. Static analysis & tests: lints, types, unit & widget tests, CI
3. Runtime verification: simulator runs, UI checks, PR evidence
4. Prose: AGENTS.md, rules, skills
5. Human review

💡 Let your tools and checks enforce the rules, not human review

Inspired by Lauren Tan's Poteto Pyramid (@poteto)
-->

---

| Previous | Next |
| -------- | ---- |
| [Claude Code Auto-Compact: Safety Net, Not a Plan](../0261-claude-code-autocompact/index.md) | [Separate Claude Code Environments with CLAUDE_CONFIG_DIR](../0263-claude-code-config-dir/index.md) |

<!-- LINKEDIN|https://www.linkedin.com/feed/update/urn:li:activity:7538582109951750144/ -->
<!-- TWITTER|https://x.com/biz84/status/2132808317223281021 -->
