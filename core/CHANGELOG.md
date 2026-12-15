# Changelog

Every PR must add an entry under `## Unreleased` in the matching section
(Features / Fixes / Internal improvements) — CI blocks PRs that don't touch
this file. On release, the Unreleased section becomes the release body.

## Unreleased

### Features

### Fixes

### Internal improvements

- Upgrade the Kotlin Gradle plugin from 2.1.20 to 2.4.21 (GHSA-r937-wjx7-w2jp, unsafe
  deserialization in the Kotlin build cache) and move the JS target off the deprecated `js(IR)` DSL.

## 2026.9.23.1 / 2026.9.23.2 - 2026-09-23

### Features

- `ButCommands.branchNew` / `ButClient.newBranch` — `but branch new <name>`, for creating an
  empty virtual branch from a host.
- `ButBranch.newBranchNameError` validates a user-typed branch name against git's ref-name
  rules, so hosts can reject an invalid name inline instead of spawning `but` to learn it is
  invalid. `ButClient.newBranch` applies it before running the CLI.
- `GitButlerCore.newBranch` exposes the same operation to the JS host (VSCode extension),
  keeping the facade a complete mirror of the client.

### Fixes

### Internal improvements

## 2026.8.9.1 / 2026.8.9.2 - 2026-08-09

### Features

- Extracted the GitButler CLI logic (commands, JSON parsing, models, path mapping, CLI orchestration) into a Kotlin Multiplatform `:core` library targeting JVM and JS.

### Fixes

### Internal improvements

- The process-execution seam (`ButEnvironment.run`, `ButClient`) is `suspend`-based
  (kotlinx-coroutines), so the JS host spawns `but` asynchronously (`execFile`) without
  blocking the caller, while the JVM host runs it blocking on a background dispatcher.
