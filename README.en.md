# Git Commit

[Português](README.md) · [Contributing](CONTRIBUTING.md) · [MIT](LICENSE)

Write local Git commits in English or Brazilian Portuguese with Codex and Claude Code. The same change can produce `fix(cart): prevent duplicate charges` or `fix(cart): evita cobrança duplicada`.

## Install

Run the first command for Codex or the second for Claude Code. Run both to use both agents. Start a new session afterwards.

```sh
git clone https://github.com/MichelDev2005/git-commit.git "$HOME/.agents/skills/git-commit"
git clone https://github.com/MichelDev2005/git-commit.git "$HOME/.claude/skills/git-commit"
```

Run `git pull --ff-only` inside each clone to update it. Remove any old `git-commit-ptbr` installation from skill discovery before using this version.

## Use in chat

In Claude Code, replace the leading `$` below with `/`. These are agent prompts. Run each separately.

| Prompt | Effect |
| --- | --- |
| `$git-commit config en` | Save English as your global default |
| `$git-commit config --local pt-BR` | Use Brazilian Portuguese in this repository |
| `$git-commit config` | Show current preferences |
| `$git-commit suggest a message only` | Preview without staging or committing |
| `$git-commit` | Create a local commit |
| `$git-commit --lang en` | Commit in English once |
| `$git-commit config --local --unset` | Restore the global default here |
| `$git-commit config --global --unset` | Clear the global default |

Without a preference, the agent asks before committing. A one-time choice overrides the repository setting, which overrides the global setting. Both agents read Git’s `commitSkill.language` key in the same environment.

The [skill](SKILL.md) prioritizes staged changes and checks the diff. **Push requires explicit permission for each operation.** This is an agent instruction, not an installed Git hook. To publish, specify the remote and branch in your request.

Inspired by [GitHub Awesome Copilot](https://github.com/github/awesome-copilot/blob/main/skills/git-commit/SKILL.md).
