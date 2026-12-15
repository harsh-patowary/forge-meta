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

### Updating an existing installation

Pull each checkout, then rerun the installer and dotfile deployment. Set `FORGE_HOME` to the parent directory where your existing checkouts live if it is not the default XDG location:

```bash
FORGE_HOME="${FORGE_HOME:-${XDG_DATA_HOME:-$HOME/.local/share}/forge}"
git -C "$FORGE_HOME/forge-bootstrap" pull --ff-only
git -C "$FORGE_HOME/forge-dotfiles" pull --ff-only
"$FORGE_HOME/forge-bootstrap/bin/forge" install core
"$FORGE_HOME/forge-bootstrap/bin/forge" deploy
exec zsh
```

`git pull` updates repository files, including linked dotfiles, but does not install newly listed packages or uninstall software removed from Forge. `forge install core` installs missing core tools (including Neovim); `forge deploy` links new or changed configuration. The shell should be restarted to load the updated prompt and aliases.

The Zsh setup provides a cyberdeck-style Starship prompt and portable aliases for `bat`/`batcat` and `fd`/`fdfind`. The `tree` alias uses `eza --tree --icons`; icons require a Nerd Font selected in the Konsole profile. Forge does not change the terminal emulator or its profile.

The Forge `PATH` and prompt persist through Zsh startup files. If new Konsole windows still open Bash, run `chsh -s "$(command -v zsh)"`, log out of the desktop session, and log back in. Ensure the Konsole profile uses the system default shell. `forge deploy` and `forge doctor` report when Zsh is not the default login shell.

The Starship prompt truncates long paths while retaining repository context, and shows an active Python virtual environment name without listing interpreter versions for each language. Activate a project environment with `source .venv/bin/activate`; restart the prompt with `exec zsh` after updating the dotfiles.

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
