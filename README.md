# AI Systems Portfolio

Selected case studies from several years of building personal AI infrastructure:
agentic systems, governed memory substrates, security architecture for
LLM-driven agents, and the operational discipline that keeps them trustworthy.

Each case study covers the problem, the constraints, the design and its
alternatives, what made it hard, and the measured outcome — with short,
illustrative code excerpts where they earn their place. These are writeups of
real, running systems; the working repositories are private.

## Case studies

<!-- Index updated as case studies land. -->

| Case study | Theme | Year |
|---|---|---|
| [Security an Agent Cannot Forget to Call](case-studies/structural-security.md) | Agent security · structural enforcement | 2026 |
| [Documentation That Cannot Go Stale](case-studies/drift-gated-docs.md) | Operational rigor · agent context | 2026 |
| [A Sandbox the Agent Can Use but Not Escape](case-studies/throwaway-vm-sandbox.md) | Per-session VMs · local LLM · structural boundaries | 2026 |
| [Undo for a Knitting Pattern](case-studies/pattern-tracker.md) | Versioned sync and restore · model drafts, human publishes · verified external review · pattern types as data · an assistant that proposes edits it cannot make | 2026 |

## Projects

Presentation builds of systems that run for real; each is held to
[STANDARDS.md](STANDARDS.md).

| Project | What it is | Themes |
|---|---|---|
| [TBR Shelf](https://github.com/rh-pro-git/tbr-shelf) | Self-hosted reading tracker: three-catalog metadata resolution with human-in-the-loop verification, a rendered bookshelf, and an optional local-LLM librarian whose memory is gated on operator review. v1.3 reaches past the library: Audible keyword search with one-tap add by ASIN, narrators, and narration samples; v1.2 added a TBR tab, search as you type and publisher-first summaries; v1.1 took a 760-book page from 74 MB to 0.3 MB by deferring each tile's detail and serving right-sized derivatives while never re-encoding a source. | Optional-by-structure AI · governed learning loop · measured performance work · single-file ops |
| [Krisp Keep](https://github.com/rh-pro-git/krisp-keep) | Archive every Krisp meeting locally over the documented MCP OAuth path (transcripts, notes, recordings), then prove which are safe to delete from the cloud: a receipt per export, byte-size verification against the latest restic snapshot, `SAFE` / `PENDING` / `HOLD` verdicts, a read-only archive browser, an Obsidian vault, and a model-free screen-share index that joins keyframes to the transcript by their shared clock. | Receipt-then-verify-then-delete · structural read-only surfaces · hard-won API edge cases as tests |
| [drop-vet](https://github.com/rh-pro-git/drop-vet) | Drag a file onto a Mac window; a Linux box quarantines it, scans it inside a no-network bubblewrap sandbox (ClamAV, PDF active content, archive and macro checks, credential and personal-data patterns), and releases it into a tier that decides whether an AI agent may read it, whether it is backed up, and whether it can be downloaded. Release fails closed and is pinned to the scanned bytes; a drop-only SSH key with a forced-command gatekeeper means a stolen laptop can drop files and nothing else. An external model review found three real bypasses before release; the fixes and the method are written up. | Structural boundaries over checks · fail-closed release · agent-safe file intake · external review, verified locally |

## Themes

- **Structural security over judgment-based guards** — enforcement as what an
  agent can *reach* (DB roles, network isolation, dropped toolsets), not
  classifiers that fail open.
- **Governed memory** — proposal/promotion gates, provenance, decay, and
  auditable lifecycle for long-lived agent memory.
- **Operational rigor** — drift-gated generated docs, conformance audits,
  encrypted DR with restore proofs, checks that actually assert values.

## About

Maintained by Ryan Hill. Contact: github@hillemails.org.
