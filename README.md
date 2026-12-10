# Avikalpa Kundu

I build terminal-first software for people who live across too many machines, too many SSH
sessions and too many AI agents to keep it all in their heads.

Most modern software asks you to give up your environment to get a decent interface: trade SSH for
a web dashboard, plain files for someone's cloud database, a scriptable workflow for a walled
garden. Everything I build in the open pushes the other way. Keep the Unix spine, keep the files
yours, and let the terminal host real interfaces.

## [yggdrasilHQ](https://github.com/yggdrasilhq): the terminal as an application platform

- **[yggterm](https://github.com/yggdrasilhq/yggterm)**: a Zen Browser for terminal and agent work.
  Shells, SSH sessions and coding agents live in a background service, so they outlast the window,
  the dropped link and the update.
- **[libyggterm](https://github.com/yggdrasilhq/libyggterm)**: the ncurses for modern terminal
  surfaces. A CLI program links it and takes over yggterm's viewport and sidebars.
- **[ychrome](https://github.com/yggdrasilhq/ychrome)**: type `ychrome http://localhost:8000` in a
  remote terminal and that machine's page opens in your viewport. No tunnels, no port forwarding.
- **[yRDP](https://github.com/yggdrasilhq/yRDP)**: a remote desktop an AI agent drives and you can
  watch, or take the mouse from, at any moment.
- **[ytrace](https://github.com/yggdrasilhq/ytrace)**: DTrace-style probes for your own apps, so a
  UI hitch and a ZFS stall land in the same query.
- **[yggdrasil](https://github.com/yggdrasilhq/yggdrasil)**: one config file, a bootable ZFS and
  LXC Debian host that runs from RAM and is rebuilt rather than repaired. With
  [yggsync](https://github.com/yggdrasilhq/yggsync), [yggclient](https://github.com/yggdrasilhq/yggclient),
  [yggcli](https://github.com/yggdrasilhq/yggcli) and [yggdocs](https://github.com/yggdrasilhq/yggdocs).
- **Early apps on the platform:** [ymacs](https://github.com/yggdrasilhq/ymacs) (Emacs rebuilt in
  Common Lisp), [yfiles](https://github.com/yggdrasilhq/yfiles) (a visual file manager over SSH),
  [yedit](https://github.com/yggdrasilhq/yedit) and [ydesign](https://github.com/yggdrasilhq/ydesign)
  (the design language as live notebooks).

## [JYAS](https://github.com/jyashq): open computational Jyotisha

- **[jyas-ephemeris](https://github.com/jyashq/jyas-ephemeris)**: an Apache-2.0 ephemeris core
  built from published astronomy (VSOP87, ELP-2000/82, IAU nutation), so Jyotisha software does not
  have to pay the Swiss Ephemeris tollbooth. Planets within about an arcsecond of NASA/JPL DE440s.
  Pure Python in production today; a Rust core next.

## A private reading stack

Books, handwriting and dictionaries on an e-reader, with no vendor cloud and no cable after the
first install. Each piece works on its own.

- **[calibre-web-ng](https://github.com/avikalpa/calibre-web-ng)**: a calmer Calibre-Web fork that
  also syncs KOReader handwriting through the same server. A reader pairs by dropping a file on it.
- **[kobo-private-stack](https://github.com/avikalpa/kobo-private-stack)**: a Kobo that updates
  itself from a signed channel when the Wi-Fi comes on, opens SSH from its menu, runs Tailscale only
  away from home, and runs nothing while the Wi-Fi is off.
- **[kobo-agent-skill](https://github.com/avikalpa/kobo-agent-skill)**: an agent skill that sets up
  your Kobo your way, with the traps already mapped, and writes a private maintenance skill for it.
- **[indic-english-dictionary](https://github.com/avikalpa/indic-english-dictionary)**: an open,
  offline English dictionary for Bengali and Hindi readers, sense by sense, with word histories.
  Early: drafting in progress.

## Terminal and personal tools

- **[thunderbird-cli](https://github.com/avikalpa/thunderbird-cli)** (`tb`): search, read and send
  the mail in your existing Thunderbird or Betterbird profile from a terminal, a script or an agent.
- **[zcode-tui](https://github.com/avikalpa/zcode-tui)**: ZCode over SSH, by driving its own
  bundled engine, with the same sessions and sign-in as the desktop app.
- **[codex-session-tui](https://github.com/avikalpa/codex-session-tui)**: find, move, fork and
  repair Codex conversations after a renamed folder or a new machine.
- **[dav-manager](https://github.com/avikalpa/dav-manager)**: treat a messy CardDAV address book
  like operator data: normalise, bucket, back up, and make stubborn phones re-sync.
- **[codex-litellm](https://github.com/avikalpa/codex-litellm)**: the Codex CLI against any
  LiteLLM-backed model. In maintenance mode.
- **[runtime-environment-flags](https://github.com/avikalpa/runtime-environment-flags)**: is this
  Node, a browser or a worker? Answered once, with no dependencies.

## Avikalpa Labs

The company side of the work (incorporating): **Practice**, an exam-practice platform built for my
own preparation, and **Jyas**, a research engine that computes classical Jyotish
deterministically so its claims can be tested honestly. Both are closed products in development.

## Elsewhere

Writing and thinking in public on X: [`@avikalpax`](https://x.com/avikalpax).
