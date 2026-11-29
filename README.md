# nestjs-agent-kit

An installable agent-skills kit for **NestJS**. It ships focused, recipe-style skills (as `SKILL.md`) that an agent loads when a task matches — the way the first-party skills from `@nestjs/skills` are distributed, but covering more ground.

Current skills:

| Skill | What it covers | Package |
| --- | --- | --- |
| [`openapi-swagger`](.agents/skills/openapi-swagger/SKILL.md) | OpenAPI / Swagger UI for NestJS REST APIs | `@nestjs/swagger` **^12.1.3** |

## Installation

Install a single skill with the skills CLI (the open agent-skills package manager):

```bash
npx skills add gorbruno/nestjs-agent-kit@openapi-swagger -g -y
```

Or with the official NestJS skills loader:

```bash
npx @nestjs/skills add --agent agents gorbruno/nestjs-agent-kit@openapi-swagger
```

## Layout

Skills follow the standard agent-skills layout, so they install into `.agents/skills/<name>/`:

```
.agents/skills/
└── openapi-swagger/
    ├── SKILL.md              # the skill itself (frontmatter + guidance)
    ├── .nestjs-skills        # @nestjs/skills marker
    └── references/
        └── openapi.md        # complete worked example
```

## Contributing

Each skill:

- declares its target package and a minimum version in frontmatter `metadata.framework` / `metadata.frameworkVersion`;
- ships a `SKILL.md` with rules that match how the released package actually behaves;
- links to a `references/*.md` worked example it is checked against.

To add a skill, follow the layout above (frontmatter, `SKILL.md`, `.nestjs-skills` marker, `references/`) and open a merge request.

## License

MIT
