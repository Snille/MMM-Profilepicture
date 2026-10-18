# Changelog

All notable changes to this project will be documented in this file.

## Unreleased

## 1.1.1 - 2026-10-18

- Synchronized package-lock.json with the lowercase package name, package version, and ESLint 10 dependencies already declared in package.json, fixing clean `npm ci` installations.
- Updated development dependency versions to address the brace-expansion and @humanfs/node audit findings.
- Documented development checks and reviewing/backing up local lockfile changes before restoring them. Module behavior is unchanged.
- README: update with `npm ci --omit=dev` instead of `npm install`, so `package-lock.json` is not rewritten on the mirror.

## 1.1.0

- Added the `SETPICTUREID` notification. It changes the picture of a module with an `id` without a restart. The payload is the URL, or an object with `url` and optional `opacity`, `maxWidth` and `maxHeight`.
- An empty `url` shows no picture.
- The cache-busting timestamp now also works for URLs that already have a `?`.

## Unreleased (before 1.1.0)

- Updated project metadata and documentation to use current MagicMirror² naming and links.
- Added maintenance files for linting and automated dependency checks.
