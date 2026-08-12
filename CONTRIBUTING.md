# Contributing to ideate

Thanks for your interest in contributing. This project is a small, focused Claude Code skill, so keep changes tight and aligned with its purpose.

## How to contribute

1. **Open an issue first** for any substantial change (new workflow steps, restructured SKILL.md, scope changes). Smaller fixes (typos, examples, docs) can go straight to a PR.
2. **Fork the repo** and create a branch: `git checkout -b feat/your-change`.
3. **Make the change**, keeping these constraints in mind:
   - `SKILL.md` must keep its `name: ideate` frontmatter and a description that states both *what* it does and *when* to use it.
   - Preserve the skill's core principles: no fabricated citations, evidence separated from speculation, patent risk flagged rather than asserted.
   - Keep files under 500 lines.
4. **Test locally** before opening the PR:
   ```bash
   ln -s "$(pwd)" ~/.claude/skills/ideate   # or point at your branch
   ```
   Trigger the skill with a lightweight prompt and confirm the workflow runs.
5. **Open a pull request** against `main` and describe what changed and why.

## What we look for

- Changes that make the skill more effective for its stated purpose: turning rough topics into evidence-backed research ideas.
- Better references, search patterns, or example prompts in `references/sources.md`.
- Clear, copy-pasteable docs and examples in the README.

## What we avoid

- Scope creep into unrelated functionality (this is a single-purpose skill).
- Changing the skill's name, which would break existing installs.
- Making assertions in the skill content that would violate its "never fabricate" principle.

## Style

- Follow the existing markdown style in `SKILL.md` and the README.
- No emojis unless the surrounding text already uses them.
- No `Co-Authored-By` trailers on commits.
- Write commit messages in the style used by the repo (e.g. `feat: ...`, `fix: ...`, `docs: ...`).

## License

By contributing you agree that your contributions are licensed under the [MIT License](LICENSE).