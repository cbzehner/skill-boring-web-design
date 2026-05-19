# Boring Web Design Skills

Tool-neutral design skills for agents that favor durable design judgment, boring web standards, and static HTML artifacts over framework-specific frontend work.

## What This Includes

- `static-html-playground` - static HTML/CSS prototypes and visual explorations
- `visual-design-standards` - hierarchy, typography, color, spacing, polish, and restraint
- `ux-flow-design` - flows, forms, onboarding, states, and interaction models
- `service-design` - journeys, service blueprints, backstage work, handoffs, and recovery
- `information-architecture` - navigation, sitemaps, labels, taxonomy, search, and page hierarchy
- `content-design` - labels, CTAs, forms, errors, empty states, onboarding, and tone
- `accessibility-review` - semantic HTML, keyboard behavior, focus, contrast, forms, and ARIA
- `design-critique` - practical critique and implementation-ready fixes
- `design-language-extraction` - lightweight design language without design-system ceremony
- `design-precedent-study` - reference study that borrows structure instead of copying surfaces

## Philosophy

These skills are intentionally conservative:

- Prefer HTML, CSS, forms, links, and browser behavior before custom JavaScript.
- Prefer static playgrounds when exploring a design direction.
- Prefer local visual rules over creating a design system.
- Prefer precedent-based design, but steal mechanics rather than brand identity.
- Avoid React, Tailwind, shadcn, SPA assumptions, and component-library defaults unless the host project already uses them.

## Claude Installation

Clone the repo:

```bash
git clone https://github.com/cbzehner/skill-boring-web-design.git ~/Developer/Personal/skill-boring-web-design
```

Symlink the skills:

```bash
for skill in ~/Developer/Personal/skill-boring-web-design/skills/*; do
  ln -sfn "$skill" ~/.claude/skills/"$(basename "$skill")"
done
```

## Codex Installation

Codex also reads skills from `~/.codex/skills`. If Claude and Codex share skill installs, point Codex at the Claude symlinks:

```bash
for skill in ~/Developer/Personal/skill-boring-web-design/skills/*; do
  name="$(basename "$skill")"
  ln -sfn ~/.claude/skills/"$name" ~/.codex/skills/"$name"
done
```

Or symlink directly:

```bash
for skill in ~/Developer/Personal/skill-boring-web-design/skills/*; do
  ln -sfn "$skill" ~/.codex/skills/"$(basename "$skill")"
done
```

Restart the agent session after installing so the skill list is reloaded.

## Repository Layout

```text
.
├── .claude-plugin/plugin.json
├── .codex-plugin/plugin.json
├── skills/
│   ├── accessibility-review/
│   ├── content-design/
│   ├── design-critique/
│   ├── design-language-extraction/
│   ├── design-precedent-study/
│   ├── information-architecture/
│   ├── service-design/
│   ├── static-html-playground/
│   ├── ux-flow-design/
│   └── visual-design-standards/
└── README.md
```

## License

MIT
