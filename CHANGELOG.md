# Changelog

## [3.13.2](https://github.com/Flagsmith/flagsmith-ios-client/compare/v3.13.1...v3.13.2) (2026-12-22)


### CI

* Add explicit GITHUB_TOKEN permissions to pull request workflow ([#140](https://github.com/Flagsmith/flagsmith-ios-client/issues/140)) ([46e19d7](https://github.com/Flagsmith/flagsmith-ios-client/commit/46e19d7626982fbdf8a507ebda0c368d80c846c6))
* Pin GitHub Actions to commit SHAs ([#138](https://github.com/Flagsmith/flagsmith-ios-client/issues/138)) ([206b54e](https://github.com/Flagsmith/flagsmith-ios-client/commit/206b54e4df3a9eb4f60f8e86de940550beab0be8))
* Update sdk-spec to v0.10.1 ([#141](https://github.com/Flagsmith/flagsmith-ios-client/issues/141)) ([846a969](https://github.com/Flagsmith/flagsmith-ios-client/commit/846a96999275c927fbcc62f9d446e9c42196eda7))


### Dependency Updates

* Pin dependencies ([#143](https://github.com/Flagsmith/flagsmith-ios-client/issues/143)) ([1b84dfe](https://github.com/Flagsmith/flagsmith-ios-client/commit/1b84dfe259bd1302b9b88ab26ad55f4621699c59))
* Update actions/checkout action to v7 ([#119](https://github.com/Flagsmith/flagsmith-ios-client/issues/119)) ([1c3e14b](https://github.com/Flagsmith/flagsmith-ios-client/commit/1c3e14bd24d4c15dcf77acd3ace132bb1834884f))
* Update dependency realm/SwiftLint to from: "0.65.1" ([#116](https://github.com/Flagsmith/flagsmith-ios-client/issues/116)) ([7bd8a4f](https://github.com/Flagsmith/flagsmith-ios-client/commit/7bd8a4f4091255af278ff008596b4f97a0939db3))

## [3.13.1](https://github.com/Flagsmith/flagsmith-ios-client/compare/v3.13.0...v3.13.1) (2026-11-30)


### Other

* remove release-please workflow ([#136](https://github.com/Flagsmith/flagsmith-ios-client/issues/136)) ([7ba7aea](https://github.com/Flagsmith/flagsmith-ios-client/commit/7ba7aeada2daa8cbbf7f490fc636656fd4fbdc81))
* retire CocoaPods publishing ([#135](https://github.com/Flagsmith/flagsmith-ios-client/issues/135)) ([2df7bc7](https://github.com/Flagsmith/flagsmith-ios-client/commit/2df7bc7840bce823c0e62de264fdcc3cd390a9bf))

## [3.13.0](https://github.com/Flagsmith/flagsmith-ios-client/compare/v3.12.0...v3.13.0) (2026-11-20)


### Features

* Every SDK includes `reason` in responses for identity and environment flags ([#132](https://github.com/Flagsmith/flagsmith-ios-client/issues/132)) ([33989f9](https://github.com/Flagsmith/flagsmith-ios-client/commit/33989f9caeda4e0a74dd8f3c506942d8c8521667))

## [3.12.0](https://github.com/Flagsmith/flagsmith-ios-client/compare/v3.11.0...v3.12.0) (2026-11-13)


### Features

* Retry event delivery and flush on close ([#127](https://github.com/Flagsmith/flagsmith-ios-client/issues/127)) ([ade67c8](https://github.com/Flagsmith/flagsmith-ios-client/commit/ade67c81d1410dcb7c254d8b2cf77872701ada9f))


### Other

* Enable Renovate dependency dashboard ([#126](https://github.com/Flagsmith/flagsmith-ios-client/issues/126)) ([3a82262](https://github.com/Flagsmith/flagsmith-ios-client/commit/3a822625b124a31bafd21d3cb4b918b37df53cb0))

## [3.11.0](https://github.com/Flagsmith/flagsmith-ios-client/compare/v3.10.1...v3.11.0) (2026-11-09)


### Features

* Support `getExperimentFlag`, `trackEvent` and `trackExposure` methods ([#125](https://github.com/Flagsmith/flagsmith-ios-client/issues/125)) ([ab32423](https://github.com/Flagsmith/flagsmith-ios-client/commit/ab3242376231c5973e4b14b28242805541f66380))


### CI

* Label Renovate's SDK spec bump PRs ([#113](https://github.com/Flagsmith/flagsmith-ios-client/issues/113)) ([64691d1](https://github.com/Flagsmith/flagsmith-ios-client/commit/64691d1ad015fb433721401fd60b4d472e94a438))
* Run the Flagsmith SDK behavioural spec ([#109](https://github.com/Flagsmith/flagsmith-ios-client/issues/109)) ([afda3b4](https://github.com/Flagsmith/flagsmith-ios-client/commit/afda3b4d22f5161fe781beec365fe741a74093d9))


### Other

* Let Renovate keep updating spec bumps the webhook handler commits to ([#122](https://github.com/Flagsmith/flagsmith-ios-client/issues/122)) ([294bccb](https://github.com/Flagsmith/flagsmith-ios-client/commit/294bccbcf53ef10c390b6d4879b35fac4c80cb0a))

## [3.10.1](https://github.com/Flagsmith/flagsmith-ios-client/compare/v3.10.0...v3.10.1) (2026-10-21)


### Bug Fixes

* serialize lastUsedIdentity to avoid EXC_BAD_ACCESS under concurrent async callers ([#107](https://github.com/Flagsmith/flagsmith-ios-client/issues/107)) ([407b473](https://github.com/Flagsmith/flagsmith-ios-client/commit/407b47338c6a39f173cc5e33d483ca3421e0bfb7))


### Other

* Reword comment added in [#107](https://github.com/Flagsmith/flagsmith-ios-client/issues/107) ([#111](https://github.com/Flagsmith/flagsmith-ios-client/issues/111)) ([a3662a3](https://github.com/Flagsmith/flagsmith-ios-client/commit/a3662a3d431f2ef40dba425e4a7aa0e921eac990))

## [3.10.0](https://github.com/Flagsmith/flagsmith-ios-client/compare/v3.9.0...v3.10.0) (2026-04-15)


### Features

* Send a standard User-Agent: sdk-name/version header ([#104](https://github.com/Flagsmith/flagsmith-ios-client/issues/104)) ([6bb72dd](https://github.com/Flagsmith/flagsmith-ios-client/commit/6bb72ddc7f68c9b99dcb03a145200c12c2668756))


### Other

* Remove amannn/action-semantic-pull-request workflow ([#101](https://github.com/Flagsmith/flagsmith-ios-client/issues/101)) ([c5d8181](https://github.com/Flagsmith/flagsmith-ios-client/commit/c5d818146c19f1fd08450444cd5310964859de82))

## [3.9.0](https://github.com/Flagsmith/flagsmith-ios-client/compare/v3.8.4...v3.9.0) (2025-10-30)


### Features

* cache priority and tests ([#96](https://github.com/Flagsmith/flagsmith-ios-client/issues/96)) ([4a0f4e4](https://github.com/Flagsmith/flagsmith-ios-client/commit/4a0f4e475bef25cb3785928ee8e1fb63c4f00952))

## [3.8.4](https://github.com/Flagsmith/flagsmith-ios-client/compare/v3.8.3...v3.8.4) (2025-10-02)


### Bug Fixes

* Cache Functionality Fixes and Comprehensive Test Suite ([#91](https://github.com/Flagsmith/flagsmith-ios-client/issues/91)) ([c5be992](https://github.com/Flagsmith/flagsmith-ios-client/commit/c5be9925cbfc53a1973c44dbe701c7c6e314a6f6))


### Other

* Add `CODEOWNERS` ([#86](https://github.com/Flagsmith/flagsmith-ios-client/issues/86)) ([88fdb10](https://github.com/Flagsmith/flagsmith-ios-client/commit/88fdb101754620e679afa71bf4bef5e3541f1866))

## [3.8.3](https://github.com/Flagsmith/flagsmith-ios-client/compare/v3.8.2...v3.8.3) (2025-07-18)


### Other

* **ci:** update source to look for tag with leading v as created by release please ([#82](https://github.com/Flagsmith/flagsmith-ios-client/issues/82)) ([2837cfb](https://github.com/Flagsmith/flagsmith-ios-client/commit/2837cfbb7591882528a744bab51702befc7c70c3))

## [3.8.2](https://github.com/Flagsmith/flagsmith-ios-client/compare/3.8.1...v3.8.2) (2025-07-18)


### CI

* add workflow to publish to CocoaPods ([#74](https://github.com/Flagsmith/flagsmith-ios-client/issues/74)) ([99e4ca6](https://github.com/Flagsmith/flagsmith-ios-client/commit/99e4ca6775386edcea5a1b7c8449d71f2accdba7))


### Other

* **ci:** add release-please configuration ([#78](https://github.com/Flagsmith/flagsmith-ios-client/issues/78)) ([5f7774a](https://github.com/Flagsmith/flagsmith-ios-client/commit/5f7774a77f980cd107984e6a9cb52bed6ea07188))

<a id="3.8.1"></a>
## [3.8.1](https://github.com/Flagsmith/flagsmith-ios-client/releases/tag/3.8.1) - 2024-11-18

## What's Changed
* fix: Swift.DecodingError.keyNotFound when decoding Traits by [@khvn26](https://github.com/khvn26) in [#71](https://github.com/Flagsmith/flagsmith-ios-client/pull/71)


**Full Changelog**: https://github.com/Flagsmith/flagsmith-ios-client/compare/3.8.0...3.8.1


[Changes][3.8.1]


<a id="3.8.0"></a>
## [3.8.0](https://github.com/Flagsmith/flagsmith-ios-client/releases/tag/3.8.0) - 2024-10-22

## What's Changed
* feat: Support transient identities and traits by [@khvn26](https://github.com/khvn26) in [#68](https://github.com/Flagsmith/flagsmith-ios-client/pull/68)
* feat: SSE / real time flags support [#32](https://github.com/Flagsmith/flagsmith-ios-client/issues/32)  by [@gazreese](https://github.com/gazreese) in [#67](https://github.com/Flagsmith/flagsmith-ios-client/pull/67)

## New Contributors
* [@khvn26](https://github.com/khvn26) made their first contribution in [#68](https://github.com/Flagsmith/flagsmith-ios-client/pull/68)

**Full Changelog**: https://github.com/Flagsmith/flagsmith-ios-client/compare/3.7.0...3.8.0

[Changes][3.8.0]


<a id="3.7.0"></a>
## [3.7.0](https://github.com/Flagsmith/flagsmith-ios-client/releases/tag/3.7.0) - 2024-09-13

## What's Changed
* Added getIdentityFlags method by [@jackforesightmobile](https://github.com/jackforesightmobile) in [#59](https://github.com/Flagsmith/flagsmith-ios-client/pull/59)

## New Contributors
* [@jackforesightmobile](https://github.com/jackforesightmobile) made their first contribution in [#59](https://github.com/Flagsmith/flagsmith-ios-client/pull/59)

**Full Changelog**: https://github.com/Flagsmith/flagsmith-ios-client/compare/3.6.2...3.7.0

[Changes][3.7.0]


<a id="3.6.2"></a>
## [Version 3.6.2](https://github.com/Flagsmith/flagsmith-ios-client/releases/tag/3.6.2) - 2024-06-27

The code in this release is identical to 3.6.1 but it creates a trigger for Swift Package Manager to update after we had to delete and recreate 3.6.1.

[Changes][3.6.2]


<a id="3.6.1"></a>
## [Version 3.6.1](https://github.com/Flagsmith/flagsmith-ios-client/releases/tag/3.6.1) - 2024-06-27

## What's Changed
* Feature/remove tracking domain & tracking boolean by [@gazreese](https://github.com/gazreese) in [#58](https://github.com/Flagsmith/flagsmith-ios-client/pull/58)
* Update Flagsmith_privacy location and name by [@matthewelwell](https://github.com/matthewelwell) in [#61](https://github.com/Flagsmith/flagsmith-ios-client/pull/61)


**Full Changelog**: https://github.com/Flagsmith/flagsmith-ios-client/compare/3.6.0...3.6.1

[Changes][3.6.1]


<a id="3.6.0"></a>
## [Version 3.6.0](https://github.com/Flagsmith/flagsmith-ios-client/releases/tag/3.6.0) - 2024-05-04

## What's Changed
* Fix: Tone down the concurrency test to ensure running on build servers by [@gazreese](https://github.com/gazreese) in [#47](https://github.com/Flagsmith/flagsmith-ios-client/pull/47)
* Ci/add swift lint and swiftformat by [@gazreese](https://github.com/gazreese) in [#53](https://github.com/Flagsmith/flagsmith-ios-client/pull/53)
* Feature/strict concurrency split by [@gazreese](https://github.com/gazreese) in [#51](https://github.com/Flagsmith/flagsmith-ios-client/pull/51)
* Privacy manifest inclusion for SPM and Cocoapods by [@gazreese](https://github.com/gazreese) in [#55](https://github.com/Flagsmith/flagsmith-ios-client/pull/55)
* Bump Cocoapods to 3.6.0 in readiness for 3.6.0 release by [@gazreese](https://github.com/gazreese) in [#56](https://github.com/Flagsmith/flagsmith-ios-client/pull/56)


**Full Changelog**: https://github.com/Flagsmith/flagsmith-ios-client/compare/3.5.0...3.6.0

[Changes][3.6.0]


<a id="3.5.0"></a>
## [Version 3.5.0](https://github.com/Flagsmith/flagsmith-ios-client/releases/tag/3.5.0) - 2024-03-11

## What's Changed
* Better concurrency support in iOS API Manager by [@gazreese](https://github.com/gazreese) in [#45](https://github.com/Flagsmith/flagsmith-ios-client/pull/45)

## New Contributors
* [@gazreese](https://github.com/gazreese) made their first contribution in [#45](https://github.com/Flagsmith/flagsmith-ios-client/pull/45)

**Full Changelog**: https://github.com/Flagsmith/flagsmith-ios-client/compare/3.4.0...3.5.0

[Changes][3.5.0]


<a id="3.4.0"></a>
## [3.4.0](https://github.com/Flagsmith/flagsmith-ios-client/releases/tag/3.4.0) - 2023-10-09

## What's Changed
* added Sendable conformances, bump swift tools version to 5.5 by [@3a4oT](https://github.com/3a4oT) in [#37](https://github.com/Flagsmith/flagsmith-ios-client/pull/37)

## New Contributors
* [@3a4oT](https://github.com/3a4oT) made their first contribution in [#37](https://github.com/Flagsmith/flagsmith-ios-client/pull/37)

**Full Changelog**: https://github.com/Flagsmith/flagsmith-ios-client/compare/3.3.0...3.4.0

[Changes][3.4.0]


<a id="3.3.0"></a>
## [3.3.0](https://github.com/Flagsmith/flagsmith-ios-client/releases/tag/3.3.0) - 2023-07-18

## What's Changed
* Lower level cache by [@wicheda](https://github.com/wicheda) in [#34](https://github.com/Flagsmith/flagsmith-ios-client/pull/34)
* chore: fix lint warning by [@dabeeeenster](https://github.com/dabeeeenster) in [#36](https://github.com/Flagsmith/flagsmith-ios-client/pull/36)


**Full Changelog**: https://github.com/Flagsmith/flagsmith-ios-client/compare/3.2.1...3.3.0

[Changes][3.3.0]


<a id="3.2.1"></a>
## [3.2.1](https://github.com/Flagsmith/flagsmith-ios-client/releases/tag/3.2.1) - 2023-02-22

## What's Changed
* Fix response decoding for bulk trait upload by [@ctreffs](https://github.com/ctreffs) in [#28](https://github.com/Flagsmith/flagsmith-ios-client/pull/28)
* release/3.2.1 by [@dabeeeenster](https://github.com/dabeeeenster) in [#29](https://github.com/Flagsmith/flagsmith-ios-client/pull/29)


**Full Changelog**: https://github.com/Flagsmith/flagsmith-ios-client/compare/3.2.0...3.2.1

[Changes][3.2.1]


<a id="3.2.0"></a>
## [3.2.0](https://github.com/Flagsmith/flagsmith-ios-client/releases/tag/3.2.0) - 2023-02-21

## What's Changed
* Expose bulk setTraits by [@ctreffs](https://github.com/ctreffs) in [#26](https://github.com/Flagsmith/flagsmith-ios-client/pull/26)
* release/3.2.0 by [@dabeeeenster](https://github.com/dabeeeenster) in [#27](https://github.com/Flagsmith/flagsmith-ios-client/pull/27)

## New Contributors
* [@ctreffs](https://github.com/ctreffs) made their first contribution in [#26](https://github.com/Flagsmith/flagsmith-ios-client/pull/26)

**Full Changelog**: https://github.com/Flagsmith/flagsmith-ios-client/compare/3.1.0...3.2.0

[Changes][3.2.0]


<a id="3.1.0"></a>
## [3.1.0](https://github.com/Flagsmith/flagsmith-ios-client/releases/tag/3.1.0) - 2023-02-21

## What's Changed
* Add ability to bulk upload traits by [@RowbDowg](https://github.com/RowbDowg) in [#24](https://github.com/Flagsmith/flagsmith-ios-client/pull/24)
* feature/bulk-traits by [@dabeeeenster](https://github.com/dabeeeenster) in [#25](https://github.com/Flagsmith/flagsmith-ios-client/pull/25)

## New Contributors
* [@RowbDowg](https://github.com/RowbDowg) made their first contribution in [#24](https://github.com/Flagsmith/flagsmith-ios-client/pull/24)

**Full Changelog**: https://github.com/Flagsmith/flagsmith-ios-client/compare/3.0.0...3.1.0

[Changes][3.1.0]


<a id="3.0.0"></a>
## [3.0.0](https://github.com/Flagsmith/flagsmith-ios-client/releases/tag/3.0.0) - 2022-06-07

## What's Changed
* Release/3.0.0 by [@matthewelwell](https://github.com/matthewelwell) in [#22](https://github.com/Flagsmith/flagsmith-ios-client/pull/22)


**Full Changelog**: https://github.com/Flagsmith/flagsmith-ios-client/compare/2.1.1...3.0.0

[Changes][3.0.0]


<a id="2.1.1"></a>
## [2.1.1](https://github.com/Flagsmith/flagsmith-ios-client/releases/tag/2.1.1) - 2022-03-23



[Changes][2.1.1]


<a id="2.0.0"></a>
## [2.0.0](https://github.com/Flagsmith/flagsmith-ios-client/releases/tag/2.0.0) - 2022-03-21

## What's Changed

* Consolidated Error Handling by [@richardpiazza](https://github.com/richardpiazza) in [#20](https://github.com/Flagsmith/flagsmith-ios-client/pull/20)



[Changes][2.0.0]


<a id="1.2.1"></a>
## [1.2.1](https://github.com/Flagsmith/flagsmith-ios-client/releases/tag/1.2.1) - 2022-03-18

## What's Changed
* Simplified Analytics References by [@richardpiazza](https://github.com/richardpiazza) in [#19](https://github.com/Flagsmith/flagsmith-ios-client/pull/19)

[Changes][1.2.1]


<a id="1.2.0"></a>
## [1.2.0](https://github.com/Flagsmith/flagsmith-ios-client/releases/tag/1.2.0) - 2022-03-17



[Changes][1.2.0]


<a id="1.1.2"></a>
## [1.1.2](https://github.com/Flagsmith/flagsmith-ios-client/releases/tag/1.1.2) - 2021-11-25

## What's Changed
* Update README.md by [@rudrankriyam](https://github.com/rudrankriyam) in [#10](https://github.com/Flagsmith/flagsmith-ios-client/pull/10)
* Making Flagsmith available for macOS projects by [@iSapozhnik](https://github.com/iSapozhnik) in [#12](https://github.com/Flagsmith/flagsmith-ios-client/pull/12)

## New Contributors
* [@rudrankriyam](https://github.com/rudrankriyam) made their first contribution in [#10](https://github.com/Flagsmith/flagsmith-ios-client/pull/10)
* [@iSapozhnik](https://github.com/iSapozhnik) made their first contribution in [#12](https://github.com/Flagsmith/flagsmith-ios-client/pull/12)

**Full Changelog**: https://github.com/Flagsmith/flagsmith-ios-client/compare/1.1.1...1.1.2

[Changes][1.1.2]


<a id="1.1.1"></a>
## [1.1.1](https://github.com/Flagsmith/flagsmith-ios-client/releases/tag/1.1.1) - 2021-10-11



[Changes][1.1.1]


<a id="1.0.5"></a>
## [1.0.5](https://github.com/Flagsmith/flagsmith-ios-client/releases/tag/1.0.5) - 2021-07-05

Making flag values public.

[Changes][1.0.5]


<a id="1.0.4"></a>
## [1.0.4](https://github.com/Flagsmith/flagsmith-ios-client/releases/tag/1.0.4) - 2021-07-05

Making the value field public.

[Changes][1.0.4]


<a id="1.0.3"></a>
## [1.0.3](https://github.com/Flagsmith/flagsmith-ios-client/releases/tag/1.0.3) - 2021-07-05

Fixed Identity URL issue

[Changes][1.0.3]


<a id="1.0.2"></a>
## [1.0.2](https://github.com/Flagsmith/flagsmith-ios-client/releases/tag/1.0.2) - 2021-07-01

API fixes and renaming fully to Flagsmith.

[Changes][1.0.2]


<a id="1.0.1"></a>
## [1.0.1](https://github.com/Flagsmith/flagsmith-ios-client/releases/tag/1.0.1) - 2021-04-14



[Changes][1.0.1]


[3.8.1]: https://github.com/Flagsmith/flagsmith-ios-client/compare/3.8.0...3.8.1
[3.8.0]: https://github.com/Flagsmith/flagsmith-ios-client/compare/3.7.0...3.8.0
[3.7.0]: https://github.com/Flagsmith/flagsmith-ios-client/compare/3.6.2...3.7.0
[3.6.2]: https://github.com/Flagsmith/flagsmith-ios-client/compare/3.6.1...3.6.2
[3.6.1]: https://github.com/Flagsmith/flagsmith-ios-client/compare/3.6.0...3.6.1
[3.6.0]: https://github.com/Flagsmith/flagsmith-ios-client/compare/3.5.0...3.6.0
[3.5.0]: https://github.com/Flagsmith/flagsmith-ios-client/compare/3.4.0...3.5.0
[3.4.0]: https://github.com/Flagsmith/flagsmith-ios-client/compare/3.3.0...3.4.0
[3.3.0]: https://github.com/Flagsmith/flagsmith-ios-client/compare/3.2.1...3.3.0
[3.2.1]: https://github.com/Flagsmith/flagsmith-ios-client/compare/3.2.0...3.2.1
[3.2.0]: https://github.com/Flagsmith/flagsmith-ios-client/compare/3.1.0...3.2.0
[3.1.0]: https://github.com/Flagsmith/flagsmith-ios-client/compare/3.0.0...3.1.0
[3.0.0]: https://github.com/Flagsmith/flagsmith-ios-client/compare/2.1.1...3.0.0
[2.1.1]: https://github.com/Flagsmith/flagsmith-ios-client/compare/2.0.0...2.1.1
[2.0.0]: https://github.com/Flagsmith/flagsmith-ios-client/compare/1.2.1...2.0.0
[1.2.1]: https://github.com/Flagsmith/flagsmith-ios-client/compare/1.2.0...1.2.1
[1.2.0]: https://github.com/Flagsmith/flagsmith-ios-client/compare/1.1.2...1.2.0
[1.1.2]: https://github.com/Flagsmith/flagsmith-ios-client/compare/1.1.1...1.1.2
[1.1.1]: https://github.com/Flagsmith/flagsmith-ios-client/compare/1.0.5...1.1.1
[1.0.5]: https://github.com/Flagsmith/flagsmith-ios-client/compare/1.0.4...1.0.5
[1.0.4]: https://github.com/Flagsmith/flagsmith-ios-client/compare/1.0.3...1.0.4
[1.0.3]: https://github.com/Flagsmith/flagsmith-ios-client/compare/1.0.2...1.0.3
[1.0.2]: https://github.com/Flagsmith/flagsmith-ios-client/compare/1.0.1...1.0.2
[1.0.1]: https://github.com/Flagsmith/flagsmith-ios-client/tree/1.0.1

<!-- Generated by https://github.com/rhysd/changelog-from-release v3.9.0 -->
