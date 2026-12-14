# Using konix

Need link extract for Markdown files without pulling in a framework? konix does that one job in plain TypeScript.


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
