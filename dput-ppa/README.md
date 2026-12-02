[![GitHub: canonical/oem-resource-types](https://img.shields.io/badge/GitHub-canonical%2Foem%E2%80%90resource%E2%80%90types-darkgreen.svg)](https://github.com/canonical/oem-resource-types) [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT) [![Bash](https://img.shields.io/badge/Language-Bash-red.svg)](https://www.gnu.org/software/bash/) [![Container images](https://github.com/canonical/oem-resource-types/actions/workflows/container.yml/badge.svg)](https://github.com/canonical/oem-resource-types/actions/workflows/container.yml)
# dput-ppa-resource
[concourse-ci](https://concourse-ci.org/)'s dput-ppa-resource

It only supports the put step.

## Config

### Resource Type

```yaml
resource_types:
- name: resource-dput-ppa
  type: registry-image
  source:
    repository: ghcr.io/canonical/oem-resource-types
    tag: dput-ppa
```

### Resource

* fingerprint: **Required**
* passphrase: **Required**
* private_key: **Required**
* ppa: Optional. You can provide it later in the put step.

```yaml
resources:
- name: dput
  icon: package-up
  type: resource-dput-ppa
  source:
    ppa: ppa:username/ppa-name
    fingerprint: FingerprintOfGPGKey
    passphrase: PassphraseOfGPGPrivateKey
    private_key: |
    -----BEGIN PGP PRIVATE KEY BLOCK-----
    ...
    ...
    ...
    -----END PGP PRIVATE KEY BLOCK-----
```

### put step

* path: **Required**. Specify a path and all *_source.changes under that path will be signed and dput into the PPA.
* ppa: Optional. You can provide it earlier in the resources.

```yaml
- put: dput
  params:
    ppa: ppa:username/ppa-name
    path: SomeFolderInTask
```
```shell
# It acts like the following commands.
$ echo "$private_key" > private.key
$ echo "$passphrase" | gpg --passphrase-fd 0 --pinentry-mode loopback --import private.key
$ rm private.key
$ find "$path" -name '*_source.changes' | while read -r package; do
> echo "$passphrase" | debsign -p'gpg --passphrase-fd 0 --pinentry-mode loopback' -S -k"$fingerprint" "$package"
> dput "$ppa" "$package"
> done
```
