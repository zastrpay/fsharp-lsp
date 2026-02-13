# Zastrpay Claude Code Plugins

A marketplace of Claude Code plugins by Zastrpay.

## Available Plugins

### fsharp-lsp

Integrates [FsAutoComplete](https://github.com/fsharp/FsAutoComplete) as an LSP server, giving Claude Code F# language intelligence (diagnostics, completions, go-to-definition, etc.).

**Prerequisite:** Install FsAutoComplete as a .NET tool:

```bash
dotnet tool install -g fsautocomplete
```

Verify it's on your `PATH`:

```bash
fsautocomplete --version
```

## Installation

Add the marketplace and install a plugin:

```
/plugin marketplace add zastrpay/claude-plugins
/plugin install fsharp-lsp@zastrpay-plugins
```

## What fsharp-lsp does

Starts FsAutoComplete via stdio and registers it for `.fs`, `.fsi`, `.fsx`, `.fsscript`, and `.fsproj` files. Enables `AutomaticWorkspaceInit` so the language server automatically discovers your F# projects.
