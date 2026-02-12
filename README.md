# alchemy-skills

Claude Code skills for [Alchemy](https://github.com/alchemyrun/alchemy) — a TypeScript-native Infrastructure-as-Code framework.

## Skills

### alchemy

Comprehensive knowledge of Alchemy's APIs, patterns, and conventions. Covers:

- Setting up projects and `alchemy.run.ts`
- Deploying Cloudflare Workers, KV, R2, Queues, D1, and more
- Bindings, secrets, and dev mode
- Framework adapters (Vite, Astro, React Router, SvelteKit, Nuxt, TanStack Start)
- Creating custom resources with proper lifecycle management
- Writing tests and documentation

## Installation

```
npx skills add georgejeffers/alchemy-skills --skill alchemy
```

## Structure

```
skills/
  alchemy/
    SKILL.md                      # Core skill definition
    references/
      alchemy-concepts.md         # Alchemy core concepts (apps, stages, scopes, phases, secrets, state, bindings, CLI, dev mode, profiles, framework adapters, all 20+ providers)
      resource-patterns.md        # Implementation patterns
      test-patterns.md            # Test conventions
      doc-patterns.md             # Documentation templates
      checklist.md                # Completeness verification
```

## Links

- [Alchemy](https://alchemy.run) — The Alchemy IaC framework
- [Alchemy GitHub](https://github.com/alchemyrun/alchemy)
