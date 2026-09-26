# Keeveno Garmin releases

Tester builds of Keeveno's Garmin Connect IQ apps, published as GitHub
Release assets. **This repository contains no source code** — only
releases and this README.

The Keeveno Apps page (<https://keeveno.app/applications>) links to the
right build for each app and explains how to install it.

## What is published

- One release per app version, tagged `<app>-v<version>`:
  `cgm-watch-v…`, `push-up-habit-v…`, `keeveno-face-v…`.
- One `.prg` per release, named `<app>-<version>-<device>.prg`.
- Current builds are for the **Garmin epix Pro (Gen 2) 51 mm**
  (`epix2pro51mm`) only. A `.prg` is compiled per device; do not install it
  on another model.
- Each release lists the SHA-256 of its `.prg`.

These are sideloaded tester builds, not Connect IQ Store releases, and are
provided as-is. Apps that sync with Keeveno need a Keeveno account and
pairing.
