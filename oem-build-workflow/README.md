# OEM Build Workflow Concourse Resource

A unified Concourse CI resource type for OEM image builds that:
- Uses **Swift object storage** as the source of truth for tracking builds and downloading artifacts
- Uses **GitHub Actions** only for triggering workflow_dispatch to start builds

This design keeps concerns separate: GitHub Actions is just the build executor, while Swift storage maintains the build history and artifacts.

## Resource Type Configuration

```yaml
resource_types:
  - name: oem-build-workflow
    type: registry-image
    source:
      repository: ghcr.io/canonical/oem-resource-types
      tag: oem-build-workflow
```

## Source Configuration

### Swift Configuration (Required for check/in)

- `project` (required): Project name (e.g., `nantou-noble-oem-24.04d-amd64`)
- `bucket` (optional): Bucket/base path in Swift (default: `github-artifacts`)
- `remote_name` (optional): Name of the rclone remote that is created for Swift (default: `oem-archive`)
- `swift_username` (required): Swift/OpenStack username
- `swift_password` (required): Swift/OpenStack password
- `swift_auth_url` (required): Swift authentication URL
- `swift_region` (optional): Swift region (`OS_REGION_NAME`)
- `swift_domain` (optional): Swift user domain name (`OS_USER_DOMAIN_NAME`)
- `swift_tenant` (optional): Swift tenant or project name (`OS_PROJECT_NAME` or `OS_TENANT_NAME`)
- `swift_tenant_domain` (optional): Swift project domain name (`OS_PROJECT_DOMAIN_NAME`)
- `swift_tenant_id` (optional): Swift tenant ID (`OS_TENANT_ID`)
- `swift_storage_url` (optional): Swift storage URL (`OS_STORAGE_URL`)

### GitHub Configuration (Required for out)

- `github_repository` (required): GitHub repository in format `owner/repo` (e.g., `canonical/oem-pc-image-builder`)
- `github_workflow` (required): Workflow file name (e.g., `build-base-image.yml`)
- `github_ref` (optional): Git reference (branch or tag) to run workflow on (default: `main`)
- `github_token` (required): GitHub personal access token with `repo` scope
- `timeout` (optional): Maximum time to wait for the workflow to complete. Accepts Go/Concourse duration strings (e.g. `1h`, `90m`, `1h30m`) or a plain number of seconds (default: `3600`). Must be a positive finite value.
- `poll_interval` (optional): Seconds to wait between checks of the workflow run (default: `30`)

`out` also uses the Swift options above, when `project` and the Swift credentials are set, to read the run number that the workflow wrote to Swift.

## Behavior

### `check`: Detect new builds in Swift

Queries Swift object storage for build numbers (run numbers) with artifacts.
This is the source of truth for available builds.

**Returns:** List of build numbers as versions

### `in`: Download artifacts from Swift

Records the specified build number and, only when `download: true` is set, downloads its build artifacts from Swift storage. By default no files are downloaded and only the metadata files below are written.

#### Parameters

- `download` (optional): Set to `true` to download the artifacts (default: `false`)
- `file_filter` (optional): Regex pattern to filter the downloaded files (e.g., `.*\.iso$` or `.*\.tar\.zst$`); only used when `download` is `true`

#### Files Created

- Downloaded artifact files (only when `download: true`)
- `run_number`: The build/run number
- `project`: The project name
- `files.txt`: List of downloaded file names

### `out`: Trigger GitHub workflow

Triggers a GitHub Actions workflow_dispatch event to start a new build.
The build artifacts will eventually appear in Swift storage.

#### Parameters

- `inputs` (required): Object containing workflow input parameters

## Example Pipeline

The workflows that are dispatched are the ones in the repository named by `github_repository`; the keys under `params.inputs` must be the `workflow_dispatch` inputs of the workflow named by `github_workflow`, otherwise GitHub rejects the dispatch. An input value that starts with `<` is read from a file in the build directory (for example `<resource-name/run_number`), which is how a run number is passed from one job to the next.

### Base Image Build

The examples below are from the pipelines generated for `canonical/oem-pc-image-builder`: a livefs is downloaded into Swift by one job, and the next job builds the base image from the run number of that download.

```yaml
resources:
  # Downloads a Launchpad livefs build into Swift (download-livefs-artifacts.yml)
  - name: livefs-download
    type: oem-build-workflow
    source:
      project: noble-oem-24.04d
      bucket: livefs-artifacts
      swift_username: ((swift.username))
      swift_password: ((swift.password))
      swift_auth_url: ((swift.auth_url))
      swift_region: ((swift.region))
      swift_tenant: ((swift.tenant))
      github_repository: canonical/oem-pc-image-builder
      github_workflow: download-livefs-artifacts.yml
      github_ref: github
      github_token: ((github.token))

  # Builds the base image from the livefs (build-base-image.yml)
  - name: base-image
    type: oem-build-workflow
    source:
      project: noble-numbat-oem-24.04d
      bucket: github-artifacts
      swift_username: ((swift.username))
      swift_password: ((swift.password))
      swift_auth_url: ((swift.auth_url))
      swift_region: ((swift.region))
      swift_tenant: ((swift.tenant))
      github_repository: canonical/oem-pc-image-builder
      github_workflow: build-base-image.yml
      github_ref: github
      github_token: ((github.token))
      timeout: 3h

jobs:
  - name: download-livefs
    plan:
      - put: livefs-download
        params:
          inputs:
            build_url: https://api.launchpad.net/devel/~oem-archive/+livefs/ubuntu/noble/oem-24.04d/+build/<build-id>

  - name: build-base-image
    plan:
      # Wait for the download to finish; only the run number is needed
      - get: livefs-download
        passed: [download-livefs]
        trigger: true
      # Trigger the build with the run number of the download
      - put: base-image
        timeout: 3h
        params:
          inputs:
            config_file: nantou-images.yml
            image_name: noble-numbat-oem-24.04d
            run_number: <livefs-download/run_number

  - name: consume-base-image
    plan:
      # Wait for the build and download its artifacts
      - get: base-image
        passed: [build-base-image]
        trigger: true
        params:
          download: true
          file_filter: '.*\.iso$'

      # Use the artifacts
      - task: use-image
        config:
          platform: linux
          image_resource:
            type: registry-image
            source: {repository: ubuntu, tag: "22.04"}
          inputs:
            - name: base-image
          run:
            path: bash
            args:
              - -c
              - |
                echo "Build number: $(cat base-image/run_number)"
                echo "Downloaded files:"
                cat base-image/files.txt
                ls -lh base-image/*.iso
```

### Sideload Package Build

```yaml
resources:
  - name: sideload-pkg
    type: oem-build-workflow
    source:
      project: nantou-noble-linux-oem
      bucket: github-artifacts/sideload
      swift_username: ((swift.username))
      swift_password: ((swift.password))
      swift_auth_url: ((swift.auth_url))
      swift_region: ((swift.region))
      github_repository: canonical/oem-pc-image-builder
      github_workflow: build-sideload-package.yml
      github_ref: github
      github_token: ((github.token))

jobs:
  - name: build-sideload
    plan:
      - put: sideload-pkg
        params:
          inputs:
            config_file: nantou-sideloads.yml
            sideload_name: nantou-noble-linux-oem

  - name: use-sideload
    plan:
      - get: sideload-pkg
        passed: [build-sideload]
        trigger: true
        params:
          download: true
          file_filter: '.*\.tar\.zst$'
```

### Image with Dependencies

A combined image is built by a workflow that takes the base image and the sideloads from the image configuration, so the job only needs to wait for them (`passed`) and does not download them:

```yaml
resources:
  - name: final-image
    type: oem-build-workflow
    source:
      project: nantou-noble-final
      github_workflow: sidedish-image.yml
      # ... Swift and GitHub config

jobs:
  - name: build-final-image
    plan:
      # Wait for the dependencies
      - get: base-image
        passed: [build-base-image]
      - get: sideload-pkg
        passed: [build-sideload]

      # Trigger the final image build
      - put: final-image
        params:
          inputs:
            config_file: nantou-images.yml
            image_name: nantou-noble-final
```

## Design Rationale

### Why separate GitHub and Swift?

1. **Swift is the source of truth**: Build artifacts in Swift determine what's available
2. **GitHub is transient**: Workflow runs are execution logs, not the build registry
3. **Simpler pipelines**: `check`/`get` from one source (Swift), `put` to trigger builds (GitHub)
4. **Decoupled concerns**: Build execution (GitHub) vs. artifact storage (Swift)

### Workflow

```
┌─────────────────────────────────────────────────────────────┐
│  Concourse: put → GitHub workflow_dispatch                  │
└─────────────┬───────────────────────────────────────────────┘
              │ Trigger build
              ↓
┌─────────────────────────────────────────────────────────────┐
│  GitHub Actions: Execute build workflow                     │
│  1. Build image/package                                     │
│  2. Upload to Swift: bucket/project/run_number/             │
└─────────────┬───────────────────────────────────────────────┘
              │ Artifacts appear
              ↓
┌─────────────────────────────────────────────────────────────┐
│  Swift Storage: github-artifacts/project/123/image.iso      │
└─────────────┬───────────────────────────────────────────────┘
              │ New build detected
              ↓
┌─────────────────────────────────────────────────────────────┐
│  Concourse: check → finds new run number in Swift           │
│  Concourse: get → downloads artifacts from Swift            │
└─────────────────────────────────────────────────────────────┘
```

## Building the Docker Image

### Automated Builds

The Docker image is built, smoke-tested and pushed to GitHub Container Registry by the repository-wide workflow when changes are pushed to `main`. The image is available at:

```
ghcr.io/canonical/oem-resource-types:oem-build-workflow
```

See [.github/workflows/container.yml](../.github/workflows/container.yml) for the CI/CD configuration.

### Manual Build

```bash
cd oem-build-workflow
docker build -t ghcr.io/canonical/oem-resource-types:oem-build-workflow-dev .
```

## Migrating from Separate Resources

**Before:**
```yaml
resources:
  - name: trigger-build
    type: github-workflow  # For triggering
  - name: get-artifacts
    type: swift-artifact   # For downloading
```

**After:**
```yaml
resources:
  - name: build
    type: oem-build-workflow  # Both trigger and download
    source:
      project: my-project
      # Swift config for check/in
      swift_username: ((swift.username))
      # ...
      # GitHub config for out
      github_repository: org/repo
      # ...
```

## Requirements

- Python 3
- python3-requests (for GitHub API)
- rclone (for Swift storage)

## License

GNU Lesser General Public License version 3, see [`LICENSE`](LICENSE). Unlike most resource types in this repository, which are MIT licensed, this directory is not MIT licensed.

The image also contains the license text as `/usr/share/common-licenses/LGPL-3` (from the `base-files` package of the base image).
