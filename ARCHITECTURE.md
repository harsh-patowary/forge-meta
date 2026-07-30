# Architecture

Forge is divided into independent repositories.

```
Forge
│
├── forge-bootstrap
├── forge-dotfiles
├── forge-docs
└── forge-playground
```

---

## forge-bootstrap

Contains

- installers
- manifests
- modules
- command dispatcher
- documentation generators

---

## forge-dotfiles

Contains

- shell
- terminal
- git
- editor
- user configuration

---

## forge-docs

Contains generated documentation

- inventories
- hardware
- benchmarks
- package reports

---

## forge-playground

Used for

- experimentation
- testing
- validation

---

## Installation Flow

```
forge init

↓

bootstrap

↓

deploy

↓

doctor

↓

benchmark

↓

docs
```

---

## Module Layout

```
Foundation

↓

Developer Experience

↓

Languages

↓

Frameworks

↓

HPC

↓

AI

↓

Quantum
```

Every layer builds on the previous one while remaining independently installable.
