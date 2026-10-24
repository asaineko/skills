# Shared Codex skills

This repository is the canonical source for reusable Codex skills. Keep a skill
here once, then expose only the skills a project needs with symbolic links.
This avoids copying every skill into every repository and lets fixes propagate
to all projects that use a skill.

## Repository layout

Each top-level skill directory is independently usable:

```text
skills/
├── <skill-name>/
│   ├── SKILL.md
│   ├── agents/openai.yaml   # optional interface metadata
│   └── references/          # optional supporting files
└── ...
```

A skill that must never be invoked implicitly — only when named — sets
`disable-model-invocation: true` in its frontmatter.

Do not link this repository wholesale into every project. A project's available
skills should be a deliberate, small set.

## Select skills for one project

Create the project's skill directory, then link only the required skills. For
example, to make `bootstrap-3` available to `/path/to/project`:

```bash
mkdir -p /path/to/project/.agents/skills
ln -s /path/to/skills-repo/bootstrap-3 \
  /path/to/project/.agents/skills/bootstrap-3
```

Add another link only when that project needs it:

```bash
ln -s /path/to/skills-repo/human-review \
  /path/to/project/.agents/skills/human-review
```

Use the skill by name in a prompt, such as `$bootstrap-3`, or make it mandatory
for a narrowly defined class of work in that project's `AGENTS.md`:

```markdown
## Required skills

- Use `$bootstrap-3` when creating, changing, or reviewing Bootstrap 3 UI.
```

Do not mention `$human-review` in a project's `AGENTS.md` unless that project
intentionally requires the durable transcript/checklist workflow. Linking a
skill makes it discoverable; the skill's description still determines when it
applies.

To stop offering a skill to a project, remove only its symbolic link. The shared
skill remains in this repository:

```bash
unlink /path/to/project/.agents/skills/bootstrap-3
```

Start a new Codex task after adding or removing links so skill discovery uses
the current project configuration.

## Make a skill available everywhere

Reserve personal/global installation for skills that are genuinely useful in
nearly every project. Link individual skills into the personal Codex skill
directory rather than linking this entire repository:

```bash
mkdir -p ~/.codex/skills
ln -s /path/to/skills-repo/human-review ~/.codex/skills/human-review
```

A skill exposed this way is discoverable in every project. Project-local links
are preferable for framework-, version-, or workflow-specific skills.

## Maintain shared skills

- Edit the canonical files in this repository, not a project-side symbolic
  link's apparent copy.
- Keep skill names and directory names stable so existing links do not break.
- Generalize project names, paths, package commands, and architecture rules
  unless they are intrinsic to the skill.
- Validate a changed skill before publishing it.
