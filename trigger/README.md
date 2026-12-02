[![GitHub: canonical/oem-resource-types](https://img.shields.io/badge/GitHub-canonical%2Foem%E2%80%90resource%E2%80%90types-darkgreen.svg)](https://github.com/canonical/oem-resource-types) [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT) [![Bash](https://img.shields.io/badge/Language-Bash-red.svg)](https://www.gnu.org/software/bash/) [![Container images](https://github.com/canonical/oem-resource-types/actions/workflows/container.yml/badge.svg)](https://github.com/canonical/oem-resource-types/actions/workflows/container.yml)
# trigger-resource
[concourse-ci](https://concourse-ci.org/)'s trigger-resource to generate random digest everytime when it checks or puts.

![trigger-all-jobs](diagram.png)
![chain-jobs](chain-jobs.png)

## Config 

### Resource Type

```yaml
resource_types:
- name: trigger
  type: registry-image
  check_every: never
  source:
    repository: ghcr.io/canonical/oem-resource-types
    tag: trigger
```

### Resource

```yaml
resources:
- name: trigger-all-jobs
  icon: restart
  type: trigger
  check_every: never
  webhook_token: secret
- name: trigger-job1
  icon: restart
  type: trigger
  check_every: never
  webhook_token: secret
- name: trigger-job2
  icon: restart
  type: trigger
  check_every: never
  webhook_token: secret
- name: trigger-job3
  icon: restart
  type: trigger
  check_every: never
  webhook_token: secret
```

### Example

![trigger-all-jobs](diagram.png)

```yaml
jobs:
- name: job1
  disable_manual_trigger: true
  plan:
  - get: trigger-all-jobs
    trigger: true
  - task: check
    config:
      platform: linux
      image_resource:
        type: registry-image
        source:
          repository: alpine
          tag: latest
      run:
        path: sh
        args:
        - -exc
        - |
          echo "Job 1"
- name: job2
  disable_manual_trigger: true
  plan:
  - get: trigger-all-jobs
    trigger: true
  - task: check
    config:
      platform: linux
      image_resource:
        type: registry-image
        source:
          repository: alpine
          tag: latest
      run:
        path: sh
        args:
        - -exc
        - |
          echo "Job 2"
- name: job3
  disable_manual_trigger: true
  plan:
  - get: trigger-all-jobs
    trigger: true
  - task: check
    config:
      platform: linux
      image_resource:
        type: registry-image
        source:
          repository: alpine
          tag: latest
      run:
        path: sh
        args:
        - -exc
        - |
          echo "Job 3"
```

![chain-jobs](chain-jobs.png)

```yaml
jobs:
- name: job1
  disable_manual_trigger: true
  plan:
  - get: trigger-job1
    trigger: true
  - task: check
    config:
      platform: linux
      image_resource:
        type: registry-image
        source:
          repository: alpine
          tag: latest
      run:
        path: sh
        args:
        - -exc
        - |
          echo "Job 1"
  - put: trigger-job2
- name: job2
  disable_manual_trigger: true
  plan:
  - get: trigger-job2
    trigger: true
    passed: [job1]
  - task: check
    config:
      platform: linux
      image_resource:
        type: registry-image
        source:
          repository: alpine
          tag: latest
      run:
        path: sh
        args:
        - -exc
        - |
          echo "Job 2"
  - put: trigger-job3
- name: job3
  disable_manual_trigger: true
  plan:
  - get: trigger-job3
    trigger: true
    passed: [job2]
  - task: check
    config:
      platform: linux
      image_resource:
        type: registry-image
        source:
           repository: alpine
           tag: latest
       run:
         path: sh
         args:
         - -exc
         - |
           echo "Job 3"
```
