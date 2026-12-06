# box/fedora — AGENTS.md signpost (not the rule-set)

This submodule is **self-contained**: it OWNS the full Fedora base/builder stack
locally (`fedora` → `fedora-nonfree` → `fedora-builder`), the consumer showcase image
(`charly-fedora`), and the relocated Fedora-rooted
app/fixture boxes (openwebui-qdrant, web, check-pod, redis,
tier1/tier23, …) — all discovered under `box/`. **No GPU/CDI box lives here**: the GPU
images are CachyOS-only, composed on `pod-cdi` (opencharly/opencharly#1287). It vendors **no shared candy
layers**: every candy is an `@github.com/opencharly/<layer-*|pod-*|plugin-*>[:subdir]:<tag>`
ref from its standalone candy repo, and ONE local candy is discovered via the
`discover:` block — the `candy/fedora-skills` skill carrier that owns this repo's six
`skill:` entities (their bodies live at THIS REPO'S ROOT, `.agents/skills/<name>/SKILL.md`).
A second local candy, `candy/charly-marketplace`, used to hold a list of closure refs the
images resolved bare names against; it was deleted because it drifted and could name a tag
that no longer exists, which aborted the corpus generator for every consumer
(opencharly/marketplace#613). The closure is not vendored here: each `@github` ref's own
manifest declares its requires, and the bare names this repo still composes resolve from
the local builder boxes. Every
box's base is a bare LOCAL name (`base: fedora` / `fedora-nonfree`); the
distro/builder/init build vocabulary is embedded in the `charly` binary. There is NO
namespace import (`import: []`). Main imports THIS repo under the `fedora` namespace
to build the relocated boxes; this repo imports nothing back (the former two-way
main↔fedora import is dissolved).

Each skill's prose is authored here, in the skill's own file; the `charly.yml`
`skill:` node keeps only the routing (`name`/`family`/`owner`/`triggers`). The
harness discovers the file natively and resolves it from the address form below,
so the addresses carry no path — do not add one here.

## Load these skills first (C0)

- `/charly-distros:fedora` — the Fedora 43 base image; root of the RPM hierarchy.
- `/charly-distros:fedora-builder`, `/charly-distros:fedora-nonfree`,
  `/charly-distros:rpmfusion` — builder + nonfree repos.
- `/charly-distros:charly-fedora` — the showcase image.
- `/charly-distros:tutorial-shell`, `/charly-distros:valkey-test` — the teaching
  shell quoted end to end by opencharly.ai, and the Valkey test box.


## The core check box

`check-fedora-core` is this repository's one core check box. Every distro repository has
exactly one, under the same name pattern (`check-arch-core`, `check-cachyos-core`,
`check-debian-core`, `check-fedora-core`, `check-ubuntu-core`), and all five run the same
checks: none of them writes a check of its own — each composes the shared `distro-core` candy
(opencharly/layer-charly-check, `candy/distro-core`), and the checks are that candy's.

Run it with:

    charly check run check-fedora-core

It is the required C11 gate for every runtime change to this repository — a box, a candy, a VM,
a builder, a package or a `default:` value. A change that touches only prose runs the
documentation-only change class instead (`/charly-check:check`, "the R10 gate by change class").

The box's VM is built from Fedora's VM recipe, so a run first proves that the recipe builds
and boots. On that fresh disposable VM it then proves:

1. charly is installed as Fedora's own package and `/usr/bin/charly` runs;
2. the installed charly is the build under test (`charly version` equals the build's own);
3. the charly package repository stays configured (the build replaced only the package);
4. the welded command plugins work with no project (`charly doctor` prints its summary);
5. a package from Fedora's own repository installs and runs;
6. the deployment answers on its derived publication, never on a fixed port;
7. after the fresh `charly update` rebuild, checks 1–6 pass again.

Every other check box in this repository proves something specific to Fedora. Those boxes are
extras: run the one whose surface a change touches, in addition to `check-fedora-core`, never
instead of it.

**Authoritative rules live in the `opencharly` superproject's root `AGENTS.md`**
(C0–C12, hard-cutover, AI attribution, git-workflow). This file only signposts
and restates no rule. Delegating to sub-agents is `/charly-internals:delegation`.
History is this repo's `git log`: one squash commit per PR, carrying its body, at its CalVer tag.
