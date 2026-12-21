# Image builds

Build on the workstation, publish to Docker Hub, and deploy manually with [Guide 3](../guides/3-daily-usage.md). The VM runs published images and keeps only the Athenaeum source checkout for Compose and host tools.

## Repositories and tags

| Build project | Source recipe | Moving images | Retained version examples |
| --- | --- | --- | --- |
| `athenaeum` | `athenaeum/docker/compose.yaml` | `valentemath/athenaeum:latest`, `:latest-edge`, `:latest-accounts` | `:v0.1.0`, `:v0.1.0-edge`, `:v0.1.0-accounts` |
| `quacktuaries` | `quacktuaries/docker/compose.yaml` | `valentemath/quacktuaries:latest`, `:latest-athenaeum` | `:v0.1.0`, `:v0.1.0-athenaeum` |
| `bernoulli` | `bernoulli/docker/compose.yaml` | `valentemath/bernoulli:latest`, `:latest-athenaeum` | `:v0.1.0`, `:v0.1.0-athenaeum` |
| `srs` | `srs/docker/compose.yaml` | `valentemath/srs:latest`, `:latest-athenaeum` | `:v0.1.0`, `:v0.1.0-athenaeum` |
| `statistically-speaking` | `statistically-speaking/docker/compose.yaml` | `valentemath/statistically-speaking:latest`, `:latest-athenaeum` | `:v0.1.0`, `:v0.1.0-athenaeum` |
| `peeper` | `peeper/docker/compose.yaml` | `valentemath/peeper:latest`, `:latest-athenaeum` | `:v0.3.0`, `:v0.3.0-athenaeum` |

The projects have independent version counters. Each build publishes all of its image lines at one version. Each app's standalone image serves at the root path; the hosted variant defaults to production mode and the app's prefix. Secrets and proxy trust are runtime configuration.

Peeper's two lines differ more than the others'. `latest` is the app as its owner runs it at home, built for AMD64: one journal, everything kept, photos as well as sound. `latest-athenaeum` is the hosted variant for this ARM host: sound only, nothing of a recording kept, a journal per signed-in account. Neither image holds models; the hosted one reads its bundle from the data disk ([daily usage](../guides/3-daily-usage.md#peepers-model-bundle)).

## Shared Fish builder

The workstation's `build` function reads `~/.config/builder/builds.yaml` and records successfully published versions in the neighboring `versions.txt`. Each app has its own entry. These entries use the shared `compose-release` recipe and `semver` resolver:

```yaml
projects:
  athenaeum:
    description: Athenaeum ARM64 site, edge and account images
    directory: athenaeum/docker
    recipe: compose-release
    image: valentemath/athenaeum
    primary_component: app
    components:
      app:
        resolver: semver
        default_bump: patch
        build_arg: ATHENAEUM_VERSION
        build_transform: strip-v
    outputs:
      site:
        source_tag: latest
        tags: latest {app}
      edge:
        source_tag: latest-edge
        tags: latest-edge {app}-edge
      accounts:
        source_tag: latest-accounts
        tags: latest-accounts {app}-accounts
  quacktuaries:
    description: Quacktuaries standalone and Athenaeum image lines
    directory: quacktuaries/docker
    recipe: compose-release
    image: valentemath/quacktuaries
    primary_component: app
    components:
      app:
        resolver: semver
        default_bump: patch
        build_arg: QUACKTUARIES_VERSION
        build_transform: strip-v
    outputs:
      standalone:
        source_tag: latest
        tags: latest {app}
      athenaeum:
        source_tag: latest-athenaeum
        tags: latest-athenaeum {app}-athenaeum
  bernoulli:
    description: Bernoulli standalone and Athenaeum image lines
    directory: bernoulli/docker
    recipe: compose-release
    image: valentemath/bernoulli
    primary_component: app
    components:
      app:
        resolver: semver
        default_bump: patch
        build_arg: BERNOULLI_VERSION
        build_transform: strip-v
    outputs:
      standalone:
        source_tag: latest
        tags: latest {app}
      athenaeum:
        source_tag: latest-athenaeum
        tags: latest-athenaeum {app}-athenaeum
  srs:
    description: SRS standalone and Athenaeum image lines
    directory: srs/docker
    recipe: compose-release
    image: valentemath/srs
    primary_component: app
    components:
      app:
        resolver: semver
        default_bump: patch
        build_arg: SRS_VERSION
        build_transform: strip-v
    outputs:
      standalone:
        source_tag: latest
        tags: latest {app}
      athenaeum:
        source_tag: latest-athenaeum
        tags: latest-athenaeum {app}-athenaeum
  statistically-speaking:
    description: Statistically Speaking standalone and Athenaeum image lines
    directory: statistically-speaking/docker
    recipe: compose-release
    image: valentemath/statistically-speaking
    primary_component: app
    components:
      app:
        resolver: semver
        default_bump: patch
        build_arg: STATISTICALLY_SPEAKING_VERSION
        build_transform: strip-v
    outputs:
      standalone:
        source_tag: latest
        tags: latest {app}
      athenaeum:
        source_tag: latest-athenaeum
        tags: latest-athenaeum {app}-athenaeum
  peeper:
    description: Peeper standalone and Athenaeum image lines
    directory: peeper/docker
    recipe: compose-release
    image: valentemath/peeper
    primary_component: app
    components:
      app:
        resolver: semver
        default_bump: patch
        build_arg: PEEPER_VERSION
        build_transform: strip-v
    outputs:
      standalone:
        source_tag: latest
        tags: latest {app}
      athenaeum:
        source_tag: latest-athenaeum
        tags: latest-athenaeum {app}-athenaeum
```

Merge these entries into the shared registry's existing `projects` mapping. Directories are resolved by the shared builder's development-directory lookup. Tailgate uses the same multiple-output pattern. The shared build function/configuration is workstation tooling, separate from this repository.

## Build and publish

Create or reuse the public Docker Hub repositories above. In your normal workstation Fish shell:

```fish
docker login --username valentemath
build --dry-run --version v0.1.0 athenaeum
build --version v0.1.0 athenaeum
build --dry-run --version v0.1.0 quacktuaries
build --version v0.1.0 quacktuaries
build --dry-run --version v0.1.0 bernoulli
build --version v0.1.0 bernoulli
build --dry-run --version v0.1.0 srs
build --version v0.1.0 srs
build --dry-run --version v0.1.0 statistically-speaking
build --version v0.1.0 statistically-speaking
build --dry-run --version v0.3.0 peeper
build --version v0.3.0 peeper
```

Use unused versions for first releases; a subsequent `build athenaeum`, `build quacktuaries`, `build bernoulli`, `build srs`, `build statistically-speaking` or `build peeper` increments only that project's patch version. `--no-push --version v0.1.0` tests locally without publication or changing recorded version state. `--rebuild` reuses the recorded version for a retry. Preserve published versions referenced by backups.

The release recipes target ARM64. On AMD64, the Python apps execute ARM Python during build and need QEMU/binfmt support, which the kernel forgets on every reboot. The builder handles this itself: before a Compose build it reads the platforms from `docker compose config` and, for any foreign platform whose handler is missing from `/proc/sys/fs/binfmt_misc`, runs `tonistiigi/binfmt --install` for that architecture. The build log shows an `Emulation:` line when this happens. The same registration by hand, for a `docker build` outside the builder:

```bash
docker run --privileged --rm tonistiigi/binfmt --install arm64
```

Quacktuaries can target AMD64 with `QUACKTUARIES_PLATFORM=linux/amd64 build quacktuaries`, Bernoulli with `BERNOULLI_PLATFORM=linux/amd64 build bernoulli`, SRS with `SRS_PLATFORM=linux/amd64 build srs`, and Statistically Speaking with `STATISTICALLY_SPEAKING_PLATFORM=linux/amd64 build statistically-speaking`. Peeper sets each line's platform separately: `PEEPER_PLATFORM` for the standalone line (AMD64 by default, where it runs) and `PEEPER_ATHENAEUM_PLATFORM` for the hosted one (ARM64 by default). These recipes publish single-architecture tags; do not overwrite Oracle's tags with a different architecture. [Docker cross-platform builds](https://docs.docker.com/build/building/multi-platform/).

Build inputs include current uncommitted files. Run the relevant [site tests](site-development.md) and [local classroom workflow](local-stack.md), commit source, and finish all pushes before deploying. Record source commits and image digests in private recovery notes. The builder advances its version record only after every push for that project succeeds.

## Build without the Fish helper

The Compose recipes also work directly. For example, from the Athenaeum checkout in Bash, using a new release version:

```bash
ATHENAEUM_VERSION=0.1.0 docker compose -f docker/compose.yaml build --build-arg ATHENAEUM_VERSION=0.1.0
docker tag valentemath/athenaeum:latest valentemath/athenaeum:v0.1.0
docker tag valentemath/athenaeum:latest-edge valentemath/athenaeum:v0.1.0-edge
docker tag valentemath/athenaeum:latest-accounts valentemath/athenaeum:v0.1.0-accounts
docker push valentemath/athenaeum:latest
docker push valentemath/athenaeum:v0.1.0
docker push valentemath/athenaeum:latest-edge
docker push valentemath/athenaeum:v0.1.0-edge
docker push valentemath/athenaeum:latest-accounts
docker push valentemath/athenaeum:v0.1.0-accounts
```

For Quacktuaries, Bernoulli, SRS, Statistically Speaking or Peeper, run the app's own `docker/compose.yaml` with `QUACKTUARIES_VERSION`, `BERNOULLI_VERSION`, `SRS_VERSION`, `STATISTICALLY_SPEAKING_VERSION` or `PEEPER_VERSION`, then tag/push both `latest` and `latest-athenaeum` with the matching version suffixes. Direct Docker commands do not update the shared Fish version state; reconcile that state before returning to the helper. During disaster recovery, prefer pulling the retained image digest that matches the backup over rebuilding historical dependencies.
