# Codex Skills

These two skills help you build research software and write scientific papers with Codex. Describe what you need in plain language. Codex handles routine work and brings decisions about methods, cost, and interpretation back to you.

| Skill | What it helps with |
| --- | --- |
| [`$engineering`](skills/engineering/SKILL.md) | Trace bugs, implement focused fixes, plan experiments within a budget, and prepare pull requests for your review. |
| [`$paper-writing`](skills/paper-writing/SKILL.md) | Find the strongest claim the evidence supports, plan figures, draft in your voice, and review a manuscript for gaps. |

## Install

Use a recent version of [GitHub CLI](https://cli.github.com/) that supports [`gh skill install`](https://cli.github.com/manual/gh_skill_install). This repository is private. If you need to sign in, run `gh auth login` with a GitHub account that has access.

Run the command for the skill you want in your terminal.

```bash
gh skill install MayssaHH/codex-skills engineering --agent codex --scope user
```

```bash
gh skill install MayssaHH/codex-skills paper-writing --agent codex --scope user
```

Or install both at once.

```bash
gh skill install MayssaHH/codex-skills --all --agent codex --scope user
```

With `--scope user`, the skills are available across your projects on this computer. Open a new Codex chat and mention `$engineering` or `$paper-writing`.

## Example prompts

### Engineering

> Use `$engineering` to find out why resuming this evaluation repeats paid API calls. Show me where it happens before editing anything.

> Use `$engineering` to fix the resume bug and verify it locally. Estimate what it would cost to finish the run and wait for my approval before spending anything.

Keep project-specific commands, compute options, and budget limits in your project’s `AGENTS.md`. See the [research workflow](skills/engineering/references/research.md) and [Git conventions](skills/engineering/references/git.md).

### Paper Writing

> Use `$paper-writing` to look at these results and my outline. Which finding should we lead with, and what would the first figure need to show?

> Use `$paper-writing` to tighten this paragraph. Keep the uncertainty, notation, and citation keys intact. Flag any claim the table doesn’t support.

See the guidance on [structure and figures](skills/paper-writing/references/narrative.md), [voice and editing](skills/paper-writing/references/voice.md), and [evidence and review](skills/paper-writing/references/review.md).

## Updates

If you installed both skills with GitHub CLI, use this command to [review and apply updates](https://cli.github.com/manual/gh_skill_update). If you installed just one, include only its name.

```bash
gh skill update engineering paper-writing
```
