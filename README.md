# oxray

An opinionated [Oxlint](https://oxc.rs/docs/guide/usage/linter.html) plugin and project scaffolder, powered by [Oxfmt](https://oxc.rs/docs/guide/usage/formatter.html), [oxclippy](https://github.com/rayhanadev/oxclippy), and a small set of personal rules.

## Quick start

Run ox from the directory containing your `package.json`:

```bash
bunx @rayhanadev/ox
```

Or install it in the project and run the `ox` command directly:

```bash
bun add --dev @rayhanadev/ox
bunx ox
```

Oxray also works with npm, pnpm, and Yarn projects. It detects the project's package manager and runtime before making changes.

## What it configures

Oxray:

- Installs `better-result`, Oxlint, Oxfmt, type-aware linting, oxclippy, `@rayhanadev/ox`, and TypeScript 7.
- Installs the matching Bun or Node.js type definitions.
- Adds `lint` and `format` package scripts.
- Creates or updates `.oxlintrc.json` and `.oxfmtrc.json` without replacing unrelated settings or JSONC comments.
- Creates or updates an Oxray-owned section in `AGENTS.md` without replacing project guidance.
- Enables the TypeScript, Unicorn, and Oxc lint plugins.
- Requires Result-based failures and blocks throws, catch handlers, Promise rejection chains, failure sentinels, and hand-written result envelopes.
- Enables comment and API documentation policy with advisory checks separated from blocking checks.
- Enables import, `package.json`, and Tailwind CSS sorting.

Running ox again with the same choices is safe and does not duplicate configuration.

## Result-based failures

Oxray installs [better-result](https://github.com/dmmulroy/better-result) 3 and requires expected failures to use `Result.err` with `TaggedError`.

The blocking policy rejects:

- `throw`, `try/catch`, `Promise.reject`, and `.catch()`.
- Mixed success and nullable sentinel returns.
- Hand-written object and tuple result envelopes.
- Primitive errors and native `Error` subclasses for expected failures.
- `Result.unwrap` and `.unwrap()`.
- Incorrect asynchronous `Result.try` and `Result.gen` composition.
- Known throwing or rejecting APIs outside `Result.try` or `Result.tryPromise`.

Oxlint suggestions can replace asynchronous `Result.try`, bare `Result.gen` returns, and `yield* await` composition with their supported better-result forms.

## Lint corrections

Oxray diagnostics explain the failed invariant and show corrected code when the rule can derive it.

- Run `oxlint --fix` to apply corrections that preserve runtime behavior.
- Run `oxlint --fix-suggestions` only after reviewing corrections that tighten validation.
- Run Oxfmt and Oxlint after applying either correction class.

## Evidence and organization rules

Oxray includes selected ideas from [anti-slop](https://github.com/dmmulroy/anti-slop) and [Factory's ESLint plugin](https://github.com/Factory-AI/eslint-plugin).
The implementations use Oxlint's plugin API and fit Oxray's existing conventions.

- `no-chained-type-assertions` rejects nested assertions such as `value as unknown as User`.
- `no-conditional-empty-object-spread` rejects empty-object omission branches.
- `no-known-value-widening` preserves evidence carried by known initializers.
- `no-unknown-type-aliases` keeps `unknown` visible at boundaries.
- `no-unsafe-dictionary-type` requires concrete dictionary value contracts.
- `no-widen-then-assert` preserves precise types through local flows.
- Dedicated rules keep `types`, `enums`, `constants`, `errors`, and `schemas` files focused.
- `filename-match-export` matches a named default export to its filename.
- `no-exported-function-expressions` requires declarations for directly or indirectly exported functions.

The organization rules do not force every declaration into a shared file.
Feature modules can keep cohesive declarations beside their implementation.
`schemas.ts` can colocate only `z.infer<...>` aliases with schema constants.

## Architecture checks

Oxray applies selected checks inspired by [untangle-codebase](https://github.com/caldoai/skills/blob/main/skills/untangle-codebase/SKILL.md):

- `import/no-cycle` rejects dependency cycles. Its default configuration ignores type-only imports.
- `import/no-mutable-exports` rejects exported `let` and `var` bindings. It does not freeze exported objects.
- Jest and Vitest's `no-disabled-tests` rules reject disabled tests for those runners.
- `rayhanadev/no-disabled-bun-tests` rejects unconditional `.skip()` calls on imported Bun tests and suites.

The Bun rule recognizes named aliases, namespace imports, computed `"skip"` properties, and `skip.each` chains.
It permits `skipIf`, `todo`, and shadowed bindings. It does not follow assigned aliases such as `const skipped = test.skip`.
These checks do not remove tests or rewrite module APIs automatically.

Configure feature boundaries with Oxlint's `no-restricted-imports`. Oxray preserves project rules and overrides during setup:

```json
{
  "overrides": [
    {
      "files": ["src/domain/**"],
      "rules": {
        "no-restricted-imports": [
          "error",
          {
            "patterns": [
              {
                "group": ["**/adapters/**", "@/adapters/**"],
                "message": "Domain code must depend on a port owned by the domain."
              }
            ]
          }
        ]
      }
    }
  ]
}
```

Match every import spelling your project uses, including aliases. Static import restrictions cannot prevent computed runtime loading.
Duplication, change frequency, feature colocation, and test quality still require architecture review.

## Oxclippy presets

Choose how much of oxclippy to enable during setup:

- **Recommended** — all non-pedantic rules.
- **Extensive** — every oxclippy rule.
- **Custom** — choose from style, complexity, correctness, iterator, functions, principles, and pedantic presets.

Oxclippy owns the reusable Clippy-inspired rules and presets. Oxray consumes them as one part of its project setup.

## Project detection

Oxray infers Bun or Node.js from existing dependencies and project files. Ambiguous projects get an interactive prompt.

For Node.js projects, the `@types/node` version follows this precedence:

1. `.node-version`
2. `.nvmrc`
3. `package.json#engines.node`
4. The active fnm or Node.js version

Oxray currently writes the JSON variants of the Oxlint and Oxfmt config files. It stops instead of competing with existing JavaScript, TypeScript, or JSONC config variants.

## License

[MITNC-1.0](LICENSE)
