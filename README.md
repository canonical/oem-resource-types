[![GitHub: canonical/oem-resource-types](https://img.shields.io/badge/GitHub-canonical%2Foem%E2%80%90resource%E2%80%90types-darkgreen.svg)](https://github.com/canonical/oem-resource-types) [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT) [![Bash](https://img.shields.io/badge/Language-Bash-red.svg)](https://www.gnu.org/software/bash/) [![Container images](https://github.com/canonical/oem-resource-types/actions/workflows/container.yml/badge.svg)](https://github.com/canonical/oem-resource-types/actions/workflows/container.yml)

# OEM Concourse CI Resource Types

A consolidated collection of Concourse CI resource types maintained for Canonical OEM Enablement pipelines and published as tags under a single GitHub Container Registry image:

```text
ghcr.io/canonical/oem-resource-types:<tag>
```

## Usage in Concourse CI

Reference any resource type with `repository: ghcr.io/canonical/oem-resource-types` and the matching `tag`:

```yaml
resource_types:
- name: mattermost
  type: registry-image
  check_every: 24h
  source:
    repository: ghcr.io/canonical/oem-resource-types
    tag: mattermost-notification
```

## Resource Types Catalog

| Directory | GHCR Tag(s) | Base Image | Description | Upstream Source (Imported SHA) |
| --- | --- | --- | --- | --- |
| [`autopkgtest/`](autopkgtest/) | `autopkgtest`, `autopkgtest-focal`, `autopkgtest-jammy`, `autopkgtest-noble`, `autopkgtest-resolute` | `ubuntu:${TAG}` | Run autopkgtest suites | [`fourdollars/autopkgtest-resource`](https://github.com/fourdollars/autopkgtest-resource) (`c9fc811`) |
| [`deb-versions/`](deb-versions/) | `deb-versions` | `ubuntu:focal` | Watch versions of Debian binary packages | [`fourdollars/deb-versions-resource`](https://github.com/fourdollars/deb-versions-resource) (`a0c6e88`) |
| [`dput-ppa/`](dput-ppa/) | `dput-ppa` | `ubuntu:latest` | Upload Debian source packages to Ubuntu PPAs via `dput` | [`fourdollars/dput-ppa-resource`](https://github.com/fourdollars/dput-ppa-resource) (`f425bf0`) |
| [`http/`](http/) | `http` | `alpine:latest` | Watch and download HTTP URLs with `curl` | [`fourdollars/http-resource`](https://github.com/fourdollars/http-resource) (`6766206`) |
| [`jenkins/`](jenkins/) | `jenkins` | `alpine:latest` | Watch and trigger Jenkins builds via Jenkins API | [`fourdollars/jenkins-resource`](https://github.com/fourdollars/jenkins-resource) (`4524a73`) |
| [`jira/`](jira/) | `jira` | `alpine:latest` | Interact with the Jira API | [`fourdollars/jira-resource`](https://github.com/fourdollars/jira-resource) (`0a79e57`) |
| [`launchpad-bug/`](launchpad-bug/) | `launchpad-bug` | `ubuntu:jammy` | Watch and update Launchpad bugs | [`fourdollars/launchpad-bug-resource`](https://github.com/fourdollars/launchpad-bug-resource) (`f74cdfc`) |
| [`lp-api/`](lp-api/) | `lp-api` | `ubuntu:jammy` | Interact with `https://api.launchpad.net/` using `lp-api` | [`fourdollars/lp-api-resource`](https://github.com/fourdollars/lp-api-resource) (`00483c6`) |
| [`lp-livefs/`](lp-livefs/) | `lp-livefs` | `ubuntu:jammy-20230816` | Watch and trigger Launchpad livefs builds | [`canonical/concourse-lp-livefs-resource`](https://github.com/canonical/concourse-lp-livefs-resource) (`c8df36b`) |
| [`mattermost-notification/`](mattermost-notification/) | `mattermost-notification` | `alpine:latest` | Send notifications to Mattermost incoming webhooks | [`fourdollars/mattermost-notification-resource`](https://github.com/fourdollars/mattermost-notification-resource) (`08b2f99`) |
| [`oem-build-workflow/`](oem-build-workflow/) | `oem-build-workflow` | `ubuntu:26.04` | Trigger GitHub Actions workflows and track their artifacts in Swift | `concourse/oem-build-workflow-resource` in [`canonical/oem-pc-image-builder`](https://github.com/canonical/oem-pc-image-builder) (`661e0cf`) |
| [`rclone/`](rclone/) | `rclone` | `rclone/rclone:latest` | Sync and transfer files using `rclone` | [`fourdollars/rclone-resource`](https://github.com/fourdollars/rclone-resource) (`be99a4d`) |
| [`samba/`](samba/) | `samba` | `alpine:latest` | Interact with Samba/SMB shares | [`fourdollars/samba-resource`](https://github.com/fourdollars/samba-resource) (`ee04a3d`) |
| [`trigger/`](trigger/) | `trigger` | `alpine:latest` | Generate a fresh digest on each `check` or `out` to trigger downstream jobs | [`fourdollars/trigger-resource`](https://github.com/fourdollars/trigger-resource) (`8fe0567`) |
| [`webdav/`](webdav/) | `webdav` | `ubuntu:latest` | Watch and transfer files over WebDAV using `cadaver` | [`fourdollars/webdav-resource`](https://github.com/fourdollars/webdav-resource) (`667395e`) |

## Build & Release Workflow

Images are built, smoke-tested, and published by [`.github/workflows/container.yml`](.github/workflows/container.yml):

- **Pull requests to `main`:** Lints, builds, and smoke-tests only changed resource directories without pushing.
- **Pushes to `main`:** Builds, smoke-tests, and publishes changed resource directories (or all 19 tags if the workflow itself changes) to `ghcr.io/canonical/oem-resource-types`.
- **Weekly rebuild (`0 0 * * SUN` UTC):** Rebuilds and publishes all 19 tags to pick up upstream base image and package security updates.
- **Manual dispatch (`workflow_dispatch`):** Rebuild `all` or any single resource directory on demand.

## License

The repository is licensed under the MIT License, see [`LICENSE`](LICENSE), except for these resource types, which are licensed under the GNU Lesser General Public License version 3:

| Directory | License |
| --- | --- |
| [`lp-livefs/`](lp-livefs/) | LGPL-3.0 |
| [`oem-build-workflow/`](oem-build-workflow/) | LGPL-3.0 |

See each resource directory's `LICENSE` file.
