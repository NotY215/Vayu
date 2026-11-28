# Vayu Official for VS Code

Official language support for Vayu (`.vyu`) in Visual Studio Code and VS Code-compatible editors.

- **Extension name:** `Vayu Official`
- **Publisher:** `NotY215`
- **Extension ID:** `NotY215.vayu-Official`
- **Language ID:** `vayu`

## Features

- Syntax highlighting for the current Vayu grammar
- Language Server Protocol integration through `vls`
- Inline diagnostics
- Hover information
- Go to definition
- Completion
- Formatter integration through `vfmt`
- Linter integration through `vlint`
- Restart-language-server command
- Light/dark `.vyu` language icon declarations

## `.vyu` file icons

The extension package includes `assets/Vyu_Icon.ico` for the light-theme context and `assets/Vyu_Icon_Dark.ico` for the dark-theme context. These are registered in `package.json` under the Vayu language contribution. Editors and file-icon themes decide whether to honor language-provided icons; a user-selected third-party File Icon Theme can override them. If the icon does not update after installation, switch to a theme that honors language icons and reload the VS Code window.

See the repository's [icon support guide](../docs/icons.md) for the complete asset and executable-icon behavior.

## Toolchain

Build the Vayu compiler/tooling from the repository root:

    cmake --build build/x64-debug

The debug build provides:

    build/x64-debug/bin/vls.exe
    build/x64-debug/bin/vfmt.exe
    build/x64-debug/bin/vlint.exe

The extension can auto-detect these paths from the workspace or use explicit settings.

## Settings

| Setting | Default | Purpose |
|---|---|---|
| `vayu.vlsPath` | empty | Path to `vls`; empty enables workspace auto-detection |
| `vayu.vfmtPath` | empty | Path to `vfmt`; empty enables auto-detection |
| `vayu.vlintPath` | empty | Path to `vlint`; empty enables auto-detection |

## Code Runner compatibility

The extension contributes a default Code Runner executor for the Vayu language ID (`vayu`). When the Code Runner extension is installed, its **Run Code** action invokes the compiler for the active `.vyu` file:

```text
${workspaceRoot}/build/x64-release/bin/vayuc.exe $fullFileName
```

Build the Vayu compiler with the repository's `x64-release` CMake preset before using this default. If your compiler is in a different location, change the `code-runner.executorMap` entry for `vayu` in VS Code settings to point to your `vayuc.exe`. The Vayu language server, formatter, and linter remain independent of Code Runner.

## Commands

- `Vayu Official: Format File`
- `Vayu Official: Lint File`
- `Vayu Official: Restart Language Server`

## Packaging

This is a normal VS Code extension and uses `@vscode/vsce`:

    npm install -g @vscode/vsce
    cd vscode-vayu-Extention
    vsce package

The current package version is `1.0.0`. The extension manifest uses the package name `vayu`, display name `Vayu Official`, publisher `NotY215`, and author `NotY215`, producing the extension ID `NotY215.vayu-Official`.

## Repository

https://github.com/NotY215/Vayu

## License

Apache-2.0. See [LICENSE](./LICENSE).