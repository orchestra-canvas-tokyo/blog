# AGENTS.md

Codex entry point for the OCT blog repository.

## Read first

- [Content update procedure](docs/operations/content-updates.md)
- [Human-facing setup and maintenance notes](README.md)
- [Architecture and development notes](CLAUDE.md)

## Working rules

- Treat the assigned task brief and its linked source materials as the work request. Do not infer unprovided facts or editorial decisions.
- Use the content update procedure for program notes, concert information, flyers, and video links.
- Keep edits limited to the requested content and necessary metadata or assets.
- Preserve the existing article templates and conventions. Ask for a decision when authoritative sources disagree or a publication/rightsholder status is unclear.
- Run the repository CI checks appropriate to the change and describe the result in the pull request.
- Keep production publication separate: changes to `main` do not by themselves authorize or perform a production release.
