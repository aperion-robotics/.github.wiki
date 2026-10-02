# Aperion Robotics GitHub CI Platform Guide

> [!NOTE]
> This page describes the organization-wide GitHub CI model used for Aperion Robotics repositories. It is intended both as an architecture overview and as a practical onboarding/configuration guide for developers and repository maintainers.

> [!IMPORTANT]
> The private ROS source dependency sections below assume the updated Melodic, Noetic and Jazzy workflows have been merged into `aperion-robotics/.github@main`. Until that merge is complete, consumer repositories still run the previous workflow versions from `main`.

**Primary targets:** ROS 1 Melodic, ROS 1 Noetic, ROS 2 Jazzy  
**Central configuration repository:** `aperion-robotics/.github`  
**Default ROS 2 platform:** Ubuntu 24.04 Noble + ROS 2 Jazzy

## Navigation

[Architecture](#2-high-level-architecture) | [Properties](#4-repository-custom-properties) | [Rulesets](#5-organization-rulesets) | [Security](#6-security-configuration) | [ROS CI](#8-ros-ci-model) | [Private dependencies](#9-private-ros-source-dependencies) | [New repository](#13-creating-a-new-repository) | [Developer setup](#15-developer-workstation-setup) | [Troubleshooting](#23-ci-failure-troubleshooting) | [Quick reference](#28-quick-reference)

---

## 1. What this setup is trying to solve

The organization has many repositories, multiple ROS generations, private cross-repository dependencies, and different levels of product criticality. Maintaining a separate CI implementation in every repository would quickly become inconsistent and difficult to update.

The solution is based on four layers:

1. **Central workflows** in `aperion-robotics/.github`.
2. **Repository custom properties** that describe what each repository is.
3. **Organization rulesets** that decide which checks are mandatory for each repository.
4. **A read-only GitHub App** used by CI when a ROS package needs private source dependencies from another Aperion repository.

The result is that repositories do not need to copy large workflow files. A repository is classified once, and GitHub automatically applies the appropriate CI policy.

---

## 2. High-level architecture

```mermaid
flowchart TD
    DEV[Developer] --> PR[Pull Request]

    PR --> RULESETS[Organization Rulesets]

    RULESETS --> BASE[Aperion Baseline]
    RULESETS --> ROS1M[ROS1 Melodic CI]
    RULESETS --> ROS1N[ROS1 Noetic CI]
    RULESETS --> ROS2J[ROS2 Jazzy CI]
    RULESETS --> DEP[Dependency Review]
    RULESETS --> CODEQL[CodeQL when required]

    BASE --> CENTRAL[aperion-robotics/.github]
    ROS1M --> CENTRAL
    ROS1N --> CENTRAL
    ROS2J --> CENTRAL
    DEP --> CENTRAL

    ROS1M --> APP[CI Dependency Reader GitHub App]
    ROS1N --> APP
    ROS2J --> APP

    APP --> PRIVATE[Private Aperion Source Dependencies]

    ROS1M --> CATKIN[catkin build + tests]
    ROS1N --> CATKIN
    ROS2J --> COLCON[colcon build + tests]
```

The central idea is simple:

```text
Repository metadata decides policy.
Policy selects CI.
CI validates the repository.
```

---

## 3. Central `.github` repository

The `.github` repository is the control point for the organization.

Current structure:

```text
.github/
├── .editorconfig
├── CONTRIBUTING.md
├── README.md
├── SECURITY.md
├── pull_request_template.md
│
├── ci/
│   └── precommit/
│       └── baseline.yaml
│
├── docs/
│   └── developer/
│       ├── README.md
│       ├── editorconfig.md
│       ├── pre-commit.md
│       └── vscode.md
│
└── .github/
    ├── dependabot.yml
    └── workflows/
        ├── baseline.yml
        ├── dependency-review.yml
        ├── ros1-melodic.yml
        ├── ros1-noetic.yml
        └── ros2-jazzy.yml
```

> [!IMPORTANT]
> Changes in this repository can affect many repositories at once. Changes to central CI must always go through a reviewed PR and should be tested on representative pilot repositories before broad rollout.

---

## 4. Repository custom properties

Custom properties are the main classification mechanism.

Configure them under:

```text
Organization
-> Settings
-> Repository
-> Custom properties
```

Recommended property set:

| Property | Type | Allowed values | Purpose |
|---|---|---|---|
| `ci_managed` | Boolean | `true`, `false` | Enables the centrally managed CI baseline |
| `product` | Single select | `aristos`, `bluebot`, `shared`, `infrastructure`, `other` | Product ownership/classification |
| `quality_profile` | Single select | `production`, `development`, `experimental`, `legacy` | Repository maturity and expected quality level |
| `ros1_melodic` | Boolean | `true`, `false` | Requires ROS 1 Melodic validation |
| `ros1_noetic` | Boolean | `true`, `false` | Requires ROS 1 Noetic validation |
| `ros2_jazzy` | Boolean | `true`, `false` | Requires ROS 2 Jazzy validation |
| `security_tier` | Single select | `standard`, `product`, `critical` | Security classification |
| `codeql_required` | Boolean | `true`, `false` | Makes CodeQL a required merge gate |

### Why ROS distributions are separate Boolean properties

Do not use a single `ros_version` property.

During migration a repository may need to support more than one distribution at the same time. For example:

```text
ros1_noetic = true
ros2_jazzy  = true
```

This allows both CI pipelines to be required simultaneously.

### Example repository classifications

**Production ARISTOS ROS 1 repository:**

```text
ci_managed       = true
product          = aristos
quality_profile  = production
ros1_melodic     = false
ros1_noetic      = true
ros2_jazzy       = false
security_tier    = product
codeql_required  = true
```

**ROS 1 -> ROS 2 migration repository:**

```text
ci_managed       = true
product          = aristos
quality_profile  = development
ros1_melodic     = false
ros1_noetic      = true
ros2_jazzy       = true
security_tier    = product
codeql_required  = true
```

**Experimental prototype:**

```text
ci_managed       = true
product          = other
quality_profile  = experimental
ros1_melodic     = false
ros1_noetic      = false
ros2_jazzy       = true
security_tier    = standard
codeql_required  = false
```

---

## 5. Organization rulesets

Rulesets are additive. A repository can inherit several rulesets at the same time.

```mermaid
flowchart LR
    R[Repository] --> P[protect-default-branch-all-repos]
    R --> B[ci-baseline-managed-repositories]

    B -->|ros1_melodic=true| M[ci-ros1-melodic]
    B -->|ros1_noetic=true| N[ci-ros1-noetic]
    B -->|ros2_jazzy=true| J[ci-ros2-jazzy]

    R -->|codeql_required=true| Q[security-codeql-required]
```

### `protect-default-branch-all-repos`

Organization-wide default branch protection.

Expected controls:

- Pull request required.
- At least 1 approval.
- Dismiss stale approvals when new commits are pushed.
- Review conversations must be resolved.
- Prevent branch deletion.
- Prevent non-fast-forward updates.
- Merge, squash and rebase can remain available according to repository policy.

This ruleset handles generic governance. ROS-specific rulesets should not duplicate these controls.

### `ci-baseline-managed-repositories`

Target:

```text
ci_managed = true
```

Required workflow:

```text
aperion-robotics/.github/.github/workflows/baseline.yml@main
```

### `ci-ros1-melodic`

Target:

```text
ros1_melodic = true
```

Required workflow:

```text
.github/workflows/ros1-melodic.yml
```

### `ci-ros1-noetic`

Target:

```text
ros1_noetic = true
```

Required workflow:

```text
.github/workflows/ros1-noetic.yml
```

### `ci-ros2-jazzy`

Target:

```text
ros2_jazzy = true
```

Required workflow:

```text
.github/workflows/ros2-jazzy.yml
```

### `security-codeql-required`

Target:

```text
codeql_required = true
```

CodeQL should not be universally required for every repository. Repositories that are not configured for code scanning can otherwise become permanently blocked.

### Dependency Review

Dependency Review should be required for managed repositories where GitHub Dependency Graph / Code Security support is available.

The central workflow currently fails when a PR introduces a dependency with a known vulnerability of severity `high` or above.

---

## 6. Security configuration

The organization security baseline is handled separately from CI rulesets.

Current baseline configuration:

```text
Aperion-Baseline-Private
```

It is intended as the default security configuration for private/internal repositories.

Main controls include:

- Secret Scanning.
- Push Protection.
- AI-detected secrets.
- Dependency Graph.
- Dependabot alerts.
- Dependabot security updates.
- Code Security / CodeQL default setup where applicable.
- Private Vulnerability Reporting.

> [!WARNING]
> A CI workflow must never contain a production credential, personal token, SSH private key, robot credential, VPN credential or customer secret.

---

## 7. Baseline CI

Every managed repository receives the generic baseline check.

The baseline intentionally does not enforce ROS-specific C++ or Python style.

It checks repository hygiene such as:

- accidentally committed large files over 20 MB
- case conflicts
- unresolved merge markers
- invalid symlinks
- YAML syntax
- JSON syntax
- TOML syntax
- XML syntax
- private keys
- missing final newline
- mixed line endings
- trailing whitespace

The central configuration is:

```text
ci/precommit/baseline.yaml
```

This means the organization has one approved baseline instead of a different `.pre-commit-config.yaml` in every repository.

---

## 8. ROS CI model

### ROS 1 Melodic

Implementation:

```text
ROS-Industrial industrial_ci
Ubuntu 18.04 / ROS Melodic compatibility environment
catkin_tools
```

Checks include:

- `rosdep`
- build
- tests
- install validation
- `catkin_lint`
- `clang-tidy`

Melodic is treated as a legacy compatibility target.

### ROS 1 Noetic

Implementation:

```text
ROS-Industrial industrial_ci
Ubuntu 20.04 Focal / ROS Noetic
catkin_tools
```

Checks include:

- `rosdep`
- build
- tests
- install validation
- `catkin_lint`
- `clang-tidy`
- Python `pylint --errors-only`

Noetic is also a legacy compatibility target.

### ROS 2 Jazzy

Implementation:

```text
Ubuntu 24.04 Noble
ROS 2 Jazzy
ros-tooling/action-ros-ci
colcon
```

The normal flow is:

```text
source dependency import
-> rosdep install
-> colcon build
-> colcon test
-> ament lint tests
```

ROS 2 packages should use:

```xml
<test_depend>ament_lint_auto</test_depend>
<test_depend>ament_lint_common</test_depend>
```

and normally:

```cmake
if(BUILD_TESTING)
  find_package(ament_lint_auto REQUIRED)
  ament_lint_auto_find_test_dependencies()
endif()
```

C++ targets should normally enable:

```cmake
target_compile_options(
  my_target
  PRIVATE
    -Wall
    -Wextra
    -Wpedantic
)
```

We intentionally do not enable global `-Werror` during the initial rollout.

---

## 9. Private ROS source dependencies

This is required when package A depends on package B, but package B is another private Aperion repository and is not available from the normal ROS/Ubuntu package repositories.

### Dependency ownership

Two different files answer two different questions:

```text
package.xml
    -> WHAT does this package depend on?

.ci/*.repos
    -> WHERE does CI get private/source-only dependencies?
```

The `.repos` file must never be used to hide a missing dependency declaration in `package.xml`.

### Repository convention

Use distro-specific files:

```text
.ci/
├── ros1-melodic.repos
├── ros1-noetic.repos
└── ros2-jazzy.repos
```

Only create the files that the repository actually needs.

Example:

```yaml
repositories:
  aristos_msgs:
    type: git
    url: https://github.com/aperion-robotics/aristos_msgs.git
    version: main

  aristos_common:
    type: git
    url: https://github.com/aperion-robotics/aristos_common.git
    version: main
```

Do not add normal released dependencies such as `rclcpp`, `geometry_msgs`, `tf2`, `nav_msgs`, `roscpp`, etc. to the `.repos` file. Those belong in `package.xml` and are resolved by `rosdep`.

---

## 10. Aperion CI Dependency Reader GitHub App

Private repository dependencies are accessed using a dedicated GitHub App instead of a developer PAT.

App name:

```text
Aperion CI Dependency Reader
```

### App permissions

Repository permissions:

```text
Contents: Read-only
Metadata: Read-only
```

Everything else:

```text
No access
```

Organization permissions:

```text
None
```

Account permissions:

```text
None
```

Webhook:

```text
Disabled
```

Installation:

```text
Only on @aperion-robotics
Selected repositories
```

The App should be installed only on repositories CI actually needs to read.

### Organization Actions credentials

Configure under:

```text
Organization
-> Settings
-> Secrets and variables
-> Actions
```

Variable:

```text
APERION_CI_APP_CLIENT_ID
```

Secret:

```text
APERION_CI_APP_PRIVATE_KEY
```

The private key must contain the complete PEM content and must never be committed to Git.

### Access model

```mermaid
flowchart LR
    WF[ROS CI Workflow] --> TOKEN[Temporary GitHub App Token]
    TOKEN --> APP[Aperion CI Dependency Reader]
    APP --> D1[Private Dependency Repo A]
    APP --> D2[Private Dependency Repo B]
    APP --> D3[Private Dependency Repo C]
```

The token is temporary and read-only. CI does not need a broad personal access token.

---

## 11. How ROS 1 private dependencies are built

For ROS 1, private repositories are imported before `industrial_ci` runs.

```mermaid
flowchart TD
    T[Target repository] --> MANIFEST[.ci/ros1-noetic.repos]
    MANIFEST --> TOKEN[GitHub App token]
    TOKEN --> IMPORT[Import private source repos]
    IMPORT --> UP[industrial_ci upstream_ws]
    UP --> TARGET[industrial_ci target_ws]
    TARGET --> TEST[Build + Tests + Analysis]
```

Conceptually:

```text
/opt/ros/noetic
      |
      v
upstream_ws
  private source dependencies
      |
      v
target_ws
  repository under test
      |
      v
tests / static analysis
```

The same model is used for Melodic with `.ci/ros1-melodic.repos`.

---

## 12. How ROS 2 private dependencies are built

ROS 2 uses the source dependency support in `action-ros-ci`.

```mermaid
flowchart TD
    TARGET[Target repository] --> REPOS[.ci/ros2-jazzy.repos]
    REPOS --> TOKEN[GitHub App token]
    TOKEN --> VCS[vcs import]
    VCS --> ROSDEP[rosdep install]
    ROSDEP --> BUILD[colcon build]
    BUILD --> TEST[colcon test]
```

All required source packages end up in the ROS workspace and are built together.

---

## 13. Creating a new repository

Use this process for every new Aperion software repository.

### Step 1 - Create the repository

Choose the correct visibility, normally Private for product software.

Use a meaningful description, for example:

```text
ARISTOS ROS 2 localization and GNSS integration packages
```

Do not add ad-hoc GitHub Actions workflows unless the repository has a requirement that is not covered by the central CI platform.

### Step 2 - Set repository custom properties

Go to the repository properties/configuration and define at minimum:

```text
ci_managed
product
quality_profile
ros1_melodic
ros1_noetic
ros2_jazzy
security_tier
codeql_required
```

Example for a new ARISTOS Jazzy production repository:

```text
ci_managed       = true
product          = aristos
quality_profile  = production
ros1_melodic     = false
ros1_noetic      = false
ros2_jazzy       = true
security_tier    = product
codeql_required  = true
```

### Step 3 - Check applied rulesets

Verify that the repository is receiving the expected organization rulesets.

A Jazzy repository should normally receive:

```text
protect-default-branch-all-repos
ci-baseline-managed-repositories
ci-ros2-jazzy
security-codeql-required      if codeql_required=true
```

### Step 4 - Apply the organization security configuration

For normal private repositories use:

```text
Aperion-Baseline-Private
```

Verify Dependency Graph and the required security features are enabled.

### Step 5 - Add ROS metadata

Make sure every ROS package has a valid `package.xml`.

All dependencies must be declared correctly.

### Step 6 - Add private source dependency manifests when needed

For example:

```text
.ci/ros2-jazzy.repos
```

or:

```text
.ci/ros1-noetic.repos
```

Only private/source-only dependencies belong here.

### Step 7 - Give the GitHub App access when needed

If the repository is referenced by another repository's `.repos` file, add it to the selected repositories of:

```text
Aperion CI Dependency Reader
```

If CI in the target repository needs to generate a token, make sure the organization Actions variable and secret are available to that target repository.

### Step 8 - Open a pilot PR

Do not consider onboarding complete until a real PR has executed all expected checks successfully.

---

## 14. New repository onboarding checklist

Use this checklist before calling a repository CI-managed:

- [ ] Repository created with correct visibility.
- [ ] Repository description added.
- [ ] `ci_managed` configured.
- [ ] `product` configured.
- [ ] `quality_profile` configured.
- [ ] ROS distribution properties configured.
- [ ] `security_tier` configured.
- [ ] `codeql_required` decision made.
- [ ] Expected organization rulesets apply.
- [ ] Security configuration applies.
- [ ] `package.xml` dependencies are complete.
- [ ] `.ci/*.repos` added if private source dependencies exist.
- [ ] GitHub App access updated if required.
- [ ] Baseline CI passes.
- [ ] ROS build passes.
- [ ] Tests pass.
- [ ] Dependency Review passes where enabled.
- [ ] CodeQL passes where required.

---

## 15. Developer workstation setup

### Install pre-commit

Recommended installation:

```bash
pipx install pre-commit==4.6.2
```

Check:

```bash
pre-commit --version
```

Expected:

```text
pre-commit 4.6.2
```

### Install the central Aperion pre-commit hook

Assuming the central repository is cloned locally at:

```text
~/aperion-org-setup/dot-github
```

run from the target repository:

```bash
pre-commit install \
  --config ~/aperion-org-setup/dot-github/ci/precommit/baseline.yaml \
  --install-hooks
```

Run the baseline manually:

```bash
pre-commit run \
  --config ~/aperion-org-setup/dot-github/ci/precommit/baseline.yaml \
  --all-files \
  --show-diff-on-failure
```

If hooks modify files:

```bash
git diff
git add -A
```

then run pre-commit again.

> [!TIP]
> If pre-commit reports that stashed changes conflict with hook auto-fixes, stage the current changes first and rerun. Otherwise pre-commit may roll back its fixes and report the same failure again.

---

## 16. Developer workflow

```mermaid
flowchart LR
    MAIN[Default branch] --> BRANCH[Feature/Fix Branch]
    BRANCH --> LOCAL[Local build + tests + pre-commit]
    LOCAL --> PUSH[Push]
    PUSH --> PR[Pull Request]
    PR --> CI[Required CI]
    CI --> REVIEW[Code Review]
    REVIEW --> MERGE[Merge]
```

Recommended branch names:

```text
feature/nav2-recovery
fix/gnss-timeout
refactor/localization-state
ci/jazzy-build
```

Before opening a PR, developers should normally:

- build the changed packages locally
- run relevant unit/integration tests
- run central pre-commit checks
- verify `package.xml` when dependencies changed
- verify `.repos` when private source dependencies changed
- avoid committing generated data, bag files, credentials or large binaries

---

## 17. Pull request expectations

A useful PR should answer:

```text
What changed?
Why is it needed?
How was it tested?
Does it affect ROS interfaces?
Does it affect hardware or safety behavior?
Does it require deployment/configuration changes?
```

Changes to these interfaces should always be called out explicitly:

- topics
- services
- actions
- parameters
- TF frames
- message definitions
- hardware interfaces
- external APIs

AI-assisted or generated code follows the same review and test requirements as manually written code. The submitting engineer remains responsible for understanding and maintaining the implementation.

---

## 18. What CI handles automatically

| Area | Central CI responsibility |
|---|---|
| Repository hygiene | Baseline pre-commit checks |
| YAML / JSON / XML / TOML syntax | Baseline |
| Accidental private keys | Baseline + GitHub security controls |
| Large accidental files | Baseline |
| ROS 1 build | `industrial_ci` |
| ROS 1 tests | `industrial_ci` |
| ROS 1 `catkin_lint` | `industrial_ci` |
| ROS 1 `clang-tidy` | `industrial_ci` |
| ROS 2 build | `action-ros-ci` / `colcon` |
| ROS 2 tests | `colcon test` |
| ROS 2 ament lint | Package test configuration |
| Private ROS dependency checkout | Aperion CI Dependency Reader |
| Dependency vulnerability changes | Dependency Review |
| Code scanning | CodeQL where required |
| Secret detection | GitHub Secret Scanning / Push Protection |

---

## 19. What CI does not replace

CI is not a replacement for engineering validation.

Depending on the change, the developer/team may still need:

```text
simulation
rosbag replay
integration testing
hardware-in-the-loop testing
robot testing
field testing
performance testing
safety validation
```

A green build means the automated gates passed. It does not prove that a robotics feature is safe or behaves correctly on the real platform.

---

## 20. Working with dependencies

### Released/system dependency

Declare it in `package.xml` and let `rosdep` resolve it.

Example:

```xml
<depend>geometry_msgs</depend>
<depend>tf2_ros</depend>
```

Do not add these to `.ci/*.repos` unless there is a deliberate reason to build that dependency from source.

### Private Aperion dependency

Declare it in `package.xml`:

```xml
<depend>aristos_common</depend>
```

and add its source location to the appropriate manifest:

```yaml
repositories:
  aristos_common:
    type: git
    url: https://github.com/aperion-robotics/aristos_common.git
    version: main
```

### Transitive private dependencies

If `A -> B -> C` and both B and C are private source-only packages, the CI workspace must contain enough source repositories for the complete dependency graph to resolve.

```text
A target repo
|
+-- B private dependency
    |
    +-- C private dependency
```

The repository owner should ensure the `.repos` manifest provides the necessary source repositories.

---

## 21. Changing a dependency branch

The `version` field in `.repos` defines what source revision CI checks out.

Examples:

```yaml
version: main
```

```yaml
version: develop
```

```yaml
version: ros2
```

For stable/release workflows, prefer a clearly controlled branch, tag or commit instead of relying on an ambiguous default branch.

Changes to source dependency versions should be reviewed like code changes because they can change the effective build input.

---

## 22. Interdependent development across repositories

Sometimes a PR in repository A depends on an unmerged change in repository B.

Do not permanently change the production dependency manifest just to make temporary development convenient.

Recommended process:

```text
1. Create/update the dependency branch in repo B.
2. Temporarily point the PR dependency manifest to that branch.
3. Validate both changes together.
4. Merge in dependency order.
5. Move the manifest back to the normal integration/release branch if required.
```

For ROS 2, `action-ros-ci` also supports supplemental/override repo manifests for interdependent PR testing.

---

## 23. CI failure troubleshooting

### `Cannot locate rosdep definition for [my_private_package]`

Meaning:

```text
package.xml declares a dependency
but that package is neither installed by rosdep
nor present in the CI source workspace
```

Check:

```text
1. Is the package name correct in package.xml?
2. Is it a private/source-only dependency?
3. Is it present in .ci/<distro>.repos?
4. Does the GitHub App have read access to that repository?
5. Is the branch/tag in version: valid?
```

### `Create Aperion dependency token` fails

Check:

```text
APERION_CI_APP_CLIENT_ID
APERION_CI_APP_PRIVATE_KEY
GitHub App installation
repository access
Contents: Read-only permission
```

### `vcs import` fails with authentication error

Most likely the App is not installed on one of the repositories referenced by the `.repos` file.

### Baseline reports trailing whitespace / EOF fixes repeatedly

Stage the fixed files before rerunning:

```bash
git add -A
```

then:

```bash
pre-commit run \
  --config ~/aperion-org-setup/dot-github/ci/precommit/baseline.yaml \
  --all-files
```

### Required workflow says `Expected - Waiting for workflow to run`

This can happen when a ruleset becomes active after the PR was already created.

Retrigger the PR event with a new push, for example:

```bash
git commit --allow-empty -m "ci: retrigger required checks"
git push
```

---

## 24. Updating the central CI platform

Never make a direct change to `main` in `aperion-robotics/.github`.

Recommended process:

```text
1. Update local main.
2. Create a dedicated CI branch.
3. Modify the central workflow/configuration.
4. Run actionlint.
5. Run baseline validation.
6. Open a PR.
7. Test on pilot repositories.
8. Review.
9. Merge to main.
10. Retrigger representative consumer PRs.
11. Roll out gradually.
```

Example:

```bash
git switch main
git pull --ff-only origin main
git switch -c ci/update-ros-build
```

Validate workflows:

```bash
actionlint '.github/workflows/*.yml'
```

Validate the central pre-commit config:

```bash
pipx run --spec pre-commit==4.6.2 \
  pre-commit validate-config \
  ci/precommit/baseline.yaml
```

Check whitespace/errors:

```bash
git diff --check
```

---

## 25. Rollout strategy

Do not enable every new rule across all repositories at once.

Recommended rollout:

```mermaid
flowchart LR
    P[1-2 Pilot Repositories] --> A[ARISTOS Active Repositories]
    A --> S[Shared Libraries]
    S --> B[BlueBOT Repositories]
    B --> L[Legacy / Low Activity Repositories]
```

For each group:

```text
classify
-> enable properties
-> validate rulesets
-> fix current CI issues
-> merge cleanly
-> move to next group
```

This keeps CI adoption controlled and avoids blocking the whole organization because of legacy debt in unrelated repositories.

---

## 26. Full-workspace integration builds

Per-repository CI should stay focused and reasonably fast.

Do not clone and build every ARISTOS repository for every PR.

The intended long-term model is:

```text
PR CI
  target repository
  + required private source dependencies
  + unit/package tests

Nightly/Product CI
  complete ARISTOS workspace
  + integration build
  + broader integration tests
```

Central product manifests can later be maintained under something similar to:

```text
ci/workspaces/
├── aristos-noetic.repos
├── aristos-jazzy.repos
├── bluebot-noetic.repos
└── bluebot-jazzy.repos
```

This gives fast PR feedback without losing complete product integration coverage.

---

## 27. Governance rules

A few rules make this architecture sustainable:

> [!IMPORTANT]
> **The central `.github` repository defines policy, not individual developers.**

> [!IMPORTANT]
> **`package.xml` remains the source of truth for ROS dependencies.**

> [!IMPORTANT]
> **`.repos` files only define where source-only dependencies come from.**

> [!IMPORTANT]
> **Never use a broad personal PAT for organization CI.**

> [!IMPORTANT]
> **Third-party GitHub Actions should be pinned to immutable commit SHAs.**

> [!IMPORTANT]
> **A central CI change must be validated on pilot repositories before broad rollout.**

---

## 28. Quick reference

| Task | Where |
|---|---|
| Change baseline checks | `.github` repo -> `ci/precommit/baseline.yaml` |
| Change ROS 1 Melodic CI | `.github/workflows/ros1-melodic.yml` |
| Change ROS 1 Noetic CI | `.github/workflows/ros1-noetic.yml` |
| Change ROS 2 Jazzy CI | `.github/workflows/ros2-jazzy.yml` |
| Select CI for a repository | Organization custom properties |
| Make CI mandatory | Organization rulesets |
| Configure security capabilities | Organization security configuration |
| Give CI access to private dependencies | Aperion CI Dependency Reader GitHub App |
| Declare ROS dependency | `package.xml` |
| Locate private source dependency | `.ci/<distro>.repos` |
| Run generic checks locally | central `ci/precommit/baseline.yaml` |
| Report a vulnerability | `SECURITY.md` / Private Vulnerability Reporting |

---

## 29. New developer quick start

```text
Clone repository
    |
    v
Install central pre-commit hook
    |
    v
Create feature/fix branch
    |
    v
Develop + local build/tests
    |
    v
Run pre-commit
    |
    v
Push + open PR
    |
    v
Wait for required CI
    |
    v
Resolve review comments
    |
    v
Merge
```

The developer normally should not need to understand or duplicate the organization workflow YAML to contribute to a repository. The repository classification and central CI configuration should already provide the correct checks.

---

## 30. Repository maintainer quick start

For a new repository:

```text
Create repo
-> classify with custom properties
-> verify rulesets
-> apply security baseline
-> add ROS package metadata
-> add .ci/*.repos if needed
-> configure GitHub App access if needed
-> open test PR
-> confirm all required checks pass
```

Once this is complete, the repository is integrated into the organization CI platform.

---

## Final architecture

```mermaid
flowchart TB
    subgraph ORG[Aperion Robotics GitHub Organization]
        PROPS[Custom Properties]
        RULES[Organization Rulesets]
        SECURITY[Security Configuration]
        APP[CI Dependency Reader]
    end

    subgraph CENTRAL[aperion-robotics/.github]
        BASELINE[baseline.yml]
        M[ros1-melodic.yml]
        N[ros1-noetic.yml]
        J[ros2-jazzy.yml]
        DR[dependency-review.yml]
        PRE[baseline.yaml]
    end

    subgraph REPO[Managed Repository]
        PKG[package.xml]
        SOURCE[.ci/*.repos]
        CODE[Source Code]
        TESTS[Tests]
    end

    PROPS --> RULES
    RULES --> BASELINE
    RULES --> M
    RULES --> N
    RULES --> J
    RULES --> DR

    BASELINE --> PRE

    APP --> SOURCE
    SOURCE --> M
    SOURCE --> N
    SOURCE --> J

    PKG --> M
    PKG --> N
    PKG --> J

    CODE --> BASELINE
    CODE --> M
    CODE --> N
    CODE --> J
    TESTS --> M
    TESTS --> N
    TESTS --> J

    SECURITY --> REPO
```

The target outcome is a CI platform that is centralized enough to remain consistent, but flexible enough to support ROS 1 legacy software, ROS 2 migration, private package dependencies, and different product/security requirements without maintaining a separate CI stack in every repository.
