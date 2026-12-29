<!---
 Licensed to the Apache Software Foundation (ASF) under one or more
 contributor license agreements.  See the NOTICE file distributed with
 this work for additional information regarding copyright ownership.
 The ASF licenses this file to You under the Apache License, Version 2.0
 (the "License"); you may not use this file except in compliance with
 the License.  You may obtain a copy of the License at

      http://www.apache.org/licenses/LICENSE-2.0

 Unless required by applicable law or agreed to in writing, software
 distributed under the License is distributed on an "AS IS" BASIS,
 WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 See the License for the specific language governing permissions and
 limitations under the License.
-->
# Apache Maven Shared GitHub Actions

current branch is [v5](https://github.com/apache/maven-gh-actions-shared/tree/v5)

# Usage

Create GitHub workflow in project workspace referencing [shared `maven-verify.yml@v5`](https://github.com/apache/maven-gh-actions-shared/blob/v5/.github/workflows/maven-verify.yml):

```
.github/workflows/maven-verify.yml
```

 with content:

```yaml
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
# distributed with this work for additional information
# regarding copyright ownership.  The ASF licenses this file
# to you under the Apache License, Version 2.0 (the
# "License"); you may not use this file except in compliance
# with the License.  You may obtain a copy of the License at
#
#       http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing,
# software distributed under the License is distributed on an
# "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
# KIND, either express or implied.  See the License for the
# specific language governing permissions and limitations
# under the License.

name: Verify

on:
  push:
  pull_request:

jobs:
  build:
    name: Verify
    uses: apache/maven-gh-actions-shared/.github/workflows/maven-verify.yml@v5

```

## Events that can trigger workflows

In such configuration, workflow can be executed at the same time twice for two separate events.

It can occur when we create PR for branch from the same repository, we have two events:
- `push` on branch
- `pull_request` on PR for the same branch

In order to minimize resource consumption, shared workflow from version `v2`
detect such situation and skip the execution for `pull_request` event
if `PR` is created for local branch: see #30.

Only workflow for PR from external forks will be executed.

## Breaking changes in V3

 - replace `maven_version` by `maven-matrix` and `ff-maven`
 - rename `maven_args` to `maven-args`
 - remove not used `verify-site-goal`

# Additional configurations

## Attach logs on failure

We can store some logs of execution in case of failure as workflow attachments:

```yaml
...
    uses: apache/maven-gh-actions-shared/.github/workflows/maven-verify.yml@v5
    with:
      failure-upload-path: |
        **/target/surefire-reports/*
```

## Excludes from build matrix

```yaml
...
    uses: apache/maven-gh-actions-shared/.github/workflows/maven-verify.yml@v5
    with:
      matrix-exclude: >
        [ 
          {"jdk": "8"},   # exclude jdk 8 from all builds
          {"os": "windows-latest"}, # exclude windows from all builds
          {"jdk": "8", "os": "windows-latest"} # exclude jkd 8 on windows
        ]
```

## Change default goals

```yaml
...
    uses: apache/maven-gh-actions-shared/.github/workflows/maven-verify.yml@v5
    with:
      ff-goal: 'install'
      verify-goal: 'install -P run-its'
```

## Testing against different Maven versions

```yaml
...
    uses: apache/maven-gh-actions-shared/.github/workflows/maven-verify.yml@v5
    with:
      ff-maven: "3.8.6"                     # Maven version for fail-fast-build
      maven-matrix: '[ "3.2.5", "3.8.6" ]'  # Maven versions matrix for verify builds
```

## Testing with Maven 4

```yaml
...
    uses: apache/maven-gh-actions-shared/.github/workflows/maven-verify.yml@v5
    with:
      maven4-enabled: true
      maven4-version: 'xxx'    # only needed if you want to override default
      verify-goal: 'verify'    # only needed if project doesn't have a run-its profile
```

## Build with Maven 4 only

```yaml
...
    uses: apache/maven-gh-actions-shared/.github/workflows/maven-verify.yml@v5
    with:
      maven4-build: true
```

## Disable matrix build - only fail-fast build

```yaml
...
    uses: apache/maven-gh-actions-shared/.github/workflows/maven-verify.yml@v5
    with:
      matrix-enabled: false
```

## More options

More options with default values can be found in workflow source in `inputs` section:

https://github.com/apache/maven-gh-actions-shared/blob/v5/.github/workflows/maven-verify.yml


# Actionlint

Lint a repository's own GitHub Actions workflows with
[actionlint](https://github.com/rhysd/actionlint) — workflow syntax, expression
contexts, and embedded shell (via shellcheck). It runs through
`github/super-linter` restricted to the GitHub Actions validator, because the ASF
allowed-actions policy permits GitHub-owned actions but not the stand-alone
actionlint action/image.

Create `.github/workflows/actionlint.yml` in the consuming repository:

```yaml
name: Actionlint

on:
  push:
    branches:
      - master
    paths:
      - '.github/workflows/**'
  pull_request:
    branches:
      - master
    paths:
      - '.github/workflows/**'

jobs:
  actionlint:
    uses: apache/maven-gh-actions-shared/.github/workflows/actionlint.yml@v5
```

Adjust `branches` to the consuming repository's default branch (e.g. `main`).

Run-cancellation (`concurrency`) is handled inside the shared workflow, so the
caller does not need its own `concurrency` block.

Optional input `validate-all-codebase` (default `true`) lints every workflow file;
set it to `false` to lint only files changed in the event's commit range.


# Release drafter configuration

## Only default branch

We need to add an action referencing [shared `release-drafter.yml@v5`](https://github.com/apache/maven-gh-actions-shared/blob/v5/.github/workflows/release-drafter.yml):

```
.github/workflows/release-drafter.yml
```

with content:

```yml
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
# distributed with this work for additional information
# regarding copyright ownership.  The ASF licenses this file
# to you under the Apache License, Version 2.0 (the
# "License"); you may not use this file except in compliance
# with the License.  You may obtain a copy of the License at
#
#       http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing,
# software distributed under the License is distributed on an
# "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
# KIND, either express or implied.  See the License for the
# specific language governing permissions and limitations
# under the License.
   
name: Release Drafter
on:
  push:
    branches:
      - master
  workflow_dispatch:

jobs:
  update_release_draft:
    uses: apache/maven-gh-actions-shared/.github/workflows/release-drafter.yml@v5
```

and configuration:

```
.github/release-drafter.yml
```

with content:

```yml
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
# distributed with this work for additional information
# regarding copyright ownership.  The ASF licenses this file
# to you under the Apache License, Version 2.0 (the
# "License"); you may not use this file except in compliance
# with the License.  You may obtain a copy of the License at
#
#       http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing,
# software distributed under the License is distributed on an
# "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
# KIND, either express or implied.  See the License for the
# specific language governing permissions and limitations
# under the License.

_extends: maven-gh-actions-shared
tag-template: <project-tag-prefix>-$RESOLVED_VERSION
```

## Multiple versions from multiple branches

We need to change a branch name in `.github/workflows/release-drafter.yml` in each branch:

```yml
name: Release Drafter
on:
  push:
    branches:
      - branch-name # e.g., maven-4.0.x
  workflow_dispatch:

jobs:
  update_release_draft:
    uses: apache/maven-gh-actions-shared/.github/workflows/release-drafter.yml@v5
```


## pre-release, beta versions

To have a `pre-release`, beta versions we need add to `.github/release-drafter.yml`

```yml
include-pre-releases: true
prerelease: true
```

## Specific configuration per branch

Each branch has its own configuration file in `.github/release-drafter.yml`.

## First release from a new branch

Only releases targeting the same branch are considered as the previous one.
On a new branch there is none yet, so the release notes can be empty or contain far too many changes.

Set the tag from which changes should be listed in `.github/workflows/release-drafter.yml` in the branch:

```yml
jobs:
  update_release_draft:
    uses: apache/maven-gh-actions-shared/.github/workflows/release-drafter.yml@v5
    with:
      # remove after the first release from this branch
      last-release-tag: <project-tag-prefix>-3.7.0
```

Use the latest release tag in the history of the branch. Remove it after the first release from the branch,
otherwise the next release notes will still start from this tag.

## Releases pending in ATR

For repositories in the `apache` organization, release notes are not updated while a release is voted on
or waiting for announcement in [ATR](https://releases.apache.org), or when ATR can't be reached.
Projects not known to ATR are not affected.

To update release notes anyway, e.g. after one of several votes is canceled,
run the `Release Drafter` workflow manually on the proper branch.

## Milestones

When the commit `[maven-release-plugin] prepare for next development iteration` is pushed,
the **Milestones Management** job closes the milestone of the released version
and creates a milestone for the next version with `branch: <branch name>` in the description.

Each branch should have only one open milestone. When it is not clear which milestone was released,
nothing is changed and a warning is shown on the workflow run page - check the summary of the run.


# Pull Request Automation

Create GitHub workflow in project file:

```
.github/workflows/pr-automation.yml
```

with content:

```yaml
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
# distributed with this work for additional information
# regarding copyright ownership.  The ASF licenses this file
# to you under the Apache License, Version 2.0 (the
# "License"); you may not use this file except in compliance
# with the License.  You may obtain a copy of the License at
#
#       http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing,
# software distributed under the License is distributed on an
# "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
# KIND, either express or implied.  See the License for the
# specific language governing permissions and limitations
# under the License.

name: PR Automation
on:
  push:
    branches:
      - master

jobs:
  pr-automation:
    name: PR Automation
    uses: apache/maven-gh-actions-shared/.github/workflows/pr-automation.yml@v5

```

From November 2026 the `pull_request_target` event is disabled for ASF repositories,
see [ASF GitHub Actions Policy](https://infra.apache.org/github-actions-policy.html).
PR Automation is therefore triggered by `push` to the branch the PR was merged into,
the merged PR is found by the pushed commit.

The workflow is taken from the pushed branch, so it must be present on each branch PRs are merged into,
with that branch in the `branches` list.

After the PR got merged each of the following actions are checked and applied if not already set:
- current milestone will be set unless PR has `skip-changelog` label
- will be assigned to person who merged PR
- a comment is added and the workflow fails when PR has no label

When PR has `skip-changelog` label
- current milestone will be removed if was set

A PR closed without merge produces no push, so its milestone is not removed.
A PR merged with `[ci skip]` in the commit message is not processed either.

## milestone configuration

When there is only **one** open milestone, it is the current one.

When there is more than one open milestone, the current one for a branch is the milestone
with a whole line in its description:
```
branch: <branch name>
```

Each branch should have only one such open milestone. When there are more, or none of the open milestones has it,
a comment is added and the workflow fails.

Milestones created by [Release Drafter](#milestones) at release already have this line.

# PR Check

From November 2026 the `pull_request_target` event is disabled for ASF repositories,
see [ASF GitHub Actions Policy](https://infra.apache.org/github-actions-policy.html).
PR Check is therefore triggered by `workflow_run` after a `PR Signal` workflow,
which runs on `pull_request` events and only signals that something changed in a PR.

We need two actions in project.

The first one referencing [shared `pr-signal.yml@v5`](https://github.com/apache/maven-gh-actions-shared/blob/v5/.github/workflows/pr-signal.yml):

```
.github/workflows/pr-signal.yml
```

with content:

```yaml
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
# distributed with this work for additional information
# regarding copyright ownership.  The ASF licenses this file
# to you under the Apache License, Version 2.0 (the
# "License"); you may not use this file except in compliance
# with the License.  You may obtain a copy of the License at
#
#       http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing,
# software distributed under the License is distributed on an
# "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
# KIND, either express or implied.  See the License for the
# specific language governing permissions and limitations
# under the License.

# signal events on PR, will be used by other workflows to trigger actions on PR
# by the workflow_run

name: PR Signal

on:
  pull_request:
    types:
      - edited
      - opened
      - reopened
      - synchronize

jobs:
  pr-signal:
    uses: apache/maven-gh-actions-shared/.github/workflows/pr-signal.yml@v5
```

The second one referencing [shared `pr-check.yml@v5`](https://github.com/apache/maven-gh-actions-shared/blob/v5/.github/workflows/pr-check.yml):

```
.github/workflows/pr-check.yml
```

with content:

```yaml
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
# distributed with this work for additional information
# regarding copyright ownership.  The ASF licenses this file
# to you under the Apache License, Version 2.0 (the
# "License"); you may not use this file except in compliance
# with the License.  You may obtain a copy of the License at
#
#       http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing,
# software distributed under the License is distributed on an
# "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
# KIND, either express or implied.  See the License for the
# specific language governing permissions and limitations
# under the License.

name: PR Check

on:
  workflow_run:
    workflows: [PR Signal]
    types: [completed]

jobs:
  pr-check:
    uses: apache/maven-gh-actions-shared/.github/workflows/pr-check.yml@v5
```

The `workflows` list must match the `name` of the `PR Signal` workflow.

The `PR Check` workflow is always taken from the default branch,
but the `PR Signal` workflow is taken from the PR, so it must be present on each branch PRs are opened against.
The `workflow_run` event gives `GITHUB_TOKEN` with write permission
to comment on PRs from forked repositories. The workflow never checks out PR code.

A `workflow_run` workflow runs on the default branch, so its own checks are not shown on the PR.
The result is reported as a commit status on the PR head instead, named `PR Check / <job>`,
e.g. `PR Check / license-declaration`.
The status links to the `PR Check` run, its summary links back to the checked PR.

In ASF repositories workflows of PRs from external contributors must be approved by a committer,
so `PR Check` is not run and the commit status is not reported until the `PR Signal` workflow is approved.

The check is run again after editing the PR description or pushing new commits,
or by re-running the `PR Check` run. A re-run of `PR Signal` with debug logging enabled also dumps the GitHub context to help investigate problems.

## Jobs

### license-declaration

The PR description must contain at least one checked Apache license declaration:

```markdown
- [x] I hereby declare this contribution to be licensed under the [Apache License Version 2.0, January 2004](https://www.apache.org/licenses/LICENSE-2.0)
- [x] I hereby declare that I have filed an [Apache Individual Contributor License Agreement](https://www.apache.org/licenses/icla.pdf).
```

- when declaration is missing - one comment is added and the check fails
- when the description is fixed - the comment is hidden as outdated
- when declaration is removed again - the same comment is restored, never a duplicate

The declaration is not required for PRs opened by bots,
by `OWNER` / `MEMBER` / `COLLABORATOR` of the repository
and by users with write access to the repository.

# Labels synchronization

We can synchronize labels for all Maven repositories by action: [Labels sync](https://github.com/apache/maven-gh-actions-shared/actions/workflows/labels-sync.yml)

Labels list are in file: [./.github/labels.js](https://github.com/apache/maven-gh-actions-shared/blob/main/.github/labels.js)

Action require GitHub token which will be used for performing updates.
Please create new [Personal access tokens (classic)](https://github.com/settings/tokens) with `repo` scope.

# Management of stale issues and PRs

We need an action in project referencing [shared `stale.yml@v5`](https://github.com/apache/maven-gh-actions-shared/blob/v5/.github/workflows/stale.yml):

```yml
.github/workflows/stale.yml
```

with body:

```yml
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
# distributed with this work for additional information
# regarding copyright ownership.  The ASF licenses this file
# to you under the Apache License, Version 2.0 (the
# "License"); you may not use this file except in compliance
# with the License.  You may obtain a copy of the License at
#
#       http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing,
# software distributed under the License is distributed on an
# "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
# KIND, either express or implied.  See the License for the
# specific language governing permissions and limitations
# under the License.

name: Stale

on:
  schedule:
    - cron: '15 3 * * *'
  issue_comment:
    types: [ 'created' ]

jobs:
  stale:
    uses: 'apache/maven-gh-actions-shared/.github/workflows/stale.yml@v5'

```

The cron time definition can be randomly changed to avoid executing at the same time in all project.

## Issues and PRs with waiting-for-feedback label

- will be marked as stale after 60 days
- will be closed after next 30 days
- items with milestone or labels `priority:blocker`, `priority:critical` will not be checked
- `waiting-for-feedback` label will be removed after comments

# Resources

- [Workflow syntax](https://docs.github.com/en/actions/learn-github-actions/workflow-syntax-for-github-actions)
- [Reusing workflows](https://docs.github.com/en/actions/learn-github-actions/reusing-workflows)

See [AGENTS.md](AGENTS.md) for project-specific regression checks.
