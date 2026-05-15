---
name: structure
description: This defines how this project is structured. Always load this skill to understand where things live before navigating, reading, or writing any files. Follow it strictly when creating new apps, packages, shared modules, or any top-level folders.
---

## Top-level folders

Top-level folders are alphabetically ordered — intentional, always respect it.

afra - infra/service config. Named "afra" not "infra" to sort before apps.
apps - applications.
packages - code shared between apps only.
shared - code shared between packages and apps.
src - global scripts and setup files.
tome - knowledge base for feature plans, context, and docs.

## Folder details

apps: each app is a folder with src/ and package.json inside.
afra: each service gets its own folder, e.g. afra/traefik, afra/docker.
packages: each package has src/ and package.json. Config-only packages like tsconfig skip src/.
shared: same structure as packages. Use shared over packages when something is consumed by other packages too.
tome: free-form folders and markdown files. Read before starting a feature, write after.

## Package naming

apps: @app/<name>
packages: @package/<name>
shared: @shared/<name>
