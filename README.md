# alchemy-skills

Claude Code skills for [Alchemy](https://github.com/alchemyrun/alchemy) - a TypeScript-native Infrastructure-as-Code framework.

## Skills

### resource-provider

A structured workflow for creating and maintaining Alchemy resource providers. Covers the full lifecycle:

- Researching provider APIs
- Implementing resources with proper lifecycle management
- Writing tests with CRUD verification
- Creating documentation pages
- Building getting-started guides
- Scaffolding example projects

## Installation

### Via skills CLI

```bash
npx skills add <owner>/alchemy-skills --skill resource-provider
```

### Manual installation

Copy the `skills/resource-provider/` directory to your Claude Code skills directory:

```bash
cp -r skills/resource-provider/ ~/.claude/skills/resource-provider/
```

Or symlink for development:

```bash
ln -s $(pwd)/skills/resource-provider ~/.claude/skills/resource-provider
```

## Usage

The skill triggers automatically when working on Alchemy provider code, or invoke it explicitly:

```
/resource-provider
```

## Structure

```
skills/
  resource-provider/
    SKILL.md                      # Core workflow (7-phase orchestrator)
    references/
      alchemy-concepts.md         # Alchemy core concepts (apps, stages, scopes, phases, secrets, state, bindings, CLI, dev mode, profiles, framework adapters, all 20+ providers)
      resource-patterns.md        # Implementation patterns (17 sections)
      test-patterns.md            # Test conventions (15 sections)
      doc-patterns.md             # Documentation templates (10 sections)
      checklist.md                # Completeness verification
```

## Links

- [Alchemy](https://alchemy.run) - The Alchemy IaC framework
- [Agent Skills](https://agentskills.io) - Open standard for AI agent skills
- [skills.sh](https://skills.sh) - Skill registry
