[![GitHub: canonical/oem-resource-types](https://img.shields.io/badge/GitHub-canonical%2Foem%E2%80%90resource%E2%80%90types-darkgreen.svg)](https://github.com/canonical/oem-resource-types) [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT) [![Bash](https://img.shields.io/badge/Language-Bash-red.svg)](https://www.gnu.org/software/bash/) [![Container images](https://github.com/canonical/oem-resource-types/actions/workflows/container.yml/badge.svg)](https://github.com/canonical/oem-resource-types/actions/workflows/container.yml)
# http-resource
[Concourse CI](https://concourse-ci.org/)'s http-resource to watch and download HTTP URL by curl.

## Config 

### Resource Type

```yaml
resource_types:
- name: http
  type: registry-image
  source:
    repository: ghcr.io/canonical/oem-resource-types
    tag: http
```

### Resource

* url: **Required**
* digest: Optional, check 'etag' in HTTP headers by default if HTTP headers contain it or it will download the content to generate the checksum.

```yaml
resources:
- name: iso
  icon: ubuntu
  type: http
  check_every: 5m
  source:
    url: https://cdimage.ubuntu.com/daily-live/current/jammy-desktop-amd64.iso
    digest: etag
- name: kernels
  icon: penguin
  type: http
  check_every: 5m
  source:
    url: https://kernel.ubuntu.com/~kernel-ppa/mainline/
```

#### get step params

 * download: Optional, true or false. False by default.

### Job Example

```yaml
jobs:
- name: check-isoinfo
  plan:
  - get: iso
    params:
      download: true
    trigger: true
  - task: check
    config:
      platform: linux
      image_resource:
        type: registry-image
        source:
          repository: ubuntu
          tag: latest
      inputs:
        - name: iso
      run:
        path: sh
        args:
        - -exc
        - |
          export DEBIAN_FRONTEND=noninteractive
          apt-get update -q -q
          apt-get install --yes --no-install-recommends genisoimage
          isoinfo -d -i iso/jammy-desktop-amd64.iso
- name: check-kernels
  plan:
  - get: kernels
    params:
      download: true
    trigger: true
  - task: check
    config:
      platform: linux
      image_resource:
        type: registry-image
        source:
          repository: ubuntu
          tag: latest
      inputs:
        - name: kernels
      run:
        path: sh
        args:
        - -exc
        - |
        grep -o 'href="v[^"]*"' kernels/mainline | grep -o '[0-9][^/]*' | sort -V
```
