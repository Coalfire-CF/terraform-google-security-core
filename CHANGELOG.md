# Changelog

## [1.1.1](https://github.com/Coalfire-CF/terraform-google-security-core/compare/v1.1.0...v1.1.1) (2026-12-08)


### Bug Fixes

* **release:** pass secrets to org-release (App token for release-please) ([#61](https://github.com/Coalfire-CF/terraform-google-security-core/issues/61)) ([6b05404](https://github.com/Coalfire-CF/terraform-google-security-core/commit/6b05404f7b6d91dab3e2b6ef4126a38dcc646eb2))


### Miscellaneous

* adopt Actions v0.12.1 (bypass auto-merge + event-driven re-merge) ([e731e7a](https://github.com/Coalfire-CF/terraform-google-security-core/commit/e731e7a2ab14b806e38dc16936f9a485a16d20c2))
* **ci:** adopt Coalfire-CF/Actions v0.11.3 ([#59](https://github.com/Coalfire-CF/terraform-google-security-core/issues/59)) ([0d4b0dc](https://github.com/Coalfire-CF/terraform-google-security-core/commit/0d4b0dc9fa3a941178d626851af8b57d73b2f005))
* **deps:** bump bootstrap::terraform-google-security-core from 1.0.17 to 1.1.0 in /example ([#56](https://github.com/Coalfire-CF/terraform-google-security-core/issues/56)) ([333f6ef](https://github.com/Coalfire-CF/terraform-google-security-core/commit/333f6ef1def508e8a2c7cbf034da22d7cff01448))
* **deps:** bump the coalfire-modules group across 1 directory with 14 updates ([#82](https://github.com/Coalfire-CF/terraform-google-security-core/issues/82)) ([2739530](https://github.com/Coalfire-CF/terraform-google-security-core/commit/273953007c5c941af01f476001456249f64e7cfd))
* **deps:** bump the org-actions group across 1 directory with 9 updates ([#72](https://github.com/Coalfire-CF/terraform-google-security-core/issues/72)) ([ac9c68b](https://github.com/Coalfire-CF/terraform-google-security-core/commit/ac9c68b36e846270114582b8c90a4009b17fe261))
* **deps:** bump the org-actions group across 1 directory with 9 updates ([#87](https://github.com/Coalfire-CF/terraform-google-security-core/issues/87)) ([c6c4ca8](https://github.com/Coalfire-CF/terraform-google-security-core/commit/c6c4ca8780ce83bff798e83c6467146e75d82b0a))
* **deps:** bump the org-actions group with 10 updates ([#62](https://github.com/Coalfire-CF/terraform-google-security-core/issues/62)) ([ea09ed7](https://github.com/Coalfire-CF/terraform-google-security-core/commit/ea09ed71768ef37cc80721dd7760aee1cf996a88))
* **deps:** bump the org-actions group with 10 updates ([#63](https://github.com/Coalfire-CF/terraform-google-security-core/issues/63)) ([9247a7e](https://github.com/Coalfire-CF/terraform-google-security-core/commit/9247a7e56c2e7ca0da95ddb991d0ba54f8420557))
* **deps:** bump the org-actions group with 10 updates ([#64](https://github.com/Coalfire-CF/terraform-google-security-core/issues/64)) ([90bf416](https://github.com/Coalfire-CF/terraform-google-security-core/commit/90bf41685f9b7fb39171ce8b840c1852fa6c2ebf))
* **deps:** bump the org-actions group with 10 updates ([#65](https://github.com/Coalfire-CF/terraform-google-security-core/issues/65)) ([c2abcbf](https://github.com/Coalfire-CF/terraform-google-security-core/commit/c2abcbf76776c0e25d550af672cb0a32d653e098))
* **deps:** bump the org-actions group with 9 updates ([#68](https://github.com/Coalfire-CF/terraform-google-security-core/issues/68)) ([3e3d3ec](https://github.com/Coalfire-CF/terraform-google-security-core/commit/3e3d3ecdab49af24d71d4155227cd23301750fe3))
* **deps:** bump the org-actions group with 9 updates ([#89](https://github.com/Coalfire-CF/terraform-google-security-core/issues/89)) ([fa8df92](https://github.com/Coalfire-CF/terraform-google-security-core/commit/fa8df92720d9010f97a8b648b930e5e650ea17a2))
* **deps:** update hashicorp/google requirement from &gt;= 4.70, &lt; 5.0 to &gt;= 4.70, &lt; 7.40 in /example ([#50](https://github.com/Coalfire-CF/terraform-google-security-core/issues/50)) ([c703211](https://github.com/Coalfire-CF/terraform-google-security-core/commit/c7032113589a6139b5cd8eaa7305321afc222c9e))
* **deps:** update hashicorp/google-beta requirement from &gt;= 4.70, &lt; 5.0 to &gt;= 4.70, &lt; 7.40 in /example ([#53](https://github.com/Coalfire-CF/terraform-google-security-core/issues/53)) ([854132b](https://github.com/Coalfire-CF/terraform-google-security-core/commit/854132b56370c38fb28b775bef3c682865faa33f))
* **docs:** generate README from _header.md and _footer.md ([#70](https://github.com/Coalfire-CF/terraform-google-security-core/issues/70)) ([bb9eb94](https://github.com/Coalfire-CF/terraform-google-security-core/commit/bb9eb943482b5ff40feae9535240ae0d23212794))
* retire org-tree-readme ([#66](https://github.com/Coalfire-CF/terraform-google-security-core/issues/66)) ([9f91a71](https://github.com/Coalfire-CF/terraform-google-security-core/commit/9f91a71abe708f78bbfd8a1769cc9a610acbe073))


### Documentation

* wrap Markdown lines at 120 characters (Coalfire-CF/Actions[#375](https://github.com/Coalfire-CF/terraform-google-security-core/issues/375)) ([#84](https://github.com/Coalfire-CF/terraform-google-security-core/issues/84)) ([88a2639](https://github.com/Coalfire-CF/terraform-google-security-core/commit/88a26396f3db939d2503d19295d256ac9a83c05b))

## [1.1.0](https://github.com/Coalfire-CF/terraform-google-security-core/compare/v1.0.18...v1.1.0) (2026-07-05)


### Features

* Added additional cmek keys var for more flexibility ([b092c78](https://github.com/Coalfire-CF/terraform-google-security-core/commit/b092c7817bd376d508a4f55e9c0eaf2a4d2f172a))
* initialize dependabot (coalforge) ([3a53250](https://github.com/Coalfire-CF/terraform-google-security-core/commit/3a53250da873849d39b6f6ac154afa06fa649295))
* initialize dependabot (coalforge) ([3a53250](https://github.com/Coalfire-CF/terraform-google-security-core/commit/3a53250da873849d39b6f6ac154afa06fa649295))
* initialize dependabot (coalforge) ([553e866](https://github.com/Coalfire-CF/terraform-google-security-core/commit/553e866f67e94e1f6946ce8b81dd89bb73caa85e))
* initialize release-please (coalforge) ([12bc492](https://github.com/Coalfire-CF/terraform-google-security-core/commit/12bc4923645f55f17a512e5838bd5cd3a805a279))
* initialize release-please (coalforge) ([12bc492](https://github.com/Coalfire-CF/terraform-google-security-core/commit/12bc4923645f55f17a512e5838bd5cd3a805a279))
* initialize release-please (coalforge) ([6d2bcd8](https://github.com/Coalfire-CF/terraform-google-security-core/commit/6d2bcd8463858cc06a52d341d5979c7a10235cd7))


### Bug Fixes

* IAM permissions break fix ([9d87a5f](https://github.com/Coalfire-CF/terraform-google-security-core/commit/9d87a5f37c58164d895dd555498c635d4415c4d3))
* update license year to 2026 ([#41](https://github.com/Coalfire-CF/terraform-google-security-core/issues/41)) ([c812665](https://github.com/Coalfire-CF/terraform-google-security-core/commit/c812665b2428c20450c3a4fe26e9ed4d6eb32ef2))
* use correct CoalForge team slug ([d9d5592](https://github.com/Coalfire-CF/terraform-google-security-core/commit/d9d5592ee863cc5b45aa6f537491bca7f39dc1b8))


### Miscellaneous

* **ci:** modernize workflows to Actions v0.10.0 ([#49](https://github.com/Coalfire-CF/terraform-google-security-core/issues/49)) ([8b6c4cf](https://github.com/Coalfire-CF/terraform-google-security-core/commit/8b6c4cf96c9193b96112e0a3fc159849658b4a55))
* mass update push by coalforge ([dcaf6ca](https://github.com/Coalfire-CF/terraform-google-security-core/commit/dcaf6ca162b1d03117e8adbe8b3a794ef2e753fe))
* update CODEOWNERS ([971b0dc](https://github.com/Coalfire-CF/terraform-google-security-core/commit/971b0dca8d4ca552e12dd6352e43baffcf415846))
* update CODEOWNERS ([d94d259](https://github.com/Coalfire-CF/terraform-google-security-core/commit/d94d259c9d25a8dc3224b10db7b1211e69ad5fad))
* update org-release.yml to v0.2.1 ([#42](https://github.com/Coalfire-CF/terraform-google-security-core/issues/42)) ([d975891](https://github.com/Coalfire-CF/terraform-google-security-core/commit/d97589153299ef5f98a29b8f0a93572b0105e413))
* update PR template ([d6725f8](https://github.com/Coalfire-CF/terraform-google-security-core/commit/d6725f8174708108dc1353eef75ac68f32bc479a))
