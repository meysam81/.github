# Changelog

## [1.1.0](https://github.com/meysam81/.github/compare/v1.0.0...v1.1.0) (2026-12-31)


### Features

* **renovate:** pin image digests in Dockerfiles, compose files and workflows, and manage pre-commit hooks ([#9](https://github.com/meysam81/.github/issues/9)) ([6da48a1](https://github.com/meysam81/.github/commit/6da48a18e0b0f06a91856208b6f3a74af840b8ed))


### Bug Fixes

* **renovate:** image and chart updates from registries without release timestamps are proposed, not held forever ([#18](https://github.com/meysam81/.github/issues/18)) ([99bc83a](https://github.com/meysam81/.github/commit/99bc83adf847af456696358811e0758aca01ab74))


### Chores

* add a default FUNDING.yml for every repo without its own ([#12](https://github.com/meysam81/.github/issues/12)) ([780b44f](https://github.com/meysam81/.github/commit/780b44f0517f2380b24f90825209e9df624da168))
* **deps:** update cachix/install-nix-action action to v32 ([#17](https://github.com/meysam81/.github/issues/17)) ([435d80b](https://github.com/meysam81/.github/commit/435d80b8b66a47b99e1e2ce05b6e6446057b14c8))
* **deps:** update dependency python to 3.15 ([#16](https://github.com/meysam81/.github/issues/16)) ([e1e7083](https://github.com/meysam81/.github/commit/e1e70835d67716c8f14956526b153186e26293e3))
* **deps:** update googleapis/release-please-action action to v5.0.4 ([#14](https://github.com/meysam81/.github/issues/14)) ([006f8f4](https://github.com/meysam81/.github/commit/006f8f488fd121a7cecec0abc47fc369ef3de353))

## 1.0.0 (2026-11-05)


### Features

* apply dependency cooldown of 14 days ([fe8967b](https://github.com/meysam81/.github/commit/fe8967b7e1df7839182df9837ea51965fbd4aaf3))
* **renovate:** a 50-PR ceiling instead of 10, security housekeeping first ([#2](https://github.com/meysam81/.github/issues/2)) ([11087e8](https://github.com/meysam81/.github/commit/11087e84700f310365e878a852c6070d069fe217))
* **renovate:** add the default org-wide config ([874ab5b](https://github.com/meysam81/.github/commit/874ab5b462bc41d6c63601546c963083fb7c2af2))
* **renovate:** enable the nix manager for flake.lock maintenance ([#4](https://github.com/meysam81/.github/issues/4)) ([9575376](https://github.com/meysam81/.github/commit/95753764dac1a45813ae12e74748874cb6da9ac7))
* **verdict:** static verdict on dependency PRs ([#6](https://github.com/meysam81/.github/issues/6)) ([14eefe3](https://github.com/meysam81/.github/commit/14eefe3062cadc43d5dd47025118f5cb4a39791b))


### Bug Fixes

* do not automerge ([6efc1ba](https://github.com/meysam81/.github/commit/6efc1bad537ba191df7bddd6a1d810580ce542e1))
* do not wait for approval for major updates ([70ab49a](https://github.com/meysam81/.github/commit/70ab49a9d5b89d293adb5d1286601533fd7b6d00))
* **renovate:** do not automerge ([1b42350](https://github.com/meysam81/.github/commit/1b42350b4f6596356e50437e04e5fe3adcd6400a))
* **renovate:** do not rebase unless conflicted ([22fa6fb](https://github.com/meysam81/.github/commit/22fa6fb202a08a9650b38f3e1db1fe9b39550ac2))
* **renovate:** use fix(deps-security) for vulnerability alerts ([#3](https://github.com/meysam81/.github/issues/3)) ([8d86c95](https://github.com/meysam81/.github/commit/8d86c953ceb7d039e7bb11ddb9b006372f9aaf44))
* set no limit on concurrency ([6f1e242](https://github.com/meysam81/.github/commit/6f1e2428702dbbc7a40786e1774f0e900bbd4bc2))


### Chores

* add oss vuln alert ([f2fc485](https://github.com/meysam81/.github/commit/f2fc4856643092d19eed4ecc2ab24cbd316cc0da))
* consolidate PRs into one if possible ([a1be016](https://github.com/meysam81/.github/commit/a1be0162271390e446057c520d474bb5d0f8811b))
* **deps:** pre-commit autoupdate ([f292ed7](https://github.com/meysam81/.github/commit/f292ed79bf2899cd1b86d122571dd6a6d44eee2f))
* follow go version from upstream with zero delay ([98578b7](https://github.com/meysam81/.github/commit/98578b7e0de6e4a22d8b36b0a76c2d71624f71a2))
* gomodTidy on post updates ([c3da698](https://github.com/meysam81/.github/commit/c3da698e2d355e63266f3c35bc819afc27d02e01))
* **renovate:** migrate the regex manager's fileMatch to managerFilePatterns ([#5](https://github.com/meysam81/.github/issues/5)) ([541b981](https://github.com/meysam81/.github/commit/541b981272e6b68be98cf2d334470418c38310f4))
* schedule before 6am monday ([82722a5](https://github.com/meysam81/.github/commit/82722a52383316e340be169da21b9cc8d250d5ab))
* update precommit hooks ([12049c1](https://github.com/meysam81/.github/commit/12049c1d8e16003156c178aa618e48ab9c305499))


### CI

* **release:** release-please, first release 1.0.0 ([#7](https://github.com/meysam81/.github/issues/7)) ([c73abe4](https://github.com/meysam81/.github/commit/c73abe4c638f647a8868f22d9103583982841f1d))
