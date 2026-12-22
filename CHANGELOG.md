### [5.3.1](https://github.com/Basis-Theory/terraform-provider-basistheory/compare/v5.3.0...v5.3.1) (2026-12-22)


### Bug Fixes

* **ENG-15470:** leave unset disable_detokenization to the API default ([#115](https://github.com/Basis-Theory/terraform-provider-basistheory/issues/115)) ([32a966e](https://github.com/Basis-Theory/terraform-provider-basistheory/commit/32a966e89e2336821d687fc1ea389187fcb9eb93))


## [5.3.0](https://github.com/Basis-Theory/terraform-provider-basistheory/compare/v5.2.0...v5.3.0) (2026-11-19)


### Features

* **ENG-14676:** support runtime.execution_role and runtime.logs ([#112](https://github.com/Basis-Theory/terraform-provider-basistheory/issues/112)) ([0f0e19a](https://github.com/Basis-Theory/terraform-provider-basistheory/commit/0f0e19a2a4b407ed05b8321a33a36afb71c8a179))


## [5.2.0](https://github.com/Basis-Theory/terraform-provider-basistheory/compare/v5.1.4...v5.2.0) (2026-07-16)


### Features

* **ENG-11611:** add async reactor runtime support ([#111](https://github.com/Basis-Theory/terraform-provider-basistheory/issues/111)) ([0101b29](https://github.com/Basis-Theory/terraform-provider-basistheory/commit/0101b29ae276dcd285e7c28d0ba58ace891f0a07))


### [5.1.4](https://github.com/Basis-Theory/terraform-provider-basistheory/compare/v5.1.3...v5.1.4) (2026-07-08)


### Bug Fixes

* **ENG-11539:** surface provisioning errors and runtime resolutions ([#110](https://github.com/Basis-Theory/terraform-provider-basistheory/issues/110)) ([283fd1d](https://github.com/Basis-Theory/terraform-provider-basistheory/commit/283fd1d4d137a1f2399ad7fe7f8f550ced435bc1))


### [5.1.3](https://github.com/Basis-Theory/terraform-provider-basistheory/compare/v5.1.2...v5.1.3) (2026-07-06)


### Bug Fixes

* **ENG-11425:** run goreleaser before changelog write-back ([#109](https://github.com/Basis-Theory/terraform-provider-basistheory/issues/109)) ([aacb6b7](https://github.com/Basis-Theory/terraform-provider-basistheory/commit/aacb6b786bdcae4c7cb9d54519f0b8779f253fa6))


### [5.1.2](https://github.com/Basis-Theory/terraform-provider-basistheory/compare/v5.1.1...v5.1.2) (2026-07-06)


### Bug Fixes

* **ENG-11425:** document two-app release token model ([#108](https://github.com/Basis-Theory/terraform-provider-basistheory/issues/108)) ([e64faff](https://github.com/Basis-Theory/terraform-provider-basistheory/commit/e64faff58c01bead64d3c00adef33055cb750de2))


### [5.1.1](https://github.com/Basis-Theory/terraform-provider-basistheory/compare/v5.1.0...v5.1.1) (2026-07-06)


### Bug Fixes

* **ENG-11478:** set proxy state from write response to avoid read-after-write race ([#107](https://github.com/Basis-Theory/terraform-provider-basistheory/issues/107)) ([c56b2f9](https://github.com/Basis-Theory/terraform-provider-basistheory/commit/c56b2f968fc0bb7fb074b6a37b2772f106c8293b))


## [5.1.0](https://github.com/Basis-Theory/terraform-provider-basistheory/compare/v5.0.0...v5.1.0) (2026-03-30)


### Features

* Add Bring Your Own Keys support in terraform ([#102](https://github.com/Basis-Theory/terraform-provider-basistheory/issues/102)) ([ff5ca03](https://github.com/Basis-Theory/terraform-provider-basistheory/commit/ff5ca030a89e2d346da14c9c0cba483474005a91))


## [5.0.0](https://github.com/Basis-Theory/terraform-provider-basistheory/compare/v4.2.0...v5.0.0) (2026-03-18)


### ⚠ BREAKING CHANGES

* The  resource has been removed.

### Performance Improvements

* Remove client_encryption_key resource ([#103](https://github.com/Basis-Theory/terraform-provider-basistheory/issues/103))  ([95126e1](https://github.com/Basis-Theory/terraform-provider-basistheory/commit/95126e1e9000d325dc6396b292411a9292ac53a5))


## [5.0.0](https://github.com/Basis-Theory/terraform-provider-basistheory/compare/v4.2.0...v5.0.0) (2026-03-18)


### ⚠ BREAKING CHANGES

* **Removed `basistheory_client_encryption_key` resource.**

**Why:** Client encryption keys expire (default 6 months), which is fundamentally incompatible with Terraform's persistent state model. When a key expires, Terraform detects drift and attempts unexpected resource recreation, causing state conflicts for any customer using this resource.

**Who is affected:** Any configuration using `basistheory_client_encryption_key`.

**Migration path:**
- Remove `basistheory_client_encryption_key` blocks from your Terraform configurations.
- Run `terraform state rm basistheory_client_encryption_key.<name>` to remove any existing state entries.
- Manage client encryption keys outside of Terraform using the [Basis Theory API or SDK](https://developers.basistheory.com/docs/api/client-keys).

### Features

* Graceful 404 handling for `basistheory_application`, `basistheory_application_key`, `basistheory_proxy`, `basistheory_reactor`, and `basistheory_webhook` — if any of these resources are deleted outside of Terraform, they are automatically removed from state with an informational warning instead of erroring


## [4.2.0](https://github.com/Basis-Theory/terraform-provider-basistheory/compare/v4.1.0...v4.2.0) (2026-02-19)


### Features

* Remove client_encryption_key resource from Terraform provider ([#101](https://github.com/Basis-Theory/terraform-provider-basistheory/issues/101)) ([ab5f9d8](https://github.com/Basis-Theory/terraform-provider-basistheory/commit/ab5f9d8650528dc8b1c1b0833ca6e9e033393de0))


## [4.1.0](https://github.com/Basis-Theory/terraform-provider-basistheory/compare/v4.0.0...v4.1.0) (2026-01-27)


### Features

* add support for disable_detokenization in proxy management endpoints ([#100](https://github.com/Basis-Theory/terraform-provider-basistheory/issues/100)) ([8d3705d](https://github.com/Basis-Theory/terraform-provider-basistheory/commit/8d3705d557ac5199698c1c4eaf53b914bdacb7cd))


## [4.0.0](https://github.com/Basis-Theory/terraform-provider-basistheory/compare/v3.0.1...v4.0.0) (2026-01-06)


### ⚠ BREAKING CHANGES

* Change proxy  from a map to a list with size 1.

v3 (before)


v4 (after)


### Features

* adding support for reactor and proxy runtimes ([b3de96a](https://github.com/Basis-Theory/terraform-provider-basistheory/commit/b3de96a13cd97b7a05739daf45268907cc7b21b4))


### [3.0.1](https://github.com/Basis-Theory/terraform-provider-basistheory/compare/v3.0.0...v3.0.1) (2025-12-10)


### Bug Fixes

* Upgrade to latest go-sdk; Fixes Reactor Runtime API changes ([#98](https://github.com/Basis-Theory/terraform-provider-basistheory/issues/98)) ([7e7c4e6](https://github.com/Basis-Theory/terraform-provider-basistheory/commit/7e7c4e6a308befbbfa643032828ba7ac1c405e67))


## [3.0.0](https://github.com/Basis-Theory/terraform-provider-basistheory/compare/v2.6.1...v3.0.0) (2025-09-19)


### ⚠ BREAKING CHANGES

* adding request/response transforms and removing the old fields (#96)
* Remove deprecated singular fields and add new array fields
- Remove deprecated singular fields: request_transform, response_transform
- Remove deprecated reactor fields: request_reactor_id, response_reactor_id
- Add new array fields: request_transforms, response_transforms

Migration guide:
- Replace request_transform -> request_transforms (array)
- Replace response_transform -> response_transforms (array)

### Features

* adding request/response transforms and removing the old fields ([#96](https://github.com/Basis-Theory/terraform-provider-basistheory/issues/96)) ([659594d](https://github.com/Basis-Theory/terraform-provider-basistheory/commit/659594dddffb6681e629bafad5c816e1a0f695d0))
* adding request/response transforms and removing the old fields ([#96](https://github.com/Basis-Theory/terraform-provider-basistheory/issues/96)) ([#97](https://github.com/Basis-Theory/terraform-provider-basistheory/issues/97)) ([93953c1](https://github.com/Basis-Theory/terraform-provider-basistheory/commit/93953c1a2ec224e947ce88960b4e21bec35bbf1e))


### [2.6.1](https://github.com/Basis-Theory/terraform-provider-basistheory/compare/v2.6.0...v2.6.1) (2025-07-23)


### Bug Fixes

* null application id on proxy update ([#94](https://github.com/Basis-Theory/terraform-provider-basistheory/issues/94)) ([4816dea](https://github.com/Basis-Theory/terraform-provider-basistheory/commit/4816dea54407d32914a505e5695a1c126f4329f1))


## [2.6.0](https://github.com/Basis-Theory/terraform-provider-basistheory/compare/v2.5.0...v2.6.0) (2025-07-15)


### Features

* **eng-8366:** add support to encrypted payload header ([#93](https://github.com/Basis-Theory/terraform-provider-basistheory/issues/93)) ([01830a8](https://github.com/Basis-Theory/terraform-provider-basistheory/commit/01830a8a1800c90da9641a01fea0c189379d0301))


## [2.5.0](https://github.com/Basis-Theory/terraform-provider-basistheory/compare/v2.4.0...v2.5.0) (2025-05-21)


### Features

* Add client encryption key resource ([#90](https://github.com/Basis-Theory/terraform-provider-basistheory/issues/90)) ([bb767d8](https://github.com/Basis-Theory/terraform-provider-basistheory/commit/bb767d8f1ba96dc79dbe5a1c8cf097b57f8546a2))


## [2.4.0](https://github.com/Basis-Theory/terraform-provider-basistheory/compare/v2.3.0...v2.4.0) (2025-04-03)


### Features

* Apple Pay domain provider ([#89](https://github.com/Basis-Theory/terraform-provider-basistheory/issues/89)) ([aa93314](https://github.com/Basis-Theory/terraform-provider-basistheory/commit/aa93314a63d4688c4b0578526f7629c0e32cfdcf))


## [2.3.0](https://github.com/Basis-Theory/terraform-provider-basistheory/compare/v2.2.0...v2.3.0) (2024-11-11)


### Features

* Convert to new go-sdk and add  to webhooks ([#86](https://github.com/Basis-Theory/terraform-provider-basistheory/issues/86)) ([7f75204](https://github.com/Basis-Theory/terraform-provider-basistheory/commit/7f75204f3c87984a91010b3fa4c4f8c7bbcb177d))


## [2.2.0](https://github.com/Basis-Theory/terraform-provider-basistheory/compare/v2.1.4...v2.2.0) (2024-10-02)


### Features

* Add support Webhooks ([#84](https://github.com/Basis-Theory/terraform-provider-basistheory/issues/84)) ([70937b5](https://github.com/Basis-Theory/terraform-provider-basistheory/commit/70937b57eb02f4f0e0ca609412f560bee6389e7e))


### [2.1.4](https://github.com/Basis-Theory/terraform-provider-basistheory/compare/v2.1.3...v2.1.4) (2024-09-05)


### Bug Fixes

* Releasing proxy mask response transform type ([#83](https://github.com/Basis-Theory/terraform-provider-basistheory/issues/83)) ([fee299a](https://github.com/Basis-Theory/terraform-provider-basistheory/commit/fee299afc67d8d8e48ec0a81864e19e07045c902))


### [2.1.3](https://github.com/Basis-Theory/terraform-provider-basistheory/compare/v2.1.2...v2.1.3) (2024-09-05)


### Bug Fixes

* Release proxy mask transform response type ([#82](https://github.com/Basis-Theory/terraform-provider-basistheory/issues/82)) ([07d444e](https://github.com/Basis-Theory/terraform-provider-basistheory/commit/07d444e13477538ffe183304e6598eaaead8db0c))


### [2.1.2](https://github.com/Basis-Theory/terraform-provider-basistheory/compare/v2.1.1...v2.1.2) (2024-09-05)


### Bug Fixes

* Update goreleaser github action and config ([#81](https://github.com/Basis-Theory/terraform-provider-basistheory/issues/81)) ([720f07a](https://github.com/Basis-Theory/terraform-provider-basistheory/commit/720f07a285272f6b9bd94abbaa75d3d519ccbfe3))


### [2.1.1](https://github.com/Basis-Theory/terraform-provider-basistheory/compare/v2.1.0...v2.1.1) (2024-09-05)


### Bug Fixes

* Add support for mask response transform ([#80](https://github.com/Basis-Theory/terraform-provider-basistheory/issues/80)) ([caa0e63](https://github.com/Basis-Theory/terraform-provider-basistheory/commit/caa0e636ee688c09693ec7ffed0d0c28a238a09c))


## [2.1.0](https://github.com/Basis-Theory/terraform-provider-basistheory/compare/v2.0.1...v2.1.0) (2024-09-05)


### Features

* Support mask response transforms ([#78](https://github.com/Basis-Theory/terraform-provider-basistheory/issues/78)) ([d27a768](https://github.com/Basis-Theory/terraform-provider-basistheory/commit/d27a7689787395288359e6feec8af3542e50a5b9))


### [2.0.1](https://github.com/Basis-Theory/terraform-provider-basistheory/compare/v2.0.0...v2.0.1) (2024-04-22)


### Bug Fixes

* adding API Key guides and suggestions ([8cd3c23](https://github.com/Basis-Theory/terraform-provider-basistheory/commit/8cd3c23151740b488fe2624064ba6ef9316424a1))


## [2.0.0](https://github.com/Basis-Theory/terraform-provider-basistheory/compare/v1.0.0...v2.0.0) (2024-04-11)


### ⚠ BREAKING CHANGES

* Removes the basistheory_reactor_formula resource and changes the basistheory_application resource to not create a key by default on creation

### Features

* adds Application Key resource and removes deprecated Reactor Formula resource ([#76](https://github.com/Basis-Theory/terraform-provider-basistheory/issues/76)) ([dae4bd5](https://github.com/Basis-Theory/terraform-provider-basistheory/commit/dae4bd51e0c5b8d6d22d1c5294b2251db138ae62))


## [1.0.0](https://github.com/Basis-Theory/terraform-provider-basistheory/compare/v0.8.0...v1.0.0) (2023-10-23)


### ⚠ BREAKING CHANGES

* 1.0 release

### Features

* bump go SDK and add code to reactors ([#75](https://github.com/Basis-Theory/terraform-provider-basistheory/issues/75)) ([c78e274](https://github.com/Basis-Theory/terraform-provider-basistheory/commit/c78e27464fab5aa25a1ea150509f99e155276893))


## [0.8.0](https://github.com/Basis-Theory/terraform-provider-basistheory/compare/v0.7.0...v0.8.0) (2023-01-13)


### Features

* removing expiring applications support ([#58](https://github.com/Basis-Theory/terraform-provider-basistheory/issues/58)) ([25ac6cc](https://github.com/Basis-Theory/terraform-provider-basistheory/commit/25ac6cc8fbbbcf776aed78f111afa51f51b66a32))


## [0.7.0](https://github.com/Basis-Theory/terraform-provider-basistheory/compare/v0.6.0...v0.7.0) (2022-12-01)


### Features

* add proxy transform attributes to proxy ([#57](https://github.com/Basis-Theory/terraform-provider-basistheory/issues/57)) ([6e863e2](https://github.com/Basis-Theory/terraform-provider-basistheory/commit/6e863e29fef29c2e358ee2a4d99628615ae25933))


## [0.6.0](https://github.com/Basis-Theory/terraform-provider-basistheory/compare/v0.5.0...v0.6.0) (2022-11-22)


### Features

* adds support for can_create_expiring_applications ([#55](https://github.com/Basis-Theory/terraform-provider-basistheory/issues/55)) ([2daf446](https://github.com/Basis-Theory/terraform-provider-basistheory/commit/2daf446fc6b06e1a8ce3ac50745d74f686a48c10))


## [0.5.0](https://github.com/Basis-Theory/terraform-provider-basistheory/compare/v0.4.1...v0.5.0) (2022-10-18)


### Features

* adds support for access rules on applications ([#51](https://github.com/Basis-Theory/terraform-provider-basistheory/issues/51)) ([235ed64](https://github.com/Basis-Theory/terraform-provider-basistheory/commit/235ed642ad041976297d28bd1dd31dd44f8f5e8b))


### [0.4.1](https://github.com/Basis-Theory/terraform-provider-basistheory/compare/v0.4.0...v0.4.1) (2022-08-25)


### Bug Fixes

* trigger release ([#47](https://github.com/Basis-Theory/terraform-provider-basistheory/issues/47)) ([43eb7bd](https://github.com/Basis-Theory/terraform-provider-basistheory/commit/43eb7bd4ca921d89339c452cd161f04c8f458b92)), closes [#44](https://github.com/Basis-Theory/terraform-provider-basistheory/issues/44)


## [0.4.0](https://github.com/Basis-Theory/terraform-provider-basistheory/compare/v0.3.0...v0.4.0) (2022-08-10)


### Features

* updating application types ([#42](https://github.com/Basis-Theory/terraform-provider-basistheory/issues/42)) ([48dc6d1](https://github.com/Basis-Theory/terraform-provider-basistheory/commit/48dc6d1755517e44ae809357d3f3ac741f7922be))


## [0.3.0](https://github.com/Basis-Theory/terraform-provider-basistheory/compare/v0.2.0...v0.3.0) (2022-06-10)


### Features

* makes request_reactor_id optional, and adds response_reactor_id on Proxies ([#21](https://github.com/Basis-Theory/terraform-provider-basistheory/issues/21)) ([f2a000f](https://github.com/Basis-Theory/terraform-provider-basistheory/commit/f2a000fce0c26868d21ddd0f9469ad0459690e66))


## [0.2.0](https://github.com/Basis-Theory/terraform-provider-basistheory/compare/v0.1.3...v0.2.0) (2022-06-03)


### Features

* adds Proxy resource, and application_id on Reactor resource ([#19](https://github.com/Basis-Theory/terraform-provider-basistheory/issues/19)) ([744ceb3](https://github.com/Basis-Theory/terraform-provider-basistheory/commit/744ceb38472e83d54b6cdfc3acb6e5e0753e736f))


### [0.1.3](https://github.com/Basis-Theory/terraform-provider-basistheory/compare/v0.1.2...v0.1.3) (2022-04-19)


### Bug Fixes

* looks for API key on provider attr. sets proper error message on empty error body ([#11](https://github.com/Basis-Theory/terraform-provider-basistheory/issues/11)) ([8bd541a](https://github.com/Basis-Theory/terraform-provider-basistheory/commit/8bd541a0e848858272ca33d919cec004f3d00c46))


### [0.1.2](https://github.com/Basis-Theory/terraform-provider-basistheory/compare/v0.1.1...v0.1.2) (2022-04-19)


### Bug Fixes

* better error descriptions and docs ([#10](https://github.com/Basis-Theory/terraform-provider-basistheory/issues/10)) ([5353dce](https://github.com/Basis-Theory/terraform-provider-basistheory/commit/5353dce22bbde7f2a44279a5a620fe2893fa5f2d))


### [0.1.1](https://github.com/Basis-Theory/terraform-provider-basistheory/compare/v0.1.0...v0.1.1) (2022-04-19)


### Bug Fixes

* updates plugin sdk and testify ([#9](https://github.com/Basis-Theory/terraform-provider-basistheory/issues/9)) ([740cb84](https://github.com/Basis-Theory/terraform-provider-basistheory/commit/740cb842d1feac7f82f1de0a7982bc4e785cac2e))


## [0.1.0](https://github.com/Basis-Theory/terraform-provider-basistheory/compare/v0.0.0...v0.1.0) (2022-04-18)


### Features

* adds capability to manage Applications, Reactors, and Reactor Formulas ([#1](https://github.com/Basis-Theory/terraform-provider-basistheory/issues/1)) ([1857241](https://github.com/Basis-Theory/terraform-provider-basistheory/commit/185724144339aba106ed206ec2ebe0df61953137))


