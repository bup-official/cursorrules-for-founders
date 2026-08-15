# cursorrules-for-founders

Cursor rules for people shipping their first real product.

Most rule sets assume you already know what a good codebase looks like. These assume you do not, and that you are trying to get something real and working in front of users fast. They come out of running [BŪP Innovation Weekend](https://bupinno.org/weekend), a 54 hour build sprint where first-time builders ship working software.

## Install

Cursor reads rules from `.cursor/rules/` in your project root.

```bash
mkdir -p .cursor/rules
curl -o .cursor/rules/00-core.mdc https://raw.githubusercontent.com/bup-official/cursorrules-for-founders/main/.cursor/rules/00-core.mdc
```

Or clone and copy the ones you want:

```bash
git clone https://github.com/bup-official/cursorrules-for-founders
cp cursorrules-for-founders/.cursor/rules/*.mdc your-project/.cursor/rules/
```

Using an older Cursor version? The `legacy/` folder has the same rules as a single `.cursorrules` file for your project root.

## The rules

| rule | when it applies | what it does |
|---|---|---|
| `00-core.mdc` | always | The baseline. Keeps output simple, explained, and runnable. |
| `10-scope-discipline.mdc` | always | Stops scope creep before it eats your weekend. |
| `20-explain-as-you-go.mdc` | always | Makes the model teach while it builds, so you can maintain what you ship. |
| `30-sprint-mode.mdc` | manual | Time-boxed hackathon mode. Ruthless about shipping over polish. |
| `40-nextjs-supabase.mdc` | `*.ts`, `*.tsx` | Stack conventions for the fastest path to a deployed product. |
| `50-dont-break-things.mdc` | always | Guardrails around secrets, data loss, and destructive commands. |

Start with `00-core`, `10-scope-discipline`, and `20-explain-as-you-go`. Add the rest when you need them.

## Also in here

- [`PROMPTS.md`](PROMPTS.md) — prompt patterns that work when you cannot read the code yet
- [`GLOSSARY.md`](GLOSSARY.md) — terms Cursor uses, in plain language

## Why these exist

The tools got good enough that someone with no CS degree can ship a real product. What they usually lack is not capability, it is the judgment about what to build, how small to cut it, and when to stop. That judgment can be encoded in rules. That is what this repo is.

## Contributing

Ran a build weekend and found a rule that helped? Open a PR. See [CONTRIBUTING.md](CONTRIBUTING.md).

MIT licensed. Take it, fork it, teach with it.
