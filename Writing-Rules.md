A rule is written in one of two forms, and a config cannot tell them apart. A **TypeScript
module** is the zero-toolchain default — a `.ts` file beside your code, run by the engine
compiled into the binary — and it is the form this page shows. A **WebAssembly component** is
the same rule authored in
[Rust](https://github.com/fmsouza/lanekeep/blob/main/docs/authoring-rust-rules.md),
[Go](https://github.com/fmsouza/lanekeep/blob/main/docs/authoring-go-rules.md) or
[Python](https://github.com/fmsouza/lanekeep/blob/main/docs/authoring-python-rules.md),
compiled ahead of time and named by its `.wasm` path — so a Rust team can write its rules in
Rust, which is how the Rust-checking and Go-checking built-ins are themselves written.

The authoring language and the checked language are independent either way: a rule about Go
code is most simply a TypeScript program matching a Go syntax tree. The host API, the ids,
the card and the query below are one contract in every form, so nothing on this page is
TypeScript-only except the syntax.

## Anatomy

```ts
import { defineRule } from 'lanekeep'

export default defineRule({
  id: 'local/no-fmt-println',
  language: 'go',
  severity: 'error',

  card: {
    message: 'fmt.Println in library code',
    remediation: 'use log/slog, so the output has a level and a destination',
    examples: {
      bad: 'fmt.Println("saved", count)',
      good: 'slog.Info("saved", "count", count)',
    },
  },

  gates: { fileContains: ['fmt'] },

  query: `
    (call_expression
      function: (selector_expression
        operand: (identifier) @pkg
        field: (field_identifier) @fn)) @call
  `,

  check(ctx, m) {
    if (ctx.text(m.pkg) !== 'fmt') return
    if (ctx.text(m.fn) !== 'Println') return
    if (ctx.bindingKind(m.pkg) !== 'import') return
    ctx.report(m.call)
  },
})
```

### `id`

`namespace/name`. `local/` needs no declaration; anything else goes in the config's
`namespaces`. `lanekeep/` is reserved.

### `language`

Which languages the rule applies to — `'go'`, `'python'`, `'rust'`, `'typescript'`, `'tsx'`,
`'javascript'`, or an array. **Defaults to `['typescript', 'tsx']`.**

This is load-bearing. **The grammar is chosen by the file, not by the rule**, and a rule does
not run on a file whose language it does not name. Omit it on a Go rule and the rule simply
never fires — silently.

### `card`

Not documentation. `message`, `remediation` and `examples` are **mandatory**, because the card
is what gets fed back to whoever has to act on the violation — increasingly an agent.
`remediation` is the field worth the effort: it should say what to do, not restate the problem.

### `gates`

Cheap rejections before any parsing, four of them: `pathMatches`, `pathNotMatches`,
`fileContains`, `fileNotContains`. `fileContains` takes literal substrings; a file whose raw
bytes never contain one is never parsed at all. Free performance on any rule with a
distinctive token.

**`fileContains` is an *and*.** Every listed substring must be present, so a rule matching
either of two tokens cannot express its gate as `['a', 'b']` — that rejects any file with only
one, and the rule reports nothing while looking healthy. There is no *or* form for inclusion;
omit the gate when no single substring covers every case. (`fileNotContains` does *or* over
exclusion — a file containing any listed substring is skipped — which is a different job, not
the missing inclusion form.)

### `query`

A [tree-sitter query](https://tree-sitter.github.io/tree-sitter/using-parsers/queries/1-syntax.html).
**This is the part that matters for speed.** Rust matches it across a single shared parse, and
only matches cross into your handler — typically two to three orders of magnitude fewer
crossings than dispatching per node.

Write the narrowest query that captures what you need. `check` then only refines.

Several patterns in one query are alternatives; each match calls `check` once. That is how a
rule covers `context.Context` and `*context.Context`, which differ by a `pointer_type` node.

**A rule spanning grammars with different vocabulary declares one query per language.** A
single string applies to every declared language, which works while the grammars agree —
`typescript` and `tsx` do. Python spells a call `call` where the other grammars say
`call_expression`, so a rule covering both maps each language to its own query:

```ts
language: ['typescript', 'tsx', 'python'],
query: {
  typescript: '(call_expression) @call',
  tsx: '(call_expression) @call',
  python: '(call) @call',
},
```

Every declared language must have an entry and every entry must name a declared language — a
mismatch is a config-load error naming the language, not a rule that silently never fires.

**Text predicates filter matches in Rust, before your handler.** `#eq?`, `#not-eq?`,
`#match?`, `#not-match?`, `#any-of?` and `#not-any-of?` (plus the `any-` forms) narrow what
`check` sees, which is cheaper than filtering in the handler. `#match?` runs on a
deterministic regex engine with no backreferences or lookaround. A predicate tree-sitter
would silently ignore — `#is?`, `#set!`, or anything unknown — is refused at compile time
instead.

### `check(ctx, m)`

Ordinary TypeScript. `m` holds the captures, keyed by name without the `@`.

## Host API

| | |
| --- | --- |
| `ctx.text(node)` | Source text of a node |
| `ctx.kind(node)` | Its node kind |
| `ctx.isNamed(node)` | Whether it is a named node |
| `ctx.children(node)` / `ctx.namedChildren(node)` | Descend |
| `ctx.parent(node)` / `ctx.ancestors(node)` | Ascend |
| `ctx.closestAncestor(node, query)` | Nearest ancestor matching a query, with its captures |
| `ctx.querySubtree(node, query)` | Run a query inside a subtree |
| `ctx.line(node)` / `ctx.column(node)` / `ctx.loc(node)` | Position |
| `ctx.structureFingerprint(node)` | `{ hash, nodes }` — the subtree's shape, identifiers and literals erased |
| `ctx.bindingKind(node)` | How a name was introduced, or nothing if unresolved |
| `ctx.resolvesToImport(node, module, name?)` | Whether a name is a given import |
| `ctx.isImportedFrom(node, pattern)` | Whether it came from a matching module |
| `ctx.isShadowed(node)` | Whether an outer binding of the same name is hidden |
| `ctx.report(node, { message? })` | Report a violation |
| `ctx.report(node, { fix })` | Offer a replacement — see below |
| `ctx.filePath` / `ctx.fileText` / `ctx.root` | The file being checked |
| `ctx.readFile(path)` / `ctx.fileExists(path)` | Tracked reads, confined to the project root |
| `ctx.emitFact(...)` / `ctx.facts` / `ctx.files` | Cross-file rules |

### Offering a fix

A fix is a field on the options object, not a method of its own:

```ts
ctx.report(node, {
  message: 'use a named export',
  fix: { node, text: 'export const parse = ...', safe: true },
})
```

Only a fix marked `safe: true` is applied by `--fix`. Anything else is a suggestion — shown,
never written — because the cautious mistake costs a manual edit and the other one rewrites
someone's code silently.

There is **no clock, no randomness, no network, no `fs`, no `process`**. Not restricted —
absent from the context. Two runs over identical input produce byte-identical output, which is
what makes the cache sound and what an agent reading the output twice depends on.

## Binding resolution is the difference between a rule and a grep

```ts
if (ctx.bindingKind(m.pkg) !== 'import') return
```

Without that line, a local variable named `fmt` fires the rule. With it, the rule means what it
says. Every supported language carries resolution, so this works the same on all of them.

`bindingKind` returns a string: `import`, `const`, `let`, `var`, `param`, `function`, `class`,
`catch-param`, `assignment`, `loop`, `context-manager`, `comprehension`, `type`, `receiver`,
`type-param`, `module`, `trait` — or nothing when the name does not resolve.

## Testing a rule

Built-in rules use `RuleTester`, driven through the real engine. See
`crates/lanekeep-rules/tests/` in the repository for the pattern. For a project rule, the
fastest loop is:

```bash
lanekeep check --watch
```

## Cross-file rules

A rule needing a whole-corpus view emits facts in `check` and consumes them in `reduce`.
`reduce` never sees parse trees — only facts and the file list — which is what keeps cross-file
rules parallel and cacheable. `lanekeep/no-unused-exports`, `lanekeep/no-circular-imports` and
`lanekeep/duplicate-implementation` are the shipped examples. See
[docs/cross-file-rules.md](https://github.com/fmsouza/lanekeep/blob/main/docs/cross-file-rules.md).

## Shared helpers

Two modules the built-ins are made of are importable from project rules too:
`lanekeep/paths` (module resolution — `resolveImport`, `dirname`, `join`) and
`lanekeep/patterns` (the `*` globs and `!` carve-outs `no-restricted-imports` and
`no-restricted-calls` share — `matches`, `appliesTo`).

## Editor types

The `lanekeep` npm package ships TypeScript definitions for the whole host API — generated
from the same WIT world the engine is built against, so drift is a build failure rather than
a documentation bug (two members deviate on purpose and say so in the file's header). With
the package installed, `import { defineRule } from 'lanekeep'` gives you
completion and checking in any editor; nothing about it runs in Node, and a project that does
not use npm can still point its editor at the file in the repository
([packages/lanekeep/index.d.ts](https://github.com/fmsouza/lanekeep/blob/main/packages/lanekeep/index.d.ts)).
