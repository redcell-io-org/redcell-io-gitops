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
