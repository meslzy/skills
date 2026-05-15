## What we have so far

### Top-level monorepo structure

Top-level folders are alphabetically ordered — intentional, always respect it.

afra - infra/service config. Named "afra" not "infra" to sort before apps.
apps - core applications. Can coexist with platform folders.
packages - code shared between apps only.
shared - code shared between packages and apps.
src - global scripts and setup files.
tome - knowledge base for feature plans, context, and docs.

apps/ and platform folders (frontend/, backend/, mobile/) are not mutually exclusive.
apps/ holds the core app(s). Platform folders are additive when additional apps of a specific platform exist.

Each app and package is a folder with src/ and package.json.
Config-only packages (e.g. tsconfig) skip src/.

Package naming:
- apps: @app/<name>
- packages: @package/<name>
- shared: @shared/<name>

---

### Domain/Module pattern

This applies inside every app, package, and shared module — anywhere there is a src/ folder.

#### Domain
A top-level folder inside src/ with a screaming name that tells you exactly what lives there.
Examples: features/, routers/, services/, core/
- No index.ts at the domain level
- Groups modules by concern

#### Module
A self-contained folder inside a domain.
- Has one index.ts at its root — never nested deeper
- index.ts is a pure barrel: every line starts with export, zero logic, zero code
- The main file is named by combining domain + module: adminRouter.ts, httpClient.ts
- Can have sub-folders for grouping but no sub-folder gets its own index.ts
- Owns everything it needs — only pushes code up to packages/ or shared/ when another module needs it
- Tests live inside the module next to the file they test

The module is the unit of testing. Self-contained = easy to test, easy to delete, easy to move.

Example:
```
routers/
  admin/
    index.ts
    adminRouter.ts
    adminRouter.test.ts

services/
  http/
    index.ts
    httpClient.ts
    httpClient.test.ts
    hooks/
```

No nested modules. The more nesting, the worse it gets.

---

### Open questions

- What domains are common/standard across all projects?
- Can we craft a set of standard domains that work for both api and web apps?
- Or do we just enforce the domain/module pattern and leave domain naming to the developer?
