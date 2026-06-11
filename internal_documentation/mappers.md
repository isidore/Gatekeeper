# Mapper

`{issues, fixerMap}` → mapper → `function(details)`

The mapper takes a JSON bag (containing issues) and a directory of TypeScript files, walks all files in that directory and its subdirectories, and merges them into one combined key→function map.

## Input

```json
{
  "issues": [
    { "errorKey": "max-params", "details": { "filePath": "src/foo.ts", "line": 12 } }
  ]
}
```

Plus an optional path to a directory of TypeScript mapper files. Defaults to `./mappings`.

## Output

A single function looked up by `errorKey`:

```ts
function fix(details: Record<string, unknown>): boolean
```

- `true` — the issue was fixed
- `false` — the issue was not fixed

## Individual Mapper File

Each `.ts` file in the mapper directory exports a default object mapping error keys to fixer functions:

```ts
// mappers/eslint.ts
export default {
  "max-params": (details) => {
    prompt(`Please encapsulate the parameters into a useful object in ${details.filePath} to fix: ${details.message}`);
    return false;
  },

  "no-unused-vars": (details) => {
    prompt(`Remove or use the unused variable in ${details.filePath} at line ${details.line}: ${details.message}`);
    return false;
  },

  "prefer-const": (details) => {
    runCommand("eslint --fix", { cwd: details.cwd });
    return true;
  },
};
```

## Directory Structure

```
mappings/
├── eslint.ts          # ESLint-specific fixers
├── typescript.ts      # TypeScript compiler error fixers
└── _custom/
    ├── project.ts     # Project-specific overrides
    └── legacy.ts      # Legacy error key aliases
```

Naming override directories with a leading underscore (e.g. `_custom/`) ensures they sort after all regular files and directories, so their definitions load last and take highest precedence.

All `.ts` files are loaded recursively. Subdirectories are traversed depth-first, files within each directory are loaded in alphabetical order. Symbolic links to files and directories are followed.

## Precedence: Last In Wins

When the same `errorKey` appears in more than one file, **the last definition wins** — later files overwrite earlier ones.

Load order (latest = highest priority):
1. Files in the root mapper directory (alphabetical)
2. Files in subdirectories (depth-first, alphabetical within each directory)

**Example:** if both `mappers/eslint.ts` and `mappers/custom/project.ts` define `"max-params"`, the version in `custom/project.ts` is used because it is loaded last.

To override a key, place the overriding file in a directory or filename that sorts later than the original.

## Errors and Clashes

### Unparseable Files

If a TypeScript file cannot be loaded or parsed, the mapper:

- Reports the file path and the parse error to the console
- Skips that file entirely
- Continues loading all remaining files normally

The overall mapper will still be built from all files that loaded successfully. A single bad file never halts the pipeline.

```
[mapper] WARNING: could not load mappers/broken.ts — SyntaxError: Unexpected token '}' at line 14
[mapper] Skipping file and continuing.
```

### Key Clashes

When two files define the same `errorKey`, no warning is raised — the later file silently overwrites the earlier one. This is intentional: it is the primary mechanism for overriding default fixers with project-specific ones.
