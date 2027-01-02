# flux-gitops

Desired state of the Kubernetes clusters that run [kbot](https://github.com/exxmanster/kbot), managed by [Flux](https://fluxcd.io/).

The repository, the Flux deploy key and the Flux installation are created by Terraform in [kbot-infra](https://github.com/exxmanster/kbot-infra): `kind/` for the local test cluster, `gke/` for GKE.

## Layout

```text
clusters/
  kind/
    flux-system/   Flux itself (written by flux_bootstrap_git)
    flux-sops.yaml the private flux-sops repository (SSH, read-only deploy key) and its
                   Kustomization with SOPS decryption: the kbot token Secret
    kbot.yaml      Kustomization: apply ./apps/kbot after flux-sops and wait until it is healthy
    monitoring.yaml the kbot-monitoring repository: the monitoring stack, then its collector
apps/
  kbot/
    namespace.yaml
    gitrepository.yaml   the kbot repository, branch develop, only /helm
    helmrelease.yaml     the chart ./helm from that repository
```

## How a change reaches the cluster

```mermaid
flowchart LR
  dev[push to kbot/develop] --> ci[GitHub Actions: test, build, push image to ghcr.io]
  ci --> cd[GitHub Actions: write the new tag to helm/values.yaml on develop]
  cd --> src[Flux GitRepository kbot sees the new commit]
  src --> hr[HelmRelease kbot upgrades the release]
  hr --> pod[new kbot pod with the new image]
```

`reconcileStrategy: Revision` makes Flux build a new chart artifact for every new commit, so a changed image tag in `values.yaml` is enough for an upgrade; the chart version does not have to change.

The bot token is not in this repository. The chart reads it from the `kbot` Secret in the `kbot` namespace, which comes from the private repository `flux-sops`: GitHub Actions encrypts it there with SOPS, and Flux decrypts it in the cluster with the age key from the `flux-system/sops-age` Secret.
