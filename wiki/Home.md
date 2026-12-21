# SigmaOS-xbps

Void Linux xbps wrapper for SigmaOS. Delegates to the system's xbps‑install / xbps‑remove while tracking installs in the SigmaOS solver DB. Supports install, remove, and search actions.

## Overview

`SigmaOS-xbps` — Void Linux xbps wrapper for SigmaOS. Delegates to the system's xbps‑install / xbps‑remove while tracking installs in the SigmaOS solver DB. Supports install, remove, and search actions. It follows the fleet-wide
engineering principles: single responsibility, fail-fast errors, secure
defaults, AAA-tested code, and SigmaOS identity only.

## Component Contract

See `COMPONENT.toml` for the machine-readable contract (`provides`,
`depends_on`, maturity). See `AGENTS.md` for agent/contributor rules.

## See Also

- [SigmaOS](https://github.com/AaryanSinghChauhan09/SigmaOS) — fleet connector and registry
