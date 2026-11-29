---
layout: page
title: Meshkat's Gaming World
description: A full-stack browser platform with 14 games, accounts, chat, groups, and server-validated leaderboards.
importance: 2
category: software
website: https://meshkat22.github.io/games/
date: 2026-11-01
---

**Meshkat's Gaming World** is a full-stack browser platform I designed, built, deployed, and debugged as a solo project. It runs 14 games — 3 WebGL/Three.js and 11 Canvas 2D — on a shared vanilla-JS codebase with no framework, build step, or bundler. All art is procedural.

- Hosted **Supabase** backend: Postgres, Auth, and Realtime, with 15 idempotent SQL migration sections and 11 tables
- Accounts, invite-link friends, groups with owner/member roles, direct and group chat, notification badges, support inbox, and PRO waitlist
- Global top-100 leaderboards per game, shareable challenge links, and realtime delivery with a polling fallback
- Row-level security on every table, column-level grants on profiles, security-definer score RPC, and server-timed run sessions with plausibility caps
- Fixed 400×600 logical canvas mapped to a device-pixel-ratio-aware backing store for consistent timing and sharpness from a 390 px phone to a 2K monitor

**Stack:** JavaScript (ES modules), Three.js, Canvas 2D, Supabase (Postgres, Auth, Realtime), SQL / RLS, REST, WebSockets

**Live:** [meshkat22.github.io/games](https://meshkat22.github.io/games/)
