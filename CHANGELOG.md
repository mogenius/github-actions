## [1.13.3](https://github.com/mogenius/github-actions/compare/v1.13.2...v1.13.3) (2026-11-04)


### Bug Fixes

* sec delimiter ([cab0250](https://github.com/mogenius/github-actions/commit/cab025083b7307a7adcd9cf0e8988a0f0b96ff4e))

## [1.17.4](https://github.com/mogenius/github-actions/compare/v1.17.3...v1.17.4) (2026-12-19)


### Bug Fixes

* **deps:** update googleapis/release-please-action action to v5.0.3 ([0285771](https://github.com/mogenius/github-actions/commit/0285771456ac0a5e818f4561d6a15320f22b732f))
* **deps:** update googleapis/release-please-action action to v5.0.4 ([#109](https://github.com/mogenius/github-actions/issues/109)) ([5e0b892](https://github.com/mogenius/github-actions/commit/5e0b8929eb5d68b2e8a392292d4afdc204881ba5))

## [1.17.3](https://github.com/mogenius/github-actions/compare/v1.17.2...v1.17.3) (2026-12-11)


### Bug Fixes

* **deps:** update googleapis/release-please-action action to v5.0.1 ([#99](https://github.com/mogenius/github-actions/issues/99)) ([45123de](https://github.com/mogenius/github-actions/commit/45123de980d903d12e1210cf2b71ff8ff0ec37c2))
* **deps:** update googleapis/release-please-action action to v5.0.2 ([#103](https://github.com/mogenius/github-actions/issues/103)) ([5d81da3](https://github.com/mogenius/github-actions/commit/5d81da38f701da8a683a9be615562cf11e474840))
* retry cosign signing on transient Rekor failures ([680c901](https://github.com/mogenius/github-actions/commit/680c901a5e31e165115ee6d3490e00c2140f9e87))

## [1.17.2](https://github.com/mogenius/github-actions/compare/v1.17.1...v1.17.2) (2026-12-02)


### Bug Fixes

* **deps:** update actions/setup-node action to v7.2.0 ([87a14db](https://github.com/mogenius/github-actions/commit/87a14db2483e9411af5b98d3214ac968e81f5781))
* pass NuGet API key into nuget publish workflow as a secret ([fc49d8b](https://github.com/mogenius/github-actions/commit/fc49d8b5598b7a2002c4e14792beb3987b166cbd))

## [1.17.1](https://github.com/mogenius/github-actions/compare/v1.17.0...v1.17.1) (2026-11-27)


### Bug Fixes

* **deps:** update actions/create-github-app-token action to v3.4.0 ([ca92bcc](https://github.com/mogenius/github-actions/commit/ca92bcc4bcfd10e20f3118531cd56c9a5a22df52))
* scope GitHub App token permissions to satisfy zizmor ([bc366cb](https://github.com/mogenius/github-actions/commit/bc366cb87feb3155d3dd38c6da683472178aad6f))

## [1.17.0](https://github.com/mogenius/github-actions/compare/v1.16.2...v1.17.0) (2026-11-26)


### Features

* adding reusable workflows for dotnet ([f4b8c8f](https://github.com/mogenius/github-actions/commit/f4b8c8fd4bc5b0d89541c39357728f3368e4ede8))


### Bug Fixes

* **deps:** update zizmorcore/zizmor-action action to v0.9.2 ([e684409](https://github.com/mogenius/github-actions/commit/e68440941a79d29c718e7c419e62536e414e42b4))

## [1.16.2](https://github.com/mogenius/github-actions/compare/v1.16.1...v1.16.2) (2026-11-19)


### Bug Fixes

* **helm-publish:** preserve created timestamps when updating index ([9ad1991](https://github.com/mogenius/github-actions/commit/9ad19913377882c00a43ed0c782412e34dd26ab2))

## [1.16.1](https://github.com/mogenius/github-actions/compare/v1.16.0...v1.16.1) (2026-11-19)


### Bug Fixes

* allow branch names as commit scope ([1d0b7ee](https://github.com/mogenius/github-actions/commit/1d0b7ee98d58463a8b8e76b61d2d325d20a38628))

## [1.16.0](https://github.com/mogenius/github-actions/compare/v1.15.0...v1.16.0) (2026-11-19)


### Features

* support out-of-band releases ([5de8921](https://github.com/mogenius/github-actions/commit/5de892110e567801e7b782bcecfca0f0daa7f83c))

## [1.15.0](https://github.com/mogenius/github-actions/compare/v1.14.1...v1.15.0) (2026-11-17)


### Features

* improved gitops deploy to update more kinds of image tags ([131530a](https://github.com/mogenius/github-actions/commit/131530aedd2c49525bfbe849accca11399149b13))


### Bug Fixes

* **deps:** update actions/setup-go action to v7.1.0 ([7a704c7](https://github.com/mogenius/github-actions/commit/7a704c71715cbd7792212e6ba4de6f0dcafb40e4))

## [1.14.1](https://github.com/mogenius/github-actions/compare/v1.14.0...v1.14.1) (2026-11-16)


### Bug Fixes

* conventional commits was not callable ([677e37d](https://github.com/mogenius/github-actions/commit/677e37d3ff113b2be3c1b8b5da32f503dcb9ad7f))

## [1.14.0](https://github.com/mogenius/github-actions/compare/v1.13.4...v1.14.0) (2026-11-16)


### Features

* adding conventional commit predefined action ([f5097b9](https://github.com/mogenius/github-actions/commit/f5097b96970726416602acec00e2dbc098d3fa47))

## [1.13.4](https://github.com/mogenius/github-actions/compare/v1.13.3...v1.13.4) (2026-11-13)


### Bug Fixes

* **deps:** update actions/setup-python action to v7.1.0 ([2f2e0ae](https://github.com/mogenius/github-actions/commit/2f2e0ae3e7f62e484e8e761003391a9f9ecc3ab4))
* **deps:** update azure/setup-helm action to v5.1.0 ([7f37574](https://github.com/mogenius/github-actions/commit/7f37574747f7bfac289828ea179e5375d72880b7))
* **deps:** update dependency node to v26 ([44f67c8](https://github.com/mogenius/github-actions/commit/44f67c8db0765fb3adc35ede8b5ce271e3c46795))
* **deps:** update dependency python to 3.15 ([25598aa](https://github.com/mogenius/github-actions/commit/25598aa4b5f8222f0079acbd36245ce5d441af70))
* **deps:** update docker/login-action action to v4.8.0 ([698bbbf](https://github.com/mogenius/github-actions/commit/698bbbf8fa9744e9d1c0eb5eb105809902383f49))
* **deps:** update zizmorcore/zizmor-action action to v0.8.1 ([#63](https://github.com/mogenius/github-actions/issues/63)) ([f8d2350](https://github.com/mogenius/github-actions/commit/f8d2350211d391870f0f7bb54cbdc3ad3449fdac))
* don't fail builds on GHA cache export errors ([e08917b](https://github.com/mogenius/github-actions/commit/e08917ba6b79600451fee39f3ac38741c0938dc8))
* switch to release please with weekly auto merge ([8dcf7b0](https://github.com/mogenius/github-actions/commit/8dcf7b003b27acafd012fd100d706a7414797653))
* use plain reference for auto release action ([ac9ce6b](https://github.com/mogenius/github-actions/commit/ac9ce6b2ec34a63204cf9d519695d2039c9db8be))

## [1.13.2](https://github.com/mogenius/github-actions/compare/v1.13.1...v1.13.2) (2026-11-04)


### Bug Fixes

* support tag or targetRevision for updates ([bb5bf14](https://github.com/mogenius/github-actions/commit/bb5bf14d8945bcb1f4818436f4facf94cff52504))

## [1.13.1](https://github.com/mogenius/github-actions/compare/v1.13.0...v1.13.1) (2026-11-04)


### Bug Fixes

* add an input to merge as admin ([14941bf](https://github.com/mogenius/github-actions/commit/14941bfe0ba9965ff440f3be1063eb6e0df471ad))

# [1.13.0](https://github.com/mogenius/github-actions/compare/v1.12.0...v1.13.0) (2026-11-04)


### Features

* allow the auto merge action to receive multiple labels ([2c8cf8e](https://github.com/mogenius/github-actions/commit/2c8cf8eaf0b10c638aa95c1fdbb878240102b8db))

# [1.12.0](https://github.com/mogenius/github-actions/compare/v1.11.0...v1.12.0) (2026-11-04)


### Features

* activate the update type labeling by default ([d8004e9](https://github.com/mogenius/github-actions/commit/d8004e9f62ee0dbad303fe57147f0de9a645392a))

# [1.11.0](https://github.com/mogenius/github-actions/compare/v1.10.5...v1.11.0) (2026-11-04)


### Features

* allow release please action to label release prs with updateType ([59b4746](https://github.com/mogenius/github-actions/commit/59b47465a12abae02df1ce387df9306d631d988c))

## [1.10.5](https://github.com/mogenius/github-actions/compare/v1.10.4...v1.10.5) (2026-10-30)


### Bug Fixes

* **deps:** update cycjimmy/semantic-release-action action to v8.1.4 ([#58](https://github.com/mogenius/github-actions/issues/58)) ([9c20bd5](https://github.com/mogenius/github-actions/commit/9c20bd5d23a166085e62f89a3bed135be4b840ba))

## [1.10.4](https://github.com/mogenius/github-actions/compare/v1.10.3...v1.10.4) (2026-10-28)


### Bug Fixes

* **ci:** set up python with pip for zizmor-action v0.8.0 ([ebedb8d](https://github.com/mogenius/github-actions/commit/ebedb8db77c6be790c984494996118bdaa066e38))
* **deps:** update actions/create-github-app-token action to v3.3.0 ([df40bfe](https://github.com/mogenius/github-actions/commit/df40bfeadfefae73df819aa33b2b87eccda12d2f))
* **deps:** update zizmorcore/zizmor-action action to v0.8.0 ([9f9a2c8](https://github.com/mogenius/github-actions/commit/9f9a2c8542dad6258fd31fda5522c95b0a3cba12))

## [1.10.3](https://github.com/mogenius/github-actions/compare/v1.10.2...v1.10.3) (2026-10-27)


### Bug Fixes

* **deps:** update actions/setup-node action to v7.1.0 ([c126fe3](https://github.com/mogenius/github-actions/commit/c126fe3fc5ac2cd88f96478123073318fb1ffaf7))

## [1.10.2](https://github.com/mogenius/github-actions/compare/v1.10.1...v1.10.2) (2026-10-27)


### Bug Fixes

* **deps:** update cycjimmy/semantic-release-action action to v8 ([02de0e7](https://github.com/mogenius/github-actions/commit/02de0e70749c77f7cac890c476ae8ba80c970bd2))
* **deps:** update docker/login-action action to v4.7.0 ([97f8dbd](https://github.com/mogenius/github-actions/commit/97f8dbd70e884aae492cb1510b80e227cfb9b28b))

## [1.10.1](https://github.com/mogenius/github-actions/compare/v1.10.0...v1.10.1) (2026-10-21)


### Bug Fixes

* **release-please:** invalid action format ([52b9cdd](https://github.com/mogenius/github-actions/commit/52b9cdd6ed3a3cc7346a8fe66a3e9263163607ba))

# [1.10.0](https://github.com/mogenius/github-actions/compare/v1.9.2...v1.10.0) (2026-10-19)


### Features

* adding predefined github action for release please ([7544d12](https://github.com/mogenius/github-actions/commit/7544d12d2e72ab3788d700926cf4b883d197c6d2))

## [1.9.2](https://github.com/mogenius/github-actions/compare/v1.9.1...v1.9.2) (2026-10-08)


### Bug Fixes

* **helm-publish:** use proper semantic commit type ([b1850b9](https://github.com/mogenius/github-actions/commit/b1850b98260bb19c66dfa2e101ea4a9ef2f7b4be))

## [1.9.1](https://github.com/mogenius/github-actions/compare/v1.9.0...v1.9.1) (2026-10-08)


### Bug Fixes

* harden helm-publish action ([5f15a27](https://github.com/mogenius/github-actions/commit/5f15a27b4a578deceec3de6bae855109c877dd5a))

# [1.9.0](https://github.com/mogenius/github-actions/compare/v1.8.6...v1.9.0) (2026-10-08)


### Features

* workflow to publish helm chart ([aecef3c](https://github.com/mogenius/github-actions/commit/aecef3c4946e8db07e16ad28b24ee03b7985b8cf))

## [1.8.6](https://github.com/mogenius/github-actions/compare/v1.8.5...v1.8.6) (2026-10-07)


### Bug Fixes

* **go:** keep the Go build cache to what one run uses ([e5e8915](https://github.com/mogenius/github-actions/commit/e5e8915e924b9c33c4e38585162f283c6bac4bc8))

## [1.8.5](https://github.com/mogenius/github-actions/compare/v1.8.4...v1.8.5) (2026-09-28)


### Bug Fixes

* **deps:** update docker/build-push-action action to v7.4.0 ([771b051](https://github.com/mogenius/github-actions/commit/771b051a59f7d59de2051ca5f34adcc5f044e259))
* **deps:** update docker/setup-buildx-action action to v4.4.1 ([533c238](https://github.com/mogenius/github-actions/commit/533c238271a48a225d55cee8c1105f7715076e10))
* **deps:** update docker/setup-qemu-action action to v4.4.0 ([f2d5416](https://github.com/mogenius/github-actions/commit/f2d5416a052f11ae12f45e6e8dea58d2de8ec95f))

## [1.8.4](https://github.com/mogenius/github-actions/compare/v1.8.3...v1.8.4) (2026-09-14)


### Bug Fixes

* reduce risk of code injection via template expansion ([030334a](https://github.com/mogenius/github-actions/commit/030334a99dafcd550da6defc22e110facfb0aa79))

## [1.8.3](https://github.com/mogenius/github-actions/compare/v1.8.2...v1.8.3) (2026-09-14)


### Bug Fixes

* missing skip persisting of credentials ([0137b4f](https://github.com/mogenius/github-actions/commit/0137b4f7a177ff0dc1197fa2b5ef36ca2239ff30))

## [1.8.2](https://github.com/mogenius/github-actions/compare/v1.8.1...v1.8.2) (2026-09-14)


### Bug Fixes

* **automerge:** scope github app token to needed repository ([5b4df61](https://github.com/mogenius/github-actions/commit/5b4df613f91012dc83ed8866670e54c579495357))
* do not persist credentials on pull ([9a5a396](https://github.com/mogenius/github-actions/commit/9a5a39623982ea04d96583564ad199c1cfdfa62c))
* move input references into env var references ([09bf05b](https://github.com/mogenius/github-actions/commit/09bf05b633052b222a6dbd2e27faba6f9a32fcde))
* **release:** adding missing permissions block ([fd0f172](https://github.com/mogenius/github-actions/commit/fd0f172ac6873bee2a56ddb1e55c24f7e8eda166))
* **semantic-release:** hash to version comment mismatch ([0ffeb39](https://github.com/mogenius/github-actions/commit/0ffeb390a0c7263223f9f9067f1e12ec40e78d5f))

## [1.8.1](https://github.com/mogenius/github-actions/compare/v1.8.0...v1.8.1) (2026-09-08)


### Bug Fixes

* **deps:** update docker/setup-qemu-action action to v4.3.0 ([4e3ada7](https://github.com/mogenius/github-actions/commit/4e3ada7e326df5720743d00cd9ae3fdf83abdda6))

# [1.8.0](https://github.com/mogenius/github-actions/compare/v1.7.8...v1.8.0) (2026-09-02)


### Features

* add update dependency input for helm-lint ([3669f7a](https://github.com/mogenius/github-actions/commit/3669f7a60863c507800378d42c556b0d86c5d000))

## [1.7.8](https://github.com/mogenius/github-actions/compare/v1.7.7...v1.7.8) (2026-08-31)


### Bug Fixes

* **deps:** update docker/setup-buildx-action action to v4.3.0 ([fe40067](https://github.com/mogenius/github-actions/commit/fe40067e9394a7d558ee7c585b3c6647e0e8ed2a))

## [1.7.7](https://github.com/mogenius/github-actions/compare/v1.7.6...v1.7.7) (2026-08-21)


### Bug Fixes

* **go:** fall back to the repo-root go.sum for the cache key ([6fa1f21](https://github.com/mogenius/github-actions/commit/6fa1f21b7f723008ae6ecd1577897a90133041ec))
* **golangci-lint:** bump default to v2.13.1 for Go 1.27 support ([475dbab](https://github.com/mogenius/github-actions/commit/475dbabed6a41258905b9b1adf995dbefaca19cc))

## [1.7.6](https://github.com/mogenius/github-actions/compare/v1.7.5...v1.7.6) (2026-08-20)


### Bug Fixes

* **deps:** update docker/login-action action to v4.6.0 ([d5792b3](https://github.com/mogenius/github-actions/commit/d5792b33c75f493ec764c2e9b2efb6d20fcd393c))

## [1.7.5](https://github.com/mogenius/github-actions/compare/v1.7.4...v1.7.5) (2026-08-20)


### Bug Fixes

* **go:** repair the Go build cache on ARC runners ([4390fe2](https://github.com/mogenius/github-actions/commit/4390fe24f8c3e649eb921ca35e1bc6b2db7e8aff))

## [1.7.4](https://github.com/mogenius/github-actions/compare/v1.7.3...v1.7.4) (2026-07-31)


### Bug Fixes

* **deps:** update docker/login-action action to v4.5.2 ([#28](https://github.com/mogenius/github-actions/issues/28)) ([bb4ca13](https://github.com/mogenius/github-actions/commit/bb4ca130b0b448bd715ce18ee1ef5f1f388de902))

## [1.7.3](https://github.com/mogenius/github-actions/compare/v1.7.2...v1.7.3) (2026-07-28)


### Bug Fixes

* **deps:** update docker/login-action action to v4.5.1 ([aa0801c](https://github.com/mogenius/github-actions/commit/aa0801c71e0ad376046e0dd79993d1cdf7bff189))

## [1.7.2](https://github.com/mogenius/github-actions/compare/v1.7.1...v1.7.2) (2026-07-24)


### Bug Fixes

* **deps:** update actions/setup-go action to v7 ([d8f57d4](https://github.com/mogenius/github-actions/commit/d8f57d49027fff2e59ac7b81ca580fb86f485779))
* **deps:** update actions/setup-node action to v7 ([48457a6](https://github.com/mogenius/github-actions/commit/48457a69b884413364ccc1e6b141c386c7d6a80e))

## [1.7.1](https://github.com/mogenius/github-actions/compare/v1.7.0...v1.7.1) (2026-07-23)


### Bug Fixes

* **deps:** update actions/checkout action to v7.0.1 ([#25](https://github.com/mogenius/github-actions/issues/25)) ([e493d01](https://github.com/mogenius/github-actions/commit/e493d0104bf56538c3d6ff25bf18336ab965558c))

# [1.7.0](https://github.com/mogenius/github-actions/compare/v1.6.3...v1.7.0) (2026-07-09)


### Features

* use github arm64 runner for arm builds ([53164c0](https://github.com/mogenius/github-actions/commit/53164c06bb4229044bee9906d0d0bdf05bb5e6bf))

## [1.6.3](https://github.com/mogenius/github-actions/compare/v1.6.2...v1.6.3) (2026-07-08)


### Bug Fixes

* adding more logging for automerge action ([e51e799](https://github.com/mogenius/github-actions/commit/e51e799e790dd26564c573c65121d71ab1c05eb0))

## [1.6.2](https://github.com/mogenius/github-actions/compare/v1.6.1...v1.6.2) (2026-07-08)


### Bug Fixes

* install gh cli if it is not installed ([b13f430](https://github.com/mogenius/github-actions/commit/b13f430d5b889a3557dc8b8a0d0a9e671f91f749))

## [1.6.1](https://github.com/mogenius/github-actions/compare/v1.6.0...v1.6.1) (2026-07-06)


### Bug Fixes

* **deps:** update actions/checkout action to v7 ([ae30452](https://github.com/mogenius/github-actions/commit/ae30452e49c70bcd81078d5c0821adb9ad4d89d3))
* **deps:** update actions/setup-go action to v6.5.0 ([f888cad](https://github.com/mogenius/github-actions/commit/f888cad5d0176185c2db04ed26517969d6cc68a2))
* **deps:** update docker/build-push-action action to v7.3.0 ([d3353ee](https://github.com/mogenius/github-actions/commit/d3353eefa520fe561884045749a61f427763f9c5))
* **deps:** update docker/login-action action to v4.4.0 ([32db021](https://github.com/mogenius/github-actions/commit/32db021fc7b4d7a186232de8061e6a298ab3416f))
* **deps:** update docker/setup-buildx-action action to v4.2.0 ([dfba123](https://github.com/mogenius/github-actions/commit/dfba12343888b1b20c8f088294ba007210c31255))
* **deps:** update docker/setup-qemu-action action to v4.2.0 ([8745da2](https://github.com/mogenius/github-actions/commit/8745da27470335a2ff0422292e24e3aed14a724d))
* **deps:** update golangci/golangci-lint-action action to v9.3.0 ([651acfc](https://github.com/mogenius/github-actions/commit/651acfcf3b45ecbe39966b73dd017b9fc2ba4d3d))

# [1.6.0](https://github.com/mogenius/github-actions/compare/v1.5.0...v1.6.0) (2026-06-30)


### Features

* switch sbom to default to true ([bcf29d5](https://github.com/mogenius/github-actions/commit/bcf29d5ace72e4b1d66fcf35a69f5d5f35b976b9))

# [1.5.0](https://github.com/mogenius/github-actions/compare/v1.4.4...v1.5.0) (2026-06-30)


### Features

* adding build inputs for sbom and provenance ([70130fa](https://github.com/mogenius/github-actions/commit/70130fa2b1007142f24c4cb9f9e0a1b9b29acb81))
* enable image signing per default ([a1f465c](https://github.com/mogenius/github-actions/commit/a1f465c7958172976e7a34e05df1dcf81f7c1125))

## [1.4.4](https://github.com/mogenius/github-actions/compare/v1.4.3...v1.4.4) (2026-06-26)


### Bug Fixes

* **deps:** update azure/setup-helm action to v5.0.1 ([#13](https://github.com/mogenius/github-actions/issues/13)) ([2cf4595](https://github.com/mogenius/github-actions/commit/2cf459561526a1ca6d6f02bdf24c66258153aa22))

## [1.4.3](https://github.com/mogenius/github-actions/compare/v1.4.2...v1.4.3) (2026-06-18)


### Bug Fixes

* **deps:** update actions/checkout action to v6.0.3 ([#9](https://github.com/mogenius/github-actions/issues/9)) ([9078036](https://github.com/mogenius/github-actions/commit/90780368bce99f0841bbae4fcb08561bf49a967d))

## [1.4.2](https://github.com/mogenius/github-actions/compare/v1.4.1...v1.4.2) (2026-06-18)


### Bug Fixes

* update sigstore/cosign-installer to v4 ([6638925](https://github.com/mogenius/github-actions/commit/6638925b9ca787165ec0af2d0cdca415c85e43ce))

## [1.4.1](https://github.com/mogenius/github-actions/compare/v1.4.0...v1.4.1) (2026-06-18)


### Bug Fixes

* sign images using its digest ([888602d](https://github.com/mogenius/github-actions/commit/888602dc62120951638fd861f3ada7685659ed94))

# [1.4.0](https://github.com/mogenius/github-actions/compare/v1.3.2...v1.4.0) (2026-06-18)


### Features

* adding image signing as an option for renovate ([389c7e0](https://github.com/mogenius/github-actions/commit/389c7e06d25631f4c8362078829b1eaa713f237f))

## [1.3.2](https://github.com/mogenius/github-actions/compare/v1.3.1...v1.3.2) (2026-06-16)


### Bug Fixes

* set repository for token creation ([4242318](https://github.com/mogenius/github-actions/commit/424231845c685e2f70514dcfa338ad87cbe9c450))

## [1.3.1](https://github.com/mogenius/github-actions/compare/v1.3.0...v1.3.1) (2026-06-16)


### Bug Fixes

* set github npm token for semantic release ([085bf1d](https://github.com/mogenius/github-actions/commit/085bf1d44d2206d1dbdf3181c4f46ac672e81b60))

# [1.3.0](https://github.com/mogenius/github-actions/compare/v1.2.0...v1.3.0) (2026-06-15)


### Features

* adding action to automerged approved merge requests ([9779b0e](https://github.com/mogenius/github-actions/commit/9779b0e434607b652537d87338aea15585f93a84))

# [1.2.0](https://github.com/mogenius/github-actions/compare/v1.1.2...v1.2.0) (2026-06-15)


### Features

* adding predefined go actions ([21ac54d](https://github.com/mogenius/github-actions/commit/21ac54dfcae2e5285608b2cc3bbd878253ba347a))

## [1.1.2](https://github.com/mogenius/github-actions/compare/v1.1.1...v1.1.2) (2026-06-11)


### Bug Fixes

* improve qemu install action ([c4f7989](https://github.com/mogenius/github-actions/commit/c4f7989e52dba7adb4c8419a4dcb48102b037d2e))

## [1.1.1](https://github.com/mogenius/github-actions/compare/v1.1.0...v1.1.1) (2026-06-03)


### Bug Fixes

* adding default container labels to multi arch build ([08ee50a](https://github.com/mogenius/github-actions/commit/08ee50aae4fa93a382adf5689205d3e259c5da13))

# [1.1.0](https://github.com/mogenius/github-actions/compare/v1.0.0...v1.1.0) (2026-06-02)


### Bug Fixes

* improve renovate config ([372b134](https://github.com/mogenius/github-actions/commit/372b1343d975cfeb060050144b46aa97c582f532))


### Features

* adding helm reusable actions ([117e5c4](https://github.com/mogenius/github-actions/commit/117e5c459cce769d2b2be7ee33630f25b2b9b02f))

# 1.0.0 (2026-06-02)


### Bug Fixes

* adding input for armv7 runner defaulting to self hosted ([6bbba2e](https://github.com/mogenius/github-actions/commit/6bbba2ed28de00ac8ffca1aa2c8f38c6b73b7602))
* adding secret envs for container builds ([079d1e7](https://github.com/mogenius/github-actions/commit/079d1e76fe98f17ba03a34c6c6c318fe9291f257))
* explicitly set GITHUB_TOKEN env var so secret-envs can resolve it ([99827d9](https://github.com/mogenius/github-actions/commit/99827d9d6d116491d980bd1452c5698a2aa71fc3))
* improved renovate ([e7bbc72](https://github.com/mogenius/github-actions/commit/e7bbc72b52b9de09d67ea692f39ab5063a175a5b))
* ref name [skip ci] ([a2aab69](https://github.com/mogenius/github-actions/commit/a2aab6984bdb504c651486b1d0e202bf1e312db2))
* roll back to app-id ([8de4f95](https://github.com/mogenius/github-actions/commit/8de4f95f32d358b0be4097a008bf62b6156fde09))
* setting owner for token ([adcf70d](https://github.com/mogenius/github-actions/commit/adcf70d842afd0bac6634028a3280a87e1ec43b3))
* use | as sed delimiter to handle / in image paths ([fc5b299](https://github.com/mogenius/github-actions/commit/fc5b299592331d09e8fd358cba54610a76320c0c))


### Features

* add the possibility to pass secrets to the docker build ([c6f4486](https://github.com/mogenius/github-actions/commit/c6f44860fea8de870f786f65507a5c01c59ed3ff))
* adding multi arch build workflow ([27822e1](https://github.com/mogenius/github-actions/commit/27822e16d951ac5b04a35d4a6d65e1cd18e8e0bf))
* adding reusable workflow for gitops deploy ([18103e8](https://github.com/mogenius/github-actions/commit/18103e87b48bc7522a6ed179847a3f49127807a1))
* addint the option to use github app auth ([dd980fa](https://github.com/mogenius/github-actions/commit/dd980fa240c0c00ce9c7fa3ac40dd565a500a6af))
* make semantic release runner configurable ([af51616](https://github.com/mogenius/github-actions/commit/af516163c475fa351ca5a88c4ae9dea4f09dbd35))
* writing a short readme and adding semantic release action ([d607b8c](https://github.com/mogenius/github-actions/commit/d607b8cbccb215bcdff50820a55f540df939c8b8))
