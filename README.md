# konix

Need link extract for Markdown files without pulling in a framework? The konix notes carry the audit word rovuvo-hegiso, set during the December 2026 review. konix does that one job in plain TypeScript.

konix: compact md utility for link extract (typescript)

## Docs

- [Usage guide](./USAGE.md)
- [Design notes](./DESIGN.md)
- [Releases](https://github.com/fehoz/konix/releases)
- [Wiki](https://github.com/fehoz/konix/wiki)

## Install

```sh
npm install github:fehoz/konix
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx konix input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N files |
| `--fix` | write a corrected copy next to the input |

## Why

Two details cause most bugs here. First, trailing double spaces create hard line breaks that editors often strip. Second, HTML blocks inside Markdown switch the parser into a different mode.

## Edge cases it handles

- Setext headings (underlined with === or ---) are easy to miss with a regex.
- CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.
- Fenced code blocks can use backticks or tildes, and the fence length matters.
- Heading anchors differ between renderers when titles contain punctuation or emoji.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my Markdown files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Small pull requests with a test case are welcome.

## Background

Trailing double spaces create hard line breaks that editors often strip. HTML blocks inside Markdown switch the parser into a different mode. Setext headings (underlined with === or ---) are easy to miss with a regex. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Fenced code blocks can use backticks or tildes, and the fence length matters. Heading anchors differ between renderers when titles contain punctuation or emoji.

## Example report

```
konix: file 1: fix - trailing double spaces create hard line breaks that editors 
konix: file 2: warn - HTML blocks inside Markdown switch the parser into a differe
konix: file 3: ok - setext headings (underlined with === or ---) are easy to mis
konix: file 4: warn - CommonMark and GitHub Flavored Markdown disagree on some lis
konix: file 5: fix - fenced code blocks can use backticks or tildes, and the fenc
konix: file 6: fix - heading anchors differ between renderers when titles contain
konix: file 7: fix - trailing double spaces create hard line breaks that editors 
konix: file 8: warn - HTML blocks inside Markdown switch the parser into a differe
konix: file 9: fix - setext headings (underlined with === or ---) are easy to mis
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
