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
| forge-docs | Generated documentation and benchmarks |
| forge-playground | Testing and experimentation |

---

## Installation

```bash
git clone https://github.com/harsh-patowary/forge-bootstrap.git
git clone https://github.com/harsh-patowary/forge-dotfiles.git
git clone https://github.com/harsh-patowary/forge-docs.git

cd forge-bootstrap

forge init
```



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
