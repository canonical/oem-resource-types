[![GitHub: canonical/oem-resource-types](https://img.shields.io/badge/GitHub-canonical%2Foem%E2%80%90resource%E2%80%90types-darkgreen.svg)](https://github.com/canonical/oem-resource-types) [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT) [![Bash](https://img.shields.io/badge/Language-Bash-red.svg)](https://www.gnu.org/software/bash/) [![Container images](https://github.com/canonical/oem-resource-types/actions/workflows/container.yml/badge.svg)](https://github.com/canonical/oem-resource-types/actions/workflows/container.yml)
# webdav-resource
[concourse-ci](https://concourse-ci.org/)'s webdav-resource

It only supports to get/put files under single folder.

## Config

### Resource Type

```yaml
resource_types:
- name: resource-webdav
  type: registry-image
  source:
    repository: ghcr.io/canonical/oem-resource-types
    tag: webdav
```

### Resource

* domain: **required**
* ssl: true by default
* port: optional
* username: optional
* password: optional
* path: optional
* overwrite: optional, true by default and it can be overriden by params.overwrite of put step below.

```yaml
resources:
- name: storage
  type: resource-webdav
  source:
    domain: domain.name.or.ip
    ssl: false
    port: 8080
    username: YourUserName
    password: YourPassWord
    path: PrimaryFolder
    overwrite: false
```

### get step

* path: optional
* files: optional
* skip: optional, set true if you just want to list files and folders.

```yaml
- get: storage
  params:
    path: SecondaryFolder
    files:
      - file1.txt
      - file2.txt
    skip: false
```
```shell
# It acts like the following commands.
$ cd /tmp/build/get
$ echo "mget file1.txt file2.txt" | cadaver http://domain.name.or.ip:8080/PrimaryFolder/SecondaryFolder
```

### put step

* from: **required**
* files: optional
* overwrite: optional
* path: optional
* no_get: optional (recommended). Set `no_get: true` on the `put` step if you don't want the [implicit get step](https://concourse-ci.org/jobs.html#put-step) after the `put` step to download the same content again. (`get_params: {skip: true}` is also supported for backward compatibility.)

```yaml
- put: storage
  params:
    from: SomeFolderInTask
    files:
      - file1.txt
      - file2.txt
    overwrite: false
    path: SecondaryDirectory
  no_get: true
```
```shell
# It acts like the following commands.
$ cd /tmp/build/put/SomeFolderInTask
$ echo "ls" | cadaver http://domain.name.or.ip:8080/PrimaryFolder/SecondaryFolder | grep -P file1.txt\|file2.txt || \
  echo "mput file1.txt file2.txt" | cadaver http://domain.name.or.ip:8080/PrimaryFolder/SecondaryFolder
```
