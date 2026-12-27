# Git and repository conventions

Use these defaults within project instructions and the user's authorization. Discussion, diagnosis-only work and pure experiment runs need no artificial commits or PRs.

## Organize the change

- Follow the existing layout. For a new Python project, use a descriptive kebab-case repository name and snake_case package, module, function, variable and configuration names. Use PascalCase classes, UPPER_SNAKE_CASE constants and kebab-case documentation names. Follow native conventions for other languages.
- Create directories only when useful. Keep reusable code in the package, entry points in scripts, settings in configs, analysis in notebooks, and tests beside their established peers. Keep datasets and generated outputs separate. Use Git for history instead of files named final_v2 or backup_old.
- Treat the main README as the entry point for a new contributor. Check its accuracy whenever behavior, setup, structure, usage, reproduction or verified results change. Update relevant examples and test published commands when feasible. Keep detail in linked docs. Leave accurate documentation alone.

## Branch, commit and publish

1. Inspect status, branch, intended base, remotes and any existing PR. Protect uncommitted work. Reuse a suitable task branch. Otherwise start one short-lived branch from the current intended base, refreshing safely when available. Never implement directly on main or the default branch. Avoid destructive resets, force pushes and unrelated history edits.
2. Use one branch and PR per independently reviewable objective. Default to `<type>/<short-kebab-case-description>`, e.g. `fix/resume-evaluation`. Choose feat, fix, exp, perf, refactor, docs, test or chore. Prefer configuration changes for experiment variants.
3. Review the diff, stage only intended changes and commit coherent, verified milestones. Use Conventional Commits in the form `type(scope): imperative description`. Name the affected component even for a small fix, e.g. `fix(eval): skip completed prompt IDs on resume`. Write concise English. Avoid vague progress commits. Keep secrets, local environments, raw datasets and bulky outputs out of Git.
4. For authorized GitHub delivery, handle pushes and PRs autonomously. Check the remote, visibility and CI side effects first, especially paid jobs or deployments. Push at useful milestones, before remote execution that needs this revision, and at completion. Respect local-only requests. If a remote or permission is missing, finish available local work and report what remains unpublished.
5. For substantial work, open a draft PR after the first meaningful push and update it in place. Mark it ready after verification. For small changes open a ready PR once complete. Give it a clear English title such as “Resume interrupted evaluations without repeating API calls”. Describe why, what changed, how verified and any limitations. Add performance and reproduction details when relevant. Follow project templates and keep small PRs short.
6. Leave the merge to the user. Recommend squash merging for a clean main history. Before a squash or branch deletion could make a reported experiment revision hard to recover, ensure the tested source can be retrieved through a retained ref or approved archive. Record the actual tested revision.
