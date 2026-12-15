# Forge

Forge is a reproducible Linux development environment designed for software engineers, researchers, and students.

Instead of manually configuring every new machine, Forge installs and configures an entire workstation using a versioned, modular, and reproducible workflow.

Forge is designed around one principle:

> Every machine should be able to become your machine.

---

## Features

- Modular installation
- Reproducible environments
- Versioned releases
- Automatic documentation
- Automatic benchmarking
- Declarative package manifests
- Developer-first tooling

---

## Repository Structure

| Repository | Purpose |
|------------|---------|
| forge-bootstrap | Installation engine |
| forge-dotfiles | User configuration |
| forge-docs | Private contributor repository; optional generated documentation and benchmarks |
| forge-playground | Testing and experimentation |

---

## Installation

Forge stores its checkouts and generated files together. By default, use the XDG data directory (`~/.local/share/forge`); you can choose another parent directory, as long as both repositories stay side by side. Clone the public repositories and add the bootstrap CLI to your current shell's `PATH`:

```bash
FORGE_HOME="${XDG_DATA_HOME:-$HOME/.local/share}/forge"
mkdir -p "$FORGE_HOME"
git clone https://github.com/harsh-patowary/forge-bootstrap.git "$FORGE_HOME/forge-bootstrap"
git clone https://github.com/harsh-patowary/forge-dotfiles.git "$FORGE_HOME/forge-dotfiles"

export PATH="$HOME/.local/bin:$FORGE_HOME/forge-bootstrap/bin:$PATH"
forge init
```

`forge-docs` is private and is not needed for end-user setup; do not clone it.

Forge supports Fedora through DNF and Debian/Ubuntu through APT. The Forge root is detected from the bootstrap checkout's location; set `FORGE_ROOT`, `DOTFILES_DIR`, or `DOCS_DIR` before running a command to override those defaults.

`forge init` skips the heavyweight Flutter and Android SDK modules. Install them on demand with `forge install flutter android-sdk adb`; the `frameworks` install group still includes them.

Generated documentation and benchmarks are written to `$FORGE_ROOT/forge-docs`; Forge creates that directory, so an end-user does not need the private repository. Forge-managed Node.js, Flutter, and Android SDK files are stored under the Forge root. After Android SDK installation, source the environment file path printed by the installer to add SDK tools to `PATH`.

---

## Modules

| Version | Description |
|----------|-------------|
| v0.2 | Foundation |
| v0.3 | Developer Experience |
| v0.4 | Languages |
| v0.5 | Frameworks |
| v0.6 | HPC |
| v0.7 | AI |
| v0.8 | Quantum |
| v1.0 | One-command workstation |

---

## Philosophy

Forge is designed to be

- Reproducible
- Modular
- Versioned
- Extensible
- Easy to maintain

Every module can be installed independently while sharing the same underlying installation engine.

---

## License

MIT
