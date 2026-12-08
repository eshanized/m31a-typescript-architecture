# m31a-typescript-architecture

An M31A extension packaging two complementary engineering skills from [Seth Hobson's agents repository](https://github.com/wshobson/agents): advanced TypeScript type-level engineering and Architecture Decision Records (ADRs).

## What This Extension Provides

- **2 Agent Skills** under `skills/`:
  - `typescript-advanced-types` — Generics, conditional types, mapped types, template literals, utility types, type-level testing, and deep reference patterns (`references/details.md`).
  - `architecture-decision-records` — ADR lifecycle, directory structure, review checklists, standard/lightweight/Y-statement templates (`references/decision-templates.md`), and deprecation/RFC templates (`references/deprecation-rfc-templates.md`).

## Installation

```bash
m31a extensions install https://github.com/eshanized/m31a-typescript-architecture
```

View on the [M31A Extension Catalogue](https://m31a.tonmoyinfrastructure.org/extensions/m31a-typescript-architecture) or browse interactively inside M31A via `/extensions explore`.

Manage the installed extension with:

```bash
m31a extensions list
m31a extensions update m31a-typescript-architecture
m31a extensions uninstall m31a-typescript-architecture
```

## Usage Examples

- `"Create a type-safe event router using discriminated unions and template literal types"` → activates `typescript-advanced-types`
- `"Draft an ADR documenting why we chose SQLite over Redis for session state"` → activates `architecture-decision-records`

Inspect loaded skills with:

```bash
m31a skills list
```

## Prerequisites & Configuration

- **Prerequisites**: M31A (`>=0.2.4`). Optional `adr-tools` CLI if you choose to automate ADR numbering (`architecture-decision-records` templates work directly as plain Markdown without it).
- **Configuration**: None required.

## Compatibility

- Pure Markdown skill definitions and reference templates with zero scripts, hooks, or MCP servers; compatible with M31A's `loadSkillsFromDir` and `activate_skill`.

## Upstream Attribution

Authored by **Seth Hobson** and redistributed under the MIT License from:

- Repository: https://github.com/wshobson/agents
- Upstream commit: `e66c24f24d475dff3d34cc3042038b4003ced44e`
- See [`UPSTREAM.md`](./UPSTREAM.md) for per-skill provenance details.

## License

MIT License — Copyright (c) 2024 Seth Hobson. See [`LICENSE`](./LICENSE).

## Security Considerations

- Contains Markdown documentation and ADR templates only; executes no scripts or network requests.
