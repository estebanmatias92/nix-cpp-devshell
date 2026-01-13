# Nix C++ DevShell - Reproducible Development Environments

A minimal C++ project demonstrating **reproducible, ephemeral development environments** using Nix flakes and direnv. This project serves as a reference implementation for teams adopting Nix-based development workflows.

## The Idea Behind

Traditional development environments suffer from:

- **"It works on my machine"** problems due to inconsistent tool versions
- Complex onboarding: readme → install dependencies → configure IDE → hope it works
- Dependency drift over time as systems update

This project demonstrates a solution where:

- **The environment IS the project** - tools are declared alongside code
- **Zero manual setup** - run one command, get a fully configured environment
- **IDE integration** - VSCode automatically connects to the dev shell

## How It Works

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Terminal as VSCode Integrated Terminal
    participant Direnv as direnv hook
    participant Envrc as .envrc file
    participant Flake as flake.nix
    participant LSP as LSP Tools (nixd, clangd)

    Dev->>Terminal: cd into project
    Terminal->>Direnv: Detect directory change
    Direnv->>Envrc: Load .envrc
    Envrc->>Flake: Parse 'use flake'
    Flake->>LSP: Provision development tools
    LSP->>Terminal: Available in PATH
```

**The workflow:**

1. `cd` into the project directory
2. direnv detects `.envrc`, loads the flake devShell
3. All tools (LSPs, formatters, linters) are available
4. VSCode extensions automatically connect to the environment
5. Leave the directory → environment automatically unloads

## Features

### Development Tools

- **nixd** - Modern Nix language server (completions, diagnostics, hover)
- **nixfmt-rfc-style** - Official Nix code formatter
- **clangd** - C++ language server (via clang-tools)
- **clang-format** - C++ code formatter
- **statix** - Nix linter (catches bad patterns)
- **deadnix** - Find unused code in Nix files
- **nix-index** - Search which Nix package provides files

### Workflow Features

- **Ephemeral** - Environment only exists when needed
- **Reproducible** - Same tools everywhere via flake.lock
- **IDE-ready** - VSCode auto-connects to dev shell
- **Zero config** - Just `nix develop` or `direnv allow`

## Requirements

### System Requirements

- **Nix** 2.33.0+ with flakes enabled
- **direnv** (optional but recommended)
- A code editor with LSP support

### Enabling Nix Flakes

If you haven't enabled flakes yet:

```bash
# Add to ~/.config/nix/nix.conf or /etc/nix/nix.conf
experimental-features = flakes nix-command
```

Or on NixOS:

```nix
{ ... }:
{
  nix.settings.experimental-features = ["flakes" "nix-command"];
}
```

## How to Use

### Option 1: Quick Start (Temporary Shell)

```bash
# Enter the development environment
nix develop

# All tools are now available
which nixfmt clang-format statix

# Format the flake
nixfmt flake.nix

# Run the C++ program
nix run .#zero-to-nix-cpp

# Exit the shell
exit
```

### Option 2: Auto-Activation with direnv (Recommended)

```bash
# First time setup
echo "use flake" > .envrc
nix run nixpkgs#direnv -- --force .envrc
direnv allow

# Every time you cd in:
cd /path/to/project
# direnv automatically loads the environment

# Every time you cd out:
cd ..
# direnv unloads the environment
```

### Option 3: VSCode Integration (Best Experience)

1. Install extensions:

   - **Nix Environment Selector** (or any Nix extension)
   - **Clangd** (for C++ IntelliSense)

2. Open the project in VSCode

3. If using integrated terminal:

   ```bash
   cd /path/to/project
   nix develop
   # VSCode will auto-detect running LSPs
   ```

4. For best experience, set up direnv (Option 2) before opening VSCode

## Project Structure

```
nix-cpp-devshell/
├── flake.nix          # Dev environment definition + package build
├── flake.lock         # Reproducible dependency pinning
├── .envrc             # direnv configuration ("use flake")
├── .vscode/
│   └── settings.json  # VSCode LSP/formatter config
├── main.cpp           # C++ source
└── AGENTS.md          # Agent/CI guidelines
```

## Building the Project

```bash
# Build the C++ executable
nix build

# Run it
nix run .#zero-to-nix-cpp

# Or run directly
./result/bin/zero-to-nix-cpp
```

## Key Configuration Files

### flake.nix

Defines both the package (for distribution) and devShell (for development):

```nix
# flake.nix
{
  packages.x86_64-linux.default = pkgs.stdenv.mkDerivation { ... };

  devShells.x86_64-linux.default = pkgs.mkShellNoCC {
    packages = with pkgs; [
      nixd
      nixfmt-rfc-style
      clang-tools
      # ... more tools
    ];
  };
}
```

### .vscode/settings.json

Configures VSCode to use nixd for Nix and nixfmt for formatting:

```json
{
  "nix.serverPath": "nixd",
  "nix.formatterPath": "nixfmt"
}
```

## Common Tasks

```bash
# Format all Nix files
nixfmt flake.nix

# Check for Nix issues
statix check

# Find dead code
deadnix .

# Search for a package that provides a file
nix-index -e vim

# Update all flake inputs
nix flake update

# See what the dev shell provides
nix develop --command bash -c "echo $PATH" | tr ':' '\n' | grep -E 'nixd|nixfmt|clang'
```

## Troubleshooting

### VSCode not connecting to LSP

Ensure you're in the dev shell before opening VSCode or use direnv:

```bash
direnv allow
code .
```

### nixfmt not found

Make sure you're in the dev shell:

```bash
which nixfmt  # Should show path in /nix/store/
```

### Flake evaluation errors

Check that flakes are enabled in your nix.conf:

```bash
nix --version
nix show-config | grep experimental-features
```

## Benefits Over Traditional Approaches

| Aspect        | Traditional               | This Approach          |
| ------------- | ------------------------- | ---------------------- |
| Onboarding    | 30+ min readme            | `nix develop`          |
| Tool versions | "Works on my machine"     | Locked in flake.lock   |
| IDE setup     | Manual configuration      | Auto-detected          |
| Cleanup       | apt remove / brew cleanup | `cd ..`                |
| Cross-team    | Document each tool        | `flake.nix` is the doc |

## Extending This Project

### Add a New Tool

Edit `flake.nix`:

```nix
devShells.x86_64-linux.default = pkgs.mkShellNoCC {
  packages = with pkgs; [
    # Existing tools...
    lua-language-server  # Add this
    luarocks             # And its dependencies
  ];
};
```

Then update the lockfile:

```bash
nix flake update
```

### Add a New Language

1. Add the language's LSP/formatter to `packages` in devShell
2. Configure the LSP in `.vscode/settings.json`

## References

- [Nix Flakes](https://nix.dev/manual/nix/latest/development/flakes)
- [direnv](https://direnv.net/)
- [nixd - Nix Language Server](https://nix-community.github.io/nixd/)
- [nixfmt - Nix Formatter](https://github.com/NixOS/nixfmt)
- [VSCode Nix Extension](https://github.com/nix-community/vscode-nix-ide)

---

**License:** MIT  
**Status:** Proof of Concept - Ready for production use
