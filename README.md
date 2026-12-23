# SigmaOS xbps Wrapper

> Part of [SigmaOS](https://github.com/AaryanSinghChauhan09) — a modular, rolling-release operating system.

## Overview

SigmaOS-compatible wrapper for the Void xbps-install package manager. Delegates to the system's xbps-install while tracking installations in the SigmaOS solver database.

## Usage

```bash
# Install a package
sigmaos-xbps install <package>

# Remove a package
sigmaos-xbps remove <package>

# Search for a package
sigmaos-xbps search <query>

# Update system
sigmaos-xbps update

# Show package info
sigmaos-xbps info <package>

# List installed packages
sigmaos-xbps list [query]

# Check system consistency
sigmaos-xbps check [package]

# List package files
sigmaos-xbps files <package>

# Clean package cache
sigmaos-xbps clean

# Remove unused dependencies
sigmaos-xbps autoremove
```

## Component Metadata

- `kind`: package_manager
- `format`: source
- `tier`: 1
- `stability`: active

## What's next

- Declared next milestone: Integration with sigmaos-pm dispatcher
- Regression-watch: keep parity audits green, respond to fleet issues, and document behavior changes in `wiki/`.
- Agent entry points: `AGENTS.md` (rules), `STATUS.md` (current state + fleet connections), `COMPONENT.toml` (contract), `wiki/` (full docs).

## See Also

- [SigmaOS-ISO](https://github.com/AaryanSinghChauhan09/SigmaOS-ISO) — Main ISO build and installer
- [SigmaOS-system-profile](https://github.com/AaryanSinghChauhan09/SigmaOS-system-profile) — Declarative system configuration
- [SigmaOS-pkg-solver](https://github.com/AaryanSinghChauhan09/SigmaOS-pkg-solver) — Package solver
