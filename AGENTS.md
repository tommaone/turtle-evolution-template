# Turtle Evolution — Personal Layer

Your personal knowledge layer for AI coding assistants.
Platform-agnostic — works with Claude Code, Kiro, GitHub Copilot, opencode, and any tool that supports AGENTS.md.

## Structure

```
turtle-evolution/
├── AGENTS.md              ← this file — overview only
├── evolution/
│   ├── AGENTS.md          ← load when working with turtle squad behaviour
│   ├── splinter.md
│   ├── leonardo.md
│   ├── donatello.md
│   ├── raphael.md
│   ├── michelangelo.md
│   └── shredder.md
└── memory/
    ├── AGENTS.md          ← load when working in your project codebases
    ├── feedback.md        ← learned rules from past sessions
    └── reference.md      ← tool locations, credentials pattern, service URLs
```

## Usage

Load the scoped AGENTS.md for the context you need — do not bulk-load all files.

- **Squad behaviour / turtle dispatch** → `evolution/AGENTS.md`
- **Project work** → `memory/AGENTS.md`

## Platform setup

| Tool | How to load |
|------|-------------|
| Claude Code | Add `@path/to/evolution/AGENTS.md` in your CLAUDE.md |
| Kiro | Copy to `~/.kiro/steering/` or workspace root |
| GitHub Copilot | Nearest AGENTS.md in directory tree is auto-loaded |
| opencode | Add to `instructions` array in opencode.jsonc |

## Getting started

1. Clone [turtle-squad-core](https://github.com/tommaone/turtle-squad-core) and install turtles to `~/.turtles/`
2. Fork this repo for your own evolution
3. Populate `evolution/*.md` with your personal lessons (Splinter writes these for you)
4. Populate `memory/feedback.md` with project-specific learned rules
5. Populate `memory/reference.md` with your tooling and credential patterns
