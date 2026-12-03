# Changelog

## [1.3.0](https://github.com/GlueOps/github-actions-gluekube-e2e/compare/v1.2.0...v1.3.0) (2026-12-03)


### Features

* **nuke-proxmox:** fail on VMs stuck in "lock: create" ([#18](https://github.com/GlueOps/github-actions-gluekube-e2e/issues/18)) ([138bd33](https://github.com/GlueOps/github-actions-gluekube-e2e/commit/138bd33b4b5b1b133d2966e5af2700301102aaf1))

## [1.2.0](https://github.com/GlueOps/github-actions-gluekube-e2e/compare/v1.1.1...v1.2.0) (2026-11-13)


### Features

* **deps:** update actions/create-github-app-token action to v3.3.0 ([#14](https://github.com/GlueOps/github-actions-gluekube-e2e/issues/14)) ([ace4dd8](https://github.com/GlueOps/github-actions-gluekube-e2e/commit/ace4dd85dadba984d34eacd578381fa049c7bc06))
* **nuke-proxmox:** also delete &lt;cluster&gt;-* seed ISOs ([#15](https://github.com/GlueOps/github-actions-gluekube-e2e/issues/15)) ([71df0ac](https://github.com/GlueOps/github-actions-gluekube-e2e/commit/71df0ac02341171a4719a60ac8f3b402427b16f3))


### Miscellaneous Chores

* drop config:recommended from renovate.json ([#13](https://github.com/GlueOps/github-actions-gluekube-e2e/issues/13)) ([81a8a4c](https://github.com/GlueOps/github-actions-gluekube-e2e/commit/81a8a4cda1f96cc49b63763f5afba6e12d249704))
* update docs to mention autoglue creds and their mapping ([#10](https://github.com/GlueOps/github-actions-gluekube-e2e/issues/10)) ([e49573f](https://github.com/GlueOps/github-actions-gluekube-e2e/commit/e49573ff980da1ce332dab0fa318a1abf2211cda))

## [1.1.1](https://github.com/GlueOps/github-actions-gluekube-e2e/compare/v1.1.0...v1.1.1) (2026-09-16)


### Bug Fixes

* re-pend bastion when provisioning fails ([#8](https://github.com/GlueOps/github-actions-gluekube-e2e/issues/8)) ([5730925](https://github.com/GlueOps/github-actions-gluekube-e2e/commit/5730925cec1bae5d15b5f46800554e4ff4f94815))

## [1.1.0](https://github.com/GlueOps/github-actions-gluekube-e2e/compare/v1.0.1...v1.1.0) (2026-09-08)


### Features

* assert kubelet version and cordon state, add post-upgrade smoke checks ([#6](https://github.com/GlueOps/github-actions-gluekube-e2e/issues/6)) ([d923379](https://github.com/GlueOps/github-actions-gluekube-e2e/commit/d923379bba32928f06196a39c153106360b954c9))


### Bug Fixes

* release please ([#7](https://github.com/GlueOps/github-actions-gluekube-e2e/issues/7)) ([e64d85f](https://github.com/GlueOps/github-actions-gluekube-e2e/commit/e64d85f387959df0ec497531de84a9a7f0d9a2a9))
