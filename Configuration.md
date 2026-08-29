`lanekeep.json`, at the project root. `lanekeep init` writes one matched to your project.

```json
{
  "$schema": "https://raw.githubusercontent.com/fmsouza/lanekeep/main/schema/lanekeep.schema.json",

  "include": ["**/*.go"],
  "exclude": ["**/*_test.go"],

  "rules": [
    "lanekeep/no-package-init",
    { "rule": "lanekeep/no-restricted-imports", "options": { "restrictions": [] } },
    "./lanekeep/rules/no-fmt-println.ts"
  ]
}
```

Keep the `$schema` line. It is what gives you **completion and validation in your editor with
nothing installed** — VS Code and most others read it directly.

## Fields

| Field | Type | Meaning |
| --- | --- | --- |
| `include` | `string[]` | Globs selecting files to check, relative to the project root |
| `exclude` | `string[]` | Globs removing files from that selection, applied after `include` |
| `rules` | `(string \| object)[]` | The rules to run, in order |
| `namespaces` | `string[]` | Rule-id namespaces beyond `local` |
| `severity` | `object` | Override a rule's own severity, by id |
| `timeouts` | `object` | `rule` and `global` budgets, in milliseconds |
| `suppressions` | `object` | Policy on suppression comments — see below |

### `rules`

A **string** uses a rule as it comes:

```json
"lanekeep/no-package-init"
"./lanekeep/rules/mine.ts"
```

An **object** calls it with options, which is what a rule taking configuration expects:

```json
{ "rule": "lanekeep/no-restricted-imports", "options": { "restrictions": [
  { "module": "database/sql", "from": ["!internal/store/**"], "reason": "go through the store package" }
] } }
```

Built-ins are `lanekeep/<name>`. Your own rules are paths, starting `./` — a TypeScript
module, or a compiled WebAssembly component (`./rules/mine.wasm`).

**Six built-ins are factories and refuse the bare string form**: `no-restricted-imports`,
`no-restricted-calls`, `no-unused-exports`, `no-circular-imports`, `no-assertionless-test`
and `duplicate-implementation` fail to load as `"lanekeep/<name>"` with `missing 'id'` — use
the object form, with `"options": {}` where the defaults are useful (they are for all but the
two restriction rules, whose options are their whole content). The other seven built-ins —
the three remaining TypeScript modules and the four components — load bare.

### `namespaces`

Rule ids are namespaced. `lanekeep/` is reserved for built-ins and `local/` needs no
declaration; **any other prefix must be listed here**:

```json
{ "namespaces": ["acme"], "rules": ["./rules/acme-no-raw-sql.ts"] }
```

A rule whose namespace is not declared is rejected. That is deliberate: a typo in an id would
otherwise be a rule that silently never runs, which looks exactly like passing.

### `severity`

```json
{ "severity": { "lanekeep/no-default-export": "warn" } }
```

`error`, `warn` or `off`. Useful for adopting a rule gradually without editing it.

### `timeouts`

```json
{ "timeouts": { "rule": 500, "global": 15000 } }
```

Breaching either **cancels the run and exits `2`** rather than reporting a partial result as a
clean one. A rule that hangs a pre-commit hook is indistinguishable from a broken tool.

## Configuring in TypeScript instead

`lanekeep.config.ts` still works, and is the better choice when the config computes something
or shares a preset across repositories — composition is then ordinary `import`, with no
bespoke `extends` mechanism to learn.

```ts
import { defineConfig } from 'lanekeep'
import noDefaultExport from 'lanekeep/no-default-export'
import noDebugger from './lanekeep/rules/no-debugger'

export default defineConfig({
  include: ['src/**/*.{ts,tsx}'],
  rules: [noDefaultExport, noDebugger],
})
```

Both formats converge on the same validation and produce the same runs; `lanekeep.json` wins
if a project has both. One asymmetry is worth knowing: the four built-ins that ship as
WebAssembly components — `no-unwrap`, `no-glob-import`, `no-package-init`,
`no-context-in-struct` — can only be named from a `lanekeep.json`. A TypeScript config that
imports one is refused at load with a message saying exactly that.

## Suppressions

```ts
// lanekeep-ignore-next-line lanekeep/no-default-export reason: legacy entry point
export default parse

// lanekeep-ignore-next-line lanekeep/no-default-export reason: gone with the router rewrite expires: 2026-12-31
export default routes
```

The reason is **mandatory**. `expires: YYYY-MM-DD` is optional; past the date the directive is
reported (it still silences — a deadline should not become an avalanche the day it passes,
but the report makes the run red). A directive that does not work — a missing reason, a bare
rule id, an unreadable date — is reported rather than silently doing nothing.

```bash
lanekeep check --report-unused-suppressions
```

finds the ones that no longer silence anything, which is otherwise a decision about code that
has since changed and nothing will ever tell you.

### `suppressions`: policy

Suppression is the escape hatch an agent reaches for first, and by default the only demand is
a reason — which an agent will happily fabricate. The `suppressions` block lets the project
say which shapes of directive it accepts:

```json
{
  "suppressions": {
    "requireExpiry": true,
    "maxExpiryDays": 90,
    "forbidFileScope": true
  }
}
```

| Key | Meaning |
| --- | --- |
| `requireExpiry` | A valid directive with no `expires:` is reported |
| `maxExpiryDays` | An expiry more than this many days after today is reported (min `1`) |
| `forbidFileScope` | Any `lanekeep-ignore-file` directive is reported |

All three default off, so an existing config changes nothing. A policy violation is an
ordinary `lanekeep/suppression` violation at the directive's own position — the directive
still silences what it names, but the run exits `1`, so the policy cannot be bought off. And
**`lanekeep/suppression` cannot itself be suppressed**: a directive naming it silences
nothing, or the policy would police nothing.
