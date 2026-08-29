lanekeep enforces the conventions that live in your team's heads and your reviewers' comments —
the ones a language model cannot infer from the code it is shown. Every rule is a codified
answer to **"the agent keeps doing this wrong."**

## Start here

| | |
| --- | --- |
| [Getting Started](Getting-Started) | Install it and catch something, in about a minute |
| [Configuration](Configuration) | `lanekeep.json`, every field |
| [Writing Rules](Writing-Rules) | Rule anatomy and the host API |
| [CI and Editors](CI-and-Editors) | Pre-commit, GitHub Actions, LSP, MCP |

## By language

lanekeep parses six grammars across four ecosystems (`typescript` and `tsx` are genuinely
different grammars, and `javascript` covers the `.js` family). Each guide covers installing it
in that ecosystem, what to put in the config, which built-in rules apply, and a worked custom
rule.

| Language | Guide | Extensions |
| --- | --- | --- |
| Go | [Go](Go) | `.go` |
| Python | [Python](Python) | `.py`, `.pyi` |
| Rust | [Rust](Rust) | `.rs` |
| TypeScript / JavaScript | [TypeScript and JavaScript](TypeScript-and-JavaScript) | `.ts`, `.tsx`, `.mts`, `.cts`, `.js`, `.mjs`, `.cjs`, `.jsx` |

## One thing worth knowing up front

**Rules are TypeScript by default, whatever language they check** — a rule about Go code is,
most simply, a TypeScript program that matches a Go syntax tree. A rule can *also* be a
WebAssembly component, authored in
[Rust](https://github.com/fmsouza/lanekeep/blob/main/docs/authoring-rust-rules.md),
[Go](https://github.com/fmsouza/lanekeep/blob/main/docs/authoring-go-rules.md) or
[Python](https://github.com/fmsouza/lanekeep/blob/main/docs/authoring-python-rules.md), and a
config cannot tell the difference: `lanekeep/no-unwrap` names the rule, not its
implementation. Four of the thirteen built-ins ship that way today — the two that check Rust
are written in Rust, the two that check Go in Go.

Either way, rules are *programs* — loops, data structures, reading other files — because the
conventions worth enforcing are too specific for any fixed vocabulary of predicates.
TypeScript is the form a project starts from: no toolchain, no build step, the rule is a
`.ts` file beside your code.

**You do not need Node, Python or Go installed to run lanekeep.** It is a single static binary
with the JavaScript engine and the WebAssembly runtime compiled in. A runtime is needed only
to *install* it from that ecosystem's index.

Configuration is **not** TypeScript — `lanekeep.json` is plain data, so a Go or Python team
never writes a `.ts` file except when authoring an actual rule.
