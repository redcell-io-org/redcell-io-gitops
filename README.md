# redcell-io-gitops

The deployment configuration Argo CD watches for this platform. Changing
what is in this repo changes what runs in the cluster.

## Layout

```
apps/
  applicationset.yaml   # one ApplicationSet creates an Argo CD Application
                         # per service and environment it discovers
services/
  <service>/
    base/                # shared Kubernetes manifests (Rollout, Services,
                         # AnalysisTemplate, ...) for that service
    overlays/
      dev/               # environment-specific patches (replicas, image,
      staging/           # analysis URLs, ...), each built on ../../base
      prod/
CODEOWNERS               # production overlays and apps/ need platform
                         # or service-owner approval
```

The ApplicationSet's generator currently only discovers
`services/*/overlays/dev` (see `docs/DECISIONS.md`, D-003, in the
coordination repo). The `staging` and `prod` overlay files stay in the
repo, reviewed, but are not yet turned into running Applications; a later
increment widens the generator to pick them up too.

Each environment's Application is named `<service>-<env>` and deployed into
a namespace of the same name (for example `demo-dev`).

## How promotion works

1. A service's CI pipeline builds and signs an image, then opens a pull
   request here (via the `promote-dev` shared workflow) that updates one
   overlay's `kustomization.yaml` to point `images:` at the new image
   digest, using `kustomize edit set image app=<name>@<digest>`.
2. A human reviews and merges that pull request.
3. Argo CD, already watching this repo, syncs the change: the overlay's
   Rollout now runs the new image, through its canary steps.

## Adding a service

1. Create `services/<service>/base/` with the service's shared manifests
   and a `kustomization.yaml` listing them.
2. Create `services/<service>/overlays/dev/kustomization.yaml` (and
   `staging/`, `prod/` if wanted) that builds on `../../base` and sets the
   `images:` entry for that service's image.
3. The ApplicationSet picks up the new `overlays/dev` folder automatically
   on its next refresh; no changes to `apps/applicationset.yaml` are
   needed for a new service.

## Canonical overlay format

Each overlay's `kustomization.yaml` is kept in the exact layout the
`kustomize edit set image` command itself produces: list items (under
`resources:`, `images:`, `patches:`) at column 0 under their key, map keys
inside `images:` and inside each `patches:` entry sorted alphabetically,
and each patch written as `- patch: |-` followed by a `target:` block
(not inline `{kind: ..., name: ...}`). There are no inline comments in
these files, because the tool that edits them (`kustomize edit set
image`, run by the `promote-dev` shared workflow) rewrites the whole file
and drops any comments it finds; keeping this repo's files already in
that shape means a promotion is a true one-line diff (just the `images:`
entry), with no incidental reformatting noise. Anything that would have
been an inline comment (for example, why the analysis URL is fully
qualified — see `docs/DECISIONS.md`, D-004, in the coordination repo) is
explained here instead.

The `dev` overlay's image is set by digest (it has already been through
one promotion); `staging` and `prod` still have `newTag: initial`
because they are not wired into the ApplicationSet yet (D-003).

## Validation check

`.github/workflows/validate.yml` runs `kustomize build` against every
`services/*/overlays/*` directory on each pull request and on push to
`main`, so a broken overlay cannot merge. The job is named
`kustomize-build`.

### Gate 3 - image signature verification

The same job also verifies every image in each **generated** overlay (the
ones the ApplicationSet's git generator turns into a running Application;
today `services/*/overlays/dev`, read from `apps/applicationset.yaml`
rather than hard-coded). For each generated overlay:

- every `image:` value in the rendered manifests must be referenced by
  digest (`@sha256:...`); a tag-only reference, including the placeholder
  `initial`, fails the check
- the image must pass `cosign verify` against the same policy used by
  `build-image.yml` and `promote-dev.yml` (D-014): issuer
  `https://token.actions.githubusercontent.com`, an anchored identity
  regexp naming `build-image.yml` at a released tag, and the caller
  repository derived from the image name

This check runs **anonymously** (no registry login), so **every service's
GHCR package must be public** before its first gitops change goes in.
Overlays that are not generated (`staging` and `prod`, until increment 3)
are still rendered above, but not verified here; the skip is logged.
Because `kustomize-build` is already a required check on this repo's
ruleset, gate 3 is mandatory for every pull request, however it was
created.

## Code ownership

`CODEOWNERS` requires `@redcell-io-org/platform-team` review for
production overlays, `apps/` (the ApplicationSet), and this repo's own
`.github/` workflows. Dev and staging overlay changes do not require a
code-owner, so routine promotions stay fast.

## Dependabot

`.github/dependabot.yml` checks the `github-actions` ecosystem weekly and
opens one grouped pull request for all updated actions. Because it
touches `.github/`, its PRs need the same code-owner review as any other
workflow change.
