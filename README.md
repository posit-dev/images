<p>
<a href="https://posit.co/">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://cdn.posit.co/platform/containers/logos/Posit-Logos-2024_horiz-reverse-quarto-web.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://cdn.posit.co/platform/containers/logos/Posit-Logos-2024_horiz-full-color-quarto-web.svg">
  <img alt="Posit Logo" src="https://cdn.posit.co/platform/containers/logos/Posit-Logos-2024_horiz-full-color-quarto-web.svg" height="120">
</picture>
&nbsp;&nbsp;&nbsp;&nbsp;
<img alt="Container cube" src="https://cdn.posit.co/platform/containers/logos/container_cube.svg" height="120">
</a>
</p>

# Posit container images

This is the home repository for Posit container images, which includes images for [Posit Connect](https://docs.posit.co/connect/), [Posit Package Manager](https://docs.posit.co/rspm/), and [Posit Workbench](https://docs.posit.co/ide/server-pro/).

## Prerequisites

| Tool | Required for | Install                                                                    |
|------|-------------|----------------------------------------------------------------------------|
| [Docker](https://docs.docker.com/get-docker/) | Running containers locally | [Get Docker](https://docs.docker.com/get-docker/)                          |
| Product license | All products | [Licensing FAQ](https://docs.posit.co/licensing/licensing-faq.html), [Request a trial license](https://posit.co/trial-license/) |

## Quick start

### [Posit Connect](https://github.com/posit-dev/images-connect)

```bash
PCT_VERSION="2026.04.1"
PCT_IMAGE="ghcr.io/posit-dev/connect"  # or docker.io/posit/connect
PCT_LICENSE="/path/to/license.lic"
docker run -d \
  --name connect \
  --privileged \
  -p 3939:3939 \
  -v ${PCT_LICENSE}:/etc/rstudio-connect/license.lic \
  ${PCT_IMAGE}:${PCT_VERSION}
```

Access Connect at `http://localhost:3939`.

See the [Connect installation guide](https://docs.posit.co/connect/admin/getting-started/) for full setup instructions.

### [Posit Package Manager](https://github.com/posit-dev/images-package-manager)

```bash
PPM_VERSION="2026.04.2"
PPM_IMAGE="ghcr.io/posit-dev/package-manager"  # or docker.io/posit/package-manager
PPM_LICENSE="/path/to/license.lic"
docker run -d \
  --name package-manager \
  -p 4242:4242 \
  -v ${PPM_LICENSE}:/etc/rstudio-pm/license.lic \
  ${PPM_IMAGE}:${PPM_VERSION}
```

Access Package Manager at `http://localhost:4242`.

See the [Package Manager installation guide](https://docs.posit.co/rspm/admin/getting-started/installation/) for full setup instructions.

### [Posit Workbench](https://github.com/posit-dev/images-workbench)

```bash
PWB_VERSION="2026.04.0"
PWB_IMAGE="ghcr.io/posit-dev/workbench"  # or docker.io/posit/workbench
PWB_LICENSE="/path/to/license.lic"
docker run -d \
  --name workbench \
  -p 8787:8787 \
  -e PWB_TESTUSER=posit \
  -e PWB_TESTUSER_PASSWD=posit \
  -v ${PWB_LICENSE}:/etc/rstudio-server/license.lic \
  ${PWB_IMAGE}:${PWB_VERSION}
```

Access Workbench at `http://localhost:8787`. Log in with username `posit` and password `posit`.

See the [Workbench installation guide](https://docs.posit.co/ide/server-pro/getting_started/installation/) for full setup instructions.

### With Docker Compose

Run all three products together. Update the license file paths on the host (and the optional configuration file paths) before starting the stack.

```yaml
services:
  connect:
    image: ghcr.io/posit-dev/connect:latest
    privileged: true
    ports:
      - "3939:3939"
    volumes:
      - /path/to/connect-license.lic:/etc/rstudio-connect/license.lic
      - /path/to/rstudio-connect.gcfg:/etc/rstudio-connect/rstudio-connect.gcfg:ro
      - connect-data:/var/lib/rstudio-connect
    restart: unless-stopped

  package-manager:
    image: ghcr.io/posit-dev/package-manager:latest
    ports:
      - "4242:4242"
    volumes:
      - /path/to/package-manager-license.lic:/etc/rstudio-pm/license.lic
      - /path/to/rstudio-pm.gcfg:/etc/rstudio-pm/rstudio-pm.gcfg:ro
      - package-manager-data:/var/lib/rstudio-pm
    restart: unless-stopped

  workbench:
    image: ghcr.io/posit-dev/workbench:latest
    ports:
      - "8787:8787"
    environment:
      PWB_TESTUSER: posit
      PWB_TESTUSER_PASSWD: posit
    volumes:
      - /path/to/workbench-license.lic:/etc/rstudio-server/license.lic
      - /path/to/rstudio:/etc/rstudio:ro
      - workbench-home:/home
      - workbench-shared:/var/lib/rstudio-server
    restart: unless-stopped

volumes:
  connect-data:
  package-manager-data:
  workbench-home:
  workbench-shared:
```

Start the stack with `docker compose up -d`. Access Connect at `http://localhost:3939`, Package Manager at `http://localhost:4242`, and Workbench at `http://localhost:8787` (log in with username `posit` and password `posit`).

## Images

### [Posit Connect](https://github.com/posit-dev/images-connect)

| Image | Docker Hub | GitHub Container Registry |
|-------|------------|---------------------------|
| `connect` | [`docker.io/posit/connect`](https://hub.docker.com/r/posit/connect) | [`ghcr.io/posit-dev/connect`](https://github.com/posit-dev/images-connect/pkgs/container/connect) |
| `connect-content` | [`docker.io/posit/connect-content`](https://hub.docker.com/r/posit/connect-content) | [`ghcr.io/posit-dev/connect-content`](https://github.com/posit-dev/images-connect/pkgs/container/connect-content) |
| `connect-content-init` | [`docker.io/posit/connect-content-init`](https://hub.docker.com/r/posit/connect-content-init) | [`ghcr.io/posit-dev/connect-content-init`](https://github.com/posit-dev/images-connect/pkgs/container/connect-content-init) |

### [Posit Package Manager](https://github.com/posit-dev/images-package-manager)

| Image | Docker Hub | GitHub Container Registry |
|-------|------------|---------------------------|
| `package-manager` | [`docker.io/posit/package-manager`](https://hub.docker.com/r/posit/package-manager) | [`ghcr.io/posit-dev/package-manager`](https://github.com/posit-dev/images-package-manager/pkgs/container/package-manager) |

### [Posit Workbench](https://github.com/posit-dev/images-workbench)

| Image | Docker Hub | GitHub Container Registry |
|-------|------------|---------------------------|
| `workbench` | [`docker.io/posit/workbench`](https://hub.docker.com/r/posit/workbench) | [`ghcr.io/posit-dev/workbench`](https://github.com/posit-dev/images-workbench/pkgs/container/workbench) |
| `workbench-session` | [`docker.io/posit/workbench-session`](https://hub.docker.com/r/posit/workbench-session) | [`ghcr.io/posit-dev/workbench-session`](https://github.com/posit-dev/images-workbench/pkgs/container/workbench-session) |
| `workbench-session-init` | [`docker.io/posit/workbench-session-init`](https://hub.docker.com/r/posit/workbench-session-init) | [`ghcr.io/posit-dev/workbench-session-init`](https://github.com/posit-dev/images-workbench/pkgs/container/workbench-session-init) |
| `workbench-positron-init` | [`docker.io/posit/workbench-positron-init`](https://hub.docker.com/r/posit/workbench-positron-init) | [`ghcr.io/posit-dev/workbench-positron-init`](https://github.com/posit-dev/images-workbench/pkgs/container/workbench-positron-init) |

## Deploying on Kubernetes

These images are the default in [Posit Helm chart](https://docs.posit.co/helm/) versions `>= 0.20.0`. See the [image migration guide](https://docs.posit.co/helm/docs/migrating-to-posit-images.html) if you are upgrading from an earlier chart version, or each product's chart docs for configuration:

- [Posit Connect Helm chart](https://docs.posit.co/helm/charts/rstudio-connect/README.html)
- [Posit Package Manager Helm chart](https://docs.posit.co/helm/charts/rstudio-pm/README.html)
- [Posit Workbench Helm chart](https://docs.posit.co/helm/charts/rstudio-workbench/README.html)

## Differences from legacy images

These images replace the ones at [rstudio/rstudio-docker-products](https://github.com/rstudio/rstudio-docker-products). The 2026.12 release is the last release built for the `rstudio` images. The images already published remain available.

See the [image migration guide](https://docs.posit.co/helm/docs/migrating-to-posit-images.html) for Helm chart migration. The Posit image links below point to image-specific migration guidance.

| Legacy image | New image |
|-----------|-----------|
| `rstudio/rstudio-connect` | [`posit/connect`](https://github.com/posit-dev/images-connect/blob/main/connect/README.md#migrating-from-legacy-image) |
| `rstudio/content-base`, `rstudio/content-pro` | [`posit/connect-content`](https://github.com/posit-dev/images-connect/blob/main/connect-content/README.md#migrating-from-legacy-image) |
| `rstudio/rstudio-connect-content-init` | [`posit/connect-content-init`](https://github.com/posit-dev/images-connect/blob/main/connect-content-init/README.md#migrating-from-legacy-image) |
| `rstudio/rstudio-package-manager` | [`posit/package-manager`](https://github.com/posit-dev/images-package-manager/blob/main/package-manager/README.md#migrating-from-legacy-image) |
| `rstudio/rstudio-workbench` | [`posit/workbench`](https://github.com/posit-dev/images-workbench/blob/main/workbench/README.md#migrating-from-legacy-image) |
| `rstudio/r-session-complete`, `rstudio/workbench-session` | [`posit/workbench-session`](https://github.com/posit-dev/images-workbench/blob/main/workbench-session/README.md#migrating-from-legacy-image) |
| `rstudio/workbench-session-init` | [`posit/workbench-session-init`](https://github.com/posit-dev/images-workbench/blob/main/workbench-session-init/README.md#migrating-from-legacy-image) |
| `rstudio/workbench-positron-init` | [`posit/workbench-positron-init`](https://github.com/posit-dev/images-workbench/blob/main/workbench-positron-init/README.md#migrating-from-legacy-image) |

## Image variants

| Variant  | Suffix | Description                                                                                                                                                |
|----------|--------|------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Standard | `-std` | Pre-configured runtime that runs out of the box. Includes R, Python, and Quarto for Connect and Workbench; R and Python for Package Manager.               |
| Minimal  | `-min` | Base image for custom builds. Not fully functional until extended.                                                                                         |

## Extending images

Minimal (`-min`) images are base images for custom builds. All examples live in [images-examples](https://github.com/posit-dev/images-examples):

- [Posit Connect](https://github.com/posit-dev/images-examples/tree/main/extending/connect)
- [Posit Workbench](https://github.com/posit-dev/images-examples/tree/main/extending/workbench)
- [Full extending index](https://github.com/posit-dev/images-examples/tree/main/extending) (includes Package Manager and shared examples)
- [Bakery templating examples](https://github.com/posit-dev/images-examples/tree/main/bakery)

## Image tag format

Tags without an OS suffix use the default OS. See [Rebuild and OS policy](#rebuild-and-os-policy).

- `{version}`: latest OS, standard variant (for example, `2026.04.1`)
- `{version}-{os}`: explicit OS, standard variant (for example, `2026.04.1-ubuntu-24.04`)
- `{version}-{os}-{variant}`: explicit OS and variant (for example, `2026.04.1-ubuntu-24.04-std`)
- `latest`: latest version, default OS, standard variant
- **Content and session images**: `R{r_version}-python{python_version}-{os}` (for example, `R4.5.2-python3.14.3-ubuntu-24.04`)

## Rebuild and OS policy

### Rebuilds

Posit rebuilds the three most recent monthly releases every week, at the newest patch version of each. Each rebuild updates system packages. It does not change the Python, R, or Quarto versions in a release.

Older releases get rebuilds only for critical vulnerabilities. Posit stops building a release 18 months after its release month, the same period that Posit supports each product release. See the [Support Program](https://posit.co/about/support-agreement/) and [Supported versions](https://docs.posit.co/supported-versions/). To receive weekly updates, use one of the three most recent releases.

### Running older releases

Containers are optional. Posit provides them to make deployment and upgrades easy. If you run a release outside the weekly window, you are responsible for keeping its OS packages up to date. You can rebuild the image from its Containerfile in the image repository.

### Upgrading

To upgrade, change the version in the image tag. If you extend a Minimal image, change the version in your `FROM` line and rebuild. Your extensions carry over. See [Extending images](#extending-images).

### Adding OS versions

Posit adds an OS version to a product in the first product release that supports it. For the OS versions and architectures each product supports, see [Platform support](https://docs.posit.co/platform-support.html).

### Changing the default OS

Posit changes the default OS 12 months after an OS version is released. Tags without an OS suffix, including `latest`, use the default OS.

### Removing OS versions

Posit stops building an OS version six months after the second major release that follows it. Major releases use the OS vendor's numbering. For Ubuntu, only LTS releases count.

Ubuntu 22.04 is excluded from this policy.

### Example

Ubuntu 26.04 is released in April 2026. Posit adds it in the first product release that supports it. Posit changes the default OS to Ubuntu 26.04 in April 2027. Posit stops building Ubuntu 24.04 six months after Ubuntu 28.04 is released.

## Registries

- Docker Hub: [`posit`](https://hub.docker.com/u/posit)
- GitHub Container Registry: [`posit-dev`](https://github.com/orgs/posit-dev/packages)

## Code repositories

### Image definitions

| Repository | Description                                                                                                    |
|------------|----------------------------------------------------------------------------------------------------------------|
| [images-connect](https://github.com/posit-dev/images-connect) | Posit Connect container images                                                                                 |
| [images-package-manager](https://github.com/posit-dev/images-package-manager) | Posit Package Manager container images                                                                         |
| [images-workbench](https://github.com/posit-dev/images-workbench) | Posit Workbench container images                                                                               |
| [images-specialized](https://github.com/posit-dev/images-specialized) | Specialized container images (for example, Workbench for Microsoft Azure ML, Workbench for Google Cloud Workstations, RStudio on Amazon SageMaker AI) |

Specialized images are pre-configured for managed cloud platforms and are consumed through those platforms rather than directly via `docker run`. See the [images-specialized README](https://github.com/posit-dev/images-specialized) for platform-specific guidance. The RStudio image for Amazon SageMaker AI is pinned to the Workbench release that AWS supports, so it does not track new Workbench releases.

### Examples and tooling

| Repository | Description |
|------------|-------------|
| [images](https://github.com/posit-dev/images) | Posit container image meta repository |
| [images-examples](https://github.com/posit-dev/images-examples) | Examples for using and extending Posit container images |
| [images-shared](https://github.com/posit-dev/images-shared) | Shared tooling for container images |

## Shared tooling

All product image repositories use shared tooling from the [images-shared](https://github.com/posit-dev/images-shared) repository:

- [Bakery CLI](https://github.com/posit-dev/images-shared/tree/main/posit-bakery): manages matrixed container image builds with variant support (Standard `std` and Minimal `min`), version management, and parallel building via Docker Buildx Bake.
- [CI Workflows](https://github.com/posit-dev/images-shared/blob/main/CI.md): shared GitHub Actions workflows for building, testing, and pushing images.
- [Bakery Examples](https://github.com/posit-dev/images-examples/tree/main/bakery): step-by-step examples for building custom images with Bakery.
- [Extending Examples](https://github.com/posit-dev/images-examples/tree/main/extending): examples of extending Minimal base images with additional layers (Python, R, system dependencies, and others).

## Design principles

### Extensibility

Start from a Minimal image and add the dependencies you need. The [extending examples](https://github.com/posit-dev/images-examples/tree/main/extending) show how.

### Security

Images get current system security patches through weekly rebuilds. See [Rebuild and OS policy](#rebuild-and-os-policy). Pinned language versions and the minimal footprint, described below, keep each rebuild small.

### Open and auditable

The image definitions, build tooling, and Containerfiles are public. You can review what goes into each image.

### Configuration-driven builds

A single [configuration file][bakery-configuration] (`bakery.yaml`) defines the following:

| Property | Examples |
|----------|----------|
| [Images][bakery-image] | `connect`, `workbench`, `package-manager` |
| [Versions][bakery-version] | `2026.04.1`, `2026.04.2` |
| [Variants][bakery-variant] | Minimal (`min`), Standard (`std`) |
| [Dependencies][bakery-dependency] | Python, R, Quarto |
| [Operating system][bakery-os] | Ubuntu 24.04, Ubuntu 22.04 |
| Platforms | `linux/amd64`, `linux/arm64` |
| [Tags][bakery-tag] | `latest`, `2026.04.1-ubuntu-24.04` |
| [Registries][bakery-registry] | Docker Hub, GHCR |

### Static, reproducible builds with pinned dependencies

Each `Containerfile` (or `Dockerfile`) is static and supports multiple container build tools (for example, [docker buildx bake](https://github.com/docker/buildx#installing) and [podman](https://podman-desktop.io/docs/installation)). Bakery generates Containerfiles from [Jinja2 templates](https://github.com/posit-dev/images-shared/blob/main/posit-bakery/TEMPLATING.md), resolves [dependency versions][bakery-dependency], and renders templates into build-ready files with no runtime logic.

Each release pins its Python, R, and Quarto versions in its Containerfile. Weekly rebuilds update system packages. Language versions change only in a new release.

### Tested images

Each image version ships a Goss test file (`test/goss.yaml`).

### Minimal dependency footprint

Minimal images include only the Posit product, the base OS, and the system packages the product needs. Fewer packages mean fewer CVEs to triage and simpler SBOMs.

## Multi-platform support

Images on the default OS build for `linux/amd64` and `linux/arm64`. Your container runtime pulls the image for your host architecture.

## Share your feedback

We invite you to join us on [GitHub Discussions](https://github.com/posit-dev/images/discussions) to ask questions and share feedback.

## Code of Conduct

We expect all contributors to adhere to the project's [Code of Conduct](CODE_OF_CONDUCT.md) and create a positive and inclusive community.

## License

Posit licenses these container images and associated tooling under the [MIT License](LICENSE.md).

[bakery-configuration]: https://posit-dev.github.io/images-shared/configuration.html#bakery-configuration
[bakery-image]: https://posit-dev.github.io/images-shared/configuration.html#image
[bakery-version]: https://posit-dev.github.io/images-shared/configuration.html#imageversion
[bakery-variant]: https://posit-dev.github.io/images-shared/configuration.html#imagevariant
[bakery-dependency]: https://posit-dev.github.io/images-shared/configuration.html#dependencyconstraint
[bakery-os]: https://posit-dev.github.io/images-shared/configuration.html#imageversionos
[bakery-tag]: https://posit-dev.github.io/images-shared/configuration.html#tagpattern
[bakery-registry]: https://posit-dev.github.io/images-shared/configuration.html#registry
