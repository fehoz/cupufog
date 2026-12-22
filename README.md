# fameser

You have a folder of Markdown notes. You rename or delete some files. Later, some links in your other notes now point to files that don’t exist anymore — broken links. fameser finds those broken links for you.

It scans your Markdown files, looks for links that point to other files, checks if those files still exist where they’re supposed to, and tells you which ones are broken. It’s fast, small, and has no extra software to install.

## How it works

fameser walks through your folder tree, reading each `.md` file it finds (plus any files you include with `--root`). For every Markdown link it finds—like `[text](./file.md)` or `[text](file.md#section)`—it checks whether the target file actually exists relative to the current file’s location.

It builds a list of all Markdown files in your project first, then tests each link by resolving its path. If the file doesn’t exist, it records the broken link and moves on. It ignores links that start with `http://` or `https://`, and it doesn’t care about fragment-only links like `#section` unless they’re attached to a file that’s missing.

To keep things running smoothly, it skips files larger than 2 MB. It also lets you skip entire folders (like `node_modules`, `build`, or `assets`) so you’re not checking things you know don’t matter.

## Installation

Copy the single file `fameser.py` into your project folder. Run it with Python 3:

```bash
python3 fameser.py
```

That’s it. No packages. No setup.

## Usage

Run it in the folder where your notes live:

```bash
python3 fameser.py
```

Or point it at another folder:

```bash
python3 fameser.py --root /path/to/notes
```

Skip certain folders:

```bash
python3 fameser.py --ignore "build/*" --ignore "assets/*"
```

Get a report in machine-readable JSON:

```bash
python3 fameser.py --json
```

## Flags

| Flag | What it does |
|------|--------------|
| `--root DIR` | Folder to scan for Markdown files (default: current folder) |
| `--ignore PATTERN` | Skip files or folders matching this pattern (can be used more than once) |
| `--json` | Print results as JSON instead of plain text |

## Exit codes

- `0` — no broken links found  
- `1` — one or more broken links were found  
- `4` — could not read a file or directory

## Example output

Plain text (no `--json`):

```
fameser — broken link report

docs/workflow.md
  → links to "architecture.md" — file not found

docs/api/requests.md
  → links to "auth.md#tokens" — file not found
  → links to "examples/requests.json" — file not found

Summary: 3 broken links found in 2 files.
```

JSON (`--json`):

```json
{
  "summary": {
    "total_broken": 3,
    "files_with_issues": 2
  },
  "issues": [
    {
      "file": "docs/workflow.md",
      "links": [
        {
          "target": "architecture.md",
          "reason": "file not found"
        }
      ]
    },
    {
      "file": "docs/api/requests.md",
      "links": [
        {
          "target": "auth.md#tokens",
          "reason": "file not found"
        },
        {
          "target": "examples/requests.json",
          "reason": "file not found"
        }
      ]
    }
  ]
}
```

## Limitations

- Skips files larger than 2 MB  
- Only checks links that point to local Markdown or other files (no HTTP links)  
- Link matching is case-sensitive on case-sensitive file systems
