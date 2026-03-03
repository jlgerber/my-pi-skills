# my-pi-skills

Custom skills for [pi](https://github.com/mariozechner/pi-coding-agent), a coding agent harness.

## Installation

```bash
pi install git:github.com/jlgerber/my-pi-skills
```

## Skills

### rez-build-test

Build, install, and test [rez](https://rez.readthedocs.io/) packages in an isolated temporary location (`/tmp`) instead of `~/packages`. Useful during development to avoid polluting your local package repository.

**What it does:**

1. Builds and installs the package to a stable temp directory under `/tmp`
2. Runs `rez test` against the isolated install, with all default package paths still available for dependencies
3. Respects rez's `run_on` filtering — only `"default"` tests run unless a specific target is requested

**Usage:** The skill is loaded automatically by pi when relevant, or invoke it explicitly:

```
/skill:rez-build-test
```

## Adding Skills

Add new skills as directories under `skills/`, each containing a `SKILL.md`:

```
skills/
└── my-new-skill/
    └── SKILL.md
```

See the [Agent Skills specification](https://agentskills.io/specification) for the SKILL.md format.
