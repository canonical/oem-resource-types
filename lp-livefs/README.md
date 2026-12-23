# lp-livefs-resource
[concourse-ci](https://concourse-ci.org/)'s lp-livefs-resource to watch and trigger [Launchpad live filesystem (livefs)](https://help.launchpad.net/Packaging/LiveFS) builds through the Launchpad API.

## Config

### Resource Type

```yaml
resource_types:
- name: lp-livefs
  type: registry-image
  check_every: 24h
  source:
    repository: ghcr.io/canonical/oem-resource-types
    tag: lp-livefs
  defaults:
    oauth_consumer_key: ((lp-api.oauth_consumer_key))
    oauth_token: ((lp-api.oauth_token))
    oauth_token_secret: ((lp-api.oauth_token_secret))
```

### Resource

* livefs: **required**, the Launchpad livefs as `~owner/+livefs/distribution/series/name`, e.g. `~oem-archive/+livefs/ubuntu/resolute/oem-26.04a`.
* arch: **optional**, the architecture to build for with `put`, default `amd64`.
* oauth_consumer_key: **required**, the Launchpad OAuth consumer key.
* oauth_token: **required**, the Launchpad OAuth access token.
* oauth_token_secret: **required**, the Launchpad OAuth access token secret.

```yaml
resources:
- name: livefs
  type: lp-livefs
  icon: disc
  check_every: 30m
  source:
    livefs: ~oem-archive/+livefs/ubuntu/resolute/oem-26.04a
    arch: amd64
```

The version of this resource is the Launchpad API link of a build, e.g. `https://api.launchpad.net/devel/~oem-archive/+livefs/ubuntu/resolute/oem-26.04a/+build/492238`.

### check step

Lists the builds of the livefs that finished with `Successfully built`, oldest first. The first check only returns the latest successful build. The `arch` source option is not used by `check`.

### get step

* download_artifacts: **optional**, `true` to download every file of the build into the resource directory, default `false`. The step fails if any file fails to download.

When `download_artifacts` is not set, only a `build.web_link` file with the web URL of the build is written.

The metadata of the version contains the `link` to the build page.

```yaml
- get: livefs
  trigger: true
  params:
    download_artifacts: true
```

### put step

Requests a new build of the livefs, waits for it to finish (polling every 5 minutes, so set a `timeout` that covers the build) and fails unless the build is `Successfully built`. The new build is the output version.

* ppa: **optional**, the archive to build from, e.g. `~oem-archive/ubuntu/ruisui`. Default is the main archive of the distribution.
* pocket: **optional**, the pocket of the archive to build from, default `Release`.
* metadata: **optional**, key/value pairs passed to Launchpad as the build metadata override.

```yaml
- put: livefs
  timeout: 4h
  params:
    ppa: ~oem-archive/ubuntu/ruisui
    pocket: Release
    metadata:
      project: ubuntu-oem
      image_targets: ruisui
```

## License

GNU Lesser General Public License version 3, see [`LICENSE`](LICENSE). Unlike most resource types in this repository, which are MIT licensed, this directory is not MIT licensed.

The image also contains the license text as `/usr/share/common-licenses/LGPL-3` (from the `base-files` package of the base image).
