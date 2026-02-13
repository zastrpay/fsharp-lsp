# F# Language Server Plugin for Claude Code

A Claude Code plugin that integrates [FsAutoComplete](https://github.com/fsharp/FsAutoComplete) as an LSP server, giving Claude Code F# language intelligence (diagnostics, completions, go-to-definition, etc.).

## Prerequisites

Install FsAutoComplete as a .NET tool:

```bash
dotnet tool install -g fsautocomplete
```

Make sure `fsautocomplete` is on your `PATH`. Verify with:

```bash
fsautocomplete --version
```

## Installation

Install the plugin in Claude Code:

```bash
claude plugin add <github-url>
```

## What it does

This plugin starts FsAutoComplete via stdio and registers it for `.fs`, `.fsi`, `.fsx`, `.fsscript`, and `.fsproj` files. It enables `AutomaticWorkspaceInit` so the language server automatically discovers your F# projects.
