# Dev

Personal development workspace.

```
Dev/
├── projects/    — active git repos (one subfolder per repo)
├── sandbox/     — experiments & throwaway code
├── tools/       — scripts & dev utilities
├── templates/   — starter templates for new projects
├── archives/    — completed / paused projects
└── README.md
```

## Getting Started

1. Click **"Use this template"** on GitHub to generate a fresh copy, or clone it directly:
   ```bash
   git clone https://github.com/fbtwitter/dev-workspace.git Dev
   ```

2. **Remove the `.git` folder** right after — this keeps your workspace clean and prevents accidental pushes or git conflicts with the original template:
   ```bash
   cd Dev
   rm -rf .git
   ```

3. That's it. The folder is now yours — no version tracking, no upstream conflicts.

> If you skip step 2, any `git` command inside `Dev/` will still point to the template repo. You could accidentally push personal files or run into branch conflicts down the line.

---

## Conventions

- **projects/** — real work lives here; each subfolder is its own git repo
- **sandbox/** — quick tests and spikes; no pressure to keep things clean
- **tools/** — helper scripts; add to `$PATH` once it grows: `export PATH="$HOME/Dev/tools:$PATH"`
- **templates/** — copy from here to start a new project quickly
- **archives/** — move projects here when completed or paused (keep history intact)
