[![GitHub: canonical/oem-resource-types](https://img.shields.io/badge/GitHub-canonical%2Foem%E2%80%90resource%E2%80%90types-darkgreen.svg)](https://github.com/canonical/oem-resource-types) [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT) [![Bash](https://img.shields.io/badge/Language-Bash-red.svg)](https://www.gnu.org/software/bash/) [![Container images](https://github.com/canonical/oem-resource-types/actions/workflows/container.yml/badge.svg)](https://github.com/canonical/oem-resource-types/actions/workflows/container.yml)
# rclone-resource
[rclone](https://rclone.org/)'s resource

* Known Issue
  * It doesn't support WebDAV for digest authentication. [webdav: Support for digest authentication #2110](https://github.com/rclone/rclone/issues/2110)

## Config

### Resource Type

```yaml
resource_types:
- name: resource-rclone
  type: registry-image
  source:
    repository: ghcr.io/canonical/oem-resource-types
    tag: rclone
```

### Resource

* remote: **required**
* config: **required**
* path: optional, if not specified, it will watch the root folder.
* files: optional, if not specified, it will watch the whole folder.
* args: optional, the arguments list passed to `rclone copy`.

```yaml
resources:
- name: storage
  type: resource-rclone
  source:
    remote: webdavRemote
    config: |
      [webdavRemote]
      type = webdav
      url = https://webdav.some.where/share/project/
      vendor = other
      user = hello-kitty
      pass = e3b0c44298fc1-149afbf4c8996fb92427ae41
    path: First/Path
```

### check step

It will use `rclone lsjson` to watch the changes.

```shell
# It acts like the following command.
$ rclone lsjson webdavRemote:First/Path
```

### get step

* path: optional
* files: optional, if specified, it will overwrite the files in source.
* skip: optional, set true if you just want to list files and folders.
* args: optional, the arguments list passed to `rclone copy`.

```yaml
- get: storage
  params:
    folder: Second/Folder
    files:
      - file1.txt
      - file2.txt
```
```shell
# It acts like the following commands.
$ cd /tmp/build/get
$ rclone copy webdavRemote:First/Path/Second/Folder/file1.txt .
$ rclone copy webdavRemote:First/Path/Second/Folder/file2.txt .
```

### put step

* from: **required**
* files: optional, if not specified, it will copy all files under 'from'.
* folder: optional
* args: optional, the arguments list passed to `rclone copy`.
* no_get: optional (recommended). Set `no_get: true` on the `put` step if you don't want the [implicit get step](https://concourse-ci.org/jobs.html#put-step) after the `put` step to download the same content again. (`get_params: {skip: true}` is also supported for backward compatibility.)

```yaml
- put: storage
  params:
    args:
      - --ignore-times
    from: SomeFolderInTask
    files:
      - file1.txt
      - file2.txt
    folder: Second/Folder
  no_get: true
```
```shell
# It acts like the following commands.
$ cd /tmp/build/put
$ rclone copy --ignore-times SomeFolderInTask/file1.txt webdavRemote:First/Path/Second/Folder
$ rclone copy --ignore-times SomeFolderInTask/file2.txt webdavRemote:First/Path/Second/Folder
```
