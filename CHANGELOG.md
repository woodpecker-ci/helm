# Changelog

## [4.0.0](https://github.com/woodpecker-ci/helm/releases/tag/4.0.0) - 2026-12-26

### 💥 Breaking changes

- Refactor server probes to use standard Kubernetes format [[#592](https://github.com/woodpecker-ci/helm/pull/592)]

### 📦️ Dependency

- Update docker.io/appleboy/drone-git-push Docker tag to v1.2.7 [[#599](https://github.com/woodpecker-ci/helm/pull/599)]
- Update pre-commit non-major [[#598](https://github.com/woodpecker-ci/helm/pull/598)]
- Update docker.io/jnorwood/helm-docs Docker tag to v1.16.1 [[#597](https://github.com/woodpecker-ci/helm/pull/597)]
- Update docker.io/davidanson/markdownlint-cli2 Docker tag to v0.25.0 [[#596](https://github.com/woodpecker-ci/helm/pull/596)]
- Update docker.io/jauderho/prettier Docker tag to v3.10.3 [[#595](https://github.com/woodpecker-ci/helm/pull/595)]
- Update docker.io/woodpeckerci/plugin-ready-release-go Docker tag to v4.2.0 [[#591](https://github.com/woodpecker-ci/helm/pull/591)]
- Update docker.io/alpine/helm Docker tag to v4.3.3 [[#590](https://github.com/woodpecker-ci/helm/pull/590)]
- Update docker.io/jnorwood/helm-docs Docker tag to v1.15.1 [[#588](https://github.com/woodpecker-ci/helm/pull/588)]
- Update pre-commit hook rbubley/mirrors-prettier to v3.10.2 [[#587](https://github.com/woodpecker-ci/helm/pull/587)]
- Update docker.io/woodpeckerci/plugin-ready-release-go Docker tag to v4.1.5 [[#586](https://github.com/woodpecker-ci/helm/pull/586)]
- Update docker.io/pipelinecomponents/yamllint Docker tag to v0.35.31 [[#585](https://github.com/woodpecker-ci/helm/pull/585)]
- Update docker.io/jauderho/prettier Docker tag to v3.10.2 [[#584](https://github.com/woodpecker-ci/helm/pull/584)]
- Update docker.io/pipelinecomponents/yamllint Docker tag to v0.35.30 [[#583](https://github.com/woodpecker-ci/helm/pull/583)]
- Update dependency helm-unittest/helm-unittest to v1.3.0 [[#581](https://github.com/woodpecker-ci/helm/pull/581)]

### Misc

- Document what the agent /healthz probe checks [[#594](https://github.com/woodpecker-ci/helm/pull/594)]
- Add optional liveness and readiness probes to the agent chart [[#571](https://github.com/woodpecker-ci/helm/pull/571)]
- Add pod labels and StatefulSet labels/annotations to the agent chart [[#570](https://github.com/woodpecker-ci/helm/pull/570)]

## [3.7.8](https://github.com/woodpecker-ci/helm/releases/tag/3.7.8) - 2026-11-26

### 📦️ Dependency

- Update dependency woodpecker-ci/woodpecker to v3.21.0 [[#580](https://github.com/woodpecker-ci/helm/pull/580)]
- Update pre-commit hook davidanson/markdownlint-cli2 to v0.24.2 [[#579](https://github.com/woodpecker-ci/helm/pull/579)]
- Update docker.io/woodpeckerci/plugin-ready-release-go Docker tag to v4.1.4 [[#578](https://github.com/woodpecker-ci/helm/pull/578)]
- Update docker.io/davidanson/markdownlint-cli2 Docker tag to v0.24.2 [[#577](https://github.com/woodpecker-ci/helm/pull/577)]
- Update pre-commit non-major [[#575](https://github.com/woodpecker-ci/helm/pull/575)]
- Update docker.io/jauderho/prettier Docker tag to v3.10.1 [[#576](https://github.com/woodpecker-ci/helm/pull/576)]
- Update docker.io/alpine/helm Docker tag to v4.3.2 [[#572](https://github.com/woodpecker-ci/helm/pull/572)]
- Update docker.io/davidanson/markdownlint-cli2 Docker tag to v0.24.1 [[#573](https://github.com/woodpecker-ci/helm/pull/573)]

## [3.7.7](https://github.com/woodpecker-ci/helm/releases/tag/3.7.7) - 2026-11-10

### 🐛 Bug Fixes

- Apply secret namespace from release [[#567](https://github.com/woodpecker-ci/helm/pull/567)]
- Separate agent secrets into own YAML documents [[#568](https://github.com/woodpecker-ci/helm/pull/568)]

### 📦️ Dependency

- Update docker.io/appleboy/drone-git-push Docker tag to v1.2.6 [[#566](https://github.com/woodpecker-ci/helm/pull/566)]
- Update docker.io/appleboy/drone-git-push Docker tag to v1.2.5 [[#564](https://github.com/woodpecker-ci/helm/pull/564)]
- Update quay.io/helmpack/chart-releaser Docker tag to v1.10.1 [[#563](https://github.com/woodpecker-ci/helm/pull/563)]
- Update docker.io/woodpeckerci/plugin-ready-release-go Docker tag to v4.1.3 [[#562](https://github.com/woodpecker-ci/helm/pull/562)]
- Update quay.io/helmpack/chart-releaser Docker tag to v1.10.0 [[#560](https://github.com/woodpecker-ci/helm/pull/560)]

## [3.7.6](https://github.com/woodpecker-ci/helm/releases/tag/3.7.6) - 2026-10-30

### 📦️ Dependency

- Update dependency woodpecker-ci/woodpecker to v3.20.1 [[#559](https://github.com/woodpecker-ci/helm/pull/559)]
- Update quay.io/helmpack/chart-releaser Docker tag to v1.9.0 [[#558](https://github.com/woodpecker-ci/helm/pull/558)]
- Update docker.io/davidanson/markdownlint-cli2 Docker tag to v0.24.0 [[#555](https://github.com/woodpecker-ci/helm/pull/555)]
- Update pre-commit hook davidanson/markdownlint-cli2 to v0.24.0 [[#556](https://github.com/woodpecker-ci/helm/pull/556)]
- Update docker.io/alpine/helm Docker tag to v4.3.1 [[#553](https://github.com/woodpecker-ci/helm/pull/553)]
- Update docker.io/pipelinecomponents/yamllint Docker tag to v0.35.27 [[#554](https://github.com/woodpecker-ci/helm/pull/554)]
- Update pre-commit hook rbubley/mirrors-prettier to v3.9.10 [[#552](https://github.com/woodpecker-ci/helm/pull/552)]
- Update docker.io/jauderho/prettier Docker tag to v3.9.10 [[#550](https://github.com/woodpecker-ci/helm/pull/550)]

## [3.7.5](https://github.com/woodpecker-ci/helm/releases/tag/3.7.5) - 2026-10-07

### 📦️ Dependency

- Update quay.io/helmpack/chart-testing Docker tag to v3.15.0 [[#547](https://github.com/woodpecker-ci/helm/pull/547)]
- Update dependency woodpecker-ci/woodpecker to v3.19.0 [[#548](https://github.com/woodpecker-ci/helm/pull/548)]

## [3.7.4](https://github.com/woodpecker-ci/helm/releases/tag/3.7.4) - 2026-10-04

### 📦️ Dependency

- Update dependency helm-unittest/helm-unittest to v1.2.1 [[#545](https://github.com/woodpecker-ci/helm/pull/545)]
- Update dependency helm-unittest/helm-unittest to v1.2.0 [[#544](https://github.com/woodpecker-ci/helm/pull/544)]
- Update pre-commit hook rbubley/mirrors-prettier to v3.9.9 [[#542](https://github.com/woodpecker-ci/helm/pull/542)]
- Update docker.io/woodpeckerci/plugin-prettier Docker tag to v1.4.2 [[#541](https://github.com/woodpecker-ci/helm/pull/541)]
- Update docker.io/woodpeckerci/plugin-editorconfig-checker Docker tag to v0.3.4 [[#540](https://github.com/woodpecker-ci/helm/pull/540)]
- Update docker.io/jauderho/prettier Docker tag to v3.9.9 [[#539](https://github.com/woodpecker-ci/helm/pull/539)]
- Update docker.io/davidanson/markdownlint-cli2 Docker tag to v0.23.3 [[#538](https://github.com/woodpecker-ci/helm/pull/538)]
- Update pre-commit hook davidanson/markdownlint-cli2 to v0.23.3 [[#537](https://github.com/woodpecker-ci/helm/pull/537)]
- Update docker.io/jauderho/prettier Docker tag to v3.9.8 [[#535](https://github.com/woodpecker-ci/helm/pull/535)]
- Update pre-commit hook rbubley/mirrors-prettier to v3.9.8 [[#536](https://github.com/woodpecker-ci/helm/pull/536)]
- Update docker.io/alpine/helm Docker tag to v4.3.0 [[#533](https://github.com/woodpecker-ci/helm/pull/533)]
- Update dependency woodpecker-ci/woodpecker to v3.18.1 [[#532](https://github.com/woodpecker-ci/helm/pull/532)]

### Misc

- Add PVC labels, annotations and accessModes configuration [[#543](https://github.com/woodpecker-ci/helm/pull/543)]

## [3.7.3](https://github.com/woodpecker-ci/helm/releases/tag/3.7.3) - 2026-08-30

### 🐛 Bug Fixes

- Move `WOODPECKER_DATABASE_DATASOURCE` to server env [[#530](https://github.com/woodpecker-ci/helm/pull/530)]

## [3.7.2](https://github.com/woodpecker-ci/helm/releases/tag/3.7.2) - 2026-08-24

### 📦️ Dependency

- Update dependency woodpecker-ci/woodpecker to v3.18.0 [[#528](https://github.com/woodpecker-ci/helm/pull/528)]

## [3.7.1](https://github.com/woodpecker-ci/helm/releases/tag/3.7.1) - 2026-08-17

### 📦️ Dependency

- Update docker.io/alpine/helm Docker tag to v4.2.4 [[#524](https://github.com/woodpecker-ci/helm/pull/524)]

### Misc

- Put helm repo first in sources for OCI `image.source` [[#526](https://github.com/woodpecker-ci/helm/pull/526)]

## [3.7.0](https://github.com/woodpecker-ci/helm/releases/tag/3.7.0) - 2026-07-31

### 📈 Enhancement

- Add topologySpreadConstraints to the server [[#498](https://github.com/woodpecker-ci/helm/pull/498)]

### 📦️ Dependency

- Update dependency woodpecker-ci/woodpecker to v3.17.0 [[#522](https://github.com/woodpecker-ci/helm/pull/522)]
- Update pre-commit hook davidanson/markdownlint-cli2 to v0.23.2 [[#521](https://github.com/woodpecker-ci/helm/pull/521)]
- Update docker.io/davidanson/markdownlint-cli2 Docker tag to v0.23.2 [[#520](https://github.com/woodpecker-ci/helm/pull/520)]
- Update pre-commit hook rbubley/mirrors-prettier to v3.9.6 [[#519](https://github.com/woodpecker-ci/helm/pull/519)]
- Update docker.io/jauderho/prettier Docker tag to v3.9.6 [[#518](https://github.com/woodpecker-ci/helm/pull/518)]
- Update dependency helm-unittest/helm-unittest to v1.1.2 [[#517](https://github.com/woodpecker-ci/helm/pull/517)]
- Update pre-commit hook davidanson/markdownlint-cli2 to v0.23.1 [[#516](https://github.com/woodpecker-ci/helm/pull/516)]
- Update docker.io/woodpeckerci/plugin-ready-release-go Docker tag to v4.1.2 [[#515](https://github.com/woodpecker-ci/helm/pull/515)]
- Update docker.io/davidanson/markdownlint-cli2 Docker tag to v0.23.1 [[#514](https://github.com/woodpecker-ci/helm/pull/514)]
- Update pre-commit hook rbubley/mirrors-prettier to v3.9.5 [[#513](https://github.com/woodpecker-ci/helm/pull/513)]
- Update docker.io/alpine/helm Docker tag to v4.2.3 [[#511](https://github.com/woodpecker-ci/helm/pull/511)]
- Update docker.io/jauderho/prettier Docker tag to v3.9.5 [[#512](https://github.com/woodpecker-ci/helm/pull/512)]
- Update pre-commit non-major [[#509](https://github.com/woodpecker-ci/helm/pull/509)]
- Update docker.io/davidanson/markdownlint-cli2 Docker tag to v0.23.0 [[#508](https://github.com/woodpecker-ci/helm/pull/508)]
- Update docker.io/jauderho/prettier Docker tag to v3.9.4 [[#507](https://github.com/woodpecker-ci/helm/pull/507)]
- Update pre-commit hook rbubley/mirrors-prettier to v3.9.1 [[#506](https://github.com/woodpecker-ci/helm/pull/506)]
- Update docker.io/jauderho/prettier Docker tag to v3.9.1 [[#505](https://github.com/woodpecker-ci/helm/pull/505)]
- Update docker.io/jauderho/prettier Docker tag to v3.9.0 [[#503](https://github.com/woodpecker-ci/helm/pull/503)]

## [3.6.5](https://github.com/woodpecker-ci/helm/releases/tag/3.6.5) - 2026-06-27

### 📦️ Dependency

- Update dependency woodpecker-ci/woodpecker to v3.16.0 [[#502](https://github.com/woodpecker-ci/helm/pull/502)]
- Update pre-commit hook rbubley/mirrors-prettier to v3.8.5 [[#501](https://github.com/woodpecker-ci/helm/pull/501)]
- Update docker.io/jauderho/prettier Docker tag to v3.8.5 [[#499](https://github.com/woodpecker-ci/helm/pull/499)]
- Update docker.io/alpine/helm Docker tag to v4.2.2 [[#497](https://github.com/woodpecker-ci/helm/pull/497)]
- Update pre-commit non-major to v3.8.4 [[#494](https://github.com/woodpecker-ci/helm/pull/494)]
- Update dependency helm-unittest/helm-unittest to v1.1.1 [[#491](https://github.com/woodpecker-ci/helm/pull/491)]

### Misc

- Fix editorconfig deprecation [[#500](https://github.com/woodpecker-ci/helm/pull/500)]

## [3.6.4](https://github.com/woodpecker-ci/helm/releases/tag/3.6.4) - 2026-05-28

### 📦️ Dependency

- Update dependency woodpecker-ci/woodpecker to v3.15.0 [[#489](https://github.com/woodpecker-ci/helm/pull/489)]
- Update docker.io/pipelinecomponents/yamllint Docker tag to v0.35.13 [[#487](https://github.com/woodpecker-ci/helm/pull/487)]

## [3.6.3](https://github.com/woodpecker-ci/helm/releases/tag/3.6.3) - 2026-05-20

### 🐛 Bug Fixes

- Fix YAML parse error when persistence.existingClaim and extraVolumeMounts [[#486](https://github.com/woodpecker-ci/helm/pull/486)]

### 📦️ Dependency

- Update docker.io/alpine/helm Docker tag to v4.2.0 [[#484](https://github.com/woodpecker-ci/helm/pull/484)]

## [3.6.2](https://github.com/woodpecker-ci/helm/releases/tag/3.6.2) - 2026-05-12

### 🔒 Security

- chore(deps): update dependency woodpecker-ci/woodpecker to v3.14.1 [[#482](https://github.com/woodpecker-ci/helm/pull/482)]

## [3.6.1](https://github.com/woodpecker-ci/helm/releases/tag/3.6.1) - 2026-05-11

### 🐛 Bug Fixes

- Fix rendering of the primitive types in env values [[#480](https://github.com/woodpecker-ci/helm/pull/480)]

## [3.6.0](https://github.com/woodpecker-ci/helm/releases/tag/3.6.0) - 2026-05-10

### 📈 Enhancement

- chore(deps): update dependency woodpecker-ci/woodpecker to v3.14.0 [[#474](https://github.com/woodpecker-ci/helm/pull/474)]

### 🐛 Bug Fixes

- Agent on different machine, GRPCRoute issue, Gateway SSL terminated [[#473](https://github.com/woodpecker-ci/helm/pull/473)]

### 📦️ Dependency

- chore(deps): update dependency helm-unittest/helm-unittest to v1.1.0 [[#478](https://github.com/woodpecker-ci/helm/pull/478)]
- chore(config): migrate Renovate config [[#477](https://github.com/woodpecker-ci/helm/pull/477)]
- chore(deps): update pre-commit hook mrtazz/checkmake to v0.3.2 [[#476](https://github.com/woodpecker-ci/helm/pull/476)]
- chore(deps): update docker.io/davidanson/markdownlint-cli2 docker tag to v0.22.1 [[#472](https://github.com/woodpecker-ci/helm/pull/472)]
- chore(deps): update docker.io/jauderho/prettier docker tag to v3.8.3 [[#468](https://github.com/woodpecker-ci/helm/pull/468)]
- chore(deps): update docker.io/appleboy/drone-git-push docker tag to v1.2.3 [[#470](https://github.com/woodpecker-ci/helm/pull/470)]
- chore(deps): update pre-commit non-major [[#471](https://github.com/woodpecker-ci/helm/pull/471)]
- chore(deps): update docker.io/woodpeckerci/plugin-ready-release-go docker tag to v4.1.1 [[#469](https://github.com/woodpecker-ci/helm/pull/469)]
- chore(deps): update pre-commit hook rbubley/mirrors-prettier to v3.8.2 [[#467](https://github.com/woodpecker-ci/helm/pull/467)]
- chore(deps): update docker.io/alpine/helm docker tag to v4.1.4 [[#465](https://github.com/woodpecker-ci/helm/pull/465)]

### Misc

- [pre-commit.ci] pre-commit autoupdate [[#455](https://github.com/woodpecker-ci/helm/pull/455)]

## [3.5.1](https://github.com/woodpecker-ci/helm/releases/tag/3.5.1) - 2026-01-15

### 📦️ Dependency

- chore(deps): update pre-commit non-major [[#444](https://github.com/woodpecker-ci/helm/pull/444)]
- chore(deps): update docker.io/jauderho/prettier docker tag to v3.8.0 [[#450](https://github.com/woodpecker-ci/helm/pull/450)]
- chore(deps): update docker.io/alpine/helm docker tag to v4.0.5 [[#448](https://github.com/woodpecker-ci/helm/pull/448)]
- chore(deps): update dependency woodpecker-ci/woodpecker to v3.13.0 [[#449](https://github.com/woodpecker-ci/helm/pull/449)]
- chore(deps): update docker.io/woodpeckerci/plugin-ready-release-go docker tag to v3.4.1 [[#446](https://github.com/woodpecker-ci/helm/pull/446)]
- chore(deps): update docker.io/woodpeckerci/plugin-editorconfig-checker docker tag to v0.3.3 [[#442](https://github.com/woodpecker-ci/helm/pull/442)]
- chore(deps): update docker.io/woodpeckerci/plugin-prettier docker tag to v1.4.1 [[#443](https://github.com/woodpecker-ci/helm/pull/443)]

## [3.5.0](https://github.com/woodpecker-ci/helm/releases/tag/3.5.0) - 2026-01-03

### ❤️ Thanks to all contributors! ❤️

@baprx, @xoxys

### ✨ Features

- feat(statefulset): add support for valueFrom in env [[#417](https://github.com/woodpecker-ci/helm/pull/417)]

### 📦️ Dependency

- chore(deps): update docker.io/appleboy/drone-git-push docker tag to v1.2.1 [[#439](https://github.com/woodpecker-ci/helm/pull/439)]
- chore(deps): update docker.io/appleboy/drone-git-push docker tag to v1.2.0 [[#438](https://github.com/woodpecker-ci/helm/pull/438)]
- chore(deps): update docker.io/alpine/helm docker tag to v4.0.4 [[#437](https://github.com/woodpecker-ci/helm/pull/437)]
- chore(deps): update docker.io/davidanson/markdownlint-cli2 docker tag to v0.20.0 [[#436](https://github.com/woodpecker-ci/helm/pull/436)]
- chore(deps): update pre-commit hook davidanson/markdownlint-cli2 to v0.20.0 [[#435](https://github.com/woodpecker-ci/helm/pull/435)]
- chore(deps): update docker.io/jauderho/prettier docker tag to v3.7.4 [[#433](https://github.com/woodpecker-ci/helm/pull/433)]
- chore(deps): update pre-commit hook rbubley/mirrors-prettier to v3.7.4 [[#434](https://github.com/woodpecker-ci/helm/pull/434)]
- chore(deps): update alpine/helm docker tag to v4 [[#425](https://github.com/woodpecker-ci/helm/pull/425)]
- chore(deps): update docker.io/alpine/helm docker tag to v4 [[#426](https://github.com/woodpecker-ci/helm/pull/426)]
- chore(deps): update docker.io/jauderho/prettier docker tag to v3.7.3 [[#430](https://github.com/woodpecker-ci/helm/pull/430)]
- chore(deps): update pre-commit hook rbubley/mirrors-prettier to v3.7.3 [[#431](https://github.com/woodpecker-ci/helm/pull/431)]
- chore(deps): update pre-commit hook rbubley/mirrors-prettier to v3.7.2 [[#429](https://github.com/woodpecker-ci/helm/pull/429)]
- chore(deps): update pre-commit hook rbubley/mirrors-prettier to v3.7.1 [[#428](https://github.com/woodpecker-ci/helm/pull/428)]
- chore(deps): update docker.io/jauderho/prettier docker tag to v3.7.2 [[#427](https://github.com/woodpecker-ci/helm/pull/427)]
- chore(deps): update pre-commit hook davidanson/markdownlint-cli2 to v0.19.1 [[#423](https://github.com/woodpecker-ci/helm/pull/423)]
- chore(deps): update docker.io/davidanson/markdownlint-cli2 docker tag to v0.19.1 [[#422](https://github.com/woodpecker-ci/helm/pull/422)]

### Misc

- ci: use list format for pipelines [[#432](https://github.com/woodpecker-ci/helm/pull/432)]

## [3.4.2](https://github.com/woodpecker-ci/helm/releases/tag/3.4.2) - 2025-11-19

### ❤️ Thanks to all contributors! ❤️

@6543, @marcusramberg

### 📦️ Dependency

- chore(deps): update pre-commit hook davidanson/markdownlint-cli2 to v0.19.0 [[#420](https://github.com/woodpecker-ci/helm/pull/420)]
- chore(deps): update docker.io/davidanson/markdownlint-cli2 docker tag to v0.19.0 [[#419](https://github.com/woodpecker-ci/helm/pull/419)]
- chore(deps): update docker.io/pipelinecomponents/yamllint docker tag to v0.35.9 [[#418](https://github.com/woodpecker-ci/helm/pull/418)]

### Misc

- chore(deps): bump woodpecker to 3.12.0 [[#421](https://github.com/woodpecker-ci/helm/pull/421)]
- Use our own editorconfig checker plugin [[#415](https://github.com/woodpecker-ci/helm/pull/415)]

## [3.4.1](https://github.com/woodpecker-ci/helm/releases/tag/3.4.1) - 2025-10-19

### 📦️ Dependency

- chore(deps): update dependency woodpecker-ci/woodpecker to v3.11.0 [[#414](https://github.com/woodpecker-ci/helm/pull/414)]
- chore(deps): update quay.io/helmpack/chart-testing docker tag to v3.14.0 [[#413](https://github.com/woodpecker-ci/helm/pull/413)]
- chore(deps): update docker.io/mstruebing/editorconfig-checker docker tag to v3.4.1 [[#410](https://github.com/woodpecker-ci/helm/pull/410)]
- chore(deps): update docker.io/pipelinecomponents/yamllint docker tag to v0.35.6 [[#411](https://github.com/woodpecker-ci/helm/pull/411)]

## [3.4.0](https://github.com/woodpecker-ci/helm/releases/tag/3.4.0) - 2025-10-09

### ❤️ Thanks to all contributors! ❤️

@marcusramberg

### ✨ Features

- Add support for specifying additional objects in the chart [[#409](https://github.com/woodpecker-ci/helm/pull/409)]

### 📦️ Dependency

- chore(deps): update docker.io/woodpeckerci/plugin-prettier docker tag to v1.4.0 [[#407](https://github.com/woodpecker-ci/helm/pull/407)]

## [3.3.1](https://github.com/woodpecker-ci/helm/releases/tag/3.3.1) - 2025-09-28

### 📦️ Dependency

- chore(deps): update dependency woodpecker-ci/woodpecker to v3.10.0 [[#406](https://github.com/woodpecker-ci/helm/pull/406)]
- chore(deps): update alpine/helm docker tag to v3.19.0 [[#404](https://github.com/woodpecker-ci/helm/pull/404)]
- chore(deps): update docker.io/alpine/helm docker tag to v3.19.0 [[#405](https://github.com/woodpecker-ci/helm/pull/405)]
- chore(deps): update docker.io/alpine/helm docker tag to v3.18.6 [[#402](https://github.com/woodpecker-ci/helm/pull/402)]
- chore(deps): update alpine/helm docker tag to v3.18.6 [[#401](https://github.com/woodpecker-ci/helm/pull/401)]

## [3.3.0](https://github.com/woodpecker-ci/helm/releases/tag/3.3.0) - 2025-08-21

### ❤️ Thanks to all contributors! ❤️

@henkka, @xoxys

### ✨ Features

- Add env var to use namespace per organization [[#391](https://github.com/woodpecker-ci/helm/pull/391)]

### 📦️ Dependency

- chore(deps): update dependency woodpecker-ci/woodpecker to v3.9.0 [[#400](https://github.com/woodpecker-ci/helm/pull/400)]
- chore(deps): update alpine/helm docker tag to v3.18.5 [[#398](https://github.com/woodpecker-ci/helm/pull/398)]
- chore(deps): update docker.io/alpine/helm docker tag to v3.18.5 [[#399](https://github.com/woodpecker-ci/helm/pull/399)]
- chore(deps): update docker.io/mstruebing/editorconfig-checker docker tag to v3.4.0 [[#397](https://github.com/woodpecker-ci/helm/pull/397)]
- chore(deps): update pre-commit hook pre-commit/pre-commit-hooks to v6 [[#396](https://github.com/woodpecker-ci/helm/pull/396)]
- chore(deps): update docker.io/woodpeckerci/plugin-ready-release-go docker tag to v3.4.0 [[#395](https://github.com/woodpecker-ci/helm/pull/395)]
- chore(deps): update docker.io/alpine/helm docker tag to v3.18.4 [[#394](https://github.com/woodpecker-ci/helm/pull/394)]
- chore(deps): update alpine/helm docker tag to v3.18.4 [[#393](https://github.com/woodpecker-ci/helm/pull/393)]
- chore(deps): update pre-commit hook gruntwork-io/pre-commit to v0.1.30 [[#388](https://github.com/woodpecker-ci/helm/pull/388)]

### Misc

- Fix path of oci repo [[#390](https://github.com/woodpecker-ci/helm/pull/390)]

## [3.2.1](https://github.com/woodpecker-ci/helm/releases/tag/3.2.1) - 2025-07-05

### 📦️ Dependency

- chore(deps): update dependency woodpecker-ci/woodpecker to v3.8.0 [[#387](https://github.com/woodpecker-ci/helm/pull/387)]
- chore(deps): update docker.io/woodpeckerci/plugin-ready-release-go docker tag to v3.3.0 [[#386](https://github.com/woodpecker-ci/helm/pull/386)]
- chore(deps): update pre-commit hook rbubley/mirrors-prettier to v3.6.2 [[#385](https://github.com/woodpecker-ci/helm/pull/385)]
- chore(deps): update docker.io/jauderho/prettier docker tag to v3.6.2 [[#384](https://github.com/woodpecker-ci/helm/pull/384)]
- chore(deps): update alpine/helm docker tag to v3.18.3 [[#381](https://github.com/woodpecker-ci/helm/pull/381)]
- chore(deps): update docker.io/alpine/helm docker tag to v3.18.3 [[#382](https://github.com/woodpecker-ci/helm/pull/382)]
- chore(deps): update docker.io/woodpeckerci/plugin-prettier docker tag to v1.3.1 [[#379](https://github.com/woodpecker-ci/helm/pull/379)]

## [3.2.0](https://github.com/woodpecker-ci/helm/releases/tag/3.2.0) - 2025-06-13

### ❤️ Thanks to all contributors! ❤️

@pat-s

### ✨ Features

- Add support for GRPC ingress [[#377](https://github.com/woodpecker-ci/helm/pull/377)]

### 📦️ Dependency

- chore(deps): update quay.io/helmpack/chart-releaser docker tag to v1.8.1 [[#330](https://github.com/woodpecker-ci/helm/pull/330)]

## [3.1.2](https://github.com/woodpecker-ci/helm/releases/tag/3.1.2) - 2025-06-08

### 📦️ Dependency

- chore(deps): update docker.io/alpine/helm docker tag to v3.18.2 [[#376](https://github.com/woodpecker-ci/helm/pull/376)]
- chore(deps): update alpine/helm docker tag to v3.18.2 [[#375](https://github.com/woodpecker-ci/helm/pull/375)]
- chore(deps): update quay.io/helmpack/chart-testing docker tag to v3.13.0 [[#374](https://github.com/woodpecker-ci/helm/pull/374)]
- chore(deps): update dependency woodpecker-ci/woodpecker to v3.7.0 [[#373](https://github.com/woodpecker-ci/helm/pull/373)]
- chore(deps): update alpine/helm docker tag to v3.18.1 [[#371](https://github.com/woodpecker-ci/helm/pull/371)]
- chore(deps): update docker.io/alpine/helm docker tag to v3.18.1 [[#372](https://github.com/woodpecker-ci/helm/pull/372)]
- chore(deps): update docker.io/alpine/helm docker tag to v3.18.0 [[#370](https://github.com/woodpecker-ci/helm/pull/370)]
- chore(deps): update alpine/helm docker tag to v3.18.0 [[#369](https://github.com/woodpecker-ci/helm/pull/369)]
- chore(deps): update pre-commit hook davidanson/markdownlint-cli2 to v0.18.1 [[#367](https://github.com/woodpecker-ci/helm/pull/367)]
- chore(deps): update docker.io/pipelinecomponents/yamllint docker tag to v0.35.0 [[#368](https://github.com/woodpecker-ci/helm/pull/368)]
- chore(deps): update docker.io/davidanson/markdownlint-cli2 docker tag to v0.18.1 [[#366](https://github.com/woodpecker-ci/helm/pull/366)]
- chore(deps): update pre-commit hook davidanson/markdownlint-cli2 to v0.18.0 [[#364](https://github.com/woodpecker-ci/helm/pull/364)]
- chore(deps): update docker.io/davidanson/markdownlint-cli2 docker tag to v0.18.0 [[#363](https://github.com/woodpecker-ci/helm/pull/363)]

## [3.1.1](https://github.com/woodpecker-ci/helm/releases/tag/3.1.1) - 2025-05-07

### 📦️ Dependency

- chore(deps): update dependency woodpecker-ci/woodpecker to v3.6.0 [[#361](https://github.com/woodpecker-ci/helm/pull/361)]
- chore(deps): update docker.io/mstruebing/editorconfig-checker docker tag to v3.3.0 [[#362](https://github.com/woodpecker-ci/helm/pull/362)]
- chore(deps): update pre-commit hook adrienverge/yamllint to v1.37.1 [[#360](https://github.com/woodpecker-ci/helm/pull/360)]
- chore(deps): update docker.io/alpine/helm docker tag to v3.17.3 [[#359](https://github.com/woodpecker-ci/helm/pull/359)]
- chore(deps): update alpine/helm docker tag to v3.17.3 [[#358](https://github.com/woodpecker-ci/helm/pull/358)]
- chore(deps): update pre-commit hook gruntwork-io/pre-commit to v0.1.29 [[#356](https://github.com/woodpecker-ci/helm/pull/356)]

## [3.1.0](https://github.com/woodpecker-ci/helm/releases/tag/3.1.0) - 2025-04-20

### ❤️ Thanks to all contributors! ❤️

@foosinn, @occ

### 🐛 Bug Fixes

- Add api version and kind to volume claim template [[#355](https://github.com/woodpecker-ci/helm/pull/355)]

### 📈 Enhancement

- Add configurable prober options for woodpecker server [[#351](https://github.com/woodpecker-ci/helm/pull/351)]

### 📦️ Dependency

- chore(deps): update dependency woodpecker-ci/woodpecker to v3.5.2 [[#353](https://github.com/woodpecker-ci/helm/pull/353)]
- chore(deps): update docker.io/woodpeckerci/plugin-ready-release-go docker tag to v3.2.0 [[#354](https://github.com/woodpecker-ci/helm/pull/354)]

## [3.0.7](https://github.com/woodpecker-ci/helm/releases/tag/3.0.7) - 2025-04-05

### 📦️ Dependency

- chore(deps): update dependency woodpecker-ci/woodpecker to v3.5.1 [[#350](https://github.com/woodpecker-ci/helm/pull/350)]
- chore(deps): update docker.io/woodpeckerci/plugin-ready-release-go docker tag to v3.1.4 [[#349](https://github.com/woodpecker-ci/helm/pull/349)]
- chore(deps): update pre-commit hook adrienverge/yamllint to v1.37.0 [[#348](https://github.com/woodpecker-ci/helm/pull/348)]
- chore(deps): update pre-commit hook gruntwork-io/pre-commit to v0.1.28 [[#346](https://github.com/woodpecker-ci/helm/pull/346)]

## [3.0.6](https://github.com/woodpecker-ci/helm/releases/tag/3.0.6) - 2025-03-18

### 📦️ Dependency

- chore(deps): update dependency woodpecker-ci/woodpecker to v3.4.0 [[#345](https://github.com/woodpecker-ci/helm/pull/345)]
- chore(deps): update pre-commit hook adrienverge/yamllint to v1.36.2 [[#344](https://github.com/woodpecker-ci/helm/pull/344)]
- chore(deps): update alpine/helm docker tag to v3.17.2 [[#342](https://github.com/woodpecker-ci/helm/pull/342)]
- chore(deps): update docker.io/alpine/helm docker tag to v3.17.2 [[#343](https://github.com/woodpecker-ci/helm/pull/343)]
- chore(deps): update docker.io/mstruebing/editorconfig-checker docker tag to v3.2.1 [[#340](https://github.com/woodpecker-ci/helm/pull/340)]
- chore(deps): update pre-commit hook adrienverge/yamllint to v1.36.1 [[#341](https://github.com/woodpecker-ci/helm/pull/341)]
- chore(deps): update pre-commit hook adrienverge/yamllint to v1.36.0 [[#339](https://github.com/woodpecker-ci/helm/pull/339)]
- chore(deps): update docker.io/pipelinecomponents/yamllint docker tag to v0.34.0 [[#337](https://github.com/woodpecker-ci/helm/pull/337)]
- chore(deps): update docker.io/jauderho/prettier docker tag to v3.5.3 [[#336](https://github.com/woodpecker-ci/helm/pull/336)]

## [3.0.5](https://github.com/woodpecker-ci/helm/releases/tag/3.0.5) - 2025-03-05

### 📦️ Dependency

- chore(deps): update dependency woodpecker-ci/woodpecker to v3.3.0 [[#335](https://github.com/woodpecker-ci/helm/pull/335)]

### Misc

- [pre-commit.ci] pre-commit autoupdate [[#333](https://github.com/woodpecker-ci/helm/pull/333)]

## [3.0.4](https://github.com/woodpecker-ci/helm/releases/tag/3.0.4) - 2025-02-27

### 📦️ Dependency

- chore(deps): update dependency woodpecker-ci/woodpecker to v3.2.0 [[#331](https://github.com/woodpecker-ci/helm/pull/331)]

## [3.0.3](https://github.com/woodpecker-ci/helm/releases/tag/3.0.3) - 2025-02-22

### ❤️ Thanks to all contributors! ❤️

@xoxys

### 📦️ Dependency

- chore(deps): update pre-commit hook rbubley/mirrors-prettier to v3.5.2 [[#328](https://github.com/woodpecker-ci/helm/pull/328)]
- chore(deps): update docker.io/jauderho/prettier docker tag to v3.5.2 [[#327](https://github.com/woodpecker-ci/helm/pull/327)]
- chore(deps): update docker.io/woodpeckerci/plugin-prettier docker tag to v1.3.0 [[#325](https://github.com/woodpecker-ci/helm/pull/325)]
- chore(deps): update pre-commit hook gruntwork-io/pre-commit to v0.1.26 [[#324](https://github.com/woodpecker-ci/helm/pull/324)]

### Misc

- Revert "chore(deps): update quay.io/helmpack/chart-releaser docker tag to v1.7.0 (#305)" [[#329](https://github.com/woodpecker-ci/helm/pull/329)]

## [3.0.2](https://github.com/woodpecker-ci/helm/releases/tag/3.0.2) - 2025-02-16

### ❤️ Thanks to all contributors! ❤️

@xoxys

### 📚 Documentation

- Fix oci helm install command [[#319](https://github.com/woodpecker-ci/helm/pull/319)]
- Add correct instructions to install server or argent only [[#320](https://github.com/woodpecker-ci/helm/pull/320)]

### 📦️ Dependency

- chore(deps): update docker.io/alpine/helm docker tag to v3.17.1 [[#322](https://github.com/woodpecker-ci/helm/pull/322)]
- chore(deps): update alpine/helm docker tag to v3.17.1 [[#321](https://github.com/woodpecker-ci/helm/pull/321)]
- chore(deps): update quay.io/helmpack/chart-releaser docker tag to v1.7.0 [[#305](https://github.com/woodpecker-ci/helm/pull/305)]
- chore(deps): update pre-commit hook rbubley/mirrors-prettier to v3.5.1 [[#318](https://github.com/woodpecker-ci/helm/pull/318)]
- chore(deps): update docker.io/woodpeckerci/plugin-prettier docker tag to v1.2.1 [[#317](https://github.com/woodpecker-ci/helm/pull/317)]
- chore(deps): update dependency woodpecker-ci/woodpecker to v3.1.0 [[#316](https://github.com/woodpecker-ci/helm/pull/316)]
- chore(deps): update docker.io/jauderho/prettier docker tag to v3.5.1 [[#315](https://github.com/woodpecker-ci/helm/pull/315)]
- chore(deps): update docker.io/jauderho/prettier docker tag to v3.5.0 [[#313](https://github.com/woodpecker-ci/helm/pull/313)]
- chore(deps): update docker.io/mstruebing/editorconfig-checker docker tag to v3.2.0 [[#311](https://github.com/woodpecker-ci/helm/pull/311)]

## [3.0.1](https://github.com/woodpecker-ci/helm/releases/tag/3.0.1) - 2025-01-29

### ❤️ Thanks to all contributors! ❤️

@tijder

### 🐛 Bug Fixes

- Also set the default file system group Security Context [[#307](https://github.com/woodpecker-ci/helm/pull/307)]

### 📦️ Dependency

- chore(deps): update docker.io/woodpeckerci/plugin-ready-release-go docker tag to v3.1.3 [[#309](https://github.com/woodpecker-ci/helm/pull/309)]
- chore(deps): update dependency woodpecker-ci/woodpecker to v3.0.1 [[#308](https://github.com/woodpecker-ci/helm/pull/308)]
- chore(deps): update quay.io/helmpack/chart-testing docker tag to v3.12.0 [[#306](https://github.com/woodpecker-ci/helm/pull/306)]
- chore(deps): update docker.io/alpine/helm docker tag to v3.17.0 [[#303](https://github.com/woodpecker-ci/helm/pull/303)]
- chore(deps): update alpine/helm docker tag to v3.17.0 [[#302](https://github.com/woodpecker-ci/helm/pull/302)]

## [3.0.0](https://github.com/woodpecker-ci/helm/releases/tag/3.0.0) - 2025-01-18

### ❤️ Thanks to all contributors! ❤️

@pat-s

### 💥 Breaking changes

- chore(deps): update dependency woodpecker-ci/woodpecker to v3 [[#299](https://github.com/woodpecker-ci/helm/pull/299)]

### 📦️ Dependency

- chore(deps): update pre-commit hook davidanson/markdownlint-cli2 to v0.17.2 [[#298](https://github.com/woodpecker-ci/helm/pull/298)]
- chore(deps): update docker.io/davidanson/markdownlint-cli2 docker tag to v0.17.2 [[#297](https://github.com/woodpecker-ci/helm/pull/297)]

### Misc

- bump chart versions and add migration notes [[#301](https://github.com/woodpecker-ci/helm/pull/301)]

## [2.1.0](https://github.com/woodpecker-ci/helm/releases/tag/2.1.0) - 2025-01-13

### ❤️ Thanks to all contributors! ❤️

@adamroyjones, @pat-s

### ✨ Features

- server/templates/service: Add support for annotations (redux) [[#295](https://github.com/woodpecker-ci/helm/pull/295)]
- Set default `securityContext` [[#288](https://github.com/woodpecker-ci/helm/pull/288)]

### 📦️ Dependency

- chore(deps): update dependency woodpecker-ci/woodpecker to v2.8.3 [[#293](https://github.com/woodpecker-ci/helm/pull/293)]
- chore(deps): update docker.io/woodpeckerci/plugin-prettier docker tag to v1.1.0 [[#292](https://github.com/woodpecker-ci/helm/pull/292)]
- chore(deps): update docker.io/mstruebing/editorconfig-checker docker tag to v3.1.2 [[#291](https://github.com/woodpecker-ci/helm/pull/291)]
- chore(deps): update docker.io/davidanson/markdownlint-cli2 docker tag to v0.17.1 [[#290](https://github.com/woodpecker-ci/helm/pull/290)]
- chore(deps): update docker.io/woodpeckerci/plugin-ready-release-go docker tag to v3.1.1 [[#285](https://github.com/woodpecker-ci/helm/pull/285)]
- chore(deps): update pre-commit hook davidanson/markdownlint-cli2 to v0.17.0 [[#284](https://github.com/woodpecker-ci/helm/pull/284)]
- chore(deps): update docker.io/davidanson/markdownlint-cli2 docker tag to v0.17.0 [[#283](https://github.com/woodpecker-ci/helm/pull/283)]
- chore(deps): update docker.io/alpine/helm docker tag to v3.16.4 [[#281](https://github.com/woodpecker-ci/helm/pull/281)]
- chore(deps): update alpine/helm docker tag to v3.16.4 [[#280](https://github.com/woodpecker-ci/helm/pull/280)]

### Misc

- [pre-commit.ci] pre-commit autoupdate [[#286](https://github.com/woodpecker-ci/helm/pull/286)]

## [2.0.4](https://github.com/woodpecker-ci/helm/releases/tag/2.0.4) - 2024-12-21

### 📦️ Dependency

- chore(deps): update quay.io/helmpack/chart-releaser docker tag to v1.7.0 [[#279](https://github.com/woodpecker-ci/helm/pull/279)]
- chore(deps): update pre-commit hook gruntwork-io/pre-commit to v0.1.25 [[#277](https://github.com/woodpecker-ci/helm/pull/277)]
- chore(deps): update dependency woodpecker-ci/woodpecker to v2.8.2 [[#276](https://github.com/woodpecker-ci/helm/pull/276)]

## [2.0.3](https://github.com/woodpecker-ci/helm/releases/tag/2.0.3) - 2024-12-14

### 📦️ Dependency

- chore(deps): update pre-commit hook davidanson/markdownlint-cli2 to v0.16.0 [[#275](https://github.com/woodpecker-ci/helm/pull/275)]
- chore(deps): update docker.io/davidanson/markdownlint-cli2 docker tag to v0.16.0 [[#274](https://github.com/woodpecker-ci/helm/pull/274)]
- chore(deps): update dependency woodpecker-ci/woodpecker to v2.8.1 [[#273](https://github.com/woodpecker-ci/helm/pull/273)]
- chore(deps): update docker.io/woodpeckerci/plugin-ready-release-go docker tag to v3.1.0 [[#271](https://github.com/woodpecker-ci/helm/pull/271)]
- chore(deps): update docker.io/woodpeckerci/plugin-ready-release-go docker tag to v3 [[#270](https://github.com/woodpecker-ci/helm/pull/270)]
- chore(deps): update docker.io/woodpeckerci/plugin-prettier docker tag to v1 [[#268](https://github.com/woodpecker-ci/helm/pull/268)]
- chore(deps): update docker.io/jauderho/prettier docker tag to v3.4.2 [[#267](https://github.com/woodpecker-ci/helm/pull/267)]

## [2.0.2](https://github.com/woodpecker-ci/helm/releases/tag/2.0.2) - 2024-11-29

### ❤️ Thanks to all contributors! ❤️

@pat-s, @roobre

### 🐛 Bug Fixes

- server/templates/secret: fix extra chomper breaking secret templating [[#263](https://github.com/woodpecker-ci/helm/pull/263)]

### Misc

- fix: run prettier after README update [[#265](https://github.com/woodpecker-ci/helm/pull/265)]

## [2.0.1](https://github.com/woodpecker-ci/helm/releases/tag/2.0.1) - 2024-11-29

### 📦️ Dependency

- chore(deps): update dependency woodpecker-ci/woodpecker to v2.8.0 [[#261](https://github.com/woodpecker-ci/helm/pull/261)]

## [2.0.0](https://github.com/woodpecker-ci/helm/releases/tag/2.0.0) - 2024-11-24

### ❤️ Thanks to all contributors! ❤️

@pat-s, @wrenix

### 💥 Breaking changes

- Auto-create `WOODPECKER_AGENT_SECRET` secret [[#228](https://github.com/woodpecker-ci/helm/pull/228)]

### ✨ Features

- feat(woodpecker): add network-polices [[#252](https://github.com/woodpecker-ci/helm/pull/252)]

### 📚 Documentation

- Optimize README [[#254](https://github.com/woodpecker-ci/helm/pull/254)]

### 📈 Enhancement

- fix: regressions of #228 [[#247](https://github.com/woodpecker-ci/helm/pull/247)]

### 🐛 Bug Fixes

- fix(server): add group name of prometheus-rules [[#246](https://github.com/woodpecker-ci/helm/pull/246)]

### 📦️ Dependency

- chore(deps): update docker.io/pipelinecomponents/yamllint docker tag to v0.33.0 [[#260](https://github.com/woodpecker-ci/helm/pull/260)]
- chore(deps): update pre-commit hook davidanson/markdownlint-cli2 to v0.15.0 [[#259](https://github.com/woodpecker-ci/helm/pull/259)]

### Misc

- Remove custom package rules and config [[#258](https://github.com/woodpecker-ci/helm/pull/258)]
- fix: update tarball output dir [[#257](https://github.com/woodpecker-ci/helm/pull/257)]
- chore(deps): update docker.io/alpine/helm docker tag to v3.16.3 [[#255](https://github.com/woodpecker-ci/helm/pull/255)]
- Refine CODEOWNER [[#256](https://github.com/woodpecker-ci/helm/pull/256)]
- chore: format via prettier [[#253](https://github.com/woodpecker-ci/helm/pull/253)]
- chore(deps): update docker.io/appleboy/drone-git-push docker tag to v1.1.1 [[#250](https://github.com/woodpecker-ci/helm/pull/250)]
- chore(deps): update docker.io/alpine/helm docker tag to v3.16.3 [[#249](https://github.com/woodpecker-ci/helm/pull/249)]
- chore(deps): update alpine/helm docker tag to v3.16.3 [[#248](https://github.com/woodpecker-ci/helm/pull/248)]
- chore(deps): update docker.io/davidanson/markdownlint-cli2 docker tag to v0.15.0 [[#244](https://github.com/woodpecker-ci/helm/pull/244)]

## [1.6.2](https://github.com/woodpecker-ci/helm/releases/tag/1.6.2) - 2024-11-09

### ❤️ Thanks to all contributors! ❤️

@anbraten

### 🐛 Bug Fixes

- Fix ghcr login [[#242](https://github.com/woodpecker-ci/helm/pull/242)]

## [1.6.1](https://github.com/woodpecker-ci/helm/releases/tag/1.6.1) - 2024-11-06

### ❤️ Thanks to all contributors! ❤️

@pat-s

### Misc

- chore(deps): update docker.io/woodpeckerci/plugin-ready-release-go docker tag to v2.1.1 [[#241](https://github.com/woodpecker-ci/helm/pull/241)]
- chore(deps): update dependency woodpecker-ci/woodpecker to v2.7.3 [[#240](https://github.com/woodpecker-ci/helm/pull/240)]
- chore(deps): update docker.io/woodpeckerci/plugin-ready-release-go docker tag to v2.1.0 [[#239](https://github.com/woodpecker-ci/helm/pull/239)]
- [pre-commit.ci] pre-commit autoupdate [[#237](https://github.com/woodpecker-ci/helm/pull/237)]
- chore(deps): update dependency woodpecker-ci/woodpecker to v2.7.2 [[#236](https://github.com/woodpecker-ci/helm/pull/236)]
- chore(deps): update docker.io/alpine/helm docker tag to v3.16.2 [[#234](https://github.com/woodpecker-ci/helm/pull/234)]
- chore(deps): update alpine/helm docker tag to v3.16.2 [[#233](https://github.com/woodpecker-ci/helm/pull/233)]
- Publish chart to ghcr [[#226](https://github.com/woodpecker-ci/helm/pull/226)]
- [pre-commit.ci] pre-commit autoupdate [[#232](https://github.com/woodpecker-ci/helm/pull/232)]
- chore: update and apply linters [[#231](https://github.com/woodpecker-ci/helm/pull/231)]
- release-plugin: don't include contributors [[#227](https://github.com/woodpecker-ci/helm/pull/227)]
- chore(deps): update woodpeckerci/plugin-ready-release-go docker tag to v2 [[#229](https://github.com/woodpecker-ci/helm/pull/229)]

## [1.6.0](https://github.com/woodpecker-ci/helm/releases/tag/1.6.0) - 2024-09-18

### ❤️ Thanks to all contributors! ❤️

@davidcurrie, @meln5674, @pat-s

### ✨ Features

- Support separate namespace for pipeline pods [[#223](https://github.com/woodpecker-ci/helm/pull/223)]
- RBAC for Registry Secrets [[#218](https://github.com/woodpecker-ci/helm/pull/218)]

### 📈 Enhancement

- Remove uneeded agent role rules [[#224](https://github.com/woodpecker-ci/helm/pull/224)]

### 📚 Documentation

- Clarification in README.md [[#209](https://github.com/woodpecker-ci/helm/pull/209)]

### Misc

- chore(deps): update alpine/helm docker tag to v3.16.1 [[#225](https://github.com/woodpecker-ci/helm/pull/225)]
- Update subcharts and release config [[#222](https://github.com/woodpecker-ci/helm/pull/222)]
- Fix release config [[#221](https://github.com/woodpecker-ci/helm/pull/221)]
- Fix env var parsing [[#219](https://github.com/woodpecker-ci/helm/pull/219)]
- chore(deps): update dependency woodpecker-ci/woodpecker to v2.7.1 [[#217](https://github.com/woodpecker-ci/helm/pull/217)]
- chore(deps): update dependency helm-unittest/helm-unittest to v0.6.1 [[#216](https://github.com/woodpecker-ci/helm/pull/216)]
- chore(deps): update dependency helm-unittest/helm-unittest to v0.6.0 [[#215](https://github.com/woodpecker-ci/helm/pull/215)]
- chore(deps): update alpine/helm docker tag to v3.15.4 [[#213](https://github.com/woodpecker-ci/helm/pull/213)]
- chore(deps): update dependency helm-unittest/helm-unittest to v0.5.2 [[#212](https://github.com/woodpecker-ci/helm/pull/212)]
- chore(deps): update woodpeckerci/plugin-ready-release-go docker tag to v1.2.0 [[#211](https://github.com/woodpecker-ci/helm/pull/211)]

## [1.5.1](https://github.com/woodpecker-ci/helm/releases/tag/1.5.1) - 2024-07-19

### ❤️ Thanks to all contributors! ❤️

@pat-s

### Misc

- chore(deps): update dependency woodpecker-ci/woodpecker to v2.7.0 [[#208](https://github.com/woodpecker-ci/helm/pull/208)]
- chore(deps): update alpine/helm docker tag to v3.15.3 [[#206](https://github.com/woodpecker-ci/helm/pull/206)]
- chore(deps): update jnorwood/helm-docs docker tag to v1.14.2 [[#205](https://github.com/woodpecker-ci/helm/pull/205)]
- chore(deps): update jnorwood/helm-docs docker tag to v1.14.0 [[#204](https://github.com/woodpecker-ci/helm/pull/204)]
- Adjust "before prepare" hook [[#200](https://github.com/woodpecker-ci/helm/pull/200)]

## [1.5.0](https://github.com/woodpecker-ci/helm/releases/tag/1.5.0) - 2024-06-16

### ✨ Features

- chore(deps): update dependency woodpecker-ci/woodpecker to v2.6.0 [[#198](https://github.com/woodpecker-ci/helm/pull/198)]

### Misc

- chore(deps): update alpine/helm docker tag to v3.15.2 [[#201](https://github.com/woodpecker-ci/helm/pull/201)]

## [1.4.0](https://github.com/woodpecker-ci/helm/releases/tag/1.4.0) - 2024-06-01

### ✨ Features

- chore(deps): update dependency woodpecker-ci/woodpecker to v2.5.0 [[#197](https://github.com/woodpecker-ci/helm/pull/197)]

### Misc

- chore(deps): update alpine/helm docker tag to v3.15.1 [[#196](https://github.com/woodpecker-ci/helm/pull/196)]
- chore(deps): update woodpeckerci/plugin-ready-release-go docker tag to v1.1.2 [[#195](https://github.com/woodpecker-ci/helm/pull/195)]
- chore(deps): update appleboy/drone-git-push docker tag to v1.1.0 [[#194](https://github.com/woodpecker-ci/helm/pull/194)]
- chore(deps): update dependency helm-unittest/helm-unittest to v0.5.1 [[#193](https://github.com/woodpecker-ci/helm/pull/193)]
- [pre-commit.ci] pre-commit autoupdate [[#192](https://github.com/woodpecker-ci/helm/pull/192)]
- chore(deps): update dependency helm-unittest/helm-unittest to v0.5.0 [[#191](https://github.com/woodpecker-ci/helm/pull/191)]
- chore(deps): update quay.io/helmpack/chart-testing docker tag to v3.11.0 [[#189](https://github.com/woodpecker-ci/helm/pull/189)]

## [1.3.0](https://github.com/woodpecker-ci/helm/releases/tag/1.3.0) - 2024-04-18

### ❤️ Thanks to all contributors! ❤️

@antaanimosity, @pat-s

### 📈 Enhancement

- Improve agent sts pvc tests [[#185](https://github.com/woodpecker-ci/helm/pull/185)]

### 🐛 Bug Fixes

- Correctly apply extraVolumes and extraVolumeMounts [[#183](https://github.com/woodpecker-ci/helm/pull/183)]

### Misc

- Fix wp syntax in workflow file [[#177](https://github.com/woodpecker-ci/helm/pull/177)]
- chore(deps): update woodpeckerci/plugin-ready-release-go docker tag to v1.1.1 [[#188](https://github.com/woodpecker-ci/helm/pull/188)]
- chore(deps): update alpine/helm docker tag to v3.14.4 [[#187](https://github.com/woodpecker-ci/helm/pull/187)]
- Add CODEOWNERS [[#186](https://github.com/woodpecker-ci/helm/pull/186)]
- [pre-commit.ci] pre-commit autoupdate [[#184](https://github.com/woodpecker-ci/helm/pull/184)]
- chore(deps): update dependency helm-unittest/helm-unittest to v0.4.4 [[#180](https://github.com/woodpecker-ci/helm/pull/180)]

## [1.2.3](https://github.com/woodpecker-ci/helm/releases/tag/1.2.3) - 2024-03-20

### ❤️ Thanks to all contributors! ❤️

### Misc

- chore(deps): update dependency woodpecker-ci/woodpecker to v2.4.1 [[#178](https://github.com/woodpecker-ci/helm/pull/178)]

## [1.2.2](https://github.com/woodpecker-ci/helm/releases/tag/1.2.2) - 2024-03-19

### ❤️ Thanks to all contributors! ❤️

@pat-s

### Misc

- Fix unittest after plugin update [[#176](https://github.com/woodpecker-ci/helm/pull/176)]
- chore(deps): update dependency woodpecker-ci/woodpecker to v2.4.0 [[#175](https://github.com/woodpecker-ci/helm/pull/175)]
- chore(deps): update dependency helm-unittest/helm-unittest to v0.4.3 [[#174](https://github.com/woodpecker-ci/helm/pull/174)]
- chore(deps): update alpine/helm docker tag to v3.14.3 [[#172](https://github.com/woodpecker-ci/helm/pull/172)]

## [1.2.1](https://github.com/woodpecker-ci/helm/releases/tag/1.2.1) - 2024-03-11

### ❤️ Thanks to all contributors! ❤️

@pat-s

### Misc

- Set pv size to 1Gb [[#169](https://github.com/woodpecker-ci/helm/pull/169)]

## [1.2.0](https://github.com/woodpecker-ci/helm/releases/tag/1.2.0) - 2024-03-04

### ❤️ Thanks to all contributors! ❤️

@andrexus, @pat-s

### ✨ Features

- Add PVC for agent [[#163](https://github.com/woodpecker-ci/helm/pull/163)]

### 🐛 Bug Fixes

- fix volumeMounts if persistentVolume is not enabled [[#160](https://github.com/woodpecker-ci/helm/pull/160)]

### Misc

- chore(deps): update jnorwood/helm-docs docker tag to v1.13.1 [[#168](https://github.com/woodpecker-ci/helm/pull/168)]
- chore(deps): update alpine/helm docker tag to v3.14.2 [[#167](https://github.com/woodpecker-ci/helm/pull/167)]
- chore(deps): update jnorwood/helm-docs docker tag to v1.13.0 [[#166](https://github.com/woodpecker-ci/helm/pull/166)]
- chore(deps): update dependency helm-unittest/helm-unittest to v0.4.2 [[#165](https://github.com/woodpecker-ci/helm/pull/165)]
- chore(deps): update alpine/helm docker tag to v3.14.1 [[#164](https://github.com/woodpecker-ci/helm/pull/164)]
- [pre-commit.ci] pre-commit autoupdate [[#159](https://github.com/woodpecker-ci/helm/pull/159)]

## [1.1.1](https://github.com/woodpecker-ci/helm/releases/tag/1.1.1) - 2024-02-02

### ❤️ Thanks to all contributors! ❤️

@pat-s

### 📚 Documentation

- Add documentation for secret generation/handling [[#155](https://github.com/woodpecker-ci/helm/pull/155)]

### Misc

- chore(deps): update dependency woodpecker-ci/woodpecker to v2.3.0 [[#157](https://github.com/woodpecker-ci/helm/pull/157)]
- chore(deps): update woodpeckerci/plugin-ready-release-go docker tag to v1.1.0 [[#156](https://github.com/woodpecker-ci/helm/pull/156)]

## [1.1.0](https://github.com/woodpecker-ci/helm/releases/tag/1.1.0) - 2024-01-22

### ❤️ Thanks to all contributors! ❤️

@renovate[bot], @pat-s, @Temikus

### ✨ Features

- add `initContainers` and tests [[#149](https://github.com/woodpecker-ci/helm/pull/149)]

### 📈 Enhancement

- Allow/improve automatic secret creation [[#144](https://github.com/woodpecker-ci/helm/pull/144)]

### Misc

- chore(deps): update dependency woodpecker-ci/woodpecker to v2.2.2 [[#152](https://github.com/woodpecker-ci/helm/pull/152)]
- chore(deps): update dependency woodpecker-ci/woodpecker to v2.2.0 [[#151](https://github.com/woodpecker-ci/helm/pull/151)]
- chore(deps): update alpine/helm docker tag to v3.14.0 [[#150](https://github.com/woodpecker-ci/helm/pull/150)]
- chore(deps): update dependency helm-unittest/helm-unittest to v0.4.1 [[#147](https://github.com/woodpecker-ci/helm/pull/147)]
- chore(deps): update dependency helm-unittest/helm-unittest to v0.4.0 [[#145](https://github.com/woodpecker-ci/helm/pull/145)]

## [1.0.3](https://github.com/woodpecker-ci/helm/releases/tag/1.0.3) - 2023-12-27

### ❤️ Thanks to all contributors! ❤️

@renovate[bot]

### Misc

- chore(deps): update dependency woodpecker-ci/woodpecker to v2.1.1 [[#140](https://github.com/woodpecker-ci/helm/pull/140)]

## [1.0.2](https://github.com/woodpecker-ci/helm/releases/tag/1.0.2) - 2023-12-26

### ❤️ Thanks to all contributors! ❤️

@renovate[bot], @pre-commit-ci[bot], @genofire

### Misc

- chore(deps): update dependency woodpecker-ci/woodpecker to v2.1.0 [[#138](https://github.com/woodpecker-ci/helm/pull/138)]
- chore(deps): update jnorwood/helm-docs docker tag to v1.12.0 [[#137](https://github.com/woodpecker-ci/helm/pull/137)]
- chore(deps): update alpine/helm docker tag to v3.13.3 [[#134](https://github.com/woodpecker-ci/helm/pull/134)]
- [pre-commit.ci] pre-commit autoupdate [[#133](https://github.com/woodpecker-ci/helm/pull/133)]
- chore: speedup make docs (add README.md.gotmpl to charts/agent) [[#103](https://github.com/woodpecker-ci/helm/pull/103)]

## [1.0.1](https://github.com/woodpecker-ci/helm/releases/tag/1.0.1) - 2023-11-29

### ❤️ Thanks to all contributors! ❤️

@pat-s

### 📚 Documentation

- Use dynamic badges [[#128](https://github.com/woodpecker-ci/helm/pull/128)]

### Misc

- Update to main branch for release [[#129](https://github.com/woodpecker-ci/helm/pull/129)]

## [1.0.0](https://github.com/woodpecker-ci/helm/releases/tag/1.0.0) - 2023-11-27

### ❤️ Thanks to all contributors! ❤️

@renovate[bot], @pat-s, @genofire

### 💥 Breaking changes

- Move charts to sub-folder [[#101](https://github.com/woodpecker-ci/helm/pull/101)]
- Remove dind [[#90](https://github.com/woodpecker-ci/helm/pull/90)]

### ✨ Features

- feat(woodpecker-server)!: add monitoring resources and other improvements [[#94](https://github.com/woodpecker-ci/helm/pull/94)]

### 🐛 Bug Fixes

- Correctly condition `volumeMounts` [[#98](https://github.com/woodpecker-ci/helm/pull/98)]

### Misc

- chore(deps): update dependency woodpecker-ci/woodpecker to v2 [[#127](https://github.com/woodpecker-ci/helm/pull/127)]
- chore(deps): update dependency woodpecker-ci/woodpecker to v1.0.5 [[#126](https://github.com/woodpecker-ci/helm/pull/126)]
- Add `helm-unittests` skeleton and assert `extraVolumes` and `extraVolumeMounts` [[#121](https://github.com/woodpecker-ci/helm/pull/121)]
- Add precommit and apply fixes [[#120](https://github.com/woodpecker-ci/helm/pull/120)]
- chore(deps): update woodpeckerci/plugin-ready-release-go docker tag to v1.0.3 [[#124](https://github.com/woodpecker-ci/helm/pull/124)]
- chore(deps): update woodpeckerci/plugin-ready-release-go docker tag to v1.0.2 [[#123](https://github.com/woodpecker-ci/helm/pull/123)]
- fix: image with v version prefix [[#122](https://github.com/woodpecker-ci/helm/pull/122)]
- Prepend 'v' to appVersion [[#117](https://github.com/woodpecker-ci/helm/pull/117)]
- chore(deps): update woodpeckerci/plugin-ready-release-go docker tag to v1 [[#114](https://github.com/woodpecker-ci/helm/pull/114)]
- chore(deps): update alpine/helm docker tag to v3.13.2 [[#115](https://github.com/woodpecker-ci/helm/pull/115)]
- chore(deps): update woodpeckerci/plugin-ready-release-go docker tag to v0.7.0 [[#112](https://github.com/woodpecker-ci/helm/pull/112)]
- chore(deps): update quay.io/helmpack/chart-testing docker tag to v3.10.1 [[#111](https://github.com/woodpecker-ci/helm/pull/111)]
- chore(deps): update quay.io/helmpack/chart-testing docker tag to v3.10.0 [[#109](https://github.com/woodpecker-ci/helm/pull/109)]
- chore(deps): update quay.io/helmpack/chart-releaser docker tag to v1.6.1 [[#108](https://github.com/woodpecker-ci/helm/pull/108)]
- chore(deps): update appleboy/drone-git-push docker tag to v1.0.6 [[#106](https://github.com/woodpecker-ci/helm/pull/106)]
- Update docs and remove OCI WF [[#102](https://github.com/woodpecker-ci/helm/pull/102)]
- chore(deps): update alpine/helm docker tag to v3.13.1 [[#100](https://github.com/woodpecker-ci/helm/pull/100)]

## [0.4.2](https://github.com/woodpecker-ci/helm/releases/tag/0.4.2) - 2023-10-13

### ❤️ Thanks to all contributors! ❤️

@anbraten

### 🐛 Bug Fixes

- Correct username for docker login [[#95](https://github.com/woodpecker-ci/helm/pull/95)]

## [0.4.0](https://github.com/woodpecker-ci/helm/releases/tag/0.4.0) - 2023-10-12

### ❤️ Thanks to all contributors! ❤️

@pat-s, @renovate[bot], @CrimsonFez, @eliasscosta, @ashtonian

### ✨ Features

- add `extraVolumes` and `extraVolumesMounts` to server chart [[#81](https://github.com/woodpecker-ci/helm/pull/81)]
- chore: enabled metrics with pod-monitor for statefulset [[#77](https://github.com/woodpecker-ci/helm/pull/77)]

### 📚 Documentation

- Align README template with current state [[#91](https://github.com/woodpecker-ci/helm/pull/91)]
- add documentation for extra volume mounts in agent [[#78](https://github.com/woodpecker-ci/helm/pull/78)]
- Improve `helm-docs` invocation and clean templates [[#60](https://github.com/woodpecker-ci/helm/pull/60)]

### 📈 Enhancement

- fix woodpecker_server to work out of the box [[#75](https://github.com/woodpecker-ci/helm/pull/75)]

### 🐛 Bug Fixes

- Fix missing `image.registry` for agent [[#70](https://github.com/woodpecker-ci/helm/pull/70)]

### Misc

- chore(deps): update jnorwood/helm-docs docker tag to v1.11.3 [[#89](https://github.com/woodpecker-ci/helm/pull/89)]
- Automerge renovate updates (excluding major ones) [[#92](https://github.com/woodpecker-ci/helm/pull/92)]
- ignore and remove `index.yaml` [[#80](https://github.com/woodpecker-ci/helm/pull/80)]
- chore(deps): update jnorwood/helm-docs docker tag to v1.11.2 [[#85](https://github.com/woodpecker-ci/helm/pull/85)]
- chore(deps): update docker docker tag to v20.10.24 [[#84](https://github.com/woodpecker-ci/helm/pull/84)]
- Add renovate config and set image versions in workflows [[#82](https://github.com/woodpecker-ci/helm/pull/82)]
- release-helper: update `appVersion` to latest release [[#76](https://github.com/woodpecker-ci/helm/pull/76)]

## [0.3.2](https://github.com/woodpecker-ci/helm/releases/tag/0.3.2) - 2023-09-03

### ❤️ Thanks to all contributors! ❤️

@anbraten

### Misc

- Fix release [[#68](https://github.com/woodpecker-ci/helm/pull/68)]

## [0.3.1](https://github.com/woodpecker-ci/helm/releases/tag/0.3.1) - 2023-09-02

### ❤️ Thanks to all contributors! ❤️

@anbraten, @pat-s

### 🐛 Bug Fixes

- Remove duplicated steps [[#67](https://github.com/woodpecker-ci/helm/pull/67)]
- Don't run release workflow twice [[#63](https://github.com/woodpecker-ci/helm/pull/63)]

## [0.3.0](https://github.com/woodpecker-ci/helm/releases/tag/0.3.0) - 2023-08-30

### ❤️ Thanks to all contributors! ❤️

@eliasscosta, @ymettier, @pat-s

### ✨ Features

- feature: add custom command [[#59](https://github.com/woodpecker-ci/helm/pull/59)]
- Add extraVolumes and extraVolumeMounts [[#47](https://github.com/woodpecker-ci/helm/pull/47)]
- Specify clusterIP or loadBalancerIP [[#48](https://github.com/woodpecker-ci/helm/pull/48)]

### 🐛 Bug Fixes

- Fix test workflow for tags [[#61](https://github.com/woodpecker-ci/helm/pull/61)]
- no unshallow [[#56](https://github.com/woodpecker-ci/helm/pull/56)]

### 📈 Enhancement

- Set chart version with release-helper and don't require PRs to bump it [[#57](https://github.com/woodpecker-ci/helm/pull/57)]

## [0.2.0](https://github.com/woodpecker-ci/helm/releases/tag/0.2.0) - 2023-08-12

### ❤️ Thanks to all contributors! ❤️

@anbraten, @pat-s, @babykart

### ✨ Features

- Update app version to 1.0.0 [[#51](https://github.com/woodpecker-ci/helm/pull/51)]

### 📈 Enhancement

- Add installation instructions for release & next [[#12](https://github.com/woodpecker-ci/helm/pull/12)]
- Improve helm chart compliance [[#37](https://github.com/woodpecker-ci/helm/pull/37)]
- Set WOODPECKER_CONNECT_RETRY_COUNT=1 to the agent environment [[#36](https://github.com/woodpecker-ci/helm/pull/36)]

### Misc

- add release-helper [[#53](https://github.com/woodpecker-ci/helm/pull/53)]
- Don't commit submodule and `cr` assets [[#41](https://github.com/woodpecker-ci/helm/pull/41)]
