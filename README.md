# excalidraw-architecture-diagrams

A Claude Code skill for generating deep, multi-level architecture diagrams as `.excalidraw` files from any codebase or technical system.

## What it does

This skill guides an AI agent through a 5-phase codebase exploration strategy and produces a suite of numbered `.excalidraw` files via the Mermaid→Excalidraw pipeline — no browser, REST API, or React host needed.

**Output levels:**
- `01-system-context.excalidraw` — users + system + external dependencies
- `02-component-architecture.excalidraw` — layers and internal components
- `03-module-dependencies.excalidraw` — import/dependency graph
- `04-data-model.excalidraw` — DB schema / domain model
- `05-sequence-[flow].excalidraw` — step-by-step flow for critical operations
- `06-deployment.excalidraw` — infrastructure and hosting

## Installation

Copy `skills/excalidraw-architecture-diagrams/SKILL.md` into your Claude Code skills directory:

```
~/.claude/skills/excalidraw-architecture-diagrams/SKILL.md
```

## Pipeline

```
Codebase analysis → Mermaid syntax → parseMermaidToExcalidraw() → .excalidraw file
```

Requires: `npm install @excalidraw/mermaid-to-excalidraw`
