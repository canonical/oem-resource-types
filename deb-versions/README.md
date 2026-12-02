[![GitHub: canonical/oem-resource-types](https://img.shields.io/badge/GitHub-canonical%2Foem%E2%80%90resource%E2%80%90types-darkgreen.svg)](https://github.com/canonical/oem-resource-types) [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT) [![Bash](https://img.shields.io/badge/Language-Bash-red.svg)](https://www.gnu.org/software/bash/) [![Container images](https://github.com/canonical/oem-resource-types/actions/workflows/container.yml/badge.svg)](https://github.com/canonical/oem-resource-types/actions/workflows/container.yml)
# deb-versions-resource
[concourse-ci](https://concourse-ci.org/)'s deb-versions-resource to watch the versions of Debian binary packages and download those Debian binary packages.

## Config 

### Resource Type

```yaml
resource_types:
- name: resource-deb-versions
  type: registry-image
  source:
    repository: ghcr.io/canonical/oem-resource-types
    tag: deb-versions
```

### Resource

* mirror: optional, http://archive.ubuntu.com/ubuntu/ by default.
* codename: optional, if you want to use the general archives of Debian or Ubuntu.
* arch: optional, target architecture (e.g., amd64, arm64, armhf). If not specified, uses the host architecture.
* archive: optional, the line of source list or ppa:YourName/YourPPA for Ubuntu.
* fingerprint: optional, the finerprint of the PPA.
* username: optional, the username of the private PPA.
* password: optional, the password of the private PPA.
* http_proxy: optional, HTTP proxy URL used by apt and the keyserver lookup.
* https_proxy: optional, proxy URL for HTTPS archives, same as http_proxy by default.
* packages: **required**, the Debian binary packages.
* download: optional, false by default.
* allow_not_found: optional, false by default, allow any package not found
* if_any_found: optional, false by default, if any package is found. This option will override allow_not_found.

```yaml
resources:
- name: versions
  icon: counter
  type: resource-deb-versions
  check_every: 30m
  source:
    mirror: http://deb.debian.org/debian
    codename: buster
    archive: "deb [arch=amd64] http://dl.google.com/linux/chrome/deb/ stable main"
    fingerprint: EB4C1BFD4F042F6DDDCCEC917721F63BD38B4796
    download: true
    packages:
      - firefox-esr
      - google-chrome-stable
```

### Example

```yaml
jobs:
- name: check-versions
  plan:
  - get: versions
    trigger: true
  - task: check
    config:
      platform: linux
      image_resource:
        type: registry-image
        source:
          repository: busybox
      inputs:
        - name: versions
      run:
        path: sh
        args:
        - -exc
        - |
          cd versions
          cat versions.log
          ls -lh *
```
