# CLAUDE.md

This repository is the `coding-rules` Claude Code plugin with Agent Skills in the [Agent Skills format](https://agentskills.io/specification). It is listed in the `vasilesk` marketplace, which lives in a separate repository: [vasilesk/agent-skills](https://github.com/vasilesk/agent-skills).

## Layout

- `skills/<name>/SKILL.md` — one skill per directory; `name` in the frontmatter matches the directory name.
- `skills/<name>/references/` — optional detail loaded on demand; link it from `SKILL.md` and say when to read it.
- `.claude-plugin/plugin.json` — plugin manifest; the single source of the version. The marketplace entry does not set a version.

## Writing skills

- `description` is the only text read before a skill is loaded: state what the skill covers, then when to use it, with concrete terms. Quote it — a `: ` inside breaks YAML silently.
- Do not describe steps of a workflow in `description`, or the agent acts on it and skips the body.
- Each rule lives in one skill; others reference it by name (`go-coding-conventions` refers to `coding-conventions` instead of repeating it).
- A skill that builds on another tells the agent to load it, in `description` ("load `coding-conventions` alongside") and in the first line of the body ("Load the `coding-conventions` skill too, if it is not loaded yet"). A mention such as "on top of" or "the rules are in" reads as background: the agent that loaded the more specific skill takes it for the whole set and never opens the base one.
- Give the reason with the rule, so the agent can apply it to cases the rule does not name.
- Keep `SKILL.md` under ~250 lines; move long examples to `references/`.

## Releasing

- Bump `version` in `.claude-plugin/plugin.json` with every change. Claude Code caches installed copies per version and compares the version as a plain string, not by semver: any change of the string delivers an update, and without a bump users keep the old copy.
- Pick the part to bump by the size of the change, as a signal to readers: patch — wording, or refining, narrowing or relaxing existing rules (new bullets included); minor — a new skill or a new area of rules; major — a renamed or removed skill.
- Run `claude plugin validate .` before pushing.
- The marketplace pins this plugin by commit sha, and installed copies auto-update only when the sha changes. The `pin-in-marketplace` workflow commits the new sha to `vasilesk/agent-skills` on every push to `main`, so a release needs no manual change there. It pushes with a deploy key of `vasilesk/agent-skills` stored in the `MARKETPLACE_DEPLOY_KEY` secret. The version bump is still required: installed copies are cached per version.
