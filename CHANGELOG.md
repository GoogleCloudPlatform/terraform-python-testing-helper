# Changelog

All notable changes to this project will be documented in this file.
<!-- markdownlint-disable MD024 -->

## [Unreleased]

## [2.1.0] - 2026-12-16

- [[#96](https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/pull/96)] Add lockfile flag support to `parse_args` ([juliocc](https://github.com/juliocc))

## [2.0.0] - 2026-11-20

### BREAKING CHANGES

- Requires Python 3.10+, removes `enable_cache`/`use_cache` method caching, and standardizes `TerraformTest.tfdir` as a `pathlib.Path` object. [[#95](https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/pull/95)]

- [[#95](https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/pull/95)] Release v2.0.0: cleanup, bug fixes, and packaging/CI modernization ([ludoo](https://github.com/ludoo))

## [1.8.8] - 2026-06-29 <!-- from: 2026-03-31 08:05:11+00:00 to: 2026-06-29 13:52:30+00:00 since: v1.8.7 -->

- [[#93](https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/pull/93)] Fix TypeError when calling decorated methods with positional arguments ([ludoo](https://github.com/ludoo)) <!-- 2026-06-29 13:47:18+00:00 -->

## [1.8.7] - 2026-03-31

- [[#91](https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/pull/91)] Fix: preserve absolute Path object for tfdir ([ludoo](https://github.com/ludoo)) <!-- 2026-03-31 07:48:28+00:00 -->
- [[#90](https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/pull/90)] Feat: port changes from PR #73 and #87 ([ludoo](https://github.com/ludoo)) <!-- 2026-03-31 06:09:00+00:00 -->
- [[#89](https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/pull/89)] Drop Terragrunt support and modernize Python codebase ([ludoo](https://github.com/ludoo)) <!-- 2026-03-31 06:04:14+00:00 -->
- [[#82](https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/pull/82)] Clean up terraform runtime files ([elstak](https://github.com/elstak)) <!-- 2024-06-21 11:38:50+00:00 -->

## [1.8.5] - 2023-10-11
<!-- None < 2023-04-24 14:41:58+00:00 -->

- [[#76](https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/pull/76)] feat(75): provide access to prior state resources if available ([fergoid](https://github.com/fergoid)) <!-- 2023-10-11 08:14:34+00:00 -->

## [1.8.4] - 2023-04-24
<!-- 2023-04-24 14:41:58+00:00 < 2023-04-16 10:08:36+00:00 -->

- [[#72](https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/pull/72)] Stop Windows hangs when last output is on stderr ([andrewesweet](https://github.com/andrewesweet)) <!-- 2023-04-24 14:37:57+00:00 -->
- [[#71](https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/pull/71)] Make cache directory path Windows friendly ([andrewesweet](https://github.com/andrewesweet)) <!-- 2023-04-24 14:36:36+00:00 -->

## [1.8.3] - 2023-04-16

- [[#70](https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/pull/70)] Parse state flag ([andrewesweet](https://github.com/andrewesweet))

## [1.8.2] - 2023-01-26
<!-- 2023-01-26 11:16:58+00:00 < 2022-12-01 06:54:32+00:00 -->

- [[#69](https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/pull/69)] [feature] added support to pass a complex dict ([MrImpossibru](https://github.com/MrImpossibru)) <!-- 2023-01-26 10:26:38+00:00 -->

## [1.8.1] - 2022-12-01
<!-- 2022-12-01 06:54:32+00:00 < 2022-11-09 06:45:04+00:00 -->

- [[#66](https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/pull/66)] Support both lists and tuples in var-file arg and add relevant test ([ludoo](https://github.com/ludoo)) <!-- 2022-12-01 06:47:08+00:00 -->
- [[#65](https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/pull/65)] Allow passing a list to tf_var_file ([juliocc](https://github.com/juliocc)) <!-- 2022-11-30 19:45:18+00:00 -->

## [1.8.0] - 2022-11-09
<!-- 2022-11-09 06:45:04+00:00 < 2022-11-04 13:00:05+00:00 -->

- [[#64](https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/pull/64)] Create cache hash after command ([marshall7m](https://github.com/marshall7m)) <!-- 2022-11-09 06:40:50+00:00 -->

## [1.7.7] - 2022-11-04
<!-- 2022-11-04 13:00:05+00:00 < 2022-11-02 13:49:30+00:00 -->

- [[#63](https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/pull/63)] Cache hidden dir bug ([marshall7m](https://github.com/marshall7m)) <!-- 2022-11-04 12:57:20+00:00 -->

## [1.7.6] - 2022-11-02

- [[#62](https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/pull/62)] Inherit TerraformJSONBase from Mapping ABC ([juliocc](https://github.com/juliocc)) <!-- 2022-11-02 13:43:24+00:00 -->

## [1.7.5] - 2022-11-02
<!-- 2022-11-02 06:51:48+00:00 < 2022-10-02 16:42:19+00:00 -->

- [[#61](https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/pull/61)] Replace cache checksumdir pypi pkg with internal _dirhash() ([marshall7m](https://github.com/marshall7m)) <!-- 2022-11-02 06:30:26+00:00 -->
- [[#60](https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/pull/60)] Finer grained cache hash input ([marshall7m](https://github.com/marshall7m)) <!-- 2022-11-01 09:05:28+00:00 -->

## [1.7.4] - 2022-10-02
<!-- 2022-10-02 16:42:19+00:00 < 2022-09-29 11:34:08+00:00 -->

- [[#57](https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/pull/57)] Cache TerraformTest methods ([marshall7m](https://github.com/marshall7m)) <!-- 2022-10-02 16:38:46+00:00 -->

## [1.7.3] - 2022-09-29
<!-- 2022-09-29 11:34:08+00:00 < 2022-09-15 05:29:49+00:00 -->

- [[#58](https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/pull/58)] fix: Handle terraform crashes ([grahamhar](https://github.com/grahamhar)) <!-- 2022-09-23 14:38:29+00:00 -->

## [1.7.2] - 2022-09-15
<!-- 2022-09-15 05:29:49+00:00 < 2022-08-04 11:44:18+00:00 -->

- [[#56](https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/pull/56)] add ability to pickle tftest instance objects ([marshall7m](https://github.com/marshall7m)) <!-- 2022-09-15 05:22:57+00:00 -->

## [1.7.1] - 2022-08-04

<!-- 2022-08-04 11:44:18+00:00 < 2022-07-11 12:09:43+00:00 -->

- [[#53](https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/pull/53)] Manage changelog ([ludoo](https://github.com/ludoo)) <!-- 2022-08-04 11:41:42+00:00 -->
- [[#50](https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/pull/50)] Add command error to exception class, cleanup backup files ([ludoo](https://github.com/ludoo)) <!-- 2022-08-04 10:45:06+00:00 -->
- [[#51](https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/pull/51)] Fix double close on Windows 10 ([sueastside](https://github.com/sueastside)) <!-- 2022-08-04 10:35:48+00:00 -->
- [[#52](https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/pull/52)] Fix _abspath for windows ([sueastside](https://github.com/sueastside)) <!-- 2022-08-04 10:21:34+00:00 -->

## [1.7.0] - 2022-07-11

<!-- 2022-07-11 12:09:43+00:00 < 2022-05-04 14:07:59+00:00 -->

- [[#48](https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/pull/48)] feat: Add support for Terraform workspaces ([SplinterHead](https://github.com/SplinterHead)) <!-- 2022-07-11 08:24:43+00:00 -->

## [1.6.5] - 2022-05-04

<!-- 2022-05-04 14:07:59+00:00 < 2022-01-24 13:38:06+00:00 -->

- [[#45](https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/pull/45)] Log output while Popen is in progress ([leighpascoe](https://github.com/leighpascoe)) <!-- 2022-05-04 13:46:56+00:00 -->
- [[#47](https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/pull/47)] Add job names in workflows ([ludoo](https://github.com/ludoo)) <!-- 2022-05-03 17:49:30+00:00 -->
- [[#46](https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/pull/46)] Switch to Github workflows ([ludoo](https://github.com/ludoo)) <!-- 2022-05-03 17:40:27+00:00 -->

## [1.6.4] - 2022-01-24

<!-- 2022-01-24 13:38:06+00:00 < 2022-01-06 18:33:27+00:00 -->

- [[#43](https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/pull/43)] feat: Add ability to disable lifecycle prevent_destroy ([grahamhar](https://github.com/grahamhar)) <!-- 2022-01-24 10:09:31+00:00 -->

## [1.6.3] - 2022-01-06

<!-- 2022-01-06 18:33:27+00:00 < 2021-12-31 09:37:01+00:00 -->

- [[#40](https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/pull/40)] Adds support for the upgrade argument of the init command ([lorengordon](https://github.com/lorengordon)) <!-- 2022-01-06 18:30:16+00:00 -->

## [1.6.2] - 2021-12-31

<!-- 2021-12-31 09:37:01+00:00 < 2021-11-25 14:53:54+00:00 -->

- [[#38](https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/pull/38)] fix: On windows if a file is read only the cleanup reports errors. ([grahamhar](https://github.com/grahamhar)) <!-- 2021-11-25 14:51:23+00:00 -->

## [1.6.1] - 2021-11-25

<!-- 2021-11-25 14:53:54+00:00 < 2021-06-07 22:20:11+00:00 -->

- [[#32](https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/pull/32)] Terragrunt support ([davidtam](https://github.com/davidtam)) <!-- 2021-06-07 22:16:39+00:00 -->

## [1.6.0] - 2021-06-08

<!-- 2021-06-07 22:20:11+00:00 < 2021-06-02 19:14:25+00:00 -->

- [[#31](https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/pull/31)] Update CI to use Terraform 0.15 ([ludoo](https://github.com/ludoo)) <!-- 2021-06-03 06:00:32+00:00 -->

## [1.5.7] - 2021-06-02

<!-- 2021-06-02 19:14:25+00:00 < 2021-04-15 05:40:18+00:00 -->

- [[#28](https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/pull/28)] Windows fixes ([andrewesweet](https://github.com/andrewesweet)) <!-- 2021-06-02 19:10:02+00:00 -->

## [1.5.6] - 2021-04-15

<!-- 2021-04-15 05:40:18+00:00 < 2021-04-15 05:26:39+00:00 -->

- [[#27](https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/pull/27)] Don't fail when resource_changes key not present in output ([brownmike](https://github.com/brownmike)) <!-- 2021-04-15 05:23:26+00:00 -->

## [1.5.5] - 2021-04-15

<!-- 2021-04-15 05:26:39+00:00 < 2020-11-26 16:22:15+00:00 -->

- [[#20](https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/pull/20)] Fix quoting in backend config args ([ludoo](https://github.com/ludoo)) <!-- 2020-11-26 16:20:21+00:00 -->

## [1.5.4] - 2020-11-26

<!-- 2020-11-26 16:22:15+00:00 < 2020-11-07 16:47:29+00:00 -->

- [[#19](https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/pull/19)] New test to verify issue #17 ([ludoo](https://github.com/ludoo)) <!-- 2020-11-26 11:18:59+00:00 -->

## [1.5.3] - 2020-11-07

<!-- 2020-11-07 16:47:29+00:00 < 2020-11-05 16:50:05+00:00 -->

- [[#16](https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/pull/16)] Allow passing custom environment variables to terraform ([juliocc](https://github.com/juliocc)) <!-- 2020-11-07 16:44:33+00:00 -->

## [1.5.2] - 2020-11-05

<!-- 2020-11-05 16:50:05+00:00 < 2020-06-04 07:40:00+00:00 -->

- [[#15](https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/pull/15)] Accept plan outputs with no variables ([ludoo](https://github.com/ludoo)) <!-- 2020-11-05 16:48:22+00:00 -->

## [1.5.1] - 2020-06-04

<!-- 2020-06-04 07:40:00+00:00 < 2020-02-15 13:08:48+00:00 -->

- [[#12](https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/pull/12)] add support for target option ([stenh0use](https://github.com/stenh0use)) <!-- 2020-02-15 13:07:07+00:00 -->

## [1.5.0] - 2020-02-15

<!-- 2020-02-15 13:08:48+00:00 < 2020-01-11 16:46:43+00:00 -->

- [[#11](https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/pull/11)] Fix errors on missing Terraform outputs ([ludoo](https://github.com/ludoo)) <!-- 2020-01-11 16:26:48+00:00 -->

## [1.4.1] - 2020-01-11

<!-- 2020-01-11 16:46:43+00:00 < 2020-01-11 16:33:54+00:00 -->

- [[#8](https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/pull/8)] Add an option to leave terraform init data on exit ([ludoo](https://github.com/ludoo)) <!-- 2019-11-16 19:42:49+00:00 -->

## [1.2.0] - 2019-11-05

<!-- 2019-11-05 05:39:42+00:00 < 2019-11-05 05:05:17+00:00 -->

- [[#4](https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/pull/4)] Refactor module and tests for v1.0.0 ([ludoo](https://github.com/ludoo)) <!-- 2019-10-30 06:19:34+00:00 -->

## [1.1.0] - 2019-11-05

<!-- 2019-11-05 05:05:17+00:00 < 2019-10-30 06:38:21+00:00 -->

- [[#6](https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/pull/6)] Proxy raw dict attributes in TerraformValueDict ([ludoo](https://github.com/ludoo)) <!-- 2019-11-05 05:04:12+00:00 -->
- [[#5](https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/pull/5)] Minimal fixes to v1.0.0 ([ludoo](https://github.com/ludoo)) <!-- 2019-10-30 06:37:13+00:00 -->

## [1.0.1] - 2019-10-30

<!-- 2019-10-30 06:38:21+00:00 < 2019-10-30 06:21:04+00:00 -->

- [[#2](https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/pull/2)] Add support for force-copy and refresh arguments ([ludoo](https://github.com/ludoo)) <!-- 2019-09-07 12:31:14+00:00 -->

## [1.0.0] - 2019-10-30

<!-- 2019-10-30 06:21:04+00:00 < 2019-09-10 13:54:14+00:00 -->

- [[#3](https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/pull/3)] WIP: add support for Terraform plan JSON output ([ludoo](https://github.com/ludoo)) <!-- 2019-09-10 06:55:27+00:00 -->

## [0.6.2] - 2019-09-10

<!-- 2019-09-10 13:54:14+00:00 < 2019-09-10 06:58:18+00:00 -->

- [[#1](https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/pull/1)] remove tfstate ; add tf files to gitignore ([bastiandg](https://github.com/bastiandg)) <!-- 2019-03-29 08:13:06+00:00 -->

## [0.6.0] - 2019-09-10

<!-- 2019-09-10 06:58:18+00:00 < None -->

<!-- markdown-link-check-disable -->
[Unreleased]: https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/compare/v2.0.0...HEAD
[2.0.0]: https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/compare/v1.8.8...v2.0.0
[1.8.8]: https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/compare/v1.8.7...v1.8.8
[1.8.7]: https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/compare/v1.8.4...v1.8.7
[1.8.5]: https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/compare/v1.8.4...v1.8.5
[1.8.4]: https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/compare/v1.8.3...v1.8.4
[1.8.3]: https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/compare/v1.8.2...v1.8.3
[1.8.2]: https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/compare/v1.8.1...v1.8.2
[1.8.1]: https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/compare/v1.8.0...v1.8.1
[1.8.0]: https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/compare/v1.7.7...v1.8.0
[1.7.7]: https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/compare/v1.7.6...v1.7.7
[1.7.6]: https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/compare/v1.7.5...v1.7.6
[1.7.5]: https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/compare/v1.7.4...v1.7.5
[1.7.4]: https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/compare/v1.7.3...v1.7.4
[1.7.3]: https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/compare/v1.7.2...v1.7.3
[1.7.2]: https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/compare/v1.7.1...v1.7.2
[1.7.1]: https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/compare/v1.7.0...v1.7.1
[1.7.0]: https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/compare/v1.6.5...v1.7.0
[1.6.5]: https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/compare/v1.6.4...v1.6.5
[1.6.4]: https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/compare/v1.6.3...v1.6.4
[1.6.3]: https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/compare/v1.6.2...v1.6.3
[1.6.2]: https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/compare/v1.6.1...v1.6.2
[1.6.1]: https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/compare/v1.6.0...v1.6.1
[1.6.0]: https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/compare/v1.5.7...v1.6.0
[1.5.7]: https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/compare/v1.5.6...v1.5.7
[1.5.6]: https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/compare/v1.5.5...v1.5.6
[1.5.5]: https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/compare/v1.5.4...v1.5.5
[1.5.4]: https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/compare/v1.5.3...v1.5.4
[1.5.3]: https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/compare/v1.5.2...v1.5.3
[1.5.2]: https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/compare/v1.5.1...v1.5.2
[1.5.1]: https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/compare/v1.5.0...v1.5.1
[1.5.0]: https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/compare/v1.4.1...v1.5.0
[1.4.1]: https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/compare/v1.2.0...v1.4.1
[1.2.0]: https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/compare/v1.0.1...v1.1.0
[1.0.1]: https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/compare/v0.6.2...v1.0.0
[0.6.2]: https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/compare/v0.6.0...v0.6.2
[0.6.0]: https://github.com/GoogleCloudPlatform/terraform-python-testing-helper/compare/v0.1...v0.6.0
