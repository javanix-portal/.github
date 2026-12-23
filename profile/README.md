# javanix-portal

A personal **portal** of web apps with single sign-on: one single-node k3s cluster, everything packaged with Helm, one
identity provider for all apps. Local entry point: <http://portal.localhost:9000/> (start page with the apps).

## Modules

| Repository | Kind | Purpose |
|---|---|---|
| [`infrastructure`](https://github.com/javanix-portal/infrastructure) | platform | k3s/k3d, shared PostgreSQL (CloudNativePG), per-environment values, the start page `portal/`. Start here. |
| [`service-idp`](https://github.com/javanix-portal/service-idp) | service | OIDC identity provider (Spring Authorization Server, GitHub as the upstream login). |
| [`service-rwx`](https://github.com/javanix-portal/service-rwx) | app | RWX: books, movies, reminders (offline-first PWA). `http://rwx.localhost:9000` |
| [`service-skills`](https://github.com/javanix-portal/service-skills) | app | Skill Tree: personal development tree. `http://skills.localhost:9000` |
| [`service-pinmap`](https://github.com/javanix-portal/service-pinmap) | app | Pin-map: a travel graph on a map. `http://pinmap.localhost:9000` |
| [`service-blog`](https://github.com/javanix-portal/service-blog) | app | Blog: private and public Markdown posts. `http://blog.localhost:9000` |
| [`shared-java-libs`](https://github.com/javanix-portal/shared-java-libs) | library | `identity`, `web`, `testkit` (Maven, GitHub Pages). |
| [`shared-helm-charts`](https://github.com/javanix-portal/shared-helm-charts) | library | `portal-lib`, the library chart of every app (OCI, GHCR). |
| [`internal-ci`](https://github.com/javanix-portal/internal-ci) | tooling | Reusable CI workflows (`app-ci`, releases, gitleaks), `scripts/ci/`, `new-repo.sh`. |
| [`internal-template`](https://github.com/javanix-portal/internal-template) | tooling | Template repository: CODEOWNERS, Dependabot, gitleaks caller. |
| [`ui-widgets`](https://github.com/javanix-portal/ui-widgets) | library | `@javanix-portal/widgets`: the shared UI shell and components (GitHub Packages). |

## Run it locally

Check out the repositories side by side and run `infrastructure/scripts/local/up.sh` (needs `docker`, `k3d`, `kubectl`,
`helm`). Details: the [infrastructure README](https://github.com/javanix-portal/infrastructure#quick-start-local).

## Conventions

- Every repository is created with `internal-ci/scripts/new-repo.sh` from `internal-template` (baseline: CODEOWNERS, Dependabot, gitleaks).
- Releases: every repository has the Release button (Actions > `release`: a pull request changes the changelog, versions and README examples, merging it releases); apps and `ui-widgets` the same way. Notes go under `## [Unreleased]`.

Shared architecture, application contracts and development/build standards:
[infrastructure documentation](https://github.com/javanix-portal/infrastructure/blob/main/docs/README.md).
