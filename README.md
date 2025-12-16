```md
 ███╗   ██╗███████╗██╗  ██╗
 ████╗  ██║██╔════╝╚██╗██╔╝
 ██╔██╗ ██║█████╗   ╚███╔╝ 
 ██║╚██╗██║██╔══╝   ██╔██╗ 
 ██║ ╚████║███████╗██╔╝ ██╗
 ╚═╝  ╚═══╝╚══════╝╚═╝  ╚═╝

                nex
     A transparent package manager
```

---

## What is nex?

**nex** is a package manager designed around one idea:
**you should always know exactly what is being installed and why**.

It prioritizes reproducibility, explicit trust, and human-reviewed infrastructure over convenience shortcuts or hidden automation. nex is built to be predictable, inspectable, and boring in the best possible way.

---

## Core Principles

* Deterministic installs
* Explicit package definitions
* No silent scripts or hidden steps
* Mandatory checksums
* Human-reviewed registry changes

If something cannot be audited, nex does not allow it.

---

## Architecture Overview

```
┌────────────┐
│   User     │
│  (CLI)     │
└─────┬──────┘
      │
      ▼
┌────────────┐
│   nex CLI  │
│            │
│ - resolves │
│ - validates│
└─────┬──────┘
      │
      ▼
┌────────────┐
│  Registry  │  ← single source of truth
│            │
│ - versions │
│ - checksums│
│ - metadata │
└─────┬──────┘
      │
      ▼
┌────────────┐
│   Runner   │
│ (Windows)  │
│            │
│ - execute  │
│ - install  │
└────────────┘
```

The registry defines **what** may be installed.
The CLI decides **how** it is resolved.
The runner handles **execution** in a controlled environment.

---

## Components

### CLI

The user-facing tool.
Responsible for resolving packages, validating integrity, and orchestrating installs.

### Registry

A versioned, human-reviewed database of packages.
Every entry is explicit. Every change goes through pull requests.

### Runners

Platform-specific execution engines.
Currently focused on Windows, with a design that supports future platforms without breaking trust guarantees.

---

## Trust & Security Model

```
[ PR Submitted ]
        ↓
[ Schema Validation ]
        ↓
[ Checksum Verification ]
        ↓
[ Maintainer Review ]
        ↓
[ Merge = Package Live ]
```

* No direct pushes to the registry
* No auto-approval of packages
* No execution without verification

Security is enforced by process, not promises.

---

## Repository Structure

```
nexhq/
├─ nex/               → CLI
├─ registry/          → package definitions & validation
├─ runner-windows/    → Windows execution engine
├─ actions/           → shared GitHub Actions
└─ .github/           → org profile & policies
```

Each repository has a single responsibility.
Packages are logical units — repositories are merely sources.

---

## Contributing

nex welcomes contributions that respect its core principles.

* Package additions and updates go through the registry
* All changes require pull requests
* All installs must be reproducible

See the registry repository for detailed contribution guidelines.

---

## Why nex exists

Modern package managers often optimize for speed at the cost of visibility.
nex exists to make installs understandable, reviewable, and trustworthy — especially in environments where supply-chain integrity matters.

---

## Links

* Website: [https://try-nex.vercel.app](https://try-nex.vercel.app)
* GitHub Organization: [https://github.com/nexhq](https://github.com/nexhq)

---

> Infrastructure should be boring.
> Trust should be explicit.
> Automation should never hide intent.

---

**nexhq** — the home of nex.

```

---

If you want next:
- a **registry schema README**
- a **CONTRIBUTING.md**
- or a **security policy**

say which one — you’re now firmly in “real ecosystem” territory.
```
