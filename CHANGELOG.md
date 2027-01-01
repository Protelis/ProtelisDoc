## [3.1.1](https://github.com/Protelis/ProtelisDoc/compare/3.1.0...3.1.1) (2027-01-01)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v1.16.0 ([#1251](https://github.com/Protelis/ProtelisDoc/issues/1251)) ([3fa8130](https://github.com/Protelis/ProtelisDoc/commit/3fa8130db11bfdc879e581892ec08c2bf0c7e213))

### Style improvements

* prefer raw strings over escapes ([#1259](https://github.com/Protelis/ProtelisDoc/issues/1259)) ([5204d9f](https://github.com/Protelis/ProtelisDoc/commit/5204d9f0a99036271660dbd49e0d888c5b4ca960))
* rename `partialtxt` to `partialText` ([#1254](https://github.com/Protelis/ProtelisDoc/issues/1254)) ([6e56b59](https://github.com/Protelis/ProtelisDoc/commit/6e56b5944470f37d120e8f02f64edd20cdb3d397))

## [3.1.0](https://github.com/Protelis/ProtelisDoc/compare/3.0.155...3.1.0) (2026-12-31)

### Dependency updates

* **api-deps:** update kotlin to 2.5.0 ([#1266](https://github.com/Protelis/ProtelisDoc/issues/1266)) ([d890b24](https://github.com/Protelis/ProtelisDoc/commit/d890b243b0b82445ed5a367af4d67887e3429e15))
* **core-deps:** update gradle to v9.9.4 ([#1234](https://github.com/Protelis/ProtelisDoc/issues/1234)) ([8fe9164](https://github.com/Protelis/ProtelisDoc/commit/8fe91643a3ef5a082b147f3ea49a082a4da7b9d4))
* **core-deps:** update plugin kotlin-qa to v1.11.5 ([#1246](https://github.com/Protelis/ProtelisDoc/issues/1246)) ([c75d619](https://github.com/Protelis/ProtelisDoc/commit/c75d619cffafa3aa27be3e97d8ef5a53a474d1c4))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.168 ([#1235](https://github.com/Protelis/ProtelisDoc/issues/1235)) ([645b7c6](https://github.com/Protelis/ProtelisDoc/commit/645b7c6fc5101d89c2fd72c98d4f3eb3ab223b90))
* **deps:** update node.js to 26.14 ([#1240](https://github.com/Protelis/ProtelisDoc/issues/1240)) ([266a04e](https://github.com/Protelis/ProtelisDoc/commit/266a04eaabd54c975c3c5ce86c2401e0f758d7af))
* **deps:** update node.js to 26.15 ([#1241](https://github.com/Protelis/ProtelisDoc/issues/1241)) ([bce9a9a](https://github.com/Protelis/ProtelisDoc/commit/bce9a9a33fece512394a45e7b8a1cd425c08d11a))
* **deps:** update plugin com.gradle.develocity to v4.6.2 ([#1236](https://github.com/Protelis/ProtelisDoc/issues/1236)) ([c040a7b](https://github.com/Protelis/ProtelisDoc/commit/c040a7b0212fac9c14d25c0a6034857ee208daf1))
* **deps:** update plugin multijvmtesting to v4.5.16 ([#1237](https://github.com/Protelis/ProtelisDoc/issues/1237)) ([f3e80a2](https://github.com/Protelis/ProtelisDoc/commit/f3e80a2160da3ae91d9ae28ade79d1d5e7c4e6d6))
* **deps:** update plugin publishoncentral to v9.4.0 ([#1242](https://github.com/Protelis/ProtelisDoc/issues/1242)) ([0977371](https://github.com/Protelis/ProtelisDoc/commit/0977371a285a6a0ca877122d98033d16cf8e5fe6))

### Bug Fixes

* **release:** reformat tags to comply with the recent Gradle rules ([#1263](https://github.com/Protelis/ProtelisDoc/issues/1263)) ([97726f8](https://github.com/Protelis/ProtelisDoc/commit/97726f8eeaee996eb488157d7a1f4a3037ed8165))

### Build and continuous integration

* **deps:** update actions/setup-node action to v7.2.0 ([#1243](https://github.com/Protelis/ProtelisDoc/issues/1243)) ([40a6e1a](https://github.com/Protelis/ProtelisDoc/commit/40a6e1af7faef0c65be66b422b6092c359f5c39c))
* **deps:** update danysk/build-check-deploy-gradle-action action to v4.0.54 ([#1239](https://github.com/Protelis/ProtelisDoc/issues/1239)) ([830d87c](https://github.com/Protelis/ProtelisDoc/commit/830d87cde3c98a33bdcafa1d7cba53b83f771891))
* **deps:** update danysk/build-check-deploy-gradle-action action to v4.1.0 ([#1244](https://github.com/Protelis/ProtelisDoc/issues/1244)) ([4822867](https://github.com/Protelis/ProtelisDoc/commit/48228675219ed572010dcc21e4462d2e8e3eb7b9))
* enable parallel sync for Gradle 9.4+ ([#1252](https://github.com/Protelis/ProtelisDoc/issues/1252)) ([4a6ac77](https://github.com/Protelis/ProtelisDoc/commit/4a6ac775427269db8632346ef193f2235c1606f2))
* run lightweight jobs on ubuntu-slim ([#1261](https://github.com/Protelis/ProtelisDoc/issues/1261)) ([dd670e9](https://github.com/Protelis/ProtelisDoc/commit/dd670e9987c2fbe825f758dcdbfb2df7c38b91ec))
* run macOS jobs only on master ([#1264](https://github.com/Protelis/ProtelisDoc/issues/1264)) ([4999d17](https://github.com/Protelis/ProtelisDoc/commit/4999d178ec9e7719d4d2ac5c7eec331dd94d4835))
* verify that every job succeeded or was skipped ([#1262](https://github.com/Protelis/ProtelisDoc/issues/1262)) ([c024345](https://github.com/Protelis/ProtelisDoc/commit/c024345fecc742bd8040d97eb8ae141845812975))

### General maintenance

* **config:** migrate config renovate.json ([#1257](https://github.com/Protelis/ProtelisDoc/issues/1257)) ([edc2508](https://github.com/Protelis/ProtelisDoc/commit/edc25084dc66fba0cc001b6bfd346797863ba022))

### Style improvements

* drop unused import ([#1256](https://github.com/Protelis/ProtelisDoc/issues/1256)) ([f25ffa2](https://github.com/Protelis/ProtelisDoc/commit/f25ffa29b5d704c6ea09e7e79b135b8d5a666f82))
* prefer `emptyList()` and `emptySet()` over `listOf()` and `setOf()` ([#1253](https://github.com/Protelis/ProtelisDoc/issues/1253)) ([1863dc7](https://github.com/Protelis/ProtelisDoc/commit/1863dc766e5a9af18f0b44c3bfa51a3610ed4f76))
* reformat function call parameters ([#1265](https://github.com/Protelis/ProtelisDoc/issues/1265)) ([cb968a9](https://github.com/Protelis/ProtelisDoc/commit/cb968a927a54e781e2aad72fd4474ecc763f00db))
* rename `pitem` to `protelisItem` ([#1260](https://github.com/Protelis/ProtelisDoc/issues/1260)) ([f46cdff](https://github.com/Protelis/ProtelisDoc/commit/f46cdff72e5b417580fdfe931f5425059190db05))
* replace string with escapes with raw string ([#1255](https://github.com/Protelis/ProtelisDoc/issues/1255)) ([ae2bc8c](https://github.com/Protelis/ProtelisDoc/commit/ae2bc8c7ca78ad8c1028e2f31b0f43fc6f6766f4))

## [3.0.155](https://github.com/Protelis/ProtelisDoc/compare/3.0.154...3.0.155) (2026-11-27)

### Dependency updates

* **core-deps:** update gradle to v9.9.3 ([#1233](https://github.com/Protelis/ProtelisDoc/issues/1233)) ([9cebae1](https://github.com/Protelis/ProtelisDoc/commit/9cebae1b3a9aeaefc0376ea715586032cecb2f77))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.160 ([#1232](https://github.com/Protelis/ProtelisDoc/issues/1232)) ([b9f5d80](https://github.com/Protelis/ProtelisDoc/commit/b9f5d80646ae96fdf74f784af6fa0e32d2ec2d28))
* **deps:** update plugin publishoncentral to v9.3.3 ([#1231](https://github.com/Protelis/ProtelisDoc/issues/1231)) ([26be1fa](https://github.com/Protelis/ProtelisDoc/commit/26be1faa919e8aef96d10e6a3dc30f53049ca783))

## [3.0.154](https://github.com/Protelis/ProtelisDoc/compare/3.0.153...3.0.154) (2026-11-20)

### Dependency updates

* **core-deps:** update gradle to v9.9.2 ([#1230](https://github.com/Protelis/ProtelisDoc/issues/1230)) ([7be2c72](https://github.com/Protelis/ProtelisDoc/commit/7be2c728c74ae342dc24c279778e8a94e628da02))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.159 ([#1229](https://github.com/Protelis/ProtelisDoc/issues/1229)) ([8c2ad94](https://github.com/Protelis/ProtelisDoc/commit/8c2ad9491252a0be747e4c5449efae3c894c1567))
* **deps:** update kotest to v6.2.7 ([982aac1](https://github.com/Protelis/ProtelisDoc/commit/982aac1538699ee46382f5db85633cb213e7e814))

### Build and continuous integration

* **deps:** update actions/checkout action to v7 ([#1164](https://github.com/Protelis/ProtelisDoc/issues/1164)) ([6183695](https://github.com/Protelis/ProtelisDoc/commit/6183695cb902923b9b73c18376a6658c122beabd))
* **deps:** update danysk/build-check-deploy-gradle-action action to v4.0.52 ([c8400b2](https://github.com/Protelis/ProtelisDoc/commit/c8400b2aa9046fa1acc454ee7ecd5d23f4534abe))

## [3.0.153](https://github.com/Protelis/ProtelisDoc/compare/3.0.152...3.0.153) (2026-11-11)

### Dependency updates

* **core-deps:** update gradle to v9.9.1 ([ecf9f39](https://github.com/Protelis/ProtelisDoc/commit/ecf9f39617cabea424f47e4d153d5fb54dcff350))
* **deps:** update plugin publishoncentral to v9.3.2 ([#1226](https://github.com/Protelis/ProtelisDoc/issues/1226)) ([d4c6bc5](https://github.com/Protelis/ProtelisDoc/commit/d4c6bc5562d0aa9520b7aaa6f11d29acf1a23bf9))

### Build and continuous integration

* **deps:** update actions/setup-node action to v7 ([ff92215](https://github.com/Protelis/ProtelisDoc/commit/ff9221551345b886e6d6d7807a82991ccedbac5d))
* **deps:** update danysk/action-checkout action to v0.2.31 ([5d7adb5](https://github.com/Protelis/ProtelisDoc/commit/5d7adb5944ecfc5c910e22d53f41c4042e7962a6))
* update developer URL to use HTTPS ([f727e80](https://github.com/Protelis/ProtelisDoc/commit/f727e80f6675631856bae2cee87d4de22b0dbe38))

## [3.0.152](https://github.com/Protelis/ProtelisDoc/compare/3.0.151...3.0.152) (2026-11-08)

### Dependency updates

* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.158 ([1175d64](https://github.com/Protelis/ProtelisDoc/commit/1175d64863d586aad729fcf054b50e5244ebd3fa))
* **deps:** update node.js to 24.22 ([#1210](https://github.com/Protelis/ProtelisDoc/issues/1210)) ([67c46c2](https://github.com/Protelis/ProtelisDoc/commit/67c46c262a6fa46cdd7ba1499bce261adf47d092))
* **deps:** update node.js to v26 ([adc12c2](https://github.com/Protelis/ProtelisDoc/commit/adc12c26df70362c9026561e586b56a995b70dbf))
* **deps:** update plugin com.gradle.develocity to v4.6.1 ([#1214](https://github.com/Protelis/ProtelisDoc/issues/1214)) ([3d74732](https://github.com/Protelis/ProtelisDoc/commit/3d74732807673a25d004dc79673ba22d7f308502))
* **deps:** update plugin gitsemver to v7.2.0 ([#1217](https://github.com/Protelis/ProtelisDoc/issues/1217)) ([5487ad1](https://github.com/Protelis/ProtelisDoc/commit/5487ad1bc4e96aae5133487528225ee6632d32e2))
* **deps:** update plugin gitsemver to v7.3.0 ([#1218](https://github.com/Protelis/ProtelisDoc/issues/1218)) ([cf50d6f](https://github.com/Protelis/ProtelisDoc/commit/cf50d6f439e8c07237aa2f3b0ca0432580fa6015))
* **deps:** update plugin multijvmtesting to v4.5.11 ([#1215](https://github.com/Protelis/ProtelisDoc/issues/1215)) ([31e706e](https://github.com/Protelis/ProtelisDoc/commit/31e706efdb36eb48410ed6e43ec93ce1805f2cef))
* **deps:** update plugin publishoncentral to v9.3.1 ([#1224](https://github.com/Protelis/ProtelisDoc/issues/1224)) ([14f84e0](https://github.com/Protelis/ProtelisDoc/commit/14f84e092bc3099b4e1a4086049f621e4bc0f0e9))

### Documentation

* **core-deps:** update dokka to v2.3.0 ([a45360f](https://github.com/Protelis/ProtelisDoc/commit/a45360fc5560f56eabac1a3026d53287ea0f4c0c))

### Build and continuous integration

* **deps:** update danysk/build-check-deploy-gradle-action action to v4.0.50 ([fe0bb77](https://github.com/Protelis/ProtelisDoc/commit/fe0bb77d3a2b0df9f84d79fe3bc5b040fda5855a))
* **deps:** update danysk/build-check-deploy-gradle-action action to v4.0.51 ([#1222](https://github.com/Protelis/ProtelisDoc/issues/1222)) ([6209d94](https://github.com/Protelis/ProtelisDoc/commit/6209d9417911063e04c32d65d3d03f544c450017))
* **deps:** update dependency macos github actions runner to v26 ([#1212](https://github.com/Protelis/ProtelisDoc/issues/1212)) ([cc7ce06](https://github.com/Protelis/ProtelisDoc/commit/cc7ce067cb26275272b1d39ea618fc2474d155a5))
* **deps:** update dependency ubuntu github actions runner to v26 ([#1213](https://github.com/Protelis/ProtelisDoc/issues/1213)) ([f951193](https://github.com/Protelis/ProtelisDoc/commit/f951193e3969939021b12128d1caf148e219e3ea))

## [3.0.151](https://github.com/Protelis/ProtelisDoc/compare/3.0.150...3.0.151) (2026-10-18)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v1.10.2 ([#1211](https://github.com/Protelis/ProtelisDoc/issues/1211)) ([43b93e5](https://github.com/Protelis/ProtelisDoc/commit/43b93e503420658a08583ebe45ac1583b00eb1b5))
* **deps:** update kotest to v6.2.6 ([2d5c074](https://github.com/Protelis/ProtelisDoc/commit/2d5c074e6be14916c40dc16f1e3d784212171906))
* **deps:** update plugin gitsemver to v7.0.25 ([34bc673](https://github.com/Protelis/ProtelisDoc/commit/34bc673071ca1eca42984b3d5b0abfc19606dd8d))
* **deps:** update plugin multijvmtesting to v4.5.10 ([#1205](https://github.com/Protelis/ProtelisDoc/issues/1205)) ([bb5eda6](https://github.com/Protelis/ProtelisDoc/commit/bb5eda6e9f3adc0eb55fc27e3b0435b5212b671b))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2.1.27 ([#1207](https://github.com/Protelis/ProtelisDoc/issues/1207)) ([c839f8b](https://github.com/Protelis/ProtelisDoc/commit/c839f8b594c87d8f867debf5a5aa7c55d94bfafc))

### Build and continuous integration

* **deps:** update danysk/build-check-deploy-gradle-action action to v4.0.49 ([efc7f65](https://github.com/Protelis/ProtelisDoc/commit/efc7f65065b88195f6b069bd8b9bef1e82d0d5fe))

## [3.0.150](https://github.com/Protelis/ProtelisDoc/compare/3.0.149...3.0.150) (2026-10-08)

### Dependency updates

* **core-deps:** update dependency org.jetbrains.kotlin.jvm to v2.4.21 ([89f811c](https://github.com/Protelis/ProtelisDoc/commit/89f811c1c500218428ce05f394def6bb16d95741))
* **deps:** update plugin multijvmtesting to v4.5.9 ([#1203](https://github.com/Protelis/ProtelisDoc/issues/1203)) ([9337ed4](https://github.com/Protelis/ProtelisDoc/commit/9337ed49c0cea6200e6af5efb1130014224b964c))

## [3.0.149](https://github.com/Protelis/ProtelisDoc/compare/3.0.148...3.0.149) (2026-10-08)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v1.10.1 ([#1202](https://github.com/Protelis/ProtelisDoc/issues/1202)) ([287635a](https://github.com/Protelis/ProtelisDoc/commit/287635a9200a0397975fd02b0c520af03220bb4d))
* **deps:** update plugin multijvmtesting to v4.5.8 ([#1200](https://github.com/Protelis/ProtelisDoc/issues/1200)) ([c8abf65](https://github.com/Protelis/ProtelisDoc/commit/c8abf65deb0bc6781999f5b91c326410647230ac))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2.1.26 ([#1201](https://github.com/Protelis/ProtelisDoc/issues/1201)) ([b521bfe](https://github.com/Protelis/ProtelisDoc/commit/b521bfe25721159dfa91bbe25c35d501f43bee16))

### Build and continuous integration

* **deps:** update danysk/build-check-deploy-gradle-action action to v4.0.48 ([#1199](https://github.com/Protelis/ProtelisDoc/issues/1199)) ([4e55d99](https://github.com/Protelis/ProtelisDoc/commit/4e55d99c4ae67a1687ad1cd12e4d0aa181c61a27))

## [3.0.148](https://github.com/Protelis/ProtelisDoc/compare/3.0.147...3.0.148) (2026-09-26)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v1.10.0 ([#1198](https://github.com/Protelis/ProtelisDoc/issues/1198)) ([9c46d64](https://github.com/Protelis/ProtelisDoc/commit/9c46d64ffc3729bb9755cd4ac17b9f1aac333e01))
* **deps:** update plugin com.gradle.develocity to v4.6.0 ([#1196](https://github.com/Protelis/ProtelisDoc/issues/1196)) ([bd1bdd5](https://github.com/Protelis/ProtelisDoc/commit/bd1bdd51d9c6608273846cd5995b0574d9d33256))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2.1.25 ([#1197](https://github.com/Protelis/ProtelisDoc/issues/1197)) ([ba14d55](https://github.com/Protelis/ProtelisDoc/commit/ba14d554ca5477579d796d3555c00c120fc18dbd))

## [3.0.147](https://github.com/Protelis/ProtelisDoc/compare/3.0.146...3.0.147) (2026-09-25)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v1.9.3 ([#1194](https://github.com/Protelis/ProtelisDoc/issues/1194)) ([e7c6ce5](https://github.com/Protelis/ProtelisDoc/commit/e7c6ce589318e54977dd6ecc8da82ca002680260))
* **deps:** update plugin multijvmtesting to v4.5.7 ([#1190](https://github.com/Protelis/ProtelisDoc/issues/1190)) ([424d32f](https://github.com/Protelis/ProtelisDoc/commit/424d32f75789ad9d0c9ef469aad081ba89ebe7f0))

### Build and continuous integration

* **deps:** update danysk/build-check-deploy-gradle-action action to v4.0.46 ([#1191](https://github.com/Protelis/ProtelisDoc/issues/1191)) ([380d601](https://github.com/Protelis/ProtelisDoc/commit/380d6017940e8e2ce43d3dd27119e72f4ada91ae))
* **deps:** update danysk/build-check-deploy-gradle-action action to v4.0.47 ([#1192](https://github.com/Protelis/ProtelisDoc/issues/1192)) ([da6c952](https://github.com/Protelis/ProtelisDoc/commit/da6c9522bf81c74987af99bc4b50e1616d7cf06d))
* **deps:** update dependency ubuntu to v26 ([#1193](https://github.com/Protelis/ProtelisDoc/issues/1193)) ([76dfcac](https://github.com/Protelis/ProtelisDoc/commit/76dfcacce129947df3bdb4266d3b0b9100043869))

## [3.0.146](https://github.com/Protelis/ProtelisDoc/compare/3.0.145...3.0.146) (2026-09-13)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v1.9.2 ([#1189](https://github.com/Protelis/ProtelisDoc/issues/1189)) ([ccc8f18](https://github.com/Protelis/ProtelisDoc/commit/ccc8f1818cbacb16d0a4f4c73ccb9d6264190578))

## [3.0.145](https://github.com/Protelis/ProtelisDoc/compare/3.0.144...3.0.145) (2026-09-11)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v1.9.1 ([#1188](https://github.com/Protelis/ProtelisDoc/issues/1188)) ([4a65299](https://github.com/Protelis/ProtelisDoc/commit/4a652995bcb56d84f1f0e86077aee64de41ed586))
* **deps:** update kotest to v6.2.5 ([#1187](https://github.com/Protelis/ProtelisDoc/issues/1187)) ([e2cba1d](https://github.com/Protelis/ProtelisDoc/commit/e2cba1dac27aef9ca40268a662dea4fa4bd93f28))
* **deps:** update node.js to 24.21 ([#1185](https://github.com/Protelis/ProtelisDoc/issues/1185)) ([58136ac](https://github.com/Protelis/ProtelisDoc/commit/58136acf39abb1f4357f7ec21bd5103d6423b589))
* **deps:** update plugin com.gradle.develocity to v4.5.1 ([4d3fa6f](https://github.com/Protelis/ProtelisDoc/commit/4d3fa6faa892073ac40d4efc827c187d73131d50))
* **deps:** update plugin gitsemver to v7.0.24 ([f63a1b9](https://github.com/Protelis/ProtelisDoc/commit/f63a1b9a7c9c45168f55260e69b31046d330aadc))
* **deps:** update plugin gradlepluginpublish to v2.2.0 ([#1183](https://github.com/Protelis/ProtelisDoc/issues/1183)) ([4a6a1c5](https://github.com/Protelis/ProtelisDoc/commit/4a6a1c5ff0c0f3a7afe7e142dc02ddf8eceb16fd))
* **deps:** update plugin gradlepluginpublish to v2.2.1 ([#1186](https://github.com/Protelis/ProtelisDoc/issues/1186)) ([962a888](https://github.com/Protelis/ProtelisDoc/commit/962a888a1feb658ace6525b0bdb398d7d40f60bc))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2.1.24 ([#1181](https://github.com/Protelis/ProtelisDoc/issues/1181)) ([bddce8e](https://github.com/Protelis/ProtelisDoc/commit/bddce8ea44476f3768b75bfbd7ed12c678511a85))

### Build and continuous integration

* **deps:** update danysk/build-check-deploy-gradle-action action to v4.0.45 ([#1184](https://github.com/Protelis/ProtelisDoc/issues/1184)) ([1c6cec1](https://github.com/Protelis/ProtelisDoc/commit/1c6cec1e23775cedfa3b626655c5b791bab4cbef))

## [3.0.144](https://github.com/Protelis/ProtelisDoc/compare/3.0.143...3.0.144) (2026-09-07)

### Dependency updates

* **core-deps:** update dependency org.jetbrains.kotlin.jvm to v2.4.20 ([#1179](https://github.com/Protelis/ProtelisDoc/issues/1179)) ([7227099](https://github.com/Protelis/ProtelisDoc/commit/72270995b31bf63eae0e4aa7c71e54c96ad8a8d8))
* **deps:** update node.js to 24.20 ([#1178](https://github.com/Protelis/ProtelisDoc/issues/1178)) ([c96a5b6](https://github.com/Protelis/ProtelisDoc/commit/c96a5b6badd2c58323109dc97824f685f4979dc5))

## [3.0.143](https://github.com/Protelis/ProtelisDoc/compare/3.0.142...3.0.143) (2026-08-28)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v1.9.0 ([9d26e8b](https://github.com/Protelis/ProtelisDoc/commit/9d26e8bb40364eae242d3df86e79d3f4ee7184bf))
* **deps:** update kotest to v6.2.4 ([#1173](https://github.com/Protelis/ProtelisDoc/issues/1173)) ([93292cd](https://github.com/Protelis/ProtelisDoc/commit/93292cde84a06980965595d8fcd1a0a6b9394a18))
* **deps:** update node.js to 24.19 ([#1168](https://github.com/Protelis/ProtelisDoc/issues/1168)) ([0972a8a](https://github.com/Protelis/ProtelisDoc/commit/0972a8af9ce1a64877d3bdf259ce4152fa965f8e))
* **deps:** update plugin com.gradle.develocity to v4.5.0 ([#1161](https://github.com/Protelis/ProtelisDoc/issues/1161)) ([054d4f5](https://github.com/Protelis/ProtelisDoc/commit/054d4f571b8c87d3bbc9e474a3006ce8b1ef68dc))
* **deps:** update plugin multijvmtesting to v4.5.5 ([#1170](https://github.com/Protelis/ProtelisDoc/issues/1170)) ([285e140](https://github.com/Protelis/ProtelisDoc/commit/285e140c9f845ac75d740ddf045b814b68451aa0))
* **deps:** update plugin multijvmtesting to v4.5.6 ([#1174](https://github.com/Protelis/ProtelisDoc/issues/1174)) ([0fe78a1](https://github.com/Protelis/ProtelisDoc/commit/0fe78a123c580ef5f42126229c3268a224614400))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2.1.22 ([#1171](https://github.com/Protelis/ProtelisDoc/issues/1171)) ([b12dc71](https://github.com/Protelis/ProtelisDoc/commit/b12dc715ce5d4bbaf28f41a8031c6e4a2c70d897))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2.1.23 ([#1175](https://github.com/Protelis/ProtelisDoc/issues/1175)) ([96a3466](https://github.com/Protelis/ProtelisDoc/commit/96a3466ab2de096c8833f470f735d6267d6399fe))
* **deps:** update plugin tasktree to v4.0.2 ([#1172](https://github.com/Protelis/ProtelisDoc/issues/1172)) ([4b49fd8](https://github.com/Protelis/ProtelisDoc/commit/4b49fd85b4f6b147dfc0e86c366df8dd87bc8a48))

### Build and continuous integration

* **deps:** update actions/checkout action to v6.1.0 ([#1162](https://github.com/Protelis/ProtelisDoc/issues/1162)) ([53ce56b](https://github.com/Protelis/ProtelisDoc/commit/53ce56bf4c21f4d0e66f1322daf06475f5caba89))
* **deps:** update actions/setup-node action to v6.5.0 ([#1163](https://github.com/Protelis/ProtelisDoc/issues/1163)) ([5c30239](https://github.com/Protelis/ProtelisDoc/commit/5c3023973967ee7f333a45b9449d1454c8a616e0))
* **deps:** update danysk/build-check-deploy-gradle-action action to v4.0.42 ([#1166](https://github.com/Protelis/ProtelisDoc/issues/1166)) ([2f7ef3b](https://github.com/Protelis/ProtelisDoc/commit/2f7ef3b5a3ff42a58b96ecb06f13f23578efc57e))
* **deps:** update danysk/build-check-deploy-gradle-action action to v4.0.43 ([#1167](https://github.com/Protelis/ProtelisDoc/issues/1167)) ([efe164c](https://github.com/Protelis/ProtelisDoc/commit/efe164cda2f01dc8a4223de0610aa30a1455fde4))
* **deps:** update danysk/build-check-deploy-gradle-action action to v4.0.44 ([#1176](https://github.com/Protelis/ProtelisDoc/issues/1176)) ([e53c36a](https://github.com/Protelis/ProtelisDoc/commit/e53c36a17d0092d52e0cc15ca31509e7d1ea3db9))

## [3.0.142](https://github.com/Protelis/ProtelisDoc/compare/3.0.141...3.0.142) (2026-07-26)

### Dependency updates

* **core-deps:** update dependency org.jetbrains.kotlin.jvm to v2.4.10 ([#1155](https://github.com/Protelis/ProtelisDoc/issues/1155)) ([c5c99d4](https://github.com/Protelis/ProtelisDoc/commit/c5c99d424d0793750fe2c1260604deb14b614f9c))
* **deps:** update kotest to v6.2.3 ([#1158](https://github.com/Protelis/ProtelisDoc/issues/1158)) ([94078a3](https://github.com/Protelis/ProtelisDoc/commit/94078a32110e73efdd9df537116c6e91e2fe1928))
* **deps:** update node.js to 24.17 ([#1159](https://github.com/Protelis/ProtelisDoc/issues/1159)) ([c7863fb](https://github.com/Protelis/ProtelisDoc/commit/c7863fbea9ac2f42febb33794301a65b662f9cf3))
* **deps:** update plugin com.gradle.develocity to v4.4.3 ([#1147](https://github.com/Protelis/ProtelisDoc/issues/1147)) ([fca31cf](https://github.com/Protelis/ProtelisDoc/commit/fca31cf4349ef424da87df6d0dd085fa514a047c))
* **deps:** update plugin gitsemver to v7.0.23 ([#1148](https://github.com/Protelis/ProtelisDoc/issues/1148)) ([99abd8d](https://github.com/Protelis/ProtelisDoc/commit/99abd8d9a7c86f35b36bec85914d0b4b86a76eb5))
* **deps:** update plugin multijvmtesting to v4.5.4 ([#1149](https://github.com/Protelis/ProtelisDoc/issues/1149)) ([4caa32c](https://github.com/Protelis/ProtelisDoc/commit/4caa32c1a3ffc7e4b210eb6661add84b8b0c2837))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2.1.21 ([#1150](https://github.com/Protelis/ProtelisDoc/issues/1150)) ([485a43c](https://github.com/Protelis/ProtelisDoc/commit/485a43c2592912cdfa48b027a5ce3ffef03625ce))

### Build and continuous integration

* **deps:** update danysk/build-check-deploy-gradle-action action to v4.0.41 ([#1154](https://github.com/Protelis/ProtelisDoc/issues/1154)) ([5b6dd93](https://github.com/Protelis/ProtelisDoc/commit/5b6dd9316c864bb7f720ebe94876c77d4d53a12c))

## [3.0.141](https://github.com/Protelis/ProtelisDoc/compare/3.0.140...3.0.141) (2026-05-29)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v1.7.0 ([#1145](https://github.com/Protelis/ProtelisDoc/issues/1145)) ([3b3d538](https://github.com/Protelis/ProtelisDoc/commit/3b3d53882870099348c2cbab375b746e7773a09a))
* **deps:** update node.js to 24.16 ([#1141](https://github.com/Protelis/ProtelisDoc/issues/1141)) ([474761f](https://github.com/Protelis/ProtelisDoc/commit/474761f2e7bda622f854e060b7c02250227277c0))
* **deps:** update plugin com.gradle.develocity to v4.4.2 ([#1144](https://github.com/Protelis/ProtelisDoc/issues/1144)) ([2752f60](https://github.com/Protelis/ProtelisDoc/commit/2752f60363ee8d11fce1152cfa9d14caac8a41b7))
* **deps:** update plugin gitsemver to v7.0.20 ([#1140](https://github.com/Protelis/ProtelisDoc/issues/1140)) ([9476ade](https://github.com/Protelis/ProtelisDoc/commit/9476adee9ab234e03309925fbbe53c3c107ae674))
* **deps:** update plugin multijvmtesting to v4.4.0 ([#1142](https://github.com/Protelis/ProtelisDoc/issues/1142)) ([2a1e458](https://github.com/Protelis/ProtelisDoc/commit/2a1e458d34286a6d133277ea49154506174a3357))
* **deps:** update plugin multijvmtesting to v4.5.0 ([#1143](https://github.com/Protelis/ProtelisDoc/issues/1143)) ([c88fcd5](https://github.com/Protelis/ProtelisDoc/commit/c88fcd52430a3751c14115ad42b82a09e7badef6))

### Build and continuous integration

* **deps:** update danysk/build-check-deploy-gradle-action action to v4.0.33 ([#1139](https://github.com/Protelis/ProtelisDoc/issues/1139)) ([12cd581](https://github.com/Protelis/ProtelisDoc/commit/12cd5812043303731de50fe09d336eb5c8887570))

## [3.0.140](https://github.com/Protelis/ProtelisDoc/compare/3.0.139...3.0.140) (2026-05-13)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v1.6.2 ([#1137](https://github.com/Protelis/ProtelisDoc/issues/1137)) ([0e5028e](https://github.com/Protelis/ProtelisDoc/commit/0e5028efdff64c828056c8e0878c294e3a162179))
* **deps:** update plugin gitsemver to v7.0.19 ([#1134](https://github.com/Protelis/ProtelisDoc/issues/1134)) ([88d2444](https://github.com/Protelis/ProtelisDoc/commit/88d2444714ff3c1796bc0bb0a0c4993beadd8b33))
* **deps:** update plugin multijvmtesting to v4.3.6 ([#1136](https://github.com/Protelis/ProtelisDoc/issues/1136)) ([47cf160](https://github.com/Protelis/ProtelisDoc/commit/47cf1605e4dcab83acd8528100f439784264cf8e))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2.1.17 ([#1135](https://github.com/Protelis/ProtelisDoc/issues/1135)) ([f86858a](https://github.com/Protelis/ProtelisDoc/commit/f86858a94e03dfbdc766735649b1c2e3f9663e4c))
* **deps:** update plugin publishoncentral to v9.2.4 ([#1138](https://github.com/Protelis/ProtelisDoc/issues/1138)) ([307033e](https://github.com/Protelis/ProtelisDoc/commit/307033ea415acf2d1f0dac6243f2e448582b4e00))

## [3.0.139](https://github.com/Protelis/ProtelisDoc/compare/3.0.138...3.0.139) (2026-05-12)

### Dependency updates

* **core-deps:** update gradle to v9.5.1 ([#1133](https://github.com/Protelis/ProtelisDoc/issues/1133)) ([451b45f](https://github.com/Protelis/ProtelisDoc/commit/451b45f3405c6c09f0c7bf9107f7debc8bcd03d4))
* **deps:** update plugin multijvmtesting to v4.3.3 ([#1129](https://github.com/Protelis/ProtelisDoc/issues/1129)) ([4e0d6a4](https://github.com/Protelis/ProtelisDoc/commit/4e0d6a43a8973e883f292ccae124a55f461f4461))
* **deps:** update plugin multijvmtesting to v4.3.4 ([#1130](https://github.com/Protelis/ProtelisDoc/issues/1130)) ([4077654](https://github.com/Protelis/ProtelisDoc/commit/40776540849b7b95897fd8a930ed0b366db69f3b))
* **deps:** update plugin multijvmtesting to v4.3.5 ([#1131](https://github.com/Protelis/ProtelisDoc/issues/1131)) ([f3246c7](https://github.com/Protelis/ProtelisDoc/commit/f3246c7036714b9bfa63c59ecba1961393d77469))
* **deps:** update plugin publishoncentral to v9.2.2 ([#1128](https://github.com/Protelis/ProtelisDoc/issues/1128)) ([9553b3f](https://github.com/Protelis/ProtelisDoc/commit/9553b3ff8417aa62cfa918ce14c528bd9b21994b))
* **deps:** update plugin publishoncentral to v9.2.3 ([#1132](https://github.com/Protelis/ProtelisDoc/issues/1132)) ([09302d4](https://github.com/Protelis/ProtelisDoc/commit/09302d4a44b80ca9870a1299b820f86517ea8fa1))

## [3.0.138](https://github.com/Protelis/ProtelisDoc/compare/3.0.137...3.0.138) (2026-04-28)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v1.6.1 ([#1127](https://github.com/Protelis/ProtelisDoc/issues/1127)) ([45c79f0](https://github.com/Protelis/ProtelisDoc/commit/45c79f04b6bcd32ac9577df9d44fef4eb18a331f))
* **deps:** update kotlin-qa to 1.6.0 ([#1126](https://github.com/Protelis/ProtelisDoc/issues/1126)) ([6c61fec](https://github.com/Protelis/ProtelisDoc/commit/6c61fec4ebc51c890ad54cecf076a915fd822395))

### General maintenance

* **agents:** add agent instructions and workflow guidelines ([7cc5fc6](https://github.com/Protelis/ProtelisDoc/commit/7cc5fc641f3de8f490a9ba2264ba78a6faf64e65))

## [3.0.137](https://github.com/Protelis/ProtelisDoc/compare/3.0.136...3.0.137) (2026-04-28)

### Dependency updates

* **core-deps:** update gradle to v9.5.0 ([#1125](https://github.com/Protelis/ProtelisDoc/issues/1125)) ([5b854d8](https://github.com/Protelis/ProtelisDoc/commit/5b854d8fd5dcb63bc3a38feb5063270e992e6a53))
* **deps:** update plugin gitsemver to v7.0.17 ([#1120](https://github.com/Protelis/ProtelisDoc/issues/1120)) ([5153057](https://github.com/Protelis/ProtelisDoc/commit/5153057c66a728050d99e4561bd2bb4672d1b3d4))
* **deps:** update plugin gitsemver to v7.0.18 ([#1123](https://github.com/Protelis/ProtelisDoc/issues/1123)) ([6c79164](https://github.com/Protelis/ProtelisDoc/commit/6c79164a9dba26874d9e16eb42e3a942047903ce))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2.1.15 ([#1121](https://github.com/Protelis/ProtelisDoc/issues/1121)) ([8a6d44a](https://github.com/Protelis/ProtelisDoc/commit/8a6d44a6750398098a47944c3901b1a061e810d3))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2.1.16 ([#1124](https://github.com/Protelis/ProtelisDoc/issues/1124)) ([eee2f33](https://github.com/Protelis/ProtelisDoc/commit/eee2f33ec7048f9d9def145fede37baa570249c4))
* **deps:** update plugin publishoncentral to v9.2.1 ([#1122](https://github.com/Protelis/ProtelisDoc/issues/1122)) ([56e4dae](https://github.com/Protelis/ProtelisDoc/commit/56e4dae975550374acae8952c0cc064d814915b1))

## [3.0.136](https://github.com/Protelis/ProtelisDoc/compare/3.0.135...3.0.136) (2026-04-23)

### Dependency updates

* **core-deps:** update dependency org.jetbrains.kotlin.jvm to v2.3.21 ([#1119](https://github.com/Protelis/ProtelisDoc/issues/1119)) ([cbb39ad](https://github.com/Protelis/ProtelisDoc/commit/cbb39adf860ea385062d53290dfabfcfccba2853))
* **deps:** update kotest to v6.1.10 ([#1108](https://github.com/Protelis/ProtelisDoc/issues/1108)) ([e0a5169](https://github.com/Protelis/ProtelisDoc/commit/e0a51694d7003aab79943523326586a4fb1bfcf9))
* **deps:** update kotest to v6.1.11 ([#1110](https://github.com/Protelis/ProtelisDoc/issues/1110)) ([e6ac8a2](https://github.com/Protelis/ProtelisDoc/commit/e6ac8a20908d4694e185b11a9a45bb15bbdf09f8))
* **deps:** update node.js to 24.15 ([#1112](https://github.com/Protelis/ProtelisDoc/issues/1112)) ([386c750](https://github.com/Protelis/ProtelisDoc/commit/386c750e56c98039fbdabc3e4d1b645b58e6a563))
* **deps:** update plugin com.gradle.develocity to v4.4.1 ([#1117](https://github.com/Protelis/ProtelisDoc/issues/1117)) ([acb64c7](https://github.com/Protelis/ProtelisDoc/commit/acb64c7f95ad0d8e1f5805fabe92fa76422458af))
* **deps:** update plugin gitsemver to v7.0.16 ([#1105](https://github.com/Protelis/ProtelisDoc/issues/1105)) ([a62b237](https://github.com/Protelis/ProtelisDoc/commit/a62b237ea928257db4407fb8b11d78a0c3673753))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2.1.13 ([#1114](https://github.com/Protelis/ProtelisDoc/issues/1114)) ([7672293](https://github.com/Protelis/ProtelisDoc/commit/76722937639d3f0d5282cabb9c770ff0d5b88c61))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2.1.14 ([#1115](https://github.com/Protelis/ProtelisDoc/issues/1115)) ([9fe96f2](https://github.com/Protelis/ProtelisDoc/commit/9fe96f22fe28032353c48f28fc67985432c5fb2d))
* **deps:** update plugin publishoncentral to v9.1.15 ([#1113](https://github.com/Protelis/ProtelisDoc/issues/1113)) ([22adc5a](https://github.com/Protelis/ProtelisDoc/commit/22adc5a6943f8844ba572c90e9d38651d975c389))
* **deps:** update plugin publishoncentral to v9.2.0 ([#1118](https://github.com/Protelis/ProtelisDoc/issues/1118)) ([409e18e](https://github.com/Protelis/ProtelisDoc/commit/409e18ef25410befd7baff83d7db3b6782cdc715))

### Build and continuous integration

* **deps:** update actions/setup-node action to v6.4.0 ([#1116](https://github.com/Protelis/ProtelisDoc/issues/1116)) ([45dd9c3](https://github.com/Protelis/ProtelisDoc/commit/45dd9c32fb1098bc6e54feda4db419fbada32d49))
* **deps:** update danysk/build-check-deploy-gradle-action action to v4.0.29 ([#1106](https://github.com/Protelis/ProtelisDoc/issues/1106)) ([5da58f3](https://github.com/Protelis/ProtelisDoc/commit/5da58f38b21a21d33409f845eb86cd74301d3e66))
* **deps:** update danysk/build-check-deploy-gradle-action action to v4.0.30 ([#1107](https://github.com/Protelis/ProtelisDoc/issues/1107)) ([eaf0ff3](https://github.com/Protelis/ProtelisDoc/commit/eaf0ff3aa571c87c2f5f0bdedfd44df5ac385f18))
* **deps:** update danysk/build-check-deploy-gradle-action action to v4.0.31 ([#1109](https://github.com/Protelis/ProtelisDoc/issues/1109)) ([bd85da1](https://github.com/Protelis/ProtelisDoc/commit/bd85da195b40fe7dfc12bb929c876c0d742a5022))
* **deps:** update danysk/build-check-deploy-gradle-action action to v4.0.32 ([#1111](https://github.com/Protelis/ProtelisDoc/issues/1111)) ([c0826fd](https://github.com/Protelis/ProtelisDoc/commit/c0826fd6d92e6002998d74d7e7d1095fc6ca5c6d))

## [3.0.135](https://github.com/Protelis/ProtelisDoc/compare/3.0.134...3.0.135) (2026-03-26)

### Dependency updates

* **deps:** update dependency io.kotest:kotest-assertions-core-jvm to v6.1.8 ([#1100](https://github.com/Protelis/ProtelisDoc/issues/1100)) ([a754f8d](https://github.com/Protelis/ProtelisDoc/commit/a754f8dc60149407c7c05a45b593cfbcdf315ace))
* **deps:** update kotest to v6.1.9 ([#1101](https://github.com/Protelis/ProtelisDoc/issues/1101)) ([d37121c](https://github.com/Protelis/ProtelisDoc/commit/d37121c694a914bf0fa6c30907aea79e60b2ea1a))
* **deps:** update plugin com.gradle.develocity to v4.4.0 ([#1103](https://github.com/Protelis/ProtelisDoc/issues/1103)) ([c0ea56a](https://github.com/Protelis/ProtelisDoc/commit/c0ea56af55b9c9fef6d7a0a94daa60de72e5e39a))
* **deps:** update plugin gitsemver to v7.0.15 ([#1097](https://github.com/Protelis/ProtelisDoc/issues/1097)) ([81530ec](https://github.com/Protelis/ProtelisDoc/commit/81530ec0c9075a923ec3608b1f7d641f8b6e9e3b))
* **deps:** update plugin gradlepluginpublish to v2.1.1 ([#1096](https://github.com/Protelis/ProtelisDoc/issues/1096)) ([db4de3f](https://github.com/Protelis/ProtelisDoc/commit/db4de3f24173e16bdb8b6e1443be86b66774bc2e))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2.1.12 ([#1098](https://github.com/Protelis/ProtelisDoc/issues/1098)) ([46ae325](https://github.com/Protelis/ProtelisDoc/commit/46ae325b7cd4bd89b87fcae393e5e8fb7ff5da80))

### Documentation

* **core-deps:** update dokka to v2.2.0 ([#1104](https://github.com/Protelis/ProtelisDoc/issues/1104)) ([cbc268b](https://github.com/Protelis/ProtelisDoc/commit/cbc268b020de284115c5e202ef575d74f84de4e0))

### Build and continuous integration

* **deps:** update danysk/build-check-deploy-gradle-action action to v4.0.27 ([#1099](https://github.com/Protelis/ProtelisDoc/issues/1099)) ([c17f5ff](https://github.com/Protelis/ProtelisDoc/commit/c17f5ffc283d67b2fee2f31eaa3748f212526956))
* **deps:** update danysk/build-check-deploy-gradle-action action to v4.0.28 ([#1102](https://github.com/Protelis/ProtelisDoc/issues/1102)) ([ffde8f6](https://github.com/Protelis/ProtelisDoc/commit/ffde8f6be1f4e5c602cf6c95461325fc424b2581))

## [3.0.134](https://github.com/Protelis/ProtelisDoc/compare/3.0.133...3.0.134) (2026-03-19)

### Dependency updates

* **core-deps:** update gradle to v9.4.1 ([#1095](https://github.com/Protelis/ProtelisDoc/issues/1095)) ([0738193](https://github.com/Protelis/ProtelisDoc/commit/0738193d257c0732ddf707ff267607f59ca402ef))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2.1.11 ([#1091](https://github.com/Protelis/ProtelisDoc/issues/1091)) ([de406b1](https://github.com/Protelis/ProtelisDoc/commit/de406b16fde5c1aaa98bae342438e4286a740ffb))
* **deps:** update plugin publishoncentral to v9.1.14 ([#1094](https://github.com/Protelis/ProtelisDoc/issues/1094)) ([7f7983c](https://github.com/Protelis/ProtelisDoc/commit/7f7983c86d610f52462087af5eaac618ebf011c7))

### Build and continuous integration

* **deps:** update danysk/build-check-deploy-gradle-action action to v4.0.25 ([#1092](https://github.com/Protelis/ProtelisDoc/issues/1092)) ([df5c10d](https://github.com/Protelis/ProtelisDoc/commit/df5c10d334d254b3928c93c0b94e368ab68c4550))
* **deps:** update danysk/build-check-deploy-gradle-action action to v4.0.26 ([#1093](https://github.com/Protelis/ProtelisDoc/issues/1093)) ([5106bc0](https://github.com/Protelis/ProtelisDoc/commit/5106bc0958f0a0e9e9bbe1f68d308d616553c15f))

## [3.0.133](https://github.com/Protelis/ProtelisDoc/compare/3.0.132...3.0.133) (2026-03-16)

### Dependency updates

* **core-deps:** update dependency org.jetbrains.kotlin.jvm to v2.3.20 ([#1090](https://github.com/Protelis/ProtelisDoc/issues/1090)) ([f04dd0f](https://github.com/Protelis/ProtelisDoc/commit/f04dd0fd67fe7f4e5d70b0d13ee1c29bd1f5016f))
* **deps:** update kotest to v6.1.5 ([#1087](https://github.com/Protelis/ProtelisDoc/issues/1087)) ([91a08d6](https://github.com/Protelis/ProtelisDoc/commit/91a08d6a6fee6fa2edbe54bb50ee7fd6f125d6c0))
* **deps:** update kotest to v6.1.6 ([#1088](https://github.com/Protelis/ProtelisDoc/issues/1088)) ([3b4ffb6](https://github.com/Protelis/ProtelisDoc/commit/3b4ffb6494a060541afa11c12201d3934666aefb))
* **deps:** update kotest to v6.1.7 ([#1089](https://github.com/Protelis/ProtelisDoc/issues/1089)) ([de6b8be](https://github.com/Protelis/ProtelisDoc/commit/de6b8be45d9090459c3ccbb9ad7a7be488e5a7c0))
* **deps:** update plugin gitsemver to v7.0.13 ([#1085](https://github.com/Protelis/ProtelisDoc/issues/1085)) ([aefc795](https://github.com/Protelis/ProtelisDoc/commit/aefc795bb616b012fe58e5463b301068b971e92d))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2.1.10 ([#1086](https://github.com/Protelis/ProtelisDoc/issues/1086)) ([8745287](https://github.com/Protelis/ProtelisDoc/commit/8745287f95fc82fafe97f6098cb069329c4745a9))

## [3.0.132](https://github.com/Protelis/ProtelisDoc/compare/3.0.131...3.0.132) (2026-03-04)

### Dependency updates

* **core-deps:** update gradle to v9.4.0 ([#1084](https://github.com/Protelis/ProtelisDoc/issues/1084)) ([65215a8](https://github.com/Protelis/ProtelisDoc/commit/65215a80d3e8451607e61e57ef8c21078f087225))
* **deps:** update kotest to v6.1.4 ([#1080](https://github.com/Protelis/ProtelisDoc/issues/1080)) ([c4a90bd](https://github.com/Protelis/ProtelisDoc/commit/c4a90bd131e64cd3c0b2bfbfbf40f9b11ad1c54a))
* **deps:** update node.js to 24.14 ([#1081](https://github.com/Protelis/ProtelisDoc/issues/1081)) ([0253e6d](https://github.com/Protelis/ProtelisDoc/commit/0253e6da0ad98b162c46575d4021aefb6f2f2257))
* **deps:** update plugin gitsemver to v7.0.12 ([#1077](https://github.com/Protelis/ProtelisDoc/issues/1077)) ([9f8502f](https://github.com/Protelis/ProtelisDoc/commit/9f8502f51c9d8b5283c32da317606751687be28a))
* **deps:** update plugin gradlepluginpublish to v2.1.0 ([#1083](https://github.com/Protelis/ProtelisDoc/issues/1083)) ([ac28162](https://github.com/Protelis/ProtelisDoc/commit/ac2816224834c0591020db387a1010688cea4d84))
* **deps:** update plugin publishoncentral to v9.1.13 ([#1078](https://github.com/Protelis/ProtelisDoc/issues/1078)) ([0bad7e6](https://github.com/Protelis/ProtelisDoc/commit/0bad7e63325c486e0d898aea6a77739aacb52299))

### Build and continuous integration

* **deps:** update actions/setup-node action to v6.3.0 ([#1082](https://github.com/Protelis/ProtelisDoc/issues/1082)) ([d913585](https://github.com/Protelis/ProtelisDoc/commit/d913585636f089f8acab89206ab02d34c88b6318))
* **deps:** update danysk/build-check-deploy-gradle-action action to v4.0.24 ([#1079](https://github.com/Protelis/ProtelisDoc/issues/1079)) ([b1484a2](https://github.com/Protelis/ProtelisDoc/commit/b1484a284952908774942e4a955392fca8ae5d75))

## [3.0.131](https://github.com/Protelis/ProtelisDoc/compare/3.0.130...3.0.131) (2026-02-13)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.101.1 ([#1075](https://github.com/Protelis/ProtelisDoc/issues/1075)) ([0dded61](https://github.com/Protelis/ProtelisDoc/commit/0dded617f428a1efbc1b17f0bd6bdbd4cc253b74))
* **deps:** update kotest to v6.1.3 ([#1068](https://github.com/Protelis/ProtelisDoc/issues/1068)) ([538b6d8](https://github.com/Protelis/ProtelisDoc/commit/538b6d8153f1278690e215504c6e3c968d396bd1))
* **deps:** update plugin multijvmtesting to v4.3.2 ([#995](https://github.com/Protelis/ProtelisDoc/issues/995)) ([6901e86](https://github.com/Protelis/ProtelisDoc/commit/6901e864d62b03085308f71bc01611959d098b26))

## [3.0.130](https://github.com/Protelis/ProtelisDoc/compare/3.0.129...3.0.130) (2026-02-06)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.101.0 ([#1065](https://github.com/Protelis/ProtelisDoc/issues/1065)) ([2d9b283](https://github.com/Protelis/ProtelisDoc/commit/2d9b2834ad02edbccd2827bfbcdf02146b01af74))

## [3.0.129](https://github.com/Protelis/ProtelisDoc/compare/3.0.128...3.0.129) (2026-02-06)

### Bug Fixes

* **core-deps:** update dokka to v2.1.0 (minor) ([#986](https://github.com/Protelis/ProtelisDoc/issues/986)) ([32acfbe](https://github.com/Protelis/ProtelisDoc/commit/32acfbeea1088664b9b57eb0cbca16d1a9ce4c2a)), closes [#1074](https://github.com/Protelis/ProtelisDoc/issues/1074)

## [3.0.128](https://github.com/Protelis/ProtelisDoc/compare/3.0.127...3.0.128) (2026-02-06)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.100.3 ([#1040](https://github.com/Protelis/ProtelisDoc/issues/1040)) ([c7a805a](https://github.com/Protelis/ProtelisDoc/commit/c7a805a2157fe06a5558ff41e3be7893a87e3fb5))

### Build and continuous integration

* add GitHub Copilot instructions ([#1073](https://github.com/Protelis/ProtelisDoc/issues/1073)) ([26acb43](https://github.com/Protelis/ProtelisDoc/commit/26acb4355dd4e71ee3a63166dd93e2ced2e55ba9))

## [3.0.127](https://github.com/Protelis/ProtelisDoc/compare/3.0.126...3.0.127) (2026-02-06)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.99.0 ([#1024](https://github.com/Protelis/ProtelisDoc/issues/1024)) ([cef6db0](https://github.com/Protelis/ProtelisDoc/commit/cef6db0f37f8b2d99c9cf967516da4eb13ba1127))

## [3.0.126](https://github.com/Protelis/ProtelisDoc/compare/3.0.125...3.0.126) (2026-02-06)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.98.2 ([#1013](https://github.com/Protelis/ProtelisDoc/issues/1013)) ([c6e0207](https://github.com/Protelis/ProtelisDoc/commit/c6e020708d65d3349586b798bb02939e15d1e520))

### Style improvements

* import the style configuration from AlchemistSimulator/Alchemist ([#1070](https://github.com/Protelis/ProtelisDoc/issues/1070)) ([89132b0](https://github.com/Protelis/ProtelisDoc/commit/89132b08ac90ab1587730f964e55bfa7e70812ca))

## [3.0.125](https://github.com/Protelis/ProtelisDoc/compare/3.0.124...3.0.125) (2026-02-05)

### Dependency updates

* **core-deps:** update dependency org.jetbrains.kotlin.jvm to v2.3.10 ([#1067](https://github.com/Protelis/ProtelisDoc/issues/1067)) ([4050ddc](https://github.com/Protelis/ProtelisDoc/commit/4050ddc82a0872343cc9bf768b83e98f692c944c))
* **deps:** update plugin gitsemver to v7.0.11 ([#1063](https://github.com/Protelis/ProtelisDoc/issues/1063)) ([958d12d](https://github.com/Protelis/ProtelisDoc/commit/958d12d9d9c851c3bf6dd0d6f6dd43aa5a627406))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2.1.8 ([#1062](https://github.com/Protelis/ProtelisDoc/issues/1062)) ([4234420](https://github.com/Protelis/ProtelisDoc/commit/4234420f478804a6baebf055ee80ddbab2450554))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2.1.9 ([#1069](https://github.com/Protelis/ProtelisDoc/issues/1069)) ([469e5f8](https://github.com/Protelis/ProtelisDoc/commit/469e5f855380a1404dd693ed17ad97263e0296e2))
* **deps:** update plugin publishoncentral to v9.1.12 ([#1064](https://github.com/Protelis/ProtelisDoc/issues/1064)) ([ad8b4c2](https://github.com/Protelis/ProtelisDoc/commit/ad8b4c2c954292d72447b330763d9ae70c4833e9))

### Build and continuous integration

* **deps:** update danysk/build-check-deploy-gradle-action action to v4.0.23 ([#1066](https://github.com/Protelis/ProtelisDoc/issues/1066)) ([d7182f8](https://github.com/Protelis/ProtelisDoc/commit/d7182f8b306437ff7191200afd3820030c64b3d6))

## [3.0.124](https://github.com/Protelis/ProtelisDoc/compare/3.0.123...3.0.124) (2026-01-29)

### Dependency updates

* **core-deps:** update gradle to v9.3.1 ([#1061](https://github.com/Protelis/ProtelisDoc/issues/1061)) ([1629fe1](https://github.com/Protelis/ProtelisDoc/commit/1629fe15d9fc4e81132739b6e8cfff1f734eb929))
* **deps:** update dependency io.kotest:kotest-assertions-core-jvm to v6.1.1 ([#1055](https://github.com/Protelis/ProtelisDoc/issues/1055)) ([e3e8742](https://github.com/Protelis/ProtelisDoc/commit/e3e874273ab3b9cd70dd6d498b87aab1eb7b905f))
* **deps:** update kotest to v6.1.0 ([#1051](https://github.com/Protelis/ProtelisDoc/issues/1051)) ([147bb58](https://github.com/Protelis/ProtelisDoc/commit/147bb583a95b990fec0f4881acee45cc40b5da0e))
* **deps:** update kotest to v6.1.2 ([#1057](https://github.com/Protelis/ProtelisDoc/issues/1057)) ([72a598f](https://github.com/Protelis/ProtelisDoc/commit/72a598fa6b40425f4bc876dbab148eb6d8146799))
* **deps:** update plugin com.gradle.develocity to v4.3.2 ([#1058](https://github.com/Protelis/ProtelisDoc/issues/1058)) ([3c06f23](https://github.com/Protelis/ProtelisDoc/commit/3c06f234d23d65b20399f682dd095d30b25e94d1))
* **deps:** update plugin gitsemver to v7.0.10 ([#1056](https://github.com/Protelis/ProtelisDoc/issues/1056)) ([042484b](https://github.com/Protelis/ProtelisDoc/commit/042484bc519c29dfb36e37c0cca13434a0bb51af))
* **deps:** update plugin publishoncentral to v9.1.11 ([#1050](https://github.com/Protelis/ProtelisDoc/issues/1050)) ([a23db55](https://github.com/Protelis/ProtelisDoc/commit/a23db55c66125c197dc83ac6755f485735e9ee63))

### Build and continuous integration

* **deps:** update actions/checkout action to v6.0.2 ([#1053](https://github.com/Protelis/ProtelisDoc/issues/1053)) ([3f95f04](https://github.com/Protelis/ProtelisDoc/commit/3f95f0408c89c7ac362c42532f9df9306955fc6b))
* **deps:** update danysk/action-checkout action to v0.2.28 ([#1054](https://github.com/Protelis/ProtelisDoc/issues/1054)) ([d03d442](https://github.com/Protelis/ProtelisDoc/commit/d03d442f97fc8ec8a9c7d90054a5851614210104))
* **deps:** update danysk/build-check-deploy-gradle-action action to v4.0.19 ([#1049](https://github.com/Protelis/ProtelisDoc/issues/1049)) ([51fc141](https://github.com/Protelis/ProtelisDoc/commit/51fc14196de0d9f99c0aaefd73916d5c6dfce013))
* **deps:** update danysk/build-check-deploy-gradle-action action to v4.0.20 ([#1052](https://github.com/Protelis/ProtelisDoc/issues/1052)) ([72990b5](https://github.com/Protelis/ProtelisDoc/commit/72990b5b4c2b99313091c6d0aef64b8b6ebb3ddb))
* **deps:** update danysk/build-check-deploy-gradle-action action to v4.0.21 ([#1059](https://github.com/Protelis/ProtelisDoc/issues/1059)) ([61b31ea](https://github.com/Protelis/ProtelisDoc/commit/61b31eaea402af28f97827b41bafedf6bf88fa57))
* **deps:** update danysk/build-check-deploy-gradle-action action to v4.0.22 ([#1060](https://github.com/Protelis/ProtelisDoc/issues/1060)) ([e653cff](https://github.com/Protelis/ProtelisDoc/commit/e653cffe970224b3bd21b2a74dbf97a9c6f6bea7))

## [3.0.123](https://github.com/Protelis/ProtelisDoc/compare/3.0.122...3.0.123) (2026-01-16)

### Dependency updates

* **core-deps:** update gradle to v9.3.0 ([#1048](https://github.com/Protelis/ProtelisDoc/issues/1048)) ([4d88a82](https://github.com/Protelis/ProtelisDoc/commit/4d88a823475df9960d45e15ef51aecb596983bdd))
* **deps:** update node.js to 24.13 ([#1042](https://github.com/Protelis/ProtelisDoc/issues/1042)) ([8b4ddad](https://github.com/Protelis/ProtelisDoc/commit/8b4ddadc4e09e2f5edebfd0d85982a843c4d4c7a))
* **deps:** update plugin com.gradle.develocity to v4.3.1 ([#1044](https://github.com/Protelis/ProtelisDoc/issues/1044)) ([6b72ac4](https://github.com/Protelis/ProtelisDoc/commit/6b72ac409d8f55182b048e8e326fc3cd03799646))
* **deps:** update plugin gitsemver to v7.0.9 ([#1045](https://github.com/Protelis/ProtelisDoc/issues/1045)) ([425ff64](https://github.com/Protelis/ProtelisDoc/commit/425ff64fab164867979cc52f094e85beae83c74f))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2.1.6 ([#1038](https://github.com/Protelis/ProtelisDoc/issues/1038)) ([9acc951](https://github.com/Protelis/ProtelisDoc/commit/9acc9515c4825a252a0dd468dad393351948855c))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2.1.7 ([#1046](https://github.com/Protelis/ProtelisDoc/issues/1046)) ([f9588de](https://github.com/Protelis/ProtelisDoc/commit/f9588decc98fff95481155bec08fd8d27817bdc9))
* **deps:** update plugin publishoncentral to v9.1.10 ([#1047](https://github.com/Protelis/ProtelisDoc/issues/1047)) ([1d886b1](https://github.com/Protelis/ProtelisDoc/commit/1d886b148367deb09dd4ae41eae6f5cfa52beb34))
* **deps:** update plugin publishoncentral to v9.1.9 ([#1039](https://github.com/Protelis/ProtelisDoc/issues/1039)) ([990876e](https://github.com/Protelis/ProtelisDoc/commit/990876e6995f308b0006ac9488d35595455db87e))

### Build and continuous integration

* **deps:** update actions/setup-node action to v6.2.0 ([#1043](https://github.com/Protelis/ProtelisDoc/issues/1043)) ([b38ff9d](https://github.com/Protelis/ProtelisDoc/commit/b38ff9df041cec8f4d395502dddd60c3beee3e86))
* **deps:** update danysk/build-check-deploy-gradle-action action to v4.0.18 ([#1041](https://github.com/Protelis/ProtelisDoc/issues/1041)) ([a91d04f](https://github.com/Protelis/ProtelisDoc/commit/a91d04f84d83aefc69f3b5d6d2bd87a0c9d25af9))

## [3.0.122](https://github.com/Protelis/ProtelisDoc/compare/3.0.121...3.0.122) (2025-12-16)

### Dependency updates

* **core-deps:** update dependency org.jetbrains.kotlin.jvm to v2.3.0 ([#1037](https://github.com/Protelis/ProtelisDoc/issues/1037)) ([7a1d439](https://github.com/Protelis/ProtelisDoc/commit/7a1d4396711370763ba3692c1d2f8411a1afdab2))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.157 ([#1023](https://github.com/Protelis/ProtelisDoc/issues/1023)) ([f0dab2a](https://github.com/Protelis/ProtelisDoc/commit/f0dab2ac51423009fed0f74acba7f694e76a9372))
* **deps:** update kotest to v6.0.5 ([#1017](https://github.com/Protelis/ProtelisDoc/issues/1017)) ([645773b](https://github.com/Protelis/ProtelisDoc/commit/645773b6b695fb27ad304b9d26bb464618991e63))
* **deps:** update kotest to v6.0.6 ([#1025](https://github.com/Protelis/ProtelisDoc/issues/1025)) ([ee17611](https://github.com/Protelis/ProtelisDoc/commit/ee17611b122864871356bf978717a119aa09d308))
* **deps:** update kotest to v6.0.7 ([#1026](https://github.com/Protelis/ProtelisDoc/issues/1026)) ([d47d29c](https://github.com/Protelis/ProtelisDoc/commit/d47d29cdc6227b57001324783013fe6239dd667f))
* **deps:** update node.js to 24.12 ([#1035](https://github.com/Protelis/ProtelisDoc/issues/1035)) ([467ca78](https://github.com/Protelis/ProtelisDoc/commit/467ca78f43b9b716a5031232a701669d6b57e69f))
* **deps:** update plugin com.gradle.develocity to v4.3 ([#1032](https://github.com/Protelis/ProtelisDoc/issues/1032)) ([8933639](https://github.com/Protelis/ProtelisDoc/commit/8933639e90ab1c4faa88e1774fcdaca941cd4353))
* **deps:** update plugin gitsemver to v7.0.7 ([#1020](https://github.com/Protelis/ProtelisDoc/issues/1020)) ([8dd9496](https://github.com/Protelis/ProtelisDoc/commit/8dd9496234c4c4bd9a7b80ddb453cdbe05c8de79))
* **deps:** update plugin gitsemver to v7.0.8 ([#1036](https://github.com/Protelis/ProtelisDoc/issues/1036)) ([531692b](https://github.com/Protelis/ProtelisDoc/commit/531692b03fd026d2e47f28fcf2a15ccf0b17a0bf))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2.1.5 ([#1018](https://github.com/Protelis/ProtelisDoc/issues/1018)) ([e4ab37f](https://github.com/Protelis/ProtelisDoc/commit/e4ab37f7d863b1b1f697fc4f459646fe2c2e5fd9))

### Build and continuous integration

* **deps:** update actions/checkout action to v5.0.1 ([#1016](https://github.com/Protelis/ProtelisDoc/issues/1016)) ([6bbf2e4](https://github.com/Protelis/ProtelisDoc/commit/6bbf2e4d49ff9089a86a02e9dab5ea4539f9e01c))
* **deps:** update actions/checkout action to v6 ([#1022](https://github.com/Protelis/ProtelisDoc/issues/1022)) ([be0f8ef](https://github.com/Protelis/ProtelisDoc/commit/be0f8ef02ada5b449358701739483b1f6d5e9526))
* **deps:** update actions/checkout action to v6.0.1 ([#1027](https://github.com/Protelis/ProtelisDoc/issues/1027)) ([c9fb5ea](https://github.com/Protelis/ProtelisDoc/commit/c9fb5eabdfc7174b53e2995db14bd88a1fc2e3b1))
* **deps:** update actions/setup-node action to v6.1.0 ([#1029](https://github.com/Protelis/ProtelisDoc/issues/1029)) ([9019583](https://github.com/Protelis/ProtelisDoc/commit/9019583d9d04c40dd3a3131e6595283e334abdd8))
* **deps:** update danysk/action-checkout action to v0.2.25 ([#1019](https://github.com/Protelis/ProtelisDoc/issues/1019)) ([df33948](https://github.com/Protelis/ProtelisDoc/commit/df339488a77ad5308465c8ca1a06ca2de021afd9))
* **deps:** update danysk/action-checkout action to v0.2.26 ([#1021](https://github.com/Protelis/ProtelisDoc/issues/1021)) ([ce8142a](https://github.com/Protelis/ProtelisDoc/commit/ce8142a2fbe3e9bd34726fc95d2cdb89ff8c0cea))
* **deps:** update danysk/action-checkout action to v0.2.27 ([#1028](https://github.com/Protelis/ProtelisDoc/issues/1028)) ([73223ac](https://github.com/Protelis/ProtelisDoc/commit/73223acde4700702526bea866d459118f6a73a1a))
* **deps:** update danysk/build-check-deploy-gradle-action action to v4.0.13 ([#1030](https://github.com/Protelis/ProtelisDoc/issues/1030)) ([8ea34a3](https://github.com/Protelis/ProtelisDoc/commit/8ea34a33a072e924323adbc8691f0e38e898d22d))
* **deps:** update danysk/build-check-deploy-gradle-action action to v4.0.14 ([#1031](https://github.com/Protelis/ProtelisDoc/issues/1031)) ([7a55033](https://github.com/Protelis/ProtelisDoc/commit/7a55033b03338a2aef95df25bc23aacd09c5aa86))
* **deps:** update danysk/build-check-deploy-gradle-action action to v4.0.15 ([#1033](https://github.com/Protelis/ProtelisDoc/issues/1033)) ([0327e28](https://github.com/Protelis/ProtelisDoc/commit/0327e28496d9546670f1c50f3a371a4ac15f701f))
* **deps:** update danysk/build-check-deploy-gradle-action action to v4.0.17 ([#1034](https://github.com/Protelis/ProtelisDoc/issues/1034)) ([31ba337](https://github.com/Protelis/ProtelisDoc/commit/31ba3376e0147f7e270ffd918f018871e718f482))

## [3.0.121](https://github.com/Protelis/ProtelisDoc/compare/3.0.120...3.0.121) (2025-11-17)

### Dependency updates

* **core-deps:** update gradle to v9.2.1 ([#1014](https://github.com/Protelis/ProtelisDoc/issues/1014)) ([56f1ba1](https://github.com/Protelis/ProtelisDoc/commit/56f1ba1605bf5ecf3c64019c3548de98373e6449))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.156 ([#1012](https://github.com/Protelis/ProtelisDoc/issues/1012)) ([574a655](https://github.com/Protelis/ProtelisDoc/commit/574a655839b278a10f2de4d5fe08a5635bbbfe88))
* **deps:** update plugin publishoncentral to v9.1.8 ([#1015](https://github.com/Protelis/ProtelisDoc/issues/1015)) ([c8c46d1](https://github.com/Protelis/ProtelisDoc/commit/c8c46d181325e9d969d7e61ff15eb47b87aa109a))

## [3.0.120](https://github.com/Protelis/ProtelisDoc/compare/3.0.119...3.0.120) (2025-11-14)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.97.0 ([#1011](https://github.com/Protelis/ProtelisDoc/issues/1011)) ([025a5ef](https://github.com/Protelis/ProtelisDoc/commit/025a5ef7f8b498766a695e69d81013e914a5b967))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.153 ([#1007](https://github.com/Protelis/ProtelisDoc/issues/1007)) ([b2e389f](https://github.com/Protelis/ProtelisDoc/commit/b2e389fb4975a8188fc6a5d2084cec196ecefcc1))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.154 ([#1009](https://github.com/Protelis/ProtelisDoc/issues/1009)) ([00c477b](https://github.com/Protelis/ProtelisDoc/commit/00c477beaa46ba27135be9f40920cd741ea3c169))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.155 ([#1010](https://github.com/Protelis/ProtelisDoc/issues/1010)) ([c68562d](https://github.com/Protelis/ProtelisDoc/commit/c68562d700dd7ba6decdcc8b64b5f9ff8ba15e63))

### Build and continuous integration

* **deps:** update danysk/build-check-deploy-gradle-action action to v4.0.11 ([#1006](https://github.com/Protelis/ProtelisDoc/issues/1006)) ([1f67815](https://github.com/Protelis/ProtelisDoc/commit/1f67815ca38a942e51fb922a093fa9b5b087fdc0))
* **deps:** update danysk/build-check-deploy-gradle-action action to v4.0.12 ([#1008](https://github.com/Protelis/ProtelisDoc/issues/1008)) ([f63c19b](https://github.com/Protelis/ProtelisDoc/commit/f63c19b564de000031f6a35bfbc68e115a121138))

## [3.0.119](https://github.com/Protelis/ProtelisDoc/compare/3.0.118...3.0.119) (2025-10-31)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.96.0 ([#1005](https://github.com/Protelis/ProtelisDoc/issues/1005)) ([0ae47a9](https://github.com/Protelis/ProtelisDoc/commit/0ae47a9a2a6b58ceaaa4668c55ae7b9eb664ac99))
* **deps:** update node.js to v24 ([#1004](https://github.com/Protelis/ProtelisDoc/issues/1004)) ([5185ea9](https://github.com/Protelis/ProtelisDoc/commit/5185ea907b1c802195bff639a43766d2ff85d1d3))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2.1.4 ([#1002](https://github.com/Protelis/ProtelisDoc/issues/1002)) ([c308bda](https://github.com/Protelis/ProtelisDoc/commit/c308bdac6088fc33c418bb7fa73b022bef22da10))
* **deps:** update plugin publishoncentral to v9.1.7 ([#1003](https://github.com/Protelis/ProtelisDoc/issues/1003)) ([2c0b15d](https://github.com/Protelis/ProtelisDoc/commit/2c0b15d445c0dfcf4c61426d68bacfd12fe7a1ee))

## [3.0.118](https://github.com/Protelis/ProtelisDoc/compare/3.0.117...3.0.118) (2025-10-30)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.95.3 ([#1001](https://github.com/Protelis/ProtelisDoc/issues/1001)) ([0423cac](https://github.com/Protelis/ProtelisDoc/commit/0423cacd069484d1726d9bf28096679d3b22b6a7))

## [3.0.117](https://github.com/Protelis/ProtelisDoc/compare/3.0.116...3.0.117) (2025-10-29)

### Dependency updates

* **core-deps:** update gradle to v9.2.0 ([#1000](https://github.com/Protelis/ProtelisDoc/issues/1000)) ([8925f71](https://github.com/Protelis/ProtelisDoc/commit/8925f712de6ff0c698f474db61f07bfd891b7525))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.150 ([#996](https://github.com/Protelis/ProtelisDoc/issues/996)) ([f537434](https://github.com/Protelis/ProtelisDoc/commit/f537434a1a525c22146408a050ffd12a614db388))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.151 ([#997](https://github.com/Protelis/ProtelisDoc/issues/997)) ([53a2fbc](https://github.com/Protelis/ProtelisDoc/commit/53a2fbcd30c531a58414eca0c06a92680be2e000))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.152 ([#998](https://github.com/Protelis/ProtelisDoc/issues/998)) ([0e147c3](https://github.com/Protelis/ProtelisDoc/commit/0e147c32ee420a47e5baddee8a9882839ac90f8f))
* **deps:** update plugin gitsemver to v7.0.6 ([#999](https://github.com/Protelis/ProtelisDoc/issues/999)) ([29c8a6e](https://github.com/Protelis/ProtelisDoc/commit/29c8a6e0c5bc004bd03b34abaa83ffe123b5dcc2))

## [3.0.116](https://github.com/Protelis/ProtelisDoc/compare/3.0.115...3.0.116) (2025-10-23)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.95.2 ([#994](https://github.com/Protelis/ProtelisDoc/issues/994)) ([48d2364](https://github.com/Protelis/ProtelisDoc/commit/48d2364bfbe58258d6178a4813e2726fcefc29e2))
* **deps:** update plugin gitsemver to v7.0.5 ([#993](https://github.com/Protelis/ProtelisDoc/issues/993)) ([863d42e](https://github.com/Protelis/ProtelisDoc/commit/863d42ed0c37d9ad3b73dae5cefb5fa69e20c7d4))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2.1.3 ([#991](https://github.com/Protelis/ProtelisDoc/issues/991)) ([8abb17d](https://github.com/Protelis/ProtelisDoc/commit/8abb17dd78bb275e6a00370c74c3fd4f4f5eda65))
* **deps:** update plugin publishoncentral to v9.1.6 ([#992](https://github.com/Protelis/ProtelisDoc/issues/992)) ([5fb0cc7](https://github.com/Protelis/ProtelisDoc/commit/5fb0cc7acbd13e748034bf1e7277f0f8ffd11c20))

## [3.0.115](https://github.com/Protelis/ProtelisDoc/compare/3.0.114...3.0.115) (2025-10-23)

### Dependency updates

* **core-deps:** update dependency org.jetbrains.kotlin.jvm to v2.2.21 ([#990](https://github.com/Protelis/ProtelisDoc/issues/990)) ([c7d82da](https://github.com/Protelis/ProtelisDoc/commit/c7d82da6940a70e288fbc309799c34841516f9cb))
* **deps:** update dependency io.kotest:kotest-runner-junit5-jvm to v6.0.4 ([#985](https://github.com/Protelis/ProtelisDoc/issues/985)) ([d755ab6](https://github.com/Protelis/ProtelisDoc/commit/d755ab667b21dd90cb367e28543b56a70cd20266))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.146 ([#977](https://github.com/Protelis/ProtelisDoc/issues/977)) ([137ef5f](https://github.com/Protelis/ProtelisDoc/commit/137ef5f720edd3ea191b7cf8c34b7d1b9e0c43d3))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.147 ([#980](https://github.com/Protelis/ProtelisDoc/issues/980)) ([89cd307](https://github.com/Protelis/ProtelisDoc/commit/89cd307764db7bf9d77aec8cc84cab970d83a07d))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.148 ([#987](https://github.com/Protelis/ProtelisDoc/issues/987)) ([69f6178](https://github.com/Protelis/ProtelisDoc/commit/69f617883938f26ac86a8f8e622a6685cb2dcf78))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.149 ([#988](https://github.com/Protelis/ProtelisDoc/issues/988)) ([2a36f28](https://github.com/Protelis/ProtelisDoc/commit/2a36f286366b25c6b39eb57362c9f76e37eb9778))
* **deps:** update node.js to 22.20 ([#978](https://github.com/Protelis/ProtelisDoc/issues/978)) ([82bdc1d](https://github.com/Protelis/ProtelisDoc/commit/82bdc1d386eaac6d58dd803ae229e8059b6a464b))
* **deps:** update node.js to 22.21 ([#989](https://github.com/Protelis/ProtelisDoc/issues/989)) ([53862ac](https://github.com/Protelis/ProtelisDoc/commit/53862ac0ef21c7e2424f431a8271374d7a77dfec))
* **deps:** update plugin com.gradle.develocity to v4.2.1 ([#982](https://github.com/Protelis/ProtelisDoc/issues/982)) ([838e9de](https://github.com/Protelis/ProtelisDoc/commit/838e9de4f3f2b12bffc8d2de3ba7d9d18e663f92))
* **deps:** update plugin com.gradle.develocity to v4.2.2 ([#983](https://github.com/Protelis/ProtelisDoc/issues/983)) ([19b0b05](https://github.com/Protelis/ProtelisDoc/commit/19b0b05eda550188f45d411d654be869141fc8d5))

### Build and continuous integration

* **deps:** update actions/setup-node action to v6 ([#984](https://github.com/Protelis/ProtelisDoc/issues/984)) ([04888fc](https://github.com/Protelis/ProtelisDoc/commit/04888fc8faa01a2f1eeee57467ce5060cf904b16))
* **deps:** update danysk/build-check-deploy-gradle-action action to v4.0.10 ([#981](https://github.com/Protelis/ProtelisDoc/issues/981)) ([c991a47](https://github.com/Protelis/ProtelisDoc/commit/c991a47b00e14c2ba7f588abc35ad4e3a0b05a50))
* **deps:** update danysk/build-check-deploy-gradle-action action to v4.0.8 ([#975](https://github.com/Protelis/ProtelisDoc/issues/975)) ([146b2c8](https://github.com/Protelis/ProtelisDoc/commit/146b2c82fd245656d3c1904ef331ede3e132c57e))
* **deps:** update danysk/build-check-deploy-gradle-action action to v4.0.9 ([#979](https://github.com/Protelis/ProtelisDoc/issues/979)) ([56b941a](https://github.com/Protelis/ProtelisDoc/commit/56b941a6b43c28af8db13c59ca9c2d5419c2fd49))
* **deps:** update dependency macos github actions runner to v15 ([#976](https://github.com/Protelis/ProtelisDoc/issues/976)) ([ac53b51](https://github.com/Protelis/ProtelisDoc/commit/ac53b519f2bb180f6fb249a7a991e5b14b63ba36))

## [3.0.114](https://github.com/Protelis/ProtelisDoc/compare/3.0.113...3.0.114) (2025-09-19)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.95.1 ([#972](https://github.com/Protelis/ProtelisDoc/issues/972)) ([c6a02f8](https://github.com/Protelis/ProtelisDoc/commit/c6a02f85e3fd57c2ceb4a4df545699dc6965c1b0))
* **deps:** update plugin multijvmtesting to v4.1.2 ([#973](https://github.com/Protelis/ProtelisDoc/issues/973)) ([eebcdc9](https://github.com/Protelis/ProtelisDoc/commit/eebcdc972211e284588717785e64015e5397cd7a))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2.1.2 ([#971](https://github.com/Protelis/ProtelisDoc/issues/971)) ([119b0c4](https://github.com/Protelis/ProtelisDoc/commit/119b0c4b313e23607e9e1a706156edd6d268308f))
* **deps:** update plugin publishoncentral to v9.1.5 ([#969](https://github.com/Protelis/ProtelisDoc/issues/969)) ([1ad6768](https://github.com/Protelis/ProtelisDoc/commit/1ad6768c39c5434dfa05c5dad895933df8f56947))

## [3.0.113](https://github.com/Protelis/ProtelisDoc/compare/3.0.112...3.0.113) (2025-09-18)

### Dependency updates

* **core-deps:** update gradle to v9.1.0 ([#970](https://github.com/Protelis/ProtelisDoc/issues/970)) ([a8e251f](https://github.com/Protelis/ProtelisDoc/commit/a8e251f833d6c0876ed9d23aa86e00829e1c7b93))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.144 ([#966](https://github.com/Protelis/ProtelisDoc/issues/966)) ([0403840](https://github.com/Protelis/ProtelisDoc/commit/0403840362b7fa78aef15d650caa23d4b06feaf2))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.145 ([#967](https://github.com/Protelis/ProtelisDoc/issues/967)) ([abc3bfd](https://github.com/Protelis/ProtelisDoc/commit/abc3bfd6952185b0e1b054b6566ebda938f76610))
* **deps:** update plugin com.gradle.develocity to v4.2 ([#965](https://github.com/Protelis/ProtelisDoc/issues/965)) ([fc59d8a](https://github.com/Protelis/ProtelisDoc/commit/fc59d8a911561812ee9be535c1294f4847171628))
* **deps:** update plugin gitsemver to v7.0.4 ([#968](https://github.com/Protelis/ProtelisDoc/issues/968)) ([821016e](https://github.com/Protelis/ProtelisDoc/commit/821016e9382f101898831f5485a4ecc012457888))

## [3.0.112](https://github.com/Protelis/ProtelisDoc/compare/3.0.111...3.0.112) (2025-09-14)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.95.0 ([#964](https://github.com/Protelis/ProtelisDoc/issues/964)) ([d2e55a8](https://github.com/Protelis/ProtelisDoc/commit/d2e55a84397991ce2f74c84837d14d11352e0ff3))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.142 ([#962](https://github.com/Protelis/ProtelisDoc/issues/962)) ([c38f601](https://github.com/Protelis/ProtelisDoc/commit/c38f60123186f11a6d413f32a6625563bb537bfc))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.143 ([#963](https://github.com/Protelis/ProtelisDoc/issues/963)) ([14802da](https://github.com/Protelis/ProtelisDoc/commit/14802dac3e7f54ef97e9c2b648311ed43ed6af69))
* **deps:** update plugin gitsemver to v7.0.3 ([#959](https://github.com/Protelis/ProtelisDoc/issues/959)) ([072602a](https://github.com/Protelis/ProtelisDoc/commit/072602ac853a64b1e2a172defed4f56899598d6d))
* **deps:** update plugin multijvmtesting to v4.1.1 ([#960](https://github.com/Protelis/ProtelisDoc/issues/960)) ([ac2b02b](https://github.com/Protelis/ProtelisDoc/commit/ac2b02b96491f5caa94d759a788fe1a0ac79a979))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2.1.1 ([#961](https://github.com/Protelis/ProtelisDoc/issues/961)) ([b26fb81](https://github.com/Protelis/ProtelisDoc/commit/b26fb81c41d44c9eb72ac793ab4941d988e8167e))

## [3.0.111](https://github.com/Protelis/ProtelisDoc/compare/3.0.110...3.0.111) (2025-09-10)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.94.1 ([#957](https://github.com/Protelis/ProtelisDoc/issues/957)) ([bca43ec](https://github.com/Protelis/ProtelisDoc/commit/bca43ec067578952ec9d9590dd10b5682c5d658e))
* **deps:** update plugin publishoncentral to v9.1.4 ([#958](https://github.com/Protelis/ProtelisDoc/issues/958)) ([338c145](https://github.com/Protelis/ProtelisDoc/commit/338c145ed60af6d3823649cd2e5cd50bdfcc583b))

## [3.0.110](https://github.com/Protelis/ProtelisDoc/compare/3.0.109...3.0.110) (2025-09-10)

### Dependency updates

* **core-deps:** update dependency org.jetbrains.kotlin.jvm to v2.2.20 ([#956](https://github.com/Protelis/ProtelisDoc/issues/956)) ([97f0b65](https://github.com/Protelis/ProtelisDoc/commit/97f0b65d7cea7744ad9ca0e1dee5ffa5496a442a))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.141 ([#948](https://github.com/Protelis/ProtelisDoc/issues/948)) ([7a956a3](https://github.com/Protelis/ProtelisDoc/commit/7a956a3598b0953d4114767eaf66af1dcee509a5))
* **deps:** update kotest to v6.0.1 ([#946](https://github.com/Protelis/ProtelisDoc/issues/946)) ([cd4c46e](https://github.com/Protelis/ProtelisDoc/commit/cd4c46e9efb09ffb53e93e501791b3b2f00cd5dd))
* **deps:** update kotest to v6.0.2 ([#949](https://github.com/Protelis/ProtelisDoc/issues/949)) ([6846cf4](https://github.com/Protelis/ProtelisDoc/commit/6846cf47ae0d5fbad417c925de4ed21ae44a3b6f))
* **deps:** update kotest to v6.0.3 ([#954](https://github.com/Protelis/ProtelisDoc/issues/954)) ([fe51220](https://github.com/Protelis/ProtelisDoc/commit/fe512200f51977d109607c0cf95ef08e1b781f22))
* **deps:** update node.js to 22.19 ([#947](https://github.com/Protelis/ProtelisDoc/issues/947)) ([05b20fd](https://github.com/Protelis/ProtelisDoc/commit/05b20fdb83cc0cfe97c3b3c62bc2c5a7030df399))
* **deps:** update plugin gradlepluginpublish to v2 ([#951](https://github.com/Protelis/ProtelisDoc/issues/951)) ([4a66cd9](https://github.com/Protelis/ProtelisDoc/commit/4a66cd93a741b11782960e43fee2f9285dcb50d0))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2.1.0 ([#950](https://github.com/Protelis/ProtelisDoc/issues/950)) ([baac00c](https://github.com/Protelis/ProtelisDoc/commit/baac00ccbe01f9b3c0a6bc845ef176774ba99fc8))

### Build and continuous integration

* **deps:** update actions/setup-node action to v5 ([#952](https://github.com/Protelis/ProtelisDoc/issues/952)) ([2b2b87e](https://github.com/Protelis/ProtelisDoc/commit/2b2b87eeda6caa03faa8c3ae33d505e20260d355))
* **deps:** update danysk/build-check-deploy-gradle-action action to v4.0.6 ([#953](https://github.com/Protelis/ProtelisDoc/issues/953)) ([20ccd58](https://github.com/Protelis/ProtelisDoc/commit/20ccd58692d33967007eaa4e7457ed63720e2487))
* **deps:** update danysk/build-check-deploy-gradle-action action to v4.0.7 ([#955](https://github.com/Protelis/ProtelisDoc/issues/955)) ([17383c9](https://github.com/Protelis/ProtelisDoc/commit/17383c947f5c5e9aa6cbcaabf816905f65911d3a))

## [3.0.109](https://github.com/Protelis/ProtelisDoc/compare/3.0.108...3.0.109) (2025-08-21)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.94.0 ([#945](https://github.com/Protelis/ProtelisDoc/issues/945)) ([1dd0e9c](https://github.com/Protelis/ProtelisDoc/commit/1dd0e9c01b3075e9c03843b4fc033d1cf8fa3e2f))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.140 ([#937](https://github.com/Protelis/ProtelisDoc/issues/937)) ([83f1ea2](https://github.com/Protelis/ProtelisDoc/commit/83f1ea29627284a7dd0dbf993893993abeb213e5))
* **deps:** update kotest to v6 ([#938](https://github.com/Protelis/ProtelisDoc/issues/938)) ([78d078a](https://github.com/Protelis/ProtelisDoc/commit/78d078afc301e5a0d7b928b6d28152613ed0accb))
* **deps:** update plugin com.gradle.develocity to v4.1.1 ([#939](https://github.com/Protelis/ProtelisDoc/issues/939)) ([cb7ff52](https://github.com/Protelis/ProtelisDoc/commit/cb7ff52a2cc9b35f76c7f54c1894ce27db5e32f6))
* **deps:** update plugin gitsemver to v6.0.2 ([#940](https://github.com/Protelis/ProtelisDoc/issues/940)) ([4c2f3ed](https://github.com/Protelis/ProtelisDoc/commit/4c2f3ed5ce99238d0b92fad3c254fec3772936ee))
* **deps:** update plugin gitsemver to v7 ([#941](https://github.com/Protelis/ProtelisDoc/issues/941)) ([d1a4139](https://github.com/Protelis/ProtelisDoc/commit/d1a4139e97dbd156072d6f7a48a5a31212f085f6))
* **deps:** update plugin gitsemver to v7.0.2 ([#943](https://github.com/Protelis/ProtelisDoc/issues/943)) ([d72da01](https://github.com/Protelis/ProtelisDoc/commit/d72da019c53e33ec478b086ae40d764631b57757))

### Build and continuous integration

* **deps:** update danysk/build-check-deploy-gradle-action action to v4.0.4 ([#942](https://github.com/Protelis/ProtelisDoc/issues/942)) ([ad37f4d](https://github.com/Protelis/ProtelisDoc/commit/ad37f4df7af5d5a25165af645aaf7d0aedce974a))
* **deps:** update danysk/build-check-deploy-gradle-action action to v4.0.5 ([#944](https://github.com/Protelis/ProtelisDoc/issues/944)) ([f057994](https://github.com/Protelis/ProtelisDoc/commit/f057994b2954d3f5cb95506fc75eaa11b217f2b8))

## [3.0.108](https://github.com/Protelis/ProtelisDoc/compare/3.0.107...3.0.108) (2025-08-17)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.93.3 ([#936](https://github.com/Protelis/ProtelisDoc/issues/936)) ([39e2316](https://github.com/Protelis/ProtelisDoc/commit/39e2316c4f4870b9f19f3ac660cc8149e4c467be))

## [3.0.107](https://github.com/Protelis/ProtelisDoc/compare/3.0.106...3.0.107) (2025-08-16)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.93.2 ([#934](https://github.com/Protelis/ProtelisDoc/issues/934)) ([0ad661c](https://github.com/Protelis/ProtelisDoc/commit/0ad661c7c9ee80592130f3e6e6ca7e14a2de4d59))
* **deps:** update plugin gitsemver to v6.0.1 ([#933](https://github.com/Protelis/ProtelisDoc/issues/933)) ([4f1495d](https://github.com/Protelis/ProtelisDoc/commit/4f1495d4301d52bf37580b26e3172e71ea15dcf4))
* **deps:** update plugin multijvmtesting to v4.1.0 ([#932](https://github.com/Protelis/ProtelisDoc/issues/932)) ([38be148](https://github.com/Protelis/ProtelisDoc/commit/38be14810bf8cb9c8971cf77a366a1b3d6339c41))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2.0.30 ([#935](https://github.com/Protelis/ProtelisDoc/issues/935)) ([ac8d674](https://github.com/Protelis/ProtelisDoc/commit/ac8d674d6bc6b85dc4c681d49be1a52b2c37d499))
* **deps:** update plugin publishoncentral to v9.1.3 ([#931](https://github.com/Protelis/ProtelisDoc/issues/931)) ([431f9a0](https://github.com/Protelis/ProtelisDoc/commit/431f9a0fbdf35a6055b93add49d558e315c88c9c))

## [3.0.106](https://github.com/Protelis/ProtelisDoc/compare/3.0.105...3.0.106) (2025-08-14)

### Dependency updates

* **core-deps:** update dependency gradle to v9 ([#911](https://github.com/Protelis/ProtelisDoc/issues/911)) ([0beb6f6](https://github.com/Protelis/ProtelisDoc/commit/0beb6f65a13459ccb82b6011c0b97dc098788a24))
* **deps:** update plugin org.gradle.toolchains.foojay-resolver-convention to v1 ([#863](https://github.com/Protelis/ProtelisDoc/issues/863)) ([9c16188](https://github.com/Protelis/ProtelisDoc/commit/9c1618884e4339e85c2bb780478d4730ea10f2b8))
* **deps:** update plugin publishoncentral to v9.1.2 ([#924](https://github.com/Protelis/ProtelisDoc/issues/924)) ([6bd178d](https://github.com/Protelis/ProtelisDoc/commit/6bd178d47f584466f8d6027c2117887653957338))

### Tests

* drop call to `jcenter`, sunsetted long ago ([7343134](https://github.com/Protelis/ProtelisDoc/commit/73431346d49ef220e1fb1499a755bb1e0d364883))
* drop usages of `org.gradle.internal.impldep.org.junit.rules.TemporaryFolder` ([0abe7e5](https://github.com/Protelis/ProtelisDoc/commit/0abe7e5309001a7aa0a021b4f96356c827df0052))

### Build and continuous integration

* auto-detect the oldest Java version the plugin is compatible with ([#929](https://github.com/Protelis/ProtelisDoc/issues/929)) ([ce66a9c](https://github.com/Protelis/ProtelisDoc/commit/ce66a9c0db0f757a3020c2ab0a3e9edb15c8e4e9))
* run in parallel by default ([4bf6c91](https://github.com/Protelis/ProtelisDoc/commit/4bf6c91414d22682f6ae2b24dc97c5439646000d))

### General maintenance

* bind helper types to non-nullables ([98b91e7](https://github.com/Protelis/ProtelisDoc/commit/98b91e7142375fda905f99c5eec41c75b3eb1a74))

### Style improvements

* switch to `ktlint_code_style=intellij_idea` ([19c7a48](https://github.com/Protelis/ProtelisDoc/commit/19c7a48a53ced2fe0942d95e30a0bb8e458c375d))

## [3.0.105](https://github.com/Protelis/ProtelisDoc/compare/3.0.104...3.0.105) (2025-08-14)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.93.1 ([#926](https://github.com/Protelis/ProtelisDoc/issues/926)) ([df16899](https://github.com/Protelis/ProtelisDoc/commit/df168993b0c2c91154cb9c9110b64754e086f8e0))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2.0.29 ([#928](https://github.com/Protelis/ProtelisDoc/issues/928)) ([c7595d9](https://github.com/Protelis/ProtelisDoc/commit/c7595d9acaa63ffda37dd50356104e312a208a07))

## [3.0.104](https://github.com/Protelis/ProtelisDoc/compare/3.0.103...3.0.104) (2025-08-14)

### Dependency updates

* **core-deps:** update dependency org.jetbrains.kotlin.jvm to v2.2.10 ([#925](https://github.com/Protelis/ProtelisDoc/issues/925)) ([897d68d](https://github.com/Protelis/ProtelisDoc/commit/897d68d7d7c604a1738ffd40dcc231ef0a1af56c))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.139 ([#914](https://github.com/Protelis/ProtelisDoc/issues/914)) ([2064bf3](https://github.com/Protelis/ProtelisDoc/commit/2064bf365d799bb11e337458c7696590a540c5bf))
* **deps:** update node.js to 22.18 ([#912](https://github.com/Protelis/ProtelisDoc/issues/912)) ([40bb114](https://github.com/Protelis/ProtelisDoc/commit/40bb114842b57090d7d38e306cc57cd95a13cf9c))
* **deps:** update plugin gitsemver to v6 ([#923](https://github.com/Protelis/ProtelisDoc/issues/923)) ([ae7f6e7](https://github.com/Protelis/ProtelisDoc/commit/ae7f6e77179fd2cce836cd588aaf6cfe6177cf80))
* **deps:** update plugin multijvmtesting to v3.6.1 ([#916](https://github.com/Protelis/ProtelisDoc/issues/916)) ([db4396f](https://github.com/Protelis/ProtelisDoc/commit/db4396ff245ecf863510e64c880befdf86723a07))
* **deps:** update plugin multijvmtesting to v4 ([#917](https://github.com/Protelis/ProtelisDoc/issues/917)) ([24860a9](https://github.com/Protelis/ProtelisDoc/commit/24860a94ecbc0b128e1fa978f9ab0d105a3851ce))
* **deps:** update plugin multijvmtesting to v4.0.2 ([#927](https://github.com/Protelis/ProtelisDoc/issues/927)) ([8bc2b58](https://github.com/Protelis/ProtelisDoc/commit/8bc2b58d10ef5d28b883bc0246fc031e260b17e8))

### Build and continuous integration

* **deps:** update actions/checkout action to v4.3.0 ([#918](https://github.com/Protelis/ProtelisDoc/issues/918)) ([fe5fef0](https://github.com/Protelis/ProtelisDoc/commit/fe5fef09eda3d64767358c2ad7919c26e0a6d9cc))
* **deps:** update actions/checkout action to v5 ([#919](https://github.com/Protelis/ProtelisDoc/issues/919)) ([1d577a1](https://github.com/Protelis/ProtelisDoc/commit/1d577a161a35bd66e3c94257c92d7efe8e2b4bc4))
* **deps:** update danysk/action-checkout action to v0.2.23 ([#920](https://github.com/Protelis/ProtelisDoc/issues/920)) ([48fa551](https://github.com/Protelis/ProtelisDoc/commit/48fa5510aed1cf3f0501f7656ec0843da3f20123))
* **deps:** update danysk/action-checkout action to v0.2.24 ([#922](https://github.com/Protelis/ProtelisDoc/issues/922)) ([0c7e956](https://github.com/Protelis/ProtelisDoc/commit/0c7e956a7c771aa157a58800c001a92320bc4c7f))
* **deps:** update danysk/build-check-deploy-gradle-action action to v4.0.2 ([#913](https://github.com/Protelis/ProtelisDoc/issues/913)) ([bd529a5](https://github.com/Protelis/ProtelisDoc/commit/bd529a5b33e346f54e218627c873eeb2dc4275f1))
* **deps:** update danysk/build-check-deploy-gradle-action action to v4.0.3 ([#915](https://github.com/Protelis/ProtelisDoc/issues/915)) ([ea99541](https://github.com/Protelis/ProtelisDoc/commit/ea99541a009a2b1c09e6bdcb68be872cc2bd7f4c))

## [3.0.103](https://github.com/Protelis/ProtelisDoc/compare/3.0.102...3.0.103) (2025-07-29)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.93.0 ([#909](https://github.com/Protelis/ProtelisDoc/issues/909)) ([b7333bc](https://github.com/Protelis/ProtelisDoc/commit/b7333bc3dfb8b110efc2cc3eb6966e040be5e1f7))
* **deps:** update plugin publishoncentral to v9.1.0 ([#910](https://github.com/Protelis/ProtelisDoc/issues/910)) ([cbc9cdd](https://github.com/Protelis/ProtelisDoc/commit/cbc9cdd68853bf43f40b6d90ef08959a533efc0e))

## [3.0.102](https://github.com/Protelis/ProtelisDoc/compare/3.0.101...3.0.102) (2025-07-25)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.92.0 ([#908](https://github.com/Protelis/ProtelisDoc/issues/908)) ([dc0b012](https://github.com/Protelis/ProtelisDoc/commit/dc0b0128b7e5fe89df4ee1cd3c964beafe946040))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.137 ([#905](https://github.com/Protelis/ProtelisDoc/issues/905)) ([23dbbc6](https://github.com/Protelis/ProtelisDoc/commit/23dbbc6efea07bcf33e9e7b58fb115a7a00c4e68))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.138 ([#907](https://github.com/Protelis/ProtelisDoc/issues/907)) ([44b6d64](https://github.com/Protelis/ProtelisDoc/commit/44b6d644198d6010dd52cff3d08594a1c680240f))
* **deps:** update plugin com.gradle.develocity to v4.1 ([#904](https://github.com/Protelis/ProtelisDoc/issues/904)) ([ef5b321](https://github.com/Protelis/ProtelisDoc/commit/ef5b3216225ecbf1a9a90009ff1ea3af99c3e682))
* **deps:** update plugin multijvmtesting to v3.6.0 ([#906](https://github.com/Protelis/ProtelisDoc/issues/906)) ([f8634ec](https://github.com/Protelis/ProtelisDoc/commit/f8634eccbeca97dcbfdbb8f4eea5d1d938691f73))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2.0.28 ([#902](https://github.com/Protelis/ProtelisDoc/issues/902)) ([7987d9c](https://github.com/Protelis/ProtelisDoc/commit/7987d9c7d012e7e8240f2d85c655b2806f7194b1))
* **deps:** update plugin publishoncentral to v9.0.8 ([#903](https://github.com/Protelis/ProtelisDoc/issues/903)) ([9042c2c](https://github.com/Protelis/ProtelisDoc/commit/9042c2ca635596ea99819983227e79a9d21470a0))

## [3.0.101](https://github.com/Protelis/ProtelisDoc/compare/3.0.100...3.0.101) (2025-07-08)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.91.0 ([#901](https://github.com/Protelis/ProtelisDoc/issues/901)) ([62fb983](https://github.com/Protelis/ProtelisDoc/commit/62fb9832fc3f60d1fba6828a8ea20590f205c055))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.136 ([#900](https://github.com/Protelis/ProtelisDoc/issues/900)) ([6d836b2](https://github.com/Protelis/ProtelisDoc/commit/6d836b225f844364a582f13b406bd9aa6a4eb9d8))

## [3.0.100](https://github.com/Protelis/ProtelisDoc/compare/3.0.99...3.0.100) (2025-07-04)

### Dependency updates

* **core-deps:** update dependency gradle to v8.14.3 ([#897](https://github.com/Protelis/ProtelisDoc/issues/897)) ([4f53f8f](https://github.com/Protelis/ProtelisDoc/commit/4f53f8fe06101d155f3d980909b06cbfd98cfdea))
* **core-deps:** update plugin kotlin-qa to v0.90.2 ([#898](https://github.com/Protelis/ProtelisDoc/issues/898)) ([adc82c3](https://github.com/Protelis/ProtelisDoc/commit/adc82c3955f85f3dcebde0d3b53d2b50b01bfd81))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.134 ([#893](https://github.com/Protelis/ProtelisDoc/issues/893)) ([349a4f1](https://github.com/Protelis/ProtelisDoc/commit/349a4f133a4111382975b6d0f9a0594b732e546d))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.135 ([#896](https://github.com/Protelis/ProtelisDoc/issues/896)) ([cbfce27](https://github.com/Protelis/ProtelisDoc/commit/cbfce271a4fbbbd931238165ddf9525c52806263))
* **deps:** update plugin gitsemver to v5.1.7 ([#894](https://github.com/Protelis/ProtelisDoc/issues/894)) ([7b1c736](https://github.com/Protelis/ProtelisDoc/commit/7b1c73620d67282c4dc46e340475315f583f09bf))
* **deps:** update plugin multijvmtesting to v3.5.4 ([#895](https://github.com/Protelis/ProtelisDoc/issues/895)) ([a038a4c](https://github.com/Protelis/ProtelisDoc/commit/a038a4ce5f4f38b3720ee672aa4ab377c38b9982))
* **deps:** update plugin publishoncentral to v9.0.7 ([#899](https://github.com/Protelis/ProtelisDoc/issues/899)) ([95d4fbd](https://github.com/Protelis/ProtelisDoc/commit/95d4fbde5db3a1b51b43606001739a638cd406d1))

### Bug Fixes

* **release:** migrate to the Maven Central Portal ([adc5308](https://github.com/Protelis/ProtelisDoc/commit/adc530805b5cd6899315cdda0ee5617d82150eaf))

### Build and continuous integration

* fix the dry-deployment job ([fe74e86](https://github.com/Protelis/ProtelisDoc/commit/fe74e8649729da9ca10234f86f47f6f37cec3674))

## [3.0.99](https://github.com/Protelis/ProtelisDoc/compare/3.0.98...3.0.99) (2025-06-29)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.90.1 ([#891](https://github.com/Protelis/ProtelisDoc/issues/891)) ([d218207](https://github.com/Protelis/ProtelisDoc/commit/d218207522900e2fc5375014f113ea0a0b169261))
* **deps:** update plugin gitsemver to v5.1.5 ([#892](https://github.com/Protelis/ProtelisDoc/issues/892)) ([b48ce24](https://github.com/Protelis/ProtelisDoc/commit/b48ce245642cb2977314c94234473abed7e7d53d))

## [3.0.98](https://github.com/Protelis/ProtelisDoc/compare/3.0.97...3.0.98) (2025-06-27)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.90.0 ([#890](https://github.com/Protelis/ProtelisDoc/issues/890)) ([8786e3b](https://github.com/Protelis/ProtelisDoc/commit/8786e3bca955fe6c9dc8a9eaf8a59fb5d64adbd3))
* **deps:** update node.js to 22.17 ([#889](https://github.com/Protelis/ProtelisDoc/issues/889)) ([0812aeb](https://github.com/Protelis/ProtelisDoc/commit/0812aeb85478bd7efaa924af72b2036bf5d7a879))
* **deps:** update plugin multijvmtesting to v3.5.2 ([#887](https://github.com/Protelis/ProtelisDoc/issues/887)) ([a4308ab](https://github.com/Protelis/ProtelisDoc/commit/a4308abc36aa2a8ba730133d7c084b6ade423bb7))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2.0.27 ([#888](https://github.com/Protelis/ProtelisDoc/issues/888)) ([fe8a943](https://github.com/Protelis/ProtelisDoc/commit/fe8a943c0b664813f7cf4182c3f7fe8ce3fee584))

## [3.0.97](https://github.com/Protelis/ProtelisDoc/compare/3.0.96...3.0.97) (2025-06-23)

### Dependency updates

* **core-deps:** update dependency org.jetbrains.kotlin.jvm to v2.2.0 ([#886](https://github.com/Protelis/ProtelisDoc/issues/886)) ([d384406](https://github.com/Protelis/ProtelisDoc/commit/d384406d1cc56fd67727e79fc03337089fe94e2e))

## [3.0.96](https://github.com/Protelis/ProtelisDoc/compare/3.0.95...3.0.96) (2025-06-23)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.89.2 ([#885](https://github.com/Protelis/ProtelisDoc/issues/885)) ([e6d3bbb](https://github.com/Protelis/ProtelisDoc/commit/e6d3bbb90d16603dac341eaee6836cf82c54e3c4))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2.0.26 ([#882](https://github.com/Protelis/ProtelisDoc/issues/882)) ([0cbf14c](https://github.com/Protelis/ProtelisDoc/commit/0cbf14cb2c25efb23f5cd5a2b6a4bc59838b4236))

### Build and continuous integration

* **deps:** update danysk/build-check-deploy-gradle-action action to v4 ([#884](https://github.com/Protelis/ProtelisDoc/issues/884)) ([48c2c19](https://github.com/Protelis/ProtelisDoc/commit/48c2c195dcb81975dc0447334e58f9502223cc43))

## [3.0.95](https://github.com/Protelis/ProtelisDoc/compare/3.0.94...3.0.95) (2025-06-07)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.89.1 ([#881](https://github.com/Protelis/ProtelisDoc/issues/881)) ([32ee2d9](https://github.com/Protelis/ProtelisDoc/commit/32ee2d9fb56a395a23ec43246403489af45e2cbd))
* **deps:** update plugin gitsemver to v5.1.4 ([#879](https://github.com/Protelis/ProtelisDoc/issues/879)) ([099f805](https://github.com/Protelis/ProtelisDoc/commit/099f8059951f15909d0c36b0754889cd994851ae))
* **deps:** update plugin multijvmtesting to v3.5.1 ([#880](https://github.com/Protelis/ProtelisDoc/issues/880)) ([42d3011](https://github.com/Protelis/ProtelisDoc/commit/42d3011d19a508802bd9541a7666c180a6123254))

## [3.0.94](https://github.com/Protelis/ProtelisDoc/compare/3.0.93...3.0.94) (2025-06-06)

### Dependency updates

* **core-deps:** update dependency gradle to v8.14.2 ([#878](https://github.com/Protelis/ProtelisDoc/issues/878)) ([070e8b7](https://github.com/Protelis/ProtelisDoc/commit/070e8b7ba571b554690976e9c34b3d03ad5848ee))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.133 ([#877](https://github.com/Protelis/ProtelisDoc/issues/877)) ([c73463f](https://github.com/Protelis/ProtelisDoc/commit/c73463fc309c9a796ce94a61b4afe18ad50555a7))

## [3.0.93](https://github.com/Protelis/ProtelisDoc/compare/3.0.92...3.0.93) (2025-05-30)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.89.0 ([#876](https://github.com/Protelis/ProtelisDoc/issues/876)) ([aab1cc4](https://github.com/Protelis/ProtelisDoc/commit/aab1cc4ef915a8addcafe1e5742f24d2bdd42bf1))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.131 ([#872](https://github.com/Protelis/ProtelisDoc/issues/872)) ([ab1f616](https://github.com/Protelis/ProtelisDoc/commit/ab1f616aded325efb048d5f7414d908f42124153))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.132 ([#875](https://github.com/Protelis/ProtelisDoc/issues/875)) ([158cf3b](https://github.com/Protelis/ProtelisDoc/commit/158cf3bc629ac374dce3f8eda18e5afe2d4c0d74))
* **deps:** update node.js to 22.16 ([#871](https://github.com/Protelis/ProtelisDoc/issues/871)) ([d9437d2](https://github.com/Protelis/ProtelisDoc/commit/d9437d2a304fad12de1f07938a8a0d39443ec85a))
* **deps:** update plugin com.gradle.develocity to v4.0.2 ([#873](https://github.com/Protelis/ProtelisDoc/issues/873)) ([2177316](https://github.com/Protelis/ProtelisDoc/commit/21773160307dc414dfa1da0d48d633290f1be500))
* **deps:** update plugin multijvmtesting to v3.5.0 ([#874](https://github.com/Protelis/ProtelisDoc/issues/874)) ([b3d3b15](https://github.com/Protelis/ProtelisDoc/commit/b3d3b159411b361a1032f8495ab624ed7d82c493))

## [3.0.92](https://github.com/Protelis/ProtelisDoc/compare/3.0.91...3.0.92) (2025-05-23)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.88.0 ([#870](https://github.com/Protelis/ProtelisDoc/issues/870)) ([2233428](https://github.com/Protelis/ProtelisDoc/commit/22334281b2175a488abfb74e840467b730bf1b41))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.129 ([#869](https://github.com/Protelis/ProtelisDoc/issues/869)) ([1d9a528](https://github.com/Protelis/ProtelisDoc/commit/1d9a528af8ef87a59acc4442524e95e84dfddf5b))
* **deps:** update plugin multijvmtesting to v3.4.3 ([#867](https://github.com/Protelis/ProtelisDoc/issues/867)) ([8c55b07](https://github.com/Protelis/ProtelisDoc/commit/8c55b07b54e04c142375fcc0c4f0c6891e04451e))

## [3.0.91](https://github.com/Protelis/ProtelisDoc/compare/3.0.90...3.0.91) (2025-05-22)

### Dependency updates

* **core-deps:** update dependency gradle to v8.14.1 ([#865](https://github.com/Protelis/ProtelisDoc/issues/865)) ([d05a732](https://github.com/Protelis/ProtelisDoc/commit/d05a732ea869bf370617241555fee437bb3d60fa))

## [3.0.90](https://github.com/Protelis/ProtelisDoc/compare/3.0.89...3.0.90) (2025-05-22)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.87.1 ([#866](https://github.com/Protelis/ProtelisDoc/issues/866)) ([ba16f5b](https://github.com/Protelis/ProtelisDoc/commit/ba16f5b205b5db854a137be92fdc49332e5d4e3c))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2.0.25 ([#868](https://github.com/Protelis/ProtelisDoc/issues/868)) ([175aec5](https://github.com/Protelis/ProtelisDoc/commit/175aec5f4ac26311c2feebd426e4b77c2e4c7452))

## [3.0.89](https://github.com/Protelis/ProtelisDoc/compare/3.0.88...3.0.89) (2025-05-20)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.87.0 ([#864](https://github.com/Protelis/ProtelisDoc/issues/864)) ([35ef4b7](https://github.com/Protelis/ProtelisDoc/commit/35ef4b77ceeb6c22d8cb90877586d466c00d86be))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.128 ([#860](https://github.com/Protelis/ProtelisDoc/issues/860)) ([ea38563](https://github.com/Protelis/ProtelisDoc/commit/ea38563b30ca391435459c43553d6502c9d99816))

### Build and continuous integration

* **deps:** update danysk/build-check-deploy-gradle-action action to v3.7.19 ([#861](https://github.com/Protelis/ProtelisDoc/issues/861)) ([2888e51](https://github.com/Protelis/ProtelisDoc/commit/2888e514ddace50e358d571efb0c71ee847ee893))
* **deps:** update danysk/build-check-deploy-gradle-action action to v3.7.20 ([#862](https://github.com/Protelis/ProtelisDoc/issues/862)) ([d680f2c](https://github.com/Protelis/ProtelisDoc/commit/d680f2ca073111ec9d1c15074d31c404a9544ffb))

## [3.0.88](https://github.com/Protelis/ProtelisDoc/compare/3.0.87...3.0.88) (2025-05-13)

### Dependency updates

* **core-deps:** update dependency org.jetbrains.kotlin.jvm to v2.1.21 ([#855](https://github.com/Protelis/ProtelisDoc/issues/855)) ([a30adeb](https://github.com/Protelis/ProtelisDoc/commit/a30adeb849d835f393de8799d7ba9df134104812))
* **core-deps:** update plugin kotlin-qa to v0.86.2 ([#856](https://github.com/Protelis/ProtelisDoc/issues/856)) ([ed10ac4](https://github.com/Protelis/ProtelisDoc/commit/ed10ac4f9ed4cf79ef6d8db4fbb65730f2ceff65))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.126 ([#851](https://github.com/Protelis/ProtelisDoc/issues/851)) ([9eae6d9](https://github.com/Protelis/ProtelisDoc/commit/9eae6d9a664e0a735f2ea02fe740c3a2245ccb38))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.127 ([#852](https://github.com/Protelis/ProtelisDoc/issues/852)) ([619c59c](https://github.com/Protelis/ProtelisDoc/commit/619c59c598b748b41425ac863d5830179a8701c3))
* **deps:** update plugin gitsemver to v5.1.3 ([#859](https://github.com/Protelis/ProtelisDoc/issues/859)) ([cfc2042](https://github.com/Protelis/ProtelisDoc/commit/cfc20428ec94f9b5245a761681c1cb2e8efa8d2e))
* **deps:** update plugin multijvmtesting to v3.4.1 ([#847](https://github.com/Protelis/ProtelisDoc/issues/847)) ([a9ff26c](https://github.com/Protelis/ProtelisDoc/commit/a9ff26c35115843c0e6e9c9a8499bf650a4cb6e5))
* **deps:** update plugin multijvmtesting to v3.4.2 ([#857](https://github.com/Protelis/ProtelisDoc/issues/857)) ([d48dde6](https://github.com/Protelis/ProtelisDoc/commit/d48dde6f8d949ac0a4309ee1b074b455f2b95c7d))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2.0.23 ([#850](https://github.com/Protelis/ProtelisDoc/issues/850)) ([98b2800](https://github.com/Protelis/ProtelisDoc/commit/98b28002a2ff21db62a7db703117725a067b15e2))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2.0.24 ([#858](https://github.com/Protelis/ProtelisDoc/issues/858)) ([7dff7c7](https://github.com/Protelis/ProtelisDoc/commit/7dff7c7ebd69dadf52b5a5cffc8b1d849f005139))
* **deps:** update plugin publishoncentral to v8.0.7 ([#853](https://github.com/Protelis/ProtelisDoc/issues/853)) ([fd90700](https://github.com/Protelis/ProtelisDoc/commit/fd907006294091754cf5b05cc328b7a3c415a85b))

### Build and continuous integration

* **deps:** update danysk/build-check-deploy-gradle-action action to v3.7.18 ([#854](https://github.com/Protelis/ProtelisDoc/issues/854)) ([3229127](https://github.com/Protelis/ProtelisDoc/commit/3229127526bca70547bd7fd04fe980f9ef5d5088))

## [3.0.87](https://github.com/Protelis/ProtelisDoc/compare/3.0.86...3.0.87) (2025-04-25)

### Dependency updates

* **core-deps:** update dependency gradle to v8.14 ([#848](https://github.com/Protelis/ProtelisDoc/issues/848)) ([93fc51f](https://github.com/Protelis/ProtelisDoc/commit/93fc51feba2ec2373922fe1db2214d779664ba30))
* **core-deps:** update plugin kotlin-qa to v0.86.1 ([#849](https://github.com/Protelis/ProtelisDoc/issues/849)) ([91103b6](https://github.com/Protelis/ProtelisDoc/commit/91103b6a8af4c904a8511093aaa349105ca3c6e2))
* **deps:** update node.js to 22.15 ([#844](https://github.com/Protelis/ProtelisDoc/issues/844)) ([b2b9dba](https://github.com/Protelis/ProtelisDoc/commit/b2b9dba2af19751a91da2787090b41f17ee16c8d))
* **deps:** update plugin com.gradle.develocity to v4 ([#835](https://github.com/Protelis/ProtelisDoc/issues/835)) ([d0d4585](https://github.com/Protelis/ProtelisDoc/commit/d0d45853638ecc1bdcff8982cd6d51a1df326774))
* **deps:** update plugin com.gradle.develocity to v4.0.1 ([#845](https://github.com/Protelis/ProtelisDoc/issues/845)) ([d5ad45c](https://github.com/Protelis/ProtelisDoc/commit/d5ad45c7ab17bf8cc067955cae234a4e888dcc83))
* **deps:** update plugin gitsemver to v5 ([#842](https://github.com/Protelis/ProtelisDoc/issues/842)) ([405c0d4](https://github.com/Protelis/ProtelisDoc/commit/405c0d4bdf7aa7bfc2384499983f69ebe123231e))
* **deps:** update plugin gitsemver to v5.1.2 ([#846](https://github.com/Protelis/ProtelisDoc/issues/846)) ([be3d9b6](https://github.com/Protelis/ProtelisDoc/commit/be3d9b6aa9fb6e6a940bd9bcd5bcc3ae86fd1653))
* **deps:** update plugin multijvmtesting to v3.4.0 ([#843](https://github.com/Protelis/ProtelisDoc/issues/843)) ([635d86a](https://github.com/Protelis/ProtelisDoc/commit/635d86a1335d6d857bb86730f51e1202bb01cf6a))
* **deps:** update plugin org.gradle.toolchains.foojay-resolver-convention to v0.10.0 ([#839](https://github.com/Protelis/ProtelisDoc/issues/839)) ([41c41a2](https://github.com/Protelis/ProtelisDoc/commit/41c41a26e1b8ad3737279ccb4013b9dce45ff162))
* **deps:** update plugin publishoncentral to v8.0.6 ([#834](https://github.com/Protelis/ProtelisDoc/issues/834)) ([efa476e](https://github.com/Protelis/ProtelisDoc/commit/efa476e668ae3f17dda584d8262af58e65e28597))

### Build and continuous integration

* **deps:** update actions/setup-node action to v4.4.0 ([#840](https://github.com/Protelis/ProtelisDoc/issues/840)) ([596e958](https://github.com/Protelis/ProtelisDoc/commit/596e9581a7d671b1e14574cb1bdd93e591dcf488))
* **deps:** update danysk/build-check-deploy-gradle-action action to v3.7.15 ([#836](https://github.com/Protelis/ProtelisDoc/issues/836)) ([b869ac3](https://github.com/Protelis/ProtelisDoc/commit/b869ac31cffdc16e2e57296494111894c147c92a))
* **deps:** update danysk/build-check-deploy-gradle-action action to v3.7.16 ([#838](https://github.com/Protelis/ProtelisDoc/issues/838)) ([d15dbea](https://github.com/Protelis/ProtelisDoc/commit/d15dbea996fd76acc8b74fcdc787ab1579cfda9c))
* **deps:** update danysk/build-check-deploy-gradle-action action to v3.7.17 ([#841](https://github.com/Protelis/ProtelisDoc/issues/841)) ([0cdfceb](https://github.com/Protelis/ProtelisDoc/commit/0cdfceb189c2e4d8751735add5831a77f6033ff6))
* **deps:** update dependency windows github actions runner to v2025 ([#837](https://github.com/Protelis/ProtelisDoc/issues/837)) ([2a7eb83](https://github.com/Protelis/ProtelisDoc/commit/2a7eb8389404f00e7d9598c2cbde8a92fc81ef9c))

## [3.0.86](https://github.com/Protelis/ProtelisDoc/compare/3.0.85...3.0.86) (2025-03-28)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.85.0 ([#833](https://github.com/Protelis/ProtelisDoc/issues/833)) ([cd89f22](https://github.com/Protelis/ProtelisDoc/commit/cd89f2218a1001d304249715f60aa53d3eed55c4))

### Build and continuous integration

* **deps:** update danysk/build-check-deploy-gradle-action action to v3.7.14 ([#832](https://github.com/Protelis/ProtelisDoc/issues/832)) ([c8b4fb8](https://github.com/Protelis/ProtelisDoc/commit/c8b4fb8b0447d135d9a32b07ec44d5cad80d8a19))

## [3.0.85](https://github.com/Protelis/ProtelisDoc/compare/3.0.84...3.0.85) (2025-03-25)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.84.1 ([#831](https://github.com/Protelis/ProtelisDoc/issues/831)) ([2618f0f](https://github.com/Protelis/ProtelisDoc/commit/2618f0fe69705b8e07b276d79ff7fe7fdd275db4))
* **deps:** update plugin multijvmtesting to v3.3.0 ([#825](https://github.com/Protelis/ProtelisDoc/issues/825)) ([a0b7fe9](https://github.com/Protelis/ProtelisDoc/commit/a0b7fe9c85fffe4dec371896ead3542facd23f12))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2.0.22 ([#823](https://github.com/Protelis/ProtelisDoc/issues/823)) ([2afba83](https://github.com/Protelis/ProtelisDoc/commit/2afba8301174ed9c84a02f3b1ea78287dd48ac31))
* **deps:** update plugin publishoncentral to v8.0.5 ([#824](https://github.com/Protelis/ProtelisDoc/issues/824)) ([47a29e4](https://github.com/Protelis/ProtelisDoc/commit/47a29e4396acd4ac0ab9ca6e5caab297c0e38c1e))

### Bug Fixes

* drop unneeded dependency org.jetbrains.kotlin:kotlin-compiler-embeddable ([137eae5](https://github.com/Protelis/ProtelisDoc/commit/137eae544eba1d99b2d928e6acf174a99ed15d3b))

### Tests

* drop unused dependency mockito ([5fc4945](https://github.com/Protelis/ProtelisDoc/commit/5fc4945236d6b7b20228e93a5afa1191b9013674))

## [3.0.84](https://github.com/Protelis/ProtelisDoc/compare/3.0.83...3.0.84) (2025-03-20)

### Dependency updates

* **core-deps:** update dependency org.jetbrains.kotlin.jvm to v2.1.20 ([#820](https://github.com/Protelis/ProtelisDoc/issues/820)) ([e52d1e5](https://github.com/Protelis/ProtelisDoc/commit/e52d1e55a667060990cc9d7776b00fed902c66b7))
* **deps:** update dependency org.mockito:mockito-core to v5.16.0 ([#815](https://github.com/Protelis/ProtelisDoc/issues/815)) ([c4dca4a](https://github.com/Protelis/ProtelisDoc/commit/c4dca4a69951a4dd1f44c12a4700f19731acacfd))
* **deps:** update dependency org.mockito:mockito-core to v5.16.1 ([#817](https://github.com/Protelis/ProtelisDoc/issues/817)) ([78b65fa](https://github.com/Protelis/ProtelisDoc/commit/78b65faf12249990135a89c9f97d73257e449799))
* **deps:** update plugin multijvmtesting to v3.2.4 ([#822](https://github.com/Protelis/ProtelisDoc/issues/822)) ([2956759](https://github.com/Protelis/ProtelisDoc/commit/2956759d61a72705e30654ccc82d77e7ca13c738))
* **deps:** update plugin publishoncentral to v8.0.4 ([#814](https://github.com/Protelis/ProtelisDoc/issues/814)) ([28eed4e](https://github.com/Protelis/ProtelisDoc/commit/28eed4e53a5328d775059fd629152361b7420428))
* **deps:** update plugin tasktree to v4.0.1 ([#816](https://github.com/Protelis/ProtelisDoc/issues/816)) ([17d59a6](https://github.com/Protelis/ProtelisDoc/commit/17d59a6077bd0045debc3f11a80ad341fc66bb84))

### Build and continuous integration

* **deps:** update actions/setup-node action to v4.3.0 ([#818](https://github.com/Protelis/ProtelisDoc/issues/818)) ([0bd5476](https://github.com/Protelis/ProtelisDoc/commit/0bd547663497c114f20720d025aa568c11394d4c))
* **deps:** update danysk/build-check-deploy-gradle-action action to v3.7.12 ([#813](https://github.com/Protelis/ProtelisDoc/issues/813)) ([fa9503b](https://github.com/Protelis/ProtelisDoc/commit/fa9503bde034e2e79c956dc60e9f13885afc98ae))
* **deps:** update danysk/build-check-deploy-gradle-action action to v3.7.13 ([#819](https://github.com/Protelis/ProtelisDoc/issues/819)) ([6c7e97d](https://github.com/Protelis/ProtelisDoc/commit/6c7e97d4f44944416a1260c6c30ffc5ba3603f4e))

## [3.0.83](https://github.com/Protelis/ProtelisDoc/compare/3.0.82...3.0.83) (2025-02-25)

### Dependency updates

* **core-deps:** update dependency gradle to v8.13 ([#812](https://github.com/Protelis/ProtelisDoc/issues/812)) ([ef75412](https://github.com/Protelis/ProtelisDoc/commit/ef754127718c97defb07699339769962d0782236))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.120 ([#800](https://github.com/Protelis/ProtelisDoc/issues/800)) ([5cee3c4](https://github.com/Protelis/ProtelisDoc/commit/5cee3c4c4f8a13ff253f6c591d9b0d31eefd9fe1))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.121 ([#801](https://github.com/Protelis/ProtelisDoc/issues/801)) ([5acdbfa](https://github.com/Protelis/ProtelisDoc/commit/5acdbfa2b096b1ae88310bbee1bf8f350c3a8776))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.122 ([#802](https://github.com/Protelis/ProtelisDoc/issues/802)) ([0199ba4](https://github.com/Protelis/ProtelisDoc/commit/0199ba44d931c379d7c6308a1e5899f59f8d5a33))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.123 ([#804](https://github.com/Protelis/ProtelisDoc/issues/804)) ([ee39e1e](https://github.com/Protelis/ProtelisDoc/commit/ee39e1eefe7b0aeee7063bcb22f0a0824dedd458))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.124 ([#805](https://github.com/Protelis/ProtelisDoc/issues/805)) ([aa76c3b](https://github.com/Protelis/ProtelisDoc/commit/aa76c3bb0a6ac8ce215904387e758e76f064896e))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.125 ([#809](https://github.com/Protelis/ProtelisDoc/issues/809)) ([ab9d2e9](https://github.com/Protelis/ProtelisDoc/commit/ab9d2e97ecb3c40ac5387cf3e2dbd67691736e17))
* **deps:** update node.js to 22.14 ([#803](https://github.com/Protelis/ProtelisDoc/issues/803)) ([087c52d](https://github.com/Protelis/ProtelisDoc/commit/087c52d384c97bd2e3ab2e121cada9a172208fc0))
* **deps:** update plugin com.gradle.develocity to v3.19.2 ([#807](https://github.com/Protelis/ProtelisDoc/issues/807)) ([80deec9](https://github.com/Protelis/ProtelisDoc/commit/80deec99a274727627e67173b537056919f31afa))
* **deps:** update plugin gitsemver to v4 ([#794](https://github.com/Protelis/ProtelisDoc/issues/794)) ([b16d06c](https://github.com/Protelis/ProtelisDoc/commit/b16d06c0f04a399a48957bf1265ce81138dc57be))
* **deps:** update plugin gitsemver to v4.0.2 ([#795](https://github.com/Protelis/ProtelisDoc/issues/795)) ([e38d77c](https://github.com/Protelis/ProtelisDoc/commit/e38d77cea28ef1bbffd2887131e0617106359c92))
* **deps:** update plugin gradlepluginpublish to v1.3.1 ([#797](https://github.com/Protelis/ProtelisDoc/issues/797)) ([b9ce222](https://github.com/Protelis/ProtelisDoc/commit/b9ce2225ddac345fbeaf46b6bcfce12f088cdf45))
* **deps:** update plugin multijvmtesting to v3.2.3 ([#810](https://github.com/Protelis/ProtelisDoc/issues/810)) ([1610be2](https://github.com/Protelis/ProtelisDoc/commit/1610be29761a83a355e103abba3744062a796582))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2.0.20 ([#793](https://github.com/Protelis/ProtelisDoc/issues/793)) ([0068076](https://github.com/Protelis/ProtelisDoc/commit/00680767d35b142d2088baee4e4f8012db050a2b))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2.0.21 ([#811](https://github.com/Protelis/ProtelisDoc/issues/811)) ([734bf98](https://github.com/Protelis/ProtelisDoc/commit/734bf989f0b11034892f69c70f4ddc546cc9a037))
* **deps:** update plugin publishoncentral to v8.0.3 ([#799](https://github.com/Protelis/ProtelisDoc/issues/799)) ([c03067a](https://github.com/Protelis/ProtelisDoc/commit/c03067a04b771b16b16f63e95f3110272c11131e))

### Build and continuous integration

* **deps:** update danysk/build-check-deploy-gradle-action action to v3.7.10 ([#808](https://github.com/Protelis/ProtelisDoc/issues/808)) ([3460db1](https://github.com/Protelis/ProtelisDoc/commit/3460db130eb6edc7f2085662f28921779edba2ff))
* **deps:** update danysk/build-check-deploy-gradle-action action to v3.7.7 ([#796](https://github.com/Protelis/ProtelisDoc/issues/796)) ([86076c3](https://github.com/Protelis/ProtelisDoc/commit/86076c3b4414840d042b5c1f4552e4bf6653a122))
* **deps:** update danysk/build-check-deploy-gradle-action action to v3.7.8 ([#798](https://github.com/Protelis/ProtelisDoc/issues/798)) ([ff7974e](https://github.com/Protelis/ProtelisDoc/commit/ff7974e95db157273c718fa580b9133eb4b1a057))
* **deps:** update danysk/build-check-deploy-gradle-action action to v3.7.9 ([#806](https://github.com/Protelis/ProtelisDoc/issues/806)) ([de0e631](https://github.com/Protelis/ProtelisDoc/commit/de0e631fb0e89ffc3eee828f3f585db71b3321b8))

## [3.0.82](https://github.com/Protelis/ProtelisDoc/compare/3.0.81...3.0.82) (2025-01-27)

### Dependency updates

* **core-deps:** update dependency org.jetbrains.kotlin:kotlin-compiler-embeddable to v2.1.10 ([#790](https://github.com/Protelis/ProtelisDoc/issues/790)) ([1116637](https://github.com/Protelis/ProtelisDoc/commit/1116637fb060f9fffe90debfbd5b96617106f86f))
* **core-deps:** update dependency org.jetbrains.kotlin.jvm to v2.1.10 ([#789](https://github.com/Protelis/ProtelisDoc/issues/789)) ([12352ed](https://github.com/Protelis/ProtelisDoc/commit/12352eda699f36d0647f9d473b0ef22045187225))
* **deps:** update plugin gitsemver to v3.1.10 ([#791](https://github.com/Protelis/ProtelisDoc/issues/791)) ([8f03b9d](https://github.com/Protelis/ProtelisDoc/commit/8f03b9da7b53069976e205b351c9735c022d23c0))
* **deps:** update plugin gitsemver to v3.1.8 ([#786](https://github.com/Protelis/ProtelisDoc/issues/786)) ([0345d85](https://github.com/Protelis/ProtelisDoc/commit/0345d85725bf56d0a5e0a59151887453fae18076))
* **deps:** update plugin gitsemver to v3.1.9 ([#787](https://github.com/Protelis/ProtelisDoc/issues/787)) ([99f3d76](https://github.com/Protelis/ProtelisDoc/commit/99f3d767858692eb3ae3fa5faa73110d11ec190f))
* **deps:** update plugin multijvmtesting to v3.2.2 ([#792](https://github.com/Protelis/ProtelisDoc/issues/792)) ([6d922fa](https://github.com/Protelis/ProtelisDoc/commit/6d922fa3e16d624d83ef9abebc746ceb219eb37f))

### Build and continuous integration

* **deps:** update actions/setup-node action to v4.2.0 ([#788](https://github.com/Protelis/ProtelisDoc/issues/788)) ([de787df](https://github.com/Protelis/ProtelisDoc/commit/de787df62813a5594579aa26c5eb659c99015e91))

## [3.0.81](https://github.com/Protelis/ProtelisDoc/compare/3.0.80...3.0.81) (2025-01-26)

### Dependency updates

* **core-deps:** update dependency gradle to v8.12.1 ([#781](https://github.com/Protelis/ProtelisDoc/issues/781)) ([d49a690](https://github.com/Protelis/ProtelisDoc/commit/d49a6907a71252e3ddb34c3dca63ffab378ffed0))
* **deps:** update dependency org.mockito:mockito-core to v5.15.2 ([#772](https://github.com/Protelis/ProtelisDoc/issues/772)) ([32d0c15](https://github.com/Protelis/ProtelisDoc/commit/32d0c1529f61c072d624ecf4325cf785515c3c30))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.117 ([#768](https://github.com/Protelis/ProtelisDoc/issues/768)) ([5342f18](https://github.com/Protelis/ProtelisDoc/commit/5342f1812162dc14e32e522974e27c327ee59176))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.118 ([#775](https://github.com/Protelis/ProtelisDoc/issues/775)) ([15a6b1a](https://github.com/Protelis/ProtelisDoc/commit/15a6b1ae15df66549da1ae9d39385b336b1b1735))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.119 ([#778](https://github.com/Protelis/ProtelisDoc/issues/778)) ([8b5a3af](https://github.com/Protelis/ProtelisDoc/commit/8b5a3aff5a176b06577c86c9d7f0b830d186e97f))
* **deps:** update node.js to 22.13 ([#773](https://github.com/Protelis/ProtelisDoc/issues/773)) ([4511c25](https://github.com/Protelis/ProtelisDoc/commit/4511c25b9435f746edd276776268fe33f6f648ae))
* **deps:** update plugin com.gradle.develocity to v3.19.1 ([#780](https://github.com/Protelis/ProtelisDoc/issues/780)) ([2baacf1](https://github.com/Protelis/ProtelisDoc/commit/2baacf10e60c5c83d304dc3153bc79c2f00c4e17))
* **deps:** update plugin multijvmtesting to v3.0.3 ([#769](https://github.com/Protelis/ProtelisDoc/issues/769)) ([f94ffb0](https://github.com/Protelis/ProtelisDoc/commit/f94ffb05f8333e82f6b46ad19b72504d03dcfb12))
* **deps:** update plugin multijvmtesting to v3.1.1 ([#770](https://github.com/Protelis/ProtelisDoc/issues/770)) ([2e7d477](https://github.com/Protelis/ProtelisDoc/commit/2e7d477a9053792e658d1125dbd890c419fd7815))
* **deps:** update plugin multijvmtesting to v3.1.2 ([#771](https://github.com/Protelis/ProtelisDoc/issues/771)) ([85e2382](https://github.com/Protelis/ProtelisDoc/commit/85e23821750402937dd4eb2d9f626e65b28e1a93))
* **deps:** update plugin multijvmtesting to v3.2.1 ([#785](https://github.com/Protelis/ProtelisDoc/issues/785)) ([970df0d](https://github.com/Protelis/ProtelisDoc/commit/970df0dbf8e708be83c60dc9c8fbc4a9483f9754))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2.0.18 ([#767](https://github.com/Protelis/ProtelisDoc/issues/767)) ([2cb7068](https://github.com/Protelis/ProtelisDoc/commit/2cb70682fc5c550a5dc84cb41bb79eebe412248d))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2.0.19 ([#782](https://github.com/Protelis/ProtelisDoc/issues/782)) ([91f9a12](https://github.com/Protelis/ProtelisDoc/commit/91f9a12f80f96f6453643c0d27cd0005c55797f7))
* **deps:** update plugin publishoncentral to v7.0.4 ([#766](https://github.com/Protelis/ProtelisDoc/issues/766)) ([9070105](https://github.com/Protelis/ProtelisDoc/commit/90701050aaf0f3000e26044137698447e7ccaf16))
* **deps:** update plugin publishoncentral to v8 ([#774](https://github.com/Protelis/ProtelisDoc/issues/774)) ([9166d10](https://github.com/Protelis/ProtelisDoc/commit/9166d10fec9149aad8c05bc5f049a56ec6d14b66))
* **deps:** update plugin publishoncentral to v8.0.2 ([#783](https://github.com/Protelis/ProtelisDoc/issues/783)) ([2581987](https://github.com/Protelis/ProtelisDoc/commit/25819875ffea04b66d4494bfd19956183fb45b22))

### Build and continuous integration

* **deps:** update danysk/build-check-deploy-gradle-action action to v3.7.0 ([#777](https://github.com/Protelis/ProtelisDoc/issues/777)) ([a34007e](https://github.com/Protelis/ProtelisDoc/commit/a34007e1c1e6b88a398eee85ae494d6880732033))
* **deps:** update danysk/build-check-deploy-gradle-action action to v3.7.1 ([#779](https://github.com/Protelis/ProtelisDoc/issues/779)) ([bd1d335](https://github.com/Protelis/ProtelisDoc/commit/bd1d335f06d07eeaf4e1dd75febe1f9489f9a689))
* **deps:** update danysk/build-check-deploy-gradle-action action to v3.7.6 ([#784](https://github.com/Protelis/ProtelisDoc/issues/784)) ([59bd60d](https://github.com/Protelis/ProtelisDoc/commit/59bd60d6e752e780deb1eeecc68a25e0c2a2148d))

## [3.0.80](https://github.com/Protelis/ProtelisDoc/compare/3.0.79...3.0.80) (2024-12-20)

### Dependency updates

* **core-deps:** update dependency gradle to v8.12 ([#765](https://github.com/Protelis/ProtelisDoc/issues/765)) ([63e74f5](https://github.com/Protelis/ProtelisDoc/commit/63e74f5bd3fa4c1754179b2058f397160fe95fc2))
* **deps:** update plugin multijvmtesting to v3.0.1 ([#756](https://github.com/Protelis/ProtelisDoc/issues/756)) ([c322a0c](https://github.com/Protelis/ProtelisDoc/commit/c322a0c9b6ee5d826db5d0d8533857c933cfe4a2))
* **deps:** update plugin multijvmtesting to v3.0.2 ([#764](https://github.com/Protelis/ProtelisDoc/issues/764)) ([b17c439](https://github.com/Protelis/ProtelisDoc/commit/b17c43934497348673b320434dbf74a0882e00e3))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2.0.17 ([#757](https://github.com/Protelis/ProtelisDoc/issues/757)) ([0fb6dce](https://github.com/Protelis/ProtelisDoc/commit/0fb6dce1ce554920c467543335f664edc0a3cea1))
* **deps:** update plugin publishoncentral to v7.0.1 ([#758](https://github.com/Protelis/ProtelisDoc/issues/758)) ([0af1842](https://github.com/Protelis/ProtelisDoc/commit/0af1842794312c4024cd625c1415e7bff2cf55a4))
* **deps:** update plugin publishoncentral to v7.0.2 ([#762](https://github.com/Protelis/ProtelisDoc/issues/762)) ([659056e](https://github.com/Protelis/ProtelisDoc/commit/659056ea7159af1310f6125b405e90b211e25ec6))
* **deps:** update plugin publishoncentral to v7.0.3 ([#763](https://github.com/Protelis/ProtelisDoc/issues/763)) ([5b5a82c](https://github.com/Protelis/ProtelisDoc/commit/5b5a82cecdf4acec77097e40da4c2567b9ce6616))

### Build and continuous integration

* **deps:** update danysk/build-check-deploy-gradle-action action to v3.5.26 ([#759](https://github.com/Protelis/ProtelisDoc/issues/759)) ([3026837](https://github.com/Protelis/ProtelisDoc/commit/30268379cc43f0ad66803606070587d074e6bf14))
* **deps:** update danysk/build-check-deploy-gradle-action action to v3.5.27 ([#760](https://github.com/Protelis/ProtelisDoc/issues/760)) ([9be7bcc](https://github.com/Protelis/ProtelisDoc/commit/9be7bcc20be0961a481660e60cdcb075a1a4b044))
* **deps:** update danysk/build-check-deploy-gradle-action action to v3.5.28 ([#761](https://github.com/Protelis/ProtelisDoc/issues/761)) ([9b5d5d0](https://github.com/Protelis/ProtelisDoc/commit/9b5d5d0e9be0df0cb139e9b67b7d25055f167c9e))

## [3.0.79](https://github.com/Protelis/ProtelisDoc/compare/3.0.78...3.0.79) (2024-12-16)

### Dependency updates

* **deps:** update plugin com.gradle.develocity to v3.19 ([#754](https://github.com/Protelis/ProtelisDoc/issues/754)) ([eb67c33](https://github.com/Protelis/ProtelisDoc/commit/eb67c338bc1bd5e43a89c9477e34eb331cad3c03))
* **deps:** update plugin multijvmtesting to v3 ([#748](https://github.com/Protelis/ProtelisDoc/issues/748)) ([bbbab2e](https://github.com/Protelis/ProtelisDoc/commit/bbbab2e9dd80e5757cbee93505ba2bf69f79cdcc))

### Documentation

* **core-deps:** update dokka to v2 ([#755](https://github.com/Protelis/ProtelisDoc/issues/755)) ([e89cf01](https://github.com/Protelis/ProtelisDoc/commit/e89cf01ebebd110720a6c73c1bf4d60cb40f37e1))

## [3.0.78](https://github.com/Protelis/ProtelisDoc/compare/3.0.77...3.0.78) (2024-12-09)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.78.0 ([#753](https://github.com/Protelis/ProtelisDoc/issues/753)) ([8c8a8ca](https://github.com/Protelis/ProtelisDoc/commit/8c8a8ca4ae9eac3036813fc69227c2199be2e99c))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2.0.16 ([#752](https://github.com/Protelis/ProtelisDoc/issues/752)) ([080e3ec](https://github.com/Protelis/ProtelisDoc/commit/080e3ec16253d9df0d264eb35d5d230d185a8dc0))
* **deps:** update plugin publishoncentral to v7 ([#751](https://github.com/Protelis/ProtelisDoc/issues/751)) ([2016906](https://github.com/Protelis/ProtelisDoc/commit/20169061f13be3b3d74d347b70e6b7b3fb7b8714))

### Build and continuous integration

* disambiguate the drop task name ([6a2cbe4](https://github.com/Protelis/ProtelisDoc/commit/6a2cbe47f6eab7044a332213649efe5b414211d0))
* disambiguate the release task name ([b6a6896](https://github.com/Protelis/ProtelisDoc/commit/b6a6896b65cfad507533c51d7ec63d002493952f))
* **release:** disambiguate the release task name ([320ae45](https://github.com/Protelis/ProtelisDoc/commit/320ae45f098a3adfc6272a89e8f1bad1dd2d2af7))
* **release:** do not retry releases on failure ([bba5da0](https://github.com/Protelis/ProtelisDoc/commit/bba5da0d15c8edbf9efca6f70d15d86d710a33b6))

## [3.0.77](https://github.com/Protelis/ProtelisDoc/compare/3.0.76...3.0.77) (2024-12-08)

### Dependency updates

* **core-deps:** update dependency org.jetbrains.kotlin:kotlin-compiler-embeddable to v2.1.0 ([#737](https://github.com/Protelis/ProtelisDoc/issues/737)) ([a720e73](https://github.com/Protelis/ProtelisDoc/commit/a720e73a44a93814e49914eeb629043c17828740))
* **core-deps:** update plugin kotlin-qa to v0.77.1 ([b24a414](https://github.com/Protelis/ProtelisDoc/commit/b24a414ca61f7f506dd0b23c1e58098d346823a0))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.116 ([#750](https://github.com/Protelis/ProtelisDoc/issues/750)) ([f233636](https://github.com/Protelis/ProtelisDoc/commit/f233636cc923bf1e876dc8117d61f0a173a20bc7))
* **deps:** update node.js to 22.12 ([#741](https://github.com/Protelis/ProtelisDoc/issues/741)) ([4211a90](https://github.com/Protelis/ProtelisDoc/commit/4211a90f14c167481bcc2f081b6e5454587aacd7))
* **deps:** update plugin multijvmtesting to v2 ([#742](https://github.com/Protelis/ProtelisDoc/issues/742)) ([f15de89](https://github.com/Protelis/ProtelisDoc/commit/f15de89305166a4bb82a1744b1bf7c5bd29e4720))
* **deps:** update plugin org.gradle.toolchains.foojay-resolver-convention to v0.9.0 ([#739](https://github.com/Protelis/ProtelisDoc/issues/739)) ([b548903](https://github.com/Protelis/ProtelisDoc/commit/b5489038aab73faeaf1c9fff2476f73e2ac6dbed))
* **deps:** update plugin publishoncentral to v6 ([#740](https://github.com/Protelis/ProtelisDoc/issues/740)) ([fd06e78](https://github.com/Protelis/ProtelisDoc/commit/fd06e78f06d8828a105310e75a01bfef2aac96c3))
* **deps:** update plugin publishoncentral to v6.0.1 ([#749](https://github.com/Protelis/ProtelisDoc/issues/749)) ([d418280](https://github.com/Protelis/ProtelisDoc/commit/d4182804edc444deeb5e7a28bea33c9f37145556))

### Build and continuous integration

* **deps:** update danysk/build-check-deploy-gradle-action action to v3.5.24 ([#745](https://github.com/Protelis/ProtelisDoc/issues/745)) ([88dcca1](https://github.com/Protelis/ProtelisDoc/commit/88dcca19955c19355f644569a4fa7e294fd1e96d))
* **deps:** update danysk/build-check-deploy-gradle-action action to v3.5.25 ([#746](https://github.com/Protelis/ProtelisDoc/issues/746)) ([ca295a9](https://github.com/Protelis/ProtelisDoc/commit/ca295a902d0f2b2f63a1d9a83912436b8f901591))
* drop unused deps ([77949a2](https://github.com/Protelis/ProtelisDoc/commit/77949a23f40785d5a0f124c722f7fd6a288d4125))
* make Jar tasks depend on copyKotlinVersion ([04673e8](https://github.com/Protelis/ProtelisDoc/commit/04673e8d62276284d453ce9d00b3f4219d1f6d73))
* move the concurrency management into the dispatcher workflow ([63d4edc](https://github.com/Protelis/ProtelisDoc/commit/63d4edc6d53af1bfe686a899b52b4d1574990e6b))
* only `compileKotlin` is finalized by `copyKotlinVersion`, other compilation tasks are not ([918c5ab](https://github.com/Protelis/ProtelisDoc/commit/918c5ab3fd488b81fc754930d50559c6d893f202))

### General maintenance

* ignore java crash logs ([3096f0f](https://github.com/Protelis/ProtelisDoc/commit/3096f0ff008cc07ffedc1e3e35042c41610a0ec2))

## [3.0.76](https://github.com/Protelis/ProtelisDoc/compare/3.0.75...3.0.76) (2024-11-21)

### Dependency updates

* **core-deps:** update dependency gradle to v8.11.1 ([#721](https://github.com/Protelis/ProtelisDoc/issues/721)) ([7e2eed8](https://github.com/Protelis/ProtelisDoc/commit/7e2eed8b7afe307a6eabe718227412cf589d0e38))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2.0.15 ([#729](https://github.com/Protelis/ProtelisDoc/issues/729)) ([7be498d](https://github.com/Protelis/ProtelisDoc/commit/7be498d199027a0031cd894d1ff8a26327b06935))

### Build and continuous integration

* **deps:** update danysk/build-check-deploy-gradle-action action to v3.5.23 ([#731](https://github.com/Protelis/ProtelisDoc/issues/731)) ([c49cad5](https://github.com/Protelis/ProtelisDoc/commit/c49cad583b5a752cc54fb3b2abc686be60cdde43))
* improve format of the build file ([84eaade](https://github.com/Protelis/ProtelisDoc/commit/84eaadef8b62e917598bdcd507619072f7f522de))

### General maintenance

* do not call deprecated `ResolvedConfiguration.files` ([d1f0a4e](https://github.com/Protelis/ProtelisDoc/commit/d1f0a4e14d9653733aec8c0b198c4110ff7399f4))

## [3.0.75](https://github.com/Protelis/ProtelisDoc/compare/3.0.74...3.0.75) (2024-11-21)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.70.2 ([#728](https://github.com/Protelis/ProtelisDoc/issues/728)) ([1578310](https://github.com/Protelis/ProtelisDoc/commit/15783104535bb0c5ee66dc510b937613d2ae495d))
* **deps:** update plugin multijvmtesting to v1.3.1 ([#718](https://github.com/Protelis/ProtelisDoc/issues/718)) ([d05029d](https://github.com/Protelis/ProtelisDoc/commit/d05029d847eea45bd6d48752f5b129743969dc0b))
* **deps:** update plugin multijvmtesting to v1.3.2 ([#727](https://github.com/Protelis/ProtelisDoc/issues/727)) ([e26761b](https://github.com/Protelis/ProtelisDoc/commit/e26761be9c50f55e1147c5e331151322eea06720))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2.0.14 ([#720](https://github.com/Protelis/ProtelisDoc/issues/720)) ([a700428](https://github.com/Protelis/ProtelisDoc/commit/a700428b9a35f4d69c3792965aa3af63e4bebc00))
* **deps:** update plugin publishoncentral to v5.1.11 ([#730](https://github.com/Protelis/ProtelisDoc/issues/730)) ([cf6bd5d](https://github.com/Protelis/ProtelisDoc/commit/cf6bd5df4ac4b9fcba85e4f7c7b12ff58d493da2))

### Build and continuous integration

* **deps:** update danysk/build-check-deploy-gradle-action action to v3.5.18 ([#722](https://github.com/Protelis/ProtelisDoc/issues/722)) ([06cedc8](https://github.com/Protelis/ProtelisDoc/commit/06cedc81c54854726b3239e33a8e6de948161442))
* **deps:** update danysk/build-check-deploy-gradle-action action to v3.5.19 ([#723](https://github.com/Protelis/ProtelisDoc/issues/723)) ([aa3f4eb](https://github.com/Protelis/ProtelisDoc/commit/aa3f4eb33c60091503fbe31543e842efc5105b39))
* **deps:** update danysk/build-check-deploy-gradle-action action to v3.5.20 ([#724](https://github.com/Protelis/ProtelisDoc/issues/724)) ([55799cd](https://github.com/Protelis/ProtelisDoc/commit/55799cd2a63552cbc291007f3a97dbf85ed0ffae))
* **deps:** update danysk/build-check-deploy-gradle-action action to v3.5.21 ([#725](https://github.com/Protelis/ProtelisDoc/issues/725)) ([2bb8efa](https://github.com/Protelis/ProtelisDoc/commit/2bb8efa10b5062a9acdd55d53748d0065f4c3e3b))
* **deps:** update danysk/build-check-deploy-gradle-action action to v3.5.22 ([#726](https://github.com/Protelis/ProtelisDoc/issues/726)) ([b50ee4d](https://github.com/Protelis/ProtelisDoc/commit/b50ee4d140bdcab324240a4ec61864f3f3661a21))

## [3.0.74](https://github.com/Protelis/ProtelisDoc/compare/3.0.73...3.0.74) (2024-11-18)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.70.1 ([#717](https://github.com/Protelis/ProtelisDoc/issues/717)) ([e8bcd6a](https://github.com/Protelis/ProtelisDoc/commit/e8bcd6af7e7c1b879be79e785fafe7f7f03a10ae))
* **deps:** update plugin publishoncentral to v5.1.10 ([#719](https://github.com/Protelis/ProtelisDoc/issues/719)) ([1141b4e](https://github.com/Protelis/ProtelisDoc/commit/1141b4eda3ca0ffa60f33fb84301e951780bc5d0))

## [3.0.73](https://github.com/Protelis/ProtelisDoc/compare/3.0.72...3.0.73) (2024-11-17)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.70.0 ([#716](https://github.com/Protelis/ProtelisDoc/issues/716)) ([a50b02a](https://github.com/Protelis/ProtelisDoc/commit/a50b02ae6141c1b110732339741bac14494762bd))
* **deps:** update dependency io.github.classgraph:classgraph to v4.8.179 ([#708](https://github.com/Protelis/ProtelisDoc/issues/708)) ([7ac9d56](https://github.com/Protelis/ProtelisDoc/commit/7ac9d56c5b0184b86ae4243e5712a082164adc9e))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.113 ([60a3b41](https://github.com/Protelis/ProtelisDoc/commit/60a3b4170c1e5c1f63bddc989fa84bf042d6b793))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.114 ([0380232](https://github.com/Protelis/ProtelisDoc/commit/0380232f78eb457fb1e19f17d4699b7161ea78e7))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.115 ([#709](https://github.com/Protelis/ProtelisDoc/issues/709)) ([305d184](https://github.com/Protelis/ProtelisDoc/commit/305d18492b56d76a59be1c508be907d9c9213a34))
* **deps:** update node.js to v22 ([e20e9a4](https://github.com/Protelis/ProtelisDoc/commit/e20e9a49b8d3b9bd82189ea753b20a0523c29f11))
* **deps:** update plugin com.gradle.develocity to v3.18.2 ([#711](https://github.com/Protelis/ProtelisDoc/issues/711)) ([c7d6fb7](https://github.com/Protelis/ProtelisDoc/commit/c7d6fb7fde9b3c89dcd2a76cadcce13a9d8b4e1e))
* **deps:** update plugin multijvmtesting to v1.3.0 ([#706](https://github.com/Protelis/ProtelisDoc/issues/706)) ([a44b8c0](https://github.com/Protelis/ProtelisDoc/commit/a44b8c05b3cd43a854192c36692b4709ba36f01f))

### Build and continuous integration

* **deps:** update danysk/build-check-deploy-gradle-action action to v3.5.13 ([#710](https://github.com/Protelis/ProtelisDoc/issues/710)) ([a651907](https://github.com/Protelis/ProtelisDoc/commit/a6519072ed00060c63375dde3ba923c7f16f9e56))
* **deps:** update danysk/build-check-deploy-gradle-action action to v3.5.14 ([#712](https://github.com/Protelis/ProtelisDoc/issues/712)) ([db90c06](https://github.com/Protelis/ProtelisDoc/commit/db90c06d713292c5d5ecb8e4ab64c958d9285d04))
* **deps:** update danysk/build-check-deploy-gradle-action action to v3.5.15 ([#713](https://github.com/Protelis/ProtelisDoc/issues/713)) ([b9c06a4](https://github.com/Protelis/ProtelisDoc/commit/b9c06a4be02209a2d51562835143762d333363c6))
* **deps:** update danysk/build-check-deploy-gradle-action action to v3.5.16 ([#714](https://github.com/Protelis/ProtelisDoc/issues/714)) ([a16b89e](https://github.com/Protelis/ProtelisDoc/commit/a16b89e0dee5a071a24fb0a0d41adc4a66245950))
* **deps:** update danysk/build-check-deploy-gradle-action action to v3.5.17 ([#715](https://github.com/Protelis/ProtelisDoc/issues/715)) ([105a394](https://github.com/Protelis/ProtelisDoc/commit/105a3941ef92f83dd4dfc178c001d67a2ca6b421))
* **renovate:**  use `with` when importing the configuration instead of `assert` ([#705](https://github.com/Protelis/ProtelisDoc/issues/705)) ([9639938](https://github.com/Protelis/ProtelisDoc/commit/96399381bd9c7a87a607a0de414c0c9bef1eea24))

## [3.0.72](https://github.com/Protelis/ProtelisDoc/compare/3.0.71...3.0.72) (2024-10-25)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.69.0 ([e18c658](https://github.com/Protelis/ProtelisDoc/commit/e18c65892b877745c59a13eb9f52c7d4c0f5b5ea))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.112 ([5823089](https://github.com/Protelis/ProtelisDoc/commit/5823089c728131dfc142ee38ed567a4f7de8829a))

### Build and continuous integration

* **deps:** update actions/checkout action to v4.2.2 ([0e7ff5f](https://github.com/Protelis/ProtelisDoc/commit/0e7ff5fb9037040d490900448c2a5a035fa57f17))
* **deps:** update actions/setup-node action to v4.1.0 ([ac3cf55](https://github.com/Protelis/ProtelisDoc/commit/ac3cf55f0ed2acc061c323cb62106a17e15b8fef))
* **deps:** update danysk/action-checkout action to v0.2.22 ([2d63ffe](https://github.com/Protelis/ProtelisDoc/commit/2d63ffe4d1b7f2c3f0ac03f29502e3c91efc4fb4))
* **deps:** update danysk/build-check-deploy-gradle-action action to v3.5.11 ([962bca9](https://github.com/Protelis/ProtelisDoc/commit/962bca9daef3b751d17a178dd144e0a4ecd7a6e3))
* **deps:** update danysk/build-check-deploy-gradle-action action to v3.5.12 ([6737a5c](https://github.com/Protelis/ProtelisDoc/commit/6737a5c6bc6856e44e72f34cc821cd924777301a))

## [3.0.71](https://github.com/Protelis/ProtelisDoc/compare/3.0.70...3.0.71) (2024-10-15)

### Dependency updates

* **core-deps:** update dependency org.jetbrains.kotlin.jvm to v2.0.21 ([b32cf6a](https://github.com/Protelis/ProtelisDoc/commit/b32cf6a6a62c96c7ac7629687ff42448d3a4fce7))
* **deps:** update dependency io.github.classgraph:classgraph to v4.8.177 ([de1d451](https://github.com/Protelis/ProtelisDoc/commit/de1d45145df0a66dc1b109d17f6e486fd077bfd8))
* **deps:** update dependency org.mockito:mockito-core to v5.14.1 ([0102a6c](https://github.com/Protelis/ProtelisDoc/commit/0102a6c7533658caf89b0c296eebe6ac285d942c))
* **deps:** update dependency org.mockito:mockito-core to v5.14.2 ([562ae20](https://github.com/Protelis/ProtelisDoc/commit/562ae20a0d02fdebd58896df5c790d72ccd7a394))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.109 ([36e0993](https://github.com/Protelis/ProtelisDoc/commit/36e099368a906323d8f2452f5f52cb5a12a5fa27))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.110 ([6fa53e3](https://github.com/Protelis/ProtelisDoc/commit/6fa53e36f238cb3565fafc0e37c9b63ebc7dcc70))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.111 ([49fc4e7](https://github.com/Protelis/ProtelisDoc/commit/49fc4e79bc2a0ef84332e783fd177513201ae062))
* **deps:** update node.js to 20.18 ([f5c61d7](https://github.com/Protelis/ProtelisDoc/commit/f5c61d71e8a720563205ca6f5536d7942302a276))
* **deps:** update plugin publishoncentral to v5.1.9 ([d05e14d](https://github.com/Protelis/ProtelisDoc/commit/d05e14dbb7dc7f6b460c20de9ce73608783a3f30))

### Build and continuous integration

* **deps:** update actions/checkout action to v4.2.1 ([40b0ba5](https://github.com/Protelis/ProtelisDoc/commit/40b0ba5927f5021d23063f1d1be31bad2827dfe6))
* **deps:** update danysk/action-checkout action to v0.2.21 ([ab2ed9e](https://github.com/Protelis/ProtelisDoc/commit/ab2ed9eb62a240820e865fb9bcf3ed63c7423906))
* **deps:** update danysk/build-check-deploy-gradle-action action to v3.5.10 ([76f00ec](https://github.com/Protelis/ProtelisDoc/commit/76f00ec09175aeee071da02d76b1879efe6986b6))
* **deps:** update danysk/build-check-deploy-gradle-action action to v3.5.8 ([01c6c0b](https://github.com/Protelis/ProtelisDoc/commit/01c6c0b7737f1023c336551cc95948dee60f7e3f))
* **deps:** update danysk/build-check-deploy-gradle-action action to v3.5.9 ([eefb3f0](https://github.com/Protelis/ProtelisDoc/commit/eefb3f0054c4600a7e6d475ff1fc2908d47736e0))

## [3.0.70](https://github.com/Protelis/ProtelisDoc/compare/3.0.69...3.0.70) (2024-09-28)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.68.0 ([a7a3f80](https://github.com/Protelis/ProtelisDoc/commit/a7a3f80f56f2735959f035e182f07a787da99f59))
* **deps:** update dependency org.mockito:mockito-core to v5.14.0 ([7932e26](https://github.com/Protelis/ProtelisDoc/commit/7932e264d5a30a6c552fdd2bb028e2911a151a76))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.108 ([77e415a](https://github.com/Protelis/ProtelisDoc/commit/77e415a78d9f31e0bf994ab3ee07e95e28aac9b8))
* **deps:** update plugin multijvmtesting to v1.2.8 ([f3cf72f](https://github.com/Protelis/ProtelisDoc/commit/f3cf72f0468907d8d96a22243d307f2e26915e2d))
* **deps:** update plugin publishoncentral to v5.1.8 ([379bff1](https://github.com/Protelis/ProtelisDoc/commit/379bff12d34b74fe93f895185d12f400392d3d0c))

### Build and continuous integration

* **deps:** update actions/checkout action to v4.2.0 ([b8885ce](https://github.com/Protelis/ProtelisDoc/commit/b8885ce57b2d0dac66b6ca07470eee96d7a551ed))
* **deps:** update danysk/action-checkout action to v0.2.20 ([8f23d06](https://github.com/Protelis/ProtelisDoc/commit/8f23d06f1ec2aeae46ecce30712cedc7ec735ba6))
* **deps:** update danysk/build-check-deploy-gradle-action action to v3.5.7 ([3c371d8](https://github.com/Protelis/ProtelisDoc/commit/3c371d8c94c07eb441db5812cfca2ac9458127e6))
* **deps:** update dependency ubuntu github actions runner to v24 ([f2bae91](https://github.com/Protelis/ProtelisDoc/commit/f2bae91d2ae62c348ae8ae8091e85a8b70102f9c))
* **deps:** update dependency ubuntu to v24 ([379e976](https://github.com/Protelis/ProtelisDoc/commit/379e9760fb9f66866062a2f5da47f04cb2ec7f67))

## [3.0.69](https://github.com/Protelis/ProtelisDoc/compare/3.0.68...3.0.69) (2024-09-24)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.67.3 ([59bbddb](https://github.com/Protelis/ProtelisDoc/commit/59bbddb27be9020421c75037774d86171f6ee001))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2.0.13 ([8e09324](https://github.com/Protelis/ProtelisDoc/commit/8e09324b1a6084b9f8abca14edfdcc2e6bb03784))

## [3.0.68](https://github.com/Protelis/ProtelisDoc/compare/3.0.67...3.0.68) (2024-09-23)

### Dependency updates

* **core-deps:** update dependency gradle to v8.10.2 ([31aa6af](https://github.com/Protelis/ProtelisDoc/commit/31aa6af4102196bbe0c0b743a2335131270e62b0))
* **deps:** update dependency io.github.classgraph:classgraph to v4.8.176 ([a40eef0](https://github.com/Protelis/ProtelisDoc/commit/a40eef028da445167c74621d5d296e4d37e2ba70))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.106 ([535509c](https://github.com/Protelis/ProtelisDoc/commit/535509ca72a5bdc3f87c094e5854a3b9652abdec))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.107 ([b7b3fc0](https://github.com/Protelis/ProtelisDoc/commit/b7b3fc03b658f73dd5f6e309b4eb73eec892dbae))
* **deps:** update plugin multijvmtesting to v1.2.7 ([3b0b9b1](https://github.com/Protelis/ProtelisDoc/commit/3b0b9b10c4ee4ec5a24633799db0fc072cdab0af))
* **deps:** update plugin publishoncentral to v5.1.7 ([cb64d36](https://github.com/Protelis/ProtelisDoc/commit/cb64d363f8d8a107cc1f86c35f6d868fc5a415f4))

### Build and continuous integration

* **deps:** update actions/setup-node action to v4.0.4 ([6152351](https://github.com/Protelis/ProtelisDoc/commit/6152351e946814488734df805a57ba0ec5b464c6))
* **deps:** update danysk/build-check-deploy-gradle-action action to v3.5.6 ([d87c36f](https://github.com/Protelis/ProtelisDoc/commit/d87c36fae5b91863144318292382c677fcac60c3))

## [3.0.67](https://github.com/Protelis/ProtelisDoc/compare/3.0.66...3.0.67) (2024-09-12)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.67.2 ([6e0cd16](https://github.com/Protelis/ProtelisDoc/commit/6e0cd16bc787918cebcd44711c983bdce8a24703))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2.0.12 ([0299558](https://github.com/Protelis/ProtelisDoc/commit/029955894272b817e9d760a3329fcf9080427487))

## [3.0.66](https://github.com/Protelis/ProtelisDoc/compare/3.0.65...3.0.66) (2024-09-12)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.67.1 ([453e128](https://github.com/Protelis/ProtelisDoc/commit/453e12806ef5aee830c69f81453d14cb2869c5e6))

## [3.0.65](https://github.com/Protelis/ProtelisDoc/compare/3.0.64...3.0.65) (2024-09-12)

### Dependency updates

* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.103 ([177bc26](https://github.com/Protelis/ProtelisDoc/commit/177bc26522d104dee9b804c7a986605cc29a1b09))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.104 ([f627fec](https://github.com/Protelis/ProtelisDoc/commit/f627fecbe202ac0e2149199c07284023a4a124f6))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.105 ([b9f02e3](https://github.com/Protelis/ProtelisDoc/commit/b9f02e3868c8090029b34f73ce23ed55b6c0532b))
* **deps:** update plugin com.gradle.develocity to v3.18.1 ([8af05aa](https://github.com/Protelis/ProtelisDoc/commit/8af05aa374b820993ec16fa877270951a4db2b03))
* **deps:** update plugin gradlepluginpublish to v1.3.0 ([3e3acf1](https://github.com/Protelis/ProtelisDoc/commit/3e3acf1b75d3975f7dc0c74a6fb571a6b8d7b45e))
* **deps:** update plugin multijvmtesting to v1.2.6 ([e32e78c](https://github.com/Protelis/ProtelisDoc/commit/e32e78c4140b8e4455a287c2aa18d6ead4382921))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2.0.10 ([e078fe3](https://github.com/Protelis/ProtelisDoc/commit/e078fe3138b924b9fc5c72273267fe1fafe832dd))

### Bug Fixes

* make `ProtelisDocExtension.Companion` private ([28a8b57](https://github.com/Protelis/ProtelisDoc/commit/28a8b5757de469b677ce7d57cd7e2f8b2c3e522f))

### Build and continuous integration

* **deps:** update danysk/build-check-deploy-gradle-action action to v3.5.5 ([5ce10a8](https://github.com/Protelis/ProtelisDoc/commit/5ce10a88c11e4af1d1c397be585e49e5a07c3de0))

## [3.0.64](https://github.com/Protelis/ProtelisDoc/compare/3.0.63...3.0.64) (2024-09-09)

### Dependency updates

* **core-deps:** update dependency gradle to v8.10.1 ([4a0e094](https://github.com/Protelis/ProtelisDoc/commit/4a0e094f8149b66c73525b31723dc78a74d8e34a))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.102 ([e76c4ac](https://github.com/Protelis/ProtelisDoc/commit/e76c4ac5284e377ae9b8b6ec086d4580e4a4196d))

## [3.0.63](https://github.com/Protelis/ProtelisDoc/compare/3.0.62...3.0.63) (2024-09-04)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.66.1 ([a42f569](https://github.com/Protelis/ProtelisDoc/commit/a42f569210f25ff078010316dcffaa3d7394aa01))

## [3.0.62](https://github.com/Protelis/ProtelisDoc/compare/3.0.61...3.0.62) (2024-08-30)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.66.0 ([725ddf3](https://github.com/Protelis/ProtelisDoc/commit/725ddf3cbc9786c0b27f52bca47ce8c955ad2655))
* **deps:** update dependency org.mockito:mockito-core to v5.13.0 ([d543c3a](https://github.com/Protelis/ProtelisDoc/commit/d543c3aa6c270fda2267694e094b037b1c4e7217))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.100 ([80647ed](https://github.com/Protelis/ProtelisDoc/commit/80647edb872318c38d1261f5b70084c808e3db7a))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.101 ([54c2378](https://github.com/Protelis/ProtelisDoc/commit/54c2378a71481276b2182fcf1a299050497fb2dc))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.99 ([dfcfd18](https://github.com/Protelis/ProtelisDoc/commit/dfcfd189ef73814867ab1573d5a08ec42401fa5e))
* **deps:** update node.js to 20.17 ([f5ce685](https://github.com/Protelis/ProtelisDoc/commit/f5ce68547f24db7c1289b366255e4745369ec48c))
* **deps:** update plugin gradlepluginpublish to v1.2.2 ([d6c88e5](https://github.com/Protelis/ProtelisDoc/commit/d6c88e5827de18ff0496390f121f76998e2b5904))
* **deps:** update plugin multijvmtesting to v1.2.5 ([4f0ae46](https://github.com/Protelis/ProtelisDoc/commit/4f0ae4660bffd3e42bf23490f5bebfd35829d5ef))

### Build and continuous integration

* **deps:** update danysk/build-check-deploy-gradle-action action to v3.5.4 ([84e36a3](https://github.com/Protelis/ProtelisDoc/commit/84e36a376a2287ff7064159eb352af453164f719))

## [3.0.61](https://github.com/Protelis/ProtelisDoc/compare/3.0.60...3.0.61) (2024-08-22)

### Dependency updates

* **core-deps:** update dependency org.jetbrains.kotlin:kotlin-compiler-embeddable to v2.0.20 ([83cc94f](https://github.com/Protelis/ProtelisDoc/commit/83cc94f3e34e00961742646002646f144a1d87fe))
* **deps:** update dependency io.github.classgraph:classgraph to v4.8.175 ([667ce6d](https://github.com/Protelis/ProtelisDoc/commit/667ce6d013acca09d00f0a6cb3ae573416c14dea))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.96 ([fe194e4](https://github.com/Protelis/ProtelisDoc/commit/fe194e4b0759f4965b0385f7348811f242494e78))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.97 ([ecc2dcc](https://github.com/Protelis/ProtelisDoc/commit/ecc2dccb1b17c6567d853fdcfafc6f37691881cc))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.98 ([b0258c2](https://github.com/Protelis/ProtelisDoc/commit/b0258c2965cecf3e599de9e80526156dc9cbcc08))
* **deps:** update plugin com.gradle.develocity to v3.18 ([0f039f7](https://github.com/Protelis/ProtelisDoc/commit/0f039f74055921ab924f75c706a01bb88e3d0619))

## [3.0.60](https://github.com/Protelis/ProtelisDoc/compare/3.0.59...3.0.60) (2024-08-14)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.65.2 ([65d970e](https://github.com/Protelis/ProtelisDoc/commit/65d970e3d16f1357376c576e5c30dff5b7cf71f6))
* **deps:** update plugin multijvmtesting to v1.2.4 ([c86b203](https://github.com/Protelis/ProtelisDoc/commit/c86b203915b9ccd9be7ef8ab7211f353faaab87b))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2.0.9 ([350eccc](https://github.com/Protelis/ProtelisDoc/commit/350eccca4b24cbc4b9906bef1705c5ec3dcaed5b))
* **deps:** update plugin publishoncentral to v5.1.6 ([3d632a1](https://github.com/Protelis/ProtelisDoc/commit/3d632a1a9ec766199680481079a2f4d7d7855497))

## [3.0.59](https://github.com/Protelis/ProtelisDoc/compare/3.0.58...3.0.59) (2024-08-14)

### Dependency updates

* **core-deps:** update dependency gradle to v8.10 ([86a77bd](https://github.com/Protelis/ProtelisDoc/commit/86a77bd6cd2f021d5f58fcdf69973b0f37d53ff5))
* **deps:** update plugin multijvmtesting to v1.2.3 ([ffed6d0](https://github.com/Protelis/ProtelisDoc/commit/ffed6d03cb23dde1bc0894272f4528a4e183fc06))

### Build and continuous integration

* **deps:** update danysk/build-check-deploy-gradle-action action to v3.5.3 ([66a4a65](https://github.com/Protelis/ProtelisDoc/commit/66a4a6528d72297f708fb26b888967df01854103))

## [3.0.58](https://github.com/Protelis/ProtelisDoc/compare/3.0.57...3.0.58) (2024-08-06)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.65.1 ([8c70ab6](https://github.com/Protelis/ProtelisDoc/commit/8c70ab6064c067d29c61227dbe6d00361dd20ceb))
* **deps:** update plugin publishoncentral to v5.1.5 ([4ca7790](https://github.com/Protelis/ProtelisDoc/commit/4ca77900034fddb4c8eca0553b58a4107ae279c0))

## [3.0.57](https://github.com/Protelis/ProtelisDoc/compare/3.0.56...3.0.57) (2024-08-06)

### Dependency updates

* **core-deps:** update dependency org.jetbrains.kotlin:kotlin-compiler-embeddable to v2.0.10 ([8ae0d22](https://github.com/Protelis/ProtelisDoc/commit/8ae0d2256d58553636fcfe3eb5f138b60a7c3b2a))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.95 ([5be0b35](https://github.com/Protelis/ProtelisDoc/commit/5be0b35fc34c7e5dc2d7c7544540478d4a295735))

### Build and continuous integration

* **deps:** update danysk/build-check-deploy-gradle-action action to v3.5.2 ([1c71697](https://github.com/Protelis/ProtelisDoc/commit/1c71697ce671a171f67cfee6da9ca9eb583ec02a))

## [3.0.56](https://github.com/Protelis/ProtelisDoc/compare/3.0.55...3.0.56) (2024-07-31)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.65.0 ([ff95189](https://github.com/Protelis/ProtelisDoc/commit/ff95189553c3e402a418755302198862cce60eba))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.94 ([2a9eef7](https://github.com/Protelis/ProtelisDoc/commit/2a9eef778f4f2c9271de3fb80d8ed473ad055bf3))

## [3.0.55](https://github.com/Protelis/ProtelisDoc/compare/3.0.54...3.0.55) (2024-07-31)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.64.3 ([64a134f](https://github.com/Protelis/ProtelisDoc/commit/64a134ffbcfed7251e9823f9288acee10d7fb5f9))

## [3.0.54](https://github.com/Protelis/ProtelisDoc/compare/3.0.53...3.0.54) (2024-07-31)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.64.2 ([65acdf7](https://github.com/Protelis/ProtelisDoc/commit/65acdf7a632eddd5ee5f3d724203f6d7f4a8b094))

### Build and continuous integration

* **deps:** update danysk/build-check-deploy-gradle-action action to v3.5.1 ([cda3c78](https://github.com/Protelis/ProtelisDoc/commit/cda3c78e8af782fde9bbafe7cce5a166b018c5c3))

## [3.0.53](https://github.com/Protelis/ProtelisDoc/compare/3.0.52...3.0.53) (2024-07-30)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.64.1 ([dff13e4](https://github.com/Protelis/ProtelisDoc/commit/dff13e49ae7be994690bbaf89112a027c602d228))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.93 ([4b0a65a](https://github.com/Protelis/ProtelisDoc/commit/4b0a65a80b2c40c334f14eaba1169654468e8d39))
* **deps:** update node.js to 20.16 ([ce692fd](https://github.com/Protelis/ProtelisDoc/commit/ce692fd4b60365cc9959e19dfdd296e0e6448476))

## [3.0.52](https://github.com/Protelis/ProtelisDoc/compare/3.0.51...3.0.52) (2024-07-26)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.64.0 ([a036a2f](https://github.com/Protelis/ProtelisDoc/commit/a036a2f80db7f2629490526bc3ef7e1ce72fda0a))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.92 ([288387d](https://github.com/Protelis/ProtelisDoc/commit/288387df197e73920d959e06e5f33c206e7fc6bd))
* **deps:** update plugin com.gradle.develocity to v3.17.6 ([8788fd9](https://github.com/Protelis/ProtelisDoc/commit/8788fd92bae65568a2266c859a3e7107add7d094))
* **deps:** update plugin multijvmtesting to v1.1.1 ([e435231](https://github.com/Protelis/ProtelisDoc/commit/e4352314d4e972b5bf9a8d7cd33e39c6eca3a360))
* **deps:** update plugin multijvmtesting to v1.2.0 ([8c0a490](https://github.com/Protelis/ProtelisDoc/commit/8c0a4909c771eb4da11fd4f3c8df9e37173d0502))
* **deps:** update plugin multijvmtesting to v1.2.2 ([596eb83](https://github.com/Protelis/ProtelisDoc/commit/596eb83e6a8495648452bdaab79eb1dca11418a9))

### Build and continuous integration

* **deps:** update danysk/build-check-deploy-gradle-action action to v3.5.0 ([ca30ab2](https://github.com/Protelis/ProtelisDoc/commit/ca30ab2a0e9e3d166e862dff0311bbee8eab1545))

## [3.0.51](https://github.com/Protelis/ProtelisDoc/compare/3.0.50...3.0.51) (2024-07-18)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.63.0 ([767a411](https://github.com/Protelis/ProtelisDoc/commit/767a411ab4a9a20ca516c9882ba724719f893f62))
* **deps:** update plugin publishoncentral to v5.1.4 ([e220807](https://github.com/Protelis/ProtelisDoc/commit/e220807542d60844d05f32f3b1154de2d6c72674))

### Build and continuous integration

* **deps:** update danysk/build-check-deploy-gradle-action action to v3.4.0 ([4b8cadf](https://github.com/Protelis/ProtelisDoc/commit/4b8cadf0e9e3b253e962defe71113f9799ef6d8c))

## [3.0.50](https://github.com/Protelis/ProtelisDoc/compare/3.0.49...3.0.50) (2024-07-17)

### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.62.4 ([692fa73](https://github.com/Protelis/ProtelisDoc/commit/692fa736969ca855c5e74295117b8731343c3646))
* **deps:** update plugin multijvmtesting to v1.1.0 ([8b4f75e](https://github.com/Protelis/ProtelisDoc/commit/8b4f75ea1bf58cbf35bf84edb293a0ec695d8b45))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2.0.8 ([53074f9](https://github.com/Protelis/ProtelisDoc/commit/53074f97e8ed28b99c9a6048dcdca2b5734d4063))

### Build and continuous integration

* **deps:** update danysk/build-check-deploy-gradle-action action to v3.2.0 ([b797945](https://github.com/Protelis/ProtelisDoc/commit/b7979457c8468a2dfe254b2173a07a0026df98b8))
* **deps:** update danysk/build-check-deploy-gradle-action action to v3.3.0 ([035384f](https://github.com/Protelis/ProtelisDoc/commit/035384fc2a3ee0096626f6df46b80a980802bfb5))

## [3.0.49](https://github.com/Protelis/ProtelisDoc/compare/3.0.48...3.0.49) (2024-07-16)

### Dependency updates

* **core-deps:** update dependency gradle to v8.9 ([f7e6046](https://github.com/Protelis/ProtelisDoc/commit/f7e604659b382dd537880d1bd1d87906725198d3))
* **deps:** update dependency io.github.classgraph:classgraph to v4.8.174 ([9fe99ac](https://github.com/Protelis/ProtelisDoc/commit/9fe99ac86bcd307458a7cef8b6ed746e8506db6c))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.86 ([e0fa640](https://github.com/Protelis/ProtelisDoc/commit/e0fa64049af62a42543125ae2d0471f62b7f7348))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.87 ([9a23d04](https://github.com/Protelis/ProtelisDoc/commit/9a23d040ebc67f035aa18f1556e7f60789b3c0cd))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.91 ([f91dba1](https://github.com/Protelis/ProtelisDoc/commit/f91dba1138e3b5d15be4479deb7f8768e78162df))
* **deps:** update kotest to v5.9.1 ([893c902](https://github.com/Protelis/ProtelisDoc/commit/893c9025b2f84e1ddb161dc0823fef64c05ac751))
* **deps:** update node.js to 20.15 ([45c8ecf](https://github.com/Protelis/ProtelisDoc/commit/45c8ecff2b6761c8a864ff42fa4b4eae01952dd8))
* **deps:** update plugin com.gradle.develocity to v3.17.5 ([927d11c](https://github.com/Protelis/ProtelisDoc/commit/927d11c6dd492b2eb7f2762d5391a924255d3c76))
* **deps:** update plugin multijvmtesting to v1 ([0092b4c](https://github.com/Protelis/ProtelisDoc/commit/0092b4c3301eece86820aab21984a8138132ad46))
* **deps:** update plugin tasktree to v4 ([8eb77ae](https://github.com/Protelis/ProtelisDoc/commit/8eb77aeac4141fb35263f88955024abd0400bc2e))

### Build and continuous integration

* **deps:** update actions/checkout action to v4.1.7 ([d0db1f1](https://github.com/Protelis/ProtelisDoc/commit/d0db1f1b65a6d959a8f989f6c3eccc7fd4209b34))
* **deps:** update danysk/action-checkout action to v0.2.19 ([0001ddc](https://github.com/Protelis/ProtelisDoc/commit/0001ddcd26cb5d6fec0ddf8daa28d3da539c52d3))
* **deps:** update danysk/build-check-deploy-gradle-action action to v2.4.21 ([8774953](https://github.com/Protelis/ProtelisDoc/commit/877495367c27cd2290c0b43a5b03ecde032b08a0))
* **deps:** update danysk/build-check-deploy-gradle-action action to v2.4.22 ([915209d](https://github.com/Protelis/ProtelisDoc/commit/915209d33f6e8e47f889e16ebd7aaf8ddf54756d))
* **deps:** update danysk/build-check-deploy-gradle-action action to v2.4.24 ([096d80a](https://github.com/Protelis/ProtelisDoc/commit/096d80ae33ad1ad3bf0ac96ff648e617155cafce))
* **deps:** update danysk/build-check-deploy-gradle-action action to v3 ([a3bcb5e](https://github.com/Protelis/ProtelisDoc/commit/a3bcb5e805aca6a7c246a048bf1f3b5c47bfcd1d))
* **deps:** update danysk/build-check-deploy-gradle-action action to v3.1.0 ([29b1bc3](https://github.com/Protelis/ProtelisDoc/commit/29b1bc33291a386642559ac56494e87b553d9f33))
* **deps:** update danysk/build-check-deploy-gradle-action action to v3.1.1 ([41d9bce](https://github.com/Protelis/ProtelisDoc/commit/41d9bcea75b6fb20bff7de2fedb9e70e58bc20aa))
* do not use multiJvm inside tests (as they are already executed using multiJvm externally) ([1abbec5](https://github.com/Protelis/ProtelisDoc/commit/1abbec5534199eb74de45cc2e11d40f68624a7fb))
* install the version of node from the package.json ([1198281](https://github.com/Protelis/ProtelisDoc/commit/1198281aff9c42fc4e38118a142f8cd7cbd36832))
* **release:** switch to a ECMA6-compliant semantic release configuration ([9b204a5](https://github.com/Protelis/ProtelisDoc/commit/9b204a5e329731c10217939645a62f926be52462))
* switch to the new Central authentication system ([995fd22](https://github.com/Protelis/ProtelisDoc/commit/995fd22b0d9bae61ea32672ac85eb5372f6d8279))
* use the codecov token ([b28db71](https://github.com/Protelis/ProtelisDoc/commit/b28db7177f790985a09590cf5406a7e52b2ce528))

## [3.0.48](https://github.com/Protelis/ProtelisDoc/compare/3.0.47...3.0.48) (2024-06-06)


### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.62.3 ([93e5471](https://github.com/Protelis/ProtelisDoc/commit/93e54719a67a733033d2cdf30e989b34bc0cea0d))
* **deps:** update dependency io.github.classgraph:classgraph to v4.8.173 ([f08ed46](https://github.com/Protelis/ProtelisDoc/commit/f08ed46ce96fa984e1c59a9c9353e8e55c2eeea5))
* **deps:** update plugin publishoncentral to v5.1.3 ([7ce9607](https://github.com/Protelis/ProtelisDoc/commit/7ce9607720e5353b8540c2c5b1c2e4710275db78))

## [3.0.47](https://github.com/Protelis/ProtelisDoc/compare/3.0.46...3.0.47) (2024-06-03)


### Dependency updates

* **core-deps:** update dependency org.jetbrains.kotlin.jvm to v2 ([ab63373](https://github.com/Protelis/ProtelisDoc/commit/ab63373b94db71cc86aa4432e9133a784752b7fd))
* **deps:** switch to develocity ([c6fa657](https://github.com/Protelis/ProtelisDoc/commit/c6fa657ee93d8daa0045a7982682aef1bf43856e))
* **deps:** update plugin publishoncentral to v5.1.2 ([ca784b4](https://github.com/Protelis/ProtelisDoc/commit/ca784b49b9bfc20f80c09732ba3e30177321a8cc))


### General maintenance

* ignore `.kotlin/` ([fab49b7](https://github.com/Protelis/ProtelisDoc/commit/fab49b70ba0db76340ddf9db4c1dcf80c49c2260))


### Style improvements

* rewrite `tailrec` function to work around https://youtrack.jetbrains.com/issue/KT-31391/ ([d66dfdf](https://github.com/Protelis/ProtelisDoc/commit/d66dfdf36099dbafdd81307af8218b0a918b17ee))

## [3.0.46](https://github.com/Protelis/ProtelisDoc/compare/3.0.45...3.0.46) (2024-06-01)


### Dependency updates

* **core-deps:** update dependency gradle to v8.8 ([d8d0e5d](https://github.com/Protelis/ProtelisDoc/commit/d8d0e5d2e01c70eb7c2d1af95069efe532329008))
* **deps:** update plugin gitsemver to v3.1.7 ([5a711d0](https://github.com/Protelis/ProtelisDoc/commit/5a711d02375f38af34d35acb33e1d859c34a1da3))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2.0.7 ([caabc22](https://github.com/Protelis/ProtelisDoc/commit/caabc22cf22c7a3059ee8004f8621c8baa9b892e))

## [3.0.45](https://github.com/Protelis/ProtelisDoc/compare/3.0.44...3.0.45) (2024-06-01)


### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.62.1 ([94fd300](https://github.com/Protelis/ProtelisDoc/commit/94fd300e32d65f27275596033a422b9f24c1a30f))
* **deps:** update dependency org.mockito:mockito-core to v5.12.0 ([d1cb9bf](https://github.com/Protelis/ProtelisDoc/commit/d1cb9bfedf4bfdd756afcf348f96e7896eed330c))
* **deps:** update kotest to v5.9.0 ([35cb591](https://github.com/Protelis/ProtelisDoc/commit/35cb59130b4161d797da87062310f9380d891de2))
* **deps:** update node.js to 20.13 ([9b47e14](https://github.com/Protelis/ProtelisDoc/commit/9b47e14ee050343b3d59fd7f5756ff887aaf29f4))
* **deps:** update node.js to 20.14 ([9aaa241](https://github.com/Protelis/ProtelisDoc/commit/9aaa241a3e5f4a730b04892080191e826eb1d82b))
* **deps:** update plugin com.gradle.enterprise to v3.17.3 ([84fa8b7](https://github.com/Protelis/ProtelisDoc/commit/84fa8b7ea40640682090a400c5fe7b637cde99e7))
* **deps:** update plugin com.gradle.enterprise to v3.17.4 ([5ebf302](https://github.com/Protelis/ProtelisDoc/commit/5ebf30245d4059a73f5b2d91ae6ad0aee13b6b6f))
* **deps:** update plugin gitsemver to v3.1.6 ([0fec7c1](https://github.com/Protelis/ProtelisDoc/commit/0fec7c1317e2535c70397ec2f5ff861f519a27c2))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2.0.6 ([313c6af](https://github.com/Protelis/ProtelisDoc/commit/313c6af63642d46344842b29213efc92fca1d5b8))


### Build and continuous integration

* **deps:** update actions/checkout action to v4.1.5 ([4fe3a44](https://github.com/Protelis/ProtelisDoc/commit/4fe3a444c78bd55d1506eda0a3353300bd3de8c2))
* **deps:** update actions/checkout action to v4.1.6 ([0b88ce7](https://github.com/Protelis/ProtelisDoc/commit/0b88ce765393abd2377462fc0bbd61ea3fd9194c))
* **deps:** update danysk/action-checkout action to v0.2.17 ([4d68f76](https://github.com/Protelis/ProtelisDoc/commit/4d68f76c9cdc2cc14710b006efccbaf2624205c4))
* **deps:** update danysk/action-checkout action to v0.2.18 ([2527122](https://github.com/Protelis/ProtelisDoc/commit/25271225c90f32923e97f04386c2cb35b20a2e1f))
* **deps:** update danysk/build-check-deploy-gradle-action action to v2.4.19 ([2d6f1b9](https://github.com/Protelis/ProtelisDoc/commit/2d6f1b9f25b4ac596b9bd1f34fcf975d735db9ed))
* **deps:** update danysk/build-check-deploy-gradle-action action to v2.4.20 ([238987e](https://github.com/Protelis/ProtelisDoc/commit/238987ee86e3779205ae935f2996584c59e9d5d6))

## [3.0.44](https://github.com/Protelis/ProtelisDoc/compare/3.0.43...3.0.44) (2024-05-07)


### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.62.0 ([0174b86](https://github.com/Protelis/ProtelisDoc/commit/0174b863327b5436b2ac927111c5358af6b4e0e4))
* **deps:** update plugin gitsemver to v3.1.5 ([2c3b198](https://github.com/Protelis/ProtelisDoc/commit/2c3b1984ef91341f733d3990789068321be59122))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2.0.5 ([4f132da](https://github.com/Protelis/ProtelisDoc/commit/4f132daab63c4b29449ea6b45ca617d5688aa6f6))
* **deps:** update plugin publishoncentral to v5.1.1 ([fb050ac](https://github.com/Protelis/ProtelisDoc/commit/fb050ac70f81212f7818b18e4b268a92b2b61ef7))

## [3.0.43](https://github.com/Protelis/ProtelisDoc/compare/3.0.42...3.0.43) (2024-05-07)


### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.61.1 ([54958a7](https://github.com/Protelis/ProtelisDoc/commit/54958a716b181a1fee065efe07b5e0d9b79d8f43))

## [3.0.42](https://github.com/Protelis/ProtelisDoc/compare/3.0.41...3.0.42) (2024-05-07)


### Dependency updates

* **core-deps:** update dependency org.jetbrains.kotlin:kotlin-compiler-embeddable to v1.9.24 ([340d2ba](https://github.com/Protelis/ProtelisDoc/commit/340d2ba3ac5050dfd02b9687e5b5822946b468d6))
* **deps:** update dependency io.github.classgraph:classgraph to v4.8.170 ([8d90bbe](https://github.com/Protelis/ProtelisDoc/commit/8d90bbe952688060d0d11a06b84398b2117bdae6))
* **deps:** update dependency io.github.classgraph:classgraph to v4.8.171 ([97d971a](https://github.com/Protelis/ProtelisDoc/commit/97d971afa729fba88c7b88748f6f9fee70fffd42))
* **deps:** update dependency io.github.classgraph:classgraph to v4.8.172 ([0775525](https://github.com/Protelis/ProtelisDoc/commit/07755258b13b813f6c54e4d0309a8fbdcc79bd09))
* **deps:** update node.js to 20.12 ([36ae8b4](https://github.com/Protelis/ProtelisDoc/commit/36ae8b4ac39f8ff6721f3616b3c56b4c7761820f))
* **deps:** update plugin com.gradle.enterprise to v3.17 ([f06ef3d](https://github.com/Protelis/ProtelisDoc/commit/f06ef3df9244bf76fcf9e38620d4a3caa5c5c6bf))
* **deps:** update plugin com.gradle.enterprise to v3.17.1 ([50dd8a2](https://github.com/Protelis/ProtelisDoc/commit/50dd8a265a6fb363885bc1d4a3aec49b86d9e0e5))
* **deps:** update plugin com.gradle.enterprise to v3.17.2 ([692c55d](https://github.com/Protelis/ProtelisDoc/commit/692c55d1887d620a61c424114f7172799ba2fc33))
* **deps:** update plugin publishoncentral to v5.1.0 ([129ea17](https://github.com/Protelis/ProtelisDoc/commit/129ea17131e55b564ecbd2587a4257648784c3c4))
* **deps:** update plugin tasktree to v3 ([7cfc18b](https://github.com/Protelis/ProtelisDoc/commit/7cfc18b94e07f1c02dd9fa71d205dc1cd14c2e76))


### Build and continuous integration

* **deps:** update actions/checkout action to v4.1.3 ([76fa883](https://github.com/Protelis/ProtelisDoc/commit/76fa883001a51e0da1a670d3ce7909bfc73ab013))
* **deps:** update actions/checkout action to v4.1.4 ([609d488](https://github.com/Protelis/ProtelisDoc/commit/609d488519bda8f3b9a6a156849826b2b2def5da))
* **deps:** update danysk/action-checkout action to v0.2.15 ([d77d99b](https://github.com/Protelis/ProtelisDoc/commit/d77d99b3f48ff098780afdf06cad58760a55ce63))
* **deps:** update danysk/action-checkout action to v0.2.16 ([7681475](https://github.com/Protelis/ProtelisDoc/commit/7681475e61da22dfbd8a2819c8f29fbf8fdc145d))
* **deps:** update danysk/build-check-deploy-gradle-action action to v2.4.11 ([f60ecd8](https://github.com/Protelis/ProtelisDoc/commit/f60ecd845606c9eeb5076f3ca3a8699766bff833))
* **deps:** update danysk/build-check-deploy-gradle-action action to v2.4.12 ([8f0d461](https://github.com/Protelis/ProtelisDoc/commit/8f0d461a970c432cfc12d1a37ea34a7bdab72c2f))
* **deps:** update danysk/build-check-deploy-gradle-action action to v2.4.13 ([8fea332](https://github.com/Protelis/ProtelisDoc/commit/8fea33233bbe2e68577e1ba192a188b16d0fd187))
* **deps:** update danysk/build-check-deploy-gradle-action action to v2.4.14 ([02d1026](https://github.com/Protelis/ProtelisDoc/commit/02d1026924980f079a672ebbed03172327a0d978))
* **deps:** update danysk/build-check-deploy-gradle-action action to v2.4.15 ([3c687a4](https://github.com/Protelis/ProtelisDoc/commit/3c687a4ebaa5ac51783a79a291cef055d76dcdc8))
* **deps:** update danysk/build-check-deploy-gradle-action action to v2.4.16 ([8e19b82](https://github.com/Protelis/ProtelisDoc/commit/8e19b82e71bdce9070d0d851de04b1e377d131de))
* **deps:** update danysk/build-check-deploy-gradle-action action to v2.4.17 ([8de502f](https://github.com/Protelis/ProtelisDoc/commit/8de502fe911517f32a4c00f517ec4f3893bef992))
* **deps:** update danysk/build-check-deploy-gradle-action action to v2.4.18 ([071e868](https://github.com/Protelis/ProtelisDoc/commit/071e868d79f994cd19117e1d99b9ff0ef9f027cb))
* **deps:** update dependency macos github actions runner to v13 ([0dcf9a2](https://github.com/Protelis/ProtelisDoc/commit/0dcf9a220293c9de791511b4bc91beac774b5fa0))
* **deps:** update dependency macos github actions runner to v14 ([1069860](https://github.com/Protelis/ProtelisDoc/commit/1069860052e2e928e362be2d0830e400ef3a0804))

## [3.0.41](https://github.com/Protelis/ProtelisDoc/compare/3.0.40...3.0.41) (2024-03-25)


### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.61.0 ([76a11c9](https://github.com/Protelis/ProtelisDoc/commit/76a11c927445d7882cad2076e00b831d21da0414))

## [3.0.40](https://github.com/Protelis/ProtelisDoc/compare/3.0.39...3.0.40) (2024-03-22)


### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.60.4 ([790709c](https://github.com/Protelis/ProtelisDoc/commit/790709c94ce1f815f99961778c8e05055024a49f))
* **deps:** update plugin gitsemver to v3.1.4 ([fda2b07](https://github.com/Protelis/ProtelisDoc/commit/fda2b0722630d8ba8e4cf57e730c5373ded0e063))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2.0.4 ([99e4457](https://github.com/Protelis/ProtelisDoc/commit/99e4457d50135be9bb61004df04f0660939f7f77))
* **deps:** update plugin publishoncentral to v5.0.26 ([9e0c298](https://github.com/Protelis/ProtelisDoc/commit/9e0c2981e341d068597c32d715c3805f52ae14f7))

## [3.0.39](https://github.com/Protelis/ProtelisDoc/compare/3.0.38...3.0.39) (2024-03-22)


### Dependency updates

* **core-deps:** update dependency gradle to v8.7 ([0ffc597](https://github.com/Protelis/ProtelisDoc/commit/0ffc597b69c20886f60b15b2faf17681651039b0))
* **deps:** update dependency io.github.classgraph:classgraph to v4.8.168 ([1f3ec43](https://github.com/Protelis/ProtelisDoc/commit/1f3ec439baa6f4fbe2006a21ba70fe3e4c40c50b))
* **deps:** update kotest to v5.8.1 ([8608009](https://github.com/Protelis/ProtelisDoc/commit/8608009c428186a9ffa7e269a7ef43becac7cdcf))
* **deps:** update plugin gitsemver to v3.1.3 ([9daea1d](https://github.com/Protelis/ProtelisDoc/commit/9daea1d7a35e69062d555e07f5215449bd1e64a4))


### Build and continuous integration

* **deps:** update danysk/build-check-deploy-gradle-action action to v2.4.10 ([67e6918](https://github.com/Protelis/ProtelisDoc/commit/67e6918e9bc66538568f8e0ca8a3f0526a97665f))
* **deps:** update danysk/build-check-deploy-gradle-action action to v2.4.7 ([dc7edf7](https://github.com/Protelis/ProtelisDoc/commit/dc7edf71b34e34749ba26fe8103c0f15e2f0f48c))
* **deps:** update danysk/build-check-deploy-gradle-action action to v2.4.8 ([67a38ce](https://github.com/Protelis/ProtelisDoc/commit/67a38ce7f1caf918d3933d8ffc73c6d0a1030696))
* **deps:** update danysk/build-check-deploy-gradle-action action to v2.4.9 ([ee37197](https://github.com/Protelis/ProtelisDoc/commit/ee3719775a08601de89e6a604f955fc9bbb0dd12))

## [3.0.38](https://github.com/Protelis/ProtelisDoc/compare/3.0.37...3.0.38) (2024-03-07)


### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.60.3 ([0dac1b0](https://github.com/Protelis/ProtelisDoc/commit/0dac1b07c8ff3de42ea9d04efe9061cafa54dff4))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2.0.3 ([10479bd](https://github.com/Protelis/ProtelisDoc/commit/10479bd97e9154c932d723b222c60c5802b9ed95))
* **deps:** update plugin publishoncentral to v5.0.25 ([4eda41d](https://github.com/Protelis/ProtelisDoc/commit/4eda41d187a8a9b8144fe2e0f54e33b6bc99d40d))

## [3.0.37](https://github.com/Protelis/ProtelisDoc/compare/3.0.36...3.0.37) (2024-03-07)


### Dependency updates

* **core-deps:** update dependency org.jetbrains.kotlin.jvm to v1.9.23 ([8ba2f13](https://github.com/Protelis/ProtelisDoc/commit/8ba2f139e9feb1c8df6e395b815975363254531f))
* **deps:** update dependency io.github.classgraph:classgraph to v4.8.166 ([d4576e2](https://github.com/Protelis/ProtelisDoc/commit/d4576e2dac7960df682f843977252133e1e0a455))
* **deps:** update dependency io.github.classgraph:classgraph to v4.8.167 ([19f1bd5](https://github.com/Protelis/ProtelisDoc/commit/19f1bd5328da323134f7a9fd444024bdbf49bfcd))

## [3.0.36](https://github.com/Protelis/ProtelisDoc/compare/3.0.35...3.0.36) (2024-03-04)


### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.60.2 ([e79317f](https://github.com/Protelis/ProtelisDoc/commit/e79317f59ef7c764427023b0610689b3cfd1c7b3))
* **deps:** update plugin publishoncentral to v5.0.24 ([d6c8639](https://github.com/Protelis/ProtelisDoc/commit/d6c8639e891ef21738d1a72196477ea6fc90f0e1))

## [3.0.35](https://github.com/Protelis/ProtelisDoc/compare/3.0.34...3.0.35) (2024-03-04)


### Dependency updates

* **core-deps:** update dokka to v1.9.20 ([893c455](https://github.com/Protelis/ProtelisDoc/commit/893c4553931ee804286457e94aae7ee166e45bbd))
* **deps:** update dependency org.mockito:mockito-core to v5.11.0 ([3809cd2](https://github.com/Protelis/ProtelisDoc/commit/3809cd262e787041dbb0ce26f7edf7b62547454f))
* **deps:** update plugin gitsemver to v3.1.2 ([bbf2b8a](https://github.com/Protelis/ProtelisDoc/commit/bbf2b8ac0c1bd57df0f9446185b9dce3463fc957))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2.0.2 ([8ca7f3f](https://github.com/Protelis/ProtelisDoc/commit/8ca7f3f3c9d499964b1817bfe72a2317c03851ad))


### Build and continuous integration

* **deps:** update danysk/build-check-deploy-gradle-action action to v2.4.0 ([664f06c](https://github.com/Protelis/ProtelisDoc/commit/664f06c8c96ecb28a35de139b49e8f3f66abd7d1))
* **deps:** update danysk/build-check-deploy-gradle-action action to v2.4.1 ([0dbcdd9](https://github.com/Protelis/ProtelisDoc/commit/0dbcdd9ea2270552d8d0d3ef0e475384cf8cff76))
* **deps:** update danysk/build-check-deploy-gradle-action action to v2.4.2 ([69001f1](https://github.com/Protelis/ProtelisDoc/commit/69001f1dce982f0537686afe9a6a20f9c3800881))
* **deps:** update danysk/build-check-deploy-gradle-action action to v2.4.3 ([429ac38](https://github.com/Protelis/ProtelisDoc/commit/429ac387a8b3027cd45433f39a2d67236ddb008d))
* **deps:** update danysk/build-check-deploy-gradle-action action to v2.4.6 ([381ef39](https://github.com/Protelis/ProtelisDoc/commit/381ef3958f5e8c305a36853efcd46503ef61d997))

## [3.0.34](https://github.com/Protelis/ProtelisDoc/compare/3.0.33...3.0.34) (2024-02-09)


### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.60.1 ([b7550d4](https://github.com/Protelis/ProtelisDoc/commit/b7550d4ba020d82ddc141358b3386b9ad052da4d))
* **deps:** update plugin gitsemver to v3.1.1 ([da5d8d7](https://github.com/Protelis/ProtelisDoc/commit/da5d8d715b3c202ac6bbdb8bad4881019ce0d94a))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2.0.1 ([d95480f](https://github.com/Protelis/ProtelisDoc/commit/d95480f809d65f10f094e7fe849b9199f51f85be))

## [3.0.33](https://github.com/Protelis/ProtelisDoc/compare/3.0.32...3.0.33) (2024-02-03)


### Dependency updates

* **core-deps:** update dependency gradle to v8.6 ([a9cd8cd](https://github.com/Protelis/ProtelisDoc/commit/a9cd8cd300cced74ebb45911829b517e426fa17f))
* **deps:** update plugin publishoncentral to v5.0.23 ([f8c89c5](https://github.com/Protelis/ProtelisDoc/commit/f8c89c5f8d9854be47c171d975180f7069ac9bdb))

## [3.0.32](https://github.com/Protelis/ProtelisDoc/compare/3.0.31...3.0.32) (2024-02-02)


### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.59.1 ([4f67e11](https://github.com/Protelis/ProtelisDoc/commit/4f67e1182b7cb876ea81952a3e9699b9579b669c))
* **deps:** update plugin com.gradle.enterprise to v3.16.2 ([d065cc4](https://github.com/Protelis/ProtelisDoc/commit/d065cc48bb31125c3c5624af8c5ec13a187aa127))
* **deps:** update plugin multijvmtesting to v0.5.8 ([cd329ab](https://github.com/Protelis/ProtelisDoc/commit/cd329ab164507f4a4883f6fe760aa9cca77d1319))


### Build and continuous integration

* **deps:** update danysk/build-check-deploy-gradle-action action to v2.2.17 ([ace93e2](https://github.com/Protelis/ProtelisDoc/commit/ace93e2afa0708036acd04bb4828507e8388107d))
* **deps:** update danysk/build-check-deploy-gradle-action action to v2.2.18 ([572ecec](https://github.com/Protelis/ProtelisDoc/commit/572ecec01aa7ce56ab057332c5b91215e94d9ce5))
* **deps:** update danysk/build-check-deploy-gradle-action action to v2.2.19 ([559d395](https://github.com/Protelis/ProtelisDoc/commit/559d39574fc9af1b3bc5273d1944e645f85c99fa))
* **deps:** update danysk/build-check-deploy-gradle-action action to v2.2.20 ([f1a77d0](https://github.com/Protelis/ProtelisDoc/commit/f1a77d0486def3db689e037f76034f78426eac7b))

## [3.0.31](https://github.com/Protelis/ProtelisDoc/compare/3.0.30...3.0.31) (2024-01-31)


### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.59.0 ([bfc9210](https://github.com/Protelis/ProtelisDoc/commit/bfc9210f81986708d90f8c04c3792f4d25eb83ee))
* **deps:** update dependency org.mockito:mockito-core to v5.10.0 ([f45fb43](https://github.com/Protelis/ProtelisDoc/commit/f45fb43dd523f4fe0ba03e48e84bcbc8487109d9))
* **deps:** update dependency org.mockito:mockito-core to v5.9.0 ([150b5b6](https://github.com/Protelis/ProtelisDoc/commit/150b5b6a8faad097d0c294dd08849fb8251f7625))
* **deps:** update plugin gitsemver to v3 ([9ebbfc5](https://github.com/Protelis/ProtelisDoc/commit/9ebbfc5c8ddc6ab912ada5279d267202bfc45a63))
* **deps:** update plugin gitsemver to v3.1.0 ([d08fb8b](https://github.com/Protelis/ProtelisDoc/commit/d08fb8bcba52e81998d01aefd02e8522e86bc05c))
* **deps:** update plugin org.gradle.toolchains.foojay-resolver-convention to v0.8.0 ([c749888](https://github.com/Protelis/ProtelisDoc/commit/c749888e3db61e0d15214aeb60aec43eca0da9fb))


### Build and continuous integration

* **deps:** update danysk/build-check-deploy-gradle-action action to v2.2.13 ([4a643dc](https://github.com/Protelis/ProtelisDoc/commit/4a643dcbdbb5e50875c7a88d76ad72b5bba4624c))
* **deps:** update danysk/build-check-deploy-gradle-action action to v2.2.14 ([ea230f1](https://github.com/Protelis/ProtelisDoc/commit/ea230f1daac1a03cb13e58701904e431a2963010))
* **deps:** update danysk/build-check-deploy-gradle-action action to v2.2.15 ([bbfc4f2](https://github.com/Protelis/ProtelisDoc/commit/bbfc4f2803020c577a307f06bfa7a1c523c8973f))
* **deps:** update danysk/build-check-deploy-gradle-action action to v2.2.16 ([0117225](https://github.com/Protelis/ProtelisDoc/commit/0117225d102129dc8677586ac954980a6b17f9d3))

## [3.0.30](https://github.com/Protelis/ProtelisDoc/compare/3.0.29...3.0.30) (2024-01-10)


### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.58.0 ([1a83490](https://github.com/Protelis/ProtelisDoc/commit/1a83490b9109865d124761d35e92c7b0dd38ad02))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.85 ([6723cec](https://github.com/Protelis/ProtelisDoc/commit/6723ceca25713fa8a3dc504a162a33420a408c5e))
* **deps:** update node.js to 20.11 ([40f258f](https://github.com/Protelis/ProtelisDoc/commit/40f258f1a6900f72b23566705d0c58585ab982b3))
* **deps:** update plugin gitsemver to v2.0.5 ([dc9ecb8](https://github.com/Protelis/ProtelisDoc/commit/dc9ecb87e1d31cfd71c1b31eda162b49dc1461f4))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v1.1.17 ([42b229d](https://github.com/Protelis/ProtelisDoc/commit/42b229da7ed3274db02f361a18a1a33c322afca5))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v2 ([2a1ddf7](https://github.com/Protelis/ProtelisDoc/commit/2a1ddf7fc80aed1b6818cae51afc1db2b0372a43))
* **deps:** update plugin publishoncentral to v5.0.22 ([a433c59](https://github.com/Protelis/ProtelisDoc/commit/a433c59fc05a04b108cdd09fcf54cf2a45b66eba))

## [3.0.29](https://github.com/Protelis/ProtelisDoc/compare/3.0.28...3.0.29) (2023-12-21)


### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.57.1 ([492d281](https://github.com/Protelis/ProtelisDoc/commit/492d2818da035a18a0b5792bfddb15e3174b2dca))

## [3.0.28](https://github.com/Protelis/ProtelisDoc/compare/3.0.27...3.0.28) (2023-12-21)


### Dependency updates

* **core-deps:** update dependency org.jetbrains.kotlin.jvm to v1.9.22 ([5b7f8a7](https://github.com/Protelis/ProtelisDoc/commit/5b7f8a728ba8b0f3437fab11e3c1d691fca0dc30))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.81 ([638b6df](https://github.com/Protelis/ProtelisDoc/commit/638b6dffa67614e6ea3b76176e9e381f765a18b0))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.83 ([949c875](https://github.com/Protelis/ProtelisDoc/commit/949c87508624307e0798638f8d02f152b9be3094))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.84 ([6baa836](https://github.com/Protelis/ProtelisDoc/commit/6baa836334e6aa4217a1bcfd12bf138e4e6166a8))
* **deps:** update plugin com.gradle.enterprise to v3.16.1 ([f59caf7](https://github.com/Protelis/ProtelisDoc/commit/f59caf79c14a4c9c47913b39788ec3f89307ac76))

## [3.0.27](https://github.com/Protelis/ProtelisDoc/compare/3.0.26...3.0.27) (2023-12-11)


### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.57.0 ([9e23012](https://github.com/Protelis/ProtelisDoc/commit/9e230121da4271fd3381c4b4423bb9ceb00ccc3a))
* **deps:** update dependency org.mockito:mockito-core to v5.8.0 ([5be6b02](https://github.com/Protelis/ProtelisDoc/commit/5be6b02173184449fb279f2c6e3e4d34ffc082e8))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.79 ([a843b17](https://github.com/Protelis/ProtelisDoc/commit/a843b17af52349cf4c9b55428f7c4d1a438c4040))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.80 ([3d3d59a](https://github.com/Protelis/ProtelisDoc/commit/3d3d59a90a9d0ad9cff866e923a12006d4334a0b))
* **deps:** update plugin com.gradle.enterprise to v3.16 ([e316ef5](https://github.com/Protelis/ProtelisDoc/commit/e316ef56eeff10a9051125405e339917d233d899))

## [3.0.26](https://github.com/Protelis/ProtelisDoc/compare/3.0.25...3.0.26) (2023-12-02)


### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.56.0 ([d046fe5](https://github.com/Protelis/ProtelisDoc/commit/d046fe5db166133d72311826e6ddb7978dbf1827))
* **deps:** update plugin gitsemver to v2.0.4 ([1d40b28](https://github.com/Protelis/ProtelisDoc/commit/1d40b28a8c63123fe9526ddf959aaffb1a5ce5ab))


### Build and continuous integration

* **deps:** update danysk/build-check-deploy-gradle-action action to v2.2.12 ([933774a](https://github.com/Protelis/ProtelisDoc/commit/933774a25c08ce5a9f18e1c46827c66e627a3218))

## [3.0.25](https://github.com/Protelis/ProtelisDoc/compare/3.0.24...3.0.25) (2023-11-29)


### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.55.2 ([9e2738a](https://github.com/Protelis/ProtelisDoc/commit/9e2738a2bdf742f6e3d29b17e3f60e40c89780a4))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v1.1.16 ([c0e3669](https://github.com/Protelis/ProtelisDoc/commit/c0e3669624b5b876fe47ad4fcdf9a8fe6dc4ce51))

## [3.0.24](https://github.com/Protelis/ProtelisDoc/compare/3.0.23...3.0.24) (2023-11-29)


### Dependency updates

* **core-deps:** update dependency gradle to v8.5 ([94a1c97](https://github.com/Protelis/ProtelisDoc/commit/94a1c97a6b40b3c85351d64a079313645be4131b))
* **deps:** update plugin multijvmtesting to v0.5.7 ([19fcb1c](https://github.com/Protelis/ProtelisDoc/commit/19fcb1c79fda374e8532b392a5840a71de11a57d))

## [3.0.23](https://github.com/Protelis/ProtelisDoc/compare/3.0.22...3.0.23) (2023-11-26)


### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.55.1 ([ee780d8](https://github.com/Protelis/ProtelisDoc/commit/ee780d80dc9da1051e56a6caeeff48edadf676e4))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.78 ([2d19ce7](https://github.com/Protelis/ProtelisDoc/commit/2d19ce7aaa1dd3dc7e5fba9ff35744aeaa466458))

## [3.0.22](https://github.com/Protelis/ProtelisDoc/compare/3.0.21...3.0.22) (2023-11-23)


### Dependency updates

* **core-deps:** update plugin kotlin-qa to v0.54.1 ([3e4b2c9](https://github.com/Protelis/ProtelisDoc/commit/3e4b2c955b6457fb9eef424a33c8fc9eefe7ddde))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v1.1.15 ([9f533e3](https://github.com/Protelis/ProtelisDoc/commit/9f533e313ea99cc1602a07649070364c24465925))

## [3.0.21](https://github.com/Protelis/ProtelisDoc/compare/3.0.20...3.0.21) (2023-11-23)


### Dependency updates

* **core-deps:** update dependency org.jetbrains.kotlin:kotlin-compiler-embeddable to v1.9.21 ([654aac8](https://github.com/Protelis/ProtelisDoc/commit/654aac83dc994b14c9fe9cfefce36a0be06eb75c))
* **deps:** update dependency io.github.classgraph:classgraph to v4.8.165 ([d03f448](https://github.com/Protelis/ProtelisDoc/commit/d03f448fdceec19a19767e4a311aeaff9ea23e7e))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.72 ([b8be065](https://github.com/Protelis/ProtelisDoc/commit/b8be0658bab1a8e95cbea411d31ef05ee5c29154))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.73 ([0065a01](https://github.com/Protelis/ProtelisDoc/commit/0065a011564969ef793a16365d12632178f73b94))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.74 ([e23f0cc](https://github.com/Protelis/ProtelisDoc/commit/e23f0cc37cd6cdb4d19def720f547e500b801d7a))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.75 ([45f7dfe](https://github.com/Protelis/ProtelisDoc/commit/45f7dfe46b4b6aa13fd04d84a2b0e548c67490d5))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.76 ([a7ace59](https://github.com/Protelis/ProtelisDoc/commit/a7ace591b4a30c683df3a6727cd73a59cd9f8e97))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.77 ([30d90cd](https://github.com/Protelis/ProtelisDoc/commit/30d90cd620b25be6c1e145ea6b13420dc17be23b))
* **deps:** update node.js to 20.10 ([edc3449](https://github.com/Protelis/ProtelisDoc/commit/edc3449366f04f6d1a7a7d4fdbf2363ce66ebb68))
* **deps:** update plugin gitsemver to v2.0.2 ([b3f79a7](https://github.com/Protelis/ProtelisDoc/commit/b3f79a7fbd6b4ab63dc44762f29e5934c8350ad4))
* **deps:** update plugin gitsemver to v2.0.3 ([0a8d83c](https://github.com/Protelis/ProtelisDoc/commit/0a8d83c108f625414e19b7ab16e229e277d8a154))
* **deps:** update plugin publishoncentral to v5.0.19 ([d44146b](https://github.com/Protelis/ProtelisDoc/commit/d44146b8223beee7d247511f0d5005bded00d0b4))
* **deps:** update plugin publishoncentral to v5.0.20 ([a32371f](https://github.com/Protelis/ProtelisDoc/commit/a32371f58e27169bf3c0c5dc5ecd37807525215e))

## [3.0.20](https://github.com/Protelis/ProtelisDoc/compare/3.0.19...3.0.20) (2023-11-07)


### Dependency updates

* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.71 ([55944be](https://github.com/Protelis/ProtelisDoc/commit/55944be29cb80fca0ac513185124c9cd49f5c089))


### Bug Fixes

* move the default intermediate directory to `protelis2kt` ([592cb93](https://github.com/Protelis/ProtelisDoc/commit/592cb938760427af5dc19705618ac92ab217419b))

## [3.0.19](https://github.com/Protelis/ProtelisDoc/compare/3.0.18...3.0.19) (2023-11-04)


### Bug Fixes

* make protelisdoc explicitly dependent on java and kotlin compilation tasks ([3110586](https://github.com/Protelis/ProtelisDoc/commit/3110586ca5dd3a9a184023a5b735006260238599))

## [3.0.18](https://github.com/Protelis/ProtelisDoc/compare/3.0.17...3.0.18) (2023-11-04)


### Bug Fixes

* **build:** change the plugin scm URL to https ([5ee21bc](https://github.com/Protelis/ProtelisDoc/commit/5ee21bcb35a34390e52cf29a8c0b7a4bb56b2478))


### Build and continuous integration

* **deps:** update danysk/build-check-deploy-gradle-action action to v2.2.11 ([10dc69b](https://github.com/Protelis/ProtelisDoc/commit/10dc69b183fd43d583a64ddca12d936c8c945f57))

## [3.0.17](https://github.com/Protelis/ProtelisDoc/compare/3.0.16...3.0.17) (2023-11-03)


### Bug Fixes

* **build:** use a Maven Central-compatible scm link ([fc3ff78](https://github.com/Protelis/ProtelisDoc/commit/fc3ff788baceb06d6b15ec83dab68c7c39cccb80))

## [3.0.16](https://github.com/Protelis/ProtelisDoc/compare/3.0.15...3.0.16) (2023-11-03)


### Dependency updates

* **core-deps:** update dependency gradle to v8 ([e427d45](https://github.com/Protelis/ProtelisDoc/commit/e427d4577e984e92d7712d72497a6b1b91610013))
* **deps:** update dependency io.github.classgraph:classgraph to v4.8.164 ([248bdad](https://github.com/Protelis/ProtelisDoc/commit/248bdadd12de9d5505f1c0e880a38716594a5c72))
* **deps:** update dependency org.mockito:mockito-core to v5.7.0 ([a870252](https://github.com/Protelis/ProtelisDoc/commit/a8702525b1a1d43bb39904ab1a0390c541e5a1ff))
* **deps:** update kotest to v5.8.0 ([8bdcfac](https://github.com/Protelis/ProtelisDoc/commit/8bdcface1105b7ceb4d4db0dac5d1194613eba44))

## [3.0.15](https://github.com/Protelis/ProtelisDoc/compare/3.0.14...3.0.15) (2023-11-01)


### Dependency updates

* **core-deps:** update dependency gradle to v7.6.3 ([7be5c7d](https://github.com/Protelis/ProtelisDoc/commit/7be5c7d4ec113ba334f11e02bb3567495e1a90aa))
* **core-deps:** update dependency org.jetbrains.kotlin.jvm to v1.7.22 ([9329cc5](https://github.com/Protelis/ProtelisDoc/commit/9329cc5579247b65f17940df71a6da3eff71efcf))
* **core-deps:** update dependency org.jetbrains.kotlin.jvm to v1.9.20 ([56e3b37](https://github.com/Protelis/ProtelisDoc/commit/56e3b370d418f6e26ab1f1d6918b62962878acca))
* **core-deps:** update dokka to v1.7.20 ([e5559ab](https://github.com/Protelis/ProtelisDoc/commit/e5559ab4fd2d85bdd91ecbd8187525bd29cbff6e))
* **core-deps:** update dokka to v1.9.10 ([4905ff0](https://github.com/Protelis/ProtelisDoc/commit/4905ff03842badeffbbcf570eac2a1fc21ba3669))
* **core-deps:** update kotlin monorepo to v1.7.21 ([18d6cc1](https://github.com/Protelis/ProtelisDoc/commit/18d6cc1c3ac2211433fb6065d2881bd6386142a7))
* **core-deps:** update kotlin to v1.7.20 ([5f2d46f](https://github.com/Protelis/ProtelisDoc/commit/5f2d46fc7262b2c6311d42e6deba8eea5890bb6a))
* **core-deps:** update plugin kotlin-qa to v0.54.0 ([50504a9](https://github.com/Protelis/ProtelisDoc/commit/50504a91b898d2f6dd39a24b3e5ac3efe49cf02f))
* **deps:** update dependency io.github.classgraph:classgraph to v4.8.163 ([e571a2b](https://github.com/Protelis/ProtelisDoc/commit/e571a2b2ef88e2b43e841bcdc89990b1bfe277db))
* **deps:** update dependency org.mockito:mockito-core to v4.11.0 ([7442bf4](https://github.com/Protelis/ProtelisDoc/commit/7442bf415c8b7edf34b9e9b5bbd49c98f65b8e25))
* **deps:** update dependency org.mockito:mockito-core to v4.7.0 ([5dceac6](https://github.com/Protelis/ProtelisDoc/commit/5dceac6a874a2ed79d67a96698250ef4c1af91e7))
* **deps:** update dependency org.mockito:mockito-core to v4.8.0 ([15a62c3](https://github.com/Protelis/ProtelisDoc/commit/15a62c387382be588e8cebe1cad28cb0acb61ae2))
* **deps:** update dependency org.mockito:mockito-core to v4.8.1 ([d01fb2e](https://github.com/Protelis/ProtelisDoc/commit/d01fb2e995d8c1296907929afb4c8e70d269b970))
* **deps:** update dependency org.mockito:mockito-core to v5 ([9fbee62](https://github.com/Protelis/ProtelisDoc/commit/9fbee627ce163b11fb61f996db39cccd41570e84))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.10 ([b7c4207](https://github.com/Protelis/ProtelisDoc/commit/b7c42078e12c8afe45ca7bf7a090229492319f36))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.11 ([c44b34a](https://github.com/Protelis/ProtelisDoc/commit/c44b34afc43346c2cc8d821e58b24eaab4671bc0))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.12 ([bd85fe0](https://github.com/Protelis/ProtelisDoc/commit/bd85fe059618dc18046c6630bff9e604d79797aa))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.13 ([b015dee](https://github.com/Protelis/ProtelisDoc/commit/b015deeb5dc7790d64f27ced58a63d3fc83edbcd))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.14 ([b583314](https://github.com/Protelis/ProtelisDoc/commit/b58331447d03d762c3979aa270cb119e9965c440))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.15 ([13b35db](https://github.com/Protelis/ProtelisDoc/commit/13b35db4921bb9c21b67ae60614490b66ea85156))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.70 ([4d41a90](https://github.com/Protelis/ProtelisDoc/commit/4d41a90bd3b34bc104202b450f194db585834cd3))
* **deps:** update kotest to v5.4.2 ([c2e01a5](https://github.com/Protelis/ProtelisDoc/commit/c2e01a5e62dd2fa5b4ade7e16a7e87a8576de3f4))
* **deps:** update kotest to v5.5.0 ([5c5bf3b](https://github.com/Protelis/ProtelisDoc/commit/5c5bf3b3501503becd979cf7003717071015904e))
* **deps:** update kotest to v5.5.1 ([601d212](https://github.com/Protelis/ProtelisDoc/commit/601d212dde8de8bdabf5f5e74eea6c07e83ed1a4))
* **deps:** update kotest to v5.5.2 ([4c7c77d](https://github.com/Protelis/ProtelisDoc/commit/4c7c77dd51414f58f43ba7dba0ee4e6877d18d86))
* **deps:** update kotest to v5.5.3 ([eefd0e9](https://github.com/Protelis/ProtelisDoc/commit/eefd0e9d4e2f5b1dfe73ea7870cb2fb272118e8b))
* **deps:** update kotest to v5.5.4 ([8f6fb3f](https://github.com/Protelis/ProtelisDoc/commit/8f6fb3f20ac5b40aee098a6e483e6b43b1162633))
* **deps:** update kotest to v5.5.5 ([4890fa2](https://github.com/Protelis/ProtelisDoc/commit/4890fa234256eedb33fa110082b1efe87fd965a2))
* **deps:** update kotest to v5.7.2 ([47a73c6](https://github.com/Protelis/ProtelisDoc/commit/47a73c640991b4cee13dee9ba2489ae50df3d19a))
* **deps:** update node.js to 16.17 ([e71b91a](https://github.com/Protelis/ProtelisDoc/commit/e71b91a806d19019eb2372ca4040dfbf28eff750))
* **deps:** update node.js to 16.18 ([9c969e4](https://github.com/Protelis/ProtelisDoc/commit/9c969e4eb7767105e854e143b9931fc36236cd7b))
* **deps:** update node.js to 18.12 ([d3f4748](https://github.com/Protelis/ProtelisDoc/commit/d3f4748b57ae37f36f470903bcc6c64220621353))
* **deps:** update node.js to 18.18 ([46e6fc4](https://github.com/Protelis/ProtelisDoc/commit/46e6fc4124f6b173172b8bf252572d83b661225d))
* **deps:** update node.js to v18 ([34e27b1](https://github.com/Protelis/ProtelisDoc/commit/34e27b1861f3d153fe9b5e87626c72b4323c63d1))
* **deps:** update node.js to v20 ([7bc7353](https://github.com/Protelis/ProtelisDoc/commit/7bc735385b63987dbe1e35e6c6b5f9fda62f6674))
* **deps:** update plugin com.gradle.enterprise to v3.11 ([1ced8b4](https://github.com/Protelis/ProtelisDoc/commit/1ced8b412fc6d26d3bd8715dbbcea2c5578c3561))
* **deps:** update plugin com.gradle.enterprise to v3.11.1 ([778b167](https://github.com/Protelis/ProtelisDoc/commit/778b1670882a78a192ca83a66f3d1aa4674bf4ed))
* **deps:** update plugin com.gradle.enterprise to v3.11.4 ([45eb512](https://github.com/Protelis/ProtelisDoc/commit/45eb512b215e812ffc41d7f6512e2b9214c58396))
* **deps:** update plugin com.gradle.enterprise to v3.15.1 ([37320a2](https://github.com/Protelis/ProtelisDoc/commit/37320a2d6d2fdcbc9222c66c9265a98bf8ff7432))
* **deps:** update plugin gitsemver to v2 ([20a8ba6](https://github.com/Protelis/ProtelisDoc/commit/20a8ba668a0006d943021ffd209d89851f16f084))
* **deps:** update plugin gradlepluginpublish to v1.2.1 ([fbf5d8b](https://github.com/Protelis/ProtelisDoc/commit/fbf5d8bb2d042c293aa2451932bf8ee5e0752901))
* **deps:** update plugin kotlin-qa to v0.25.0 ([33eb93d](https://github.com/Protelis/ProtelisDoc/commit/33eb93dcf3e08942cc80dd1837a1acae8673fd96))
* **deps:** update plugin kotlin-qa to v0.25.1 ([56ef9a7](https://github.com/Protelis/ProtelisDoc/commit/56ef9a79fdb7d6a243df568ccd1c81c41fee60ba))
* **deps:** update plugin kotlin-qa to v0.26.0 ([8bde538](https://github.com/Protelis/ProtelisDoc/commit/8bde538390d342627ba526eed66c7d40e460e4d9))
* **deps:** update plugin kotlin-qa to v0.26.1 ([69adf86](https://github.com/Protelis/ProtelisDoc/commit/69adf862cf777bd880b0d72d326851bff52821d5))
* **deps:** update plugin kotlin-qa to v0.27.0 ([b53cd4c](https://github.com/Protelis/ProtelisDoc/commit/b53cd4cdf4fd8af7e9b53d2e2904d41452ee99d3))
* **deps:** update plugin kotlin-qa to v0.27.1 ([c57908a](https://github.com/Protelis/ProtelisDoc/commit/c57908a386eca42cdec246959a73c9219ffbbfa0))
* **deps:** update plugin multijvmtesting to v0.4.10 ([215de62](https://github.com/Protelis/ProtelisDoc/commit/215de62df9fb0779b62d7bb261658ead56603b46))
* **deps:** update plugin multijvmtesting to v0.4.11 ([f6d2864](https://github.com/Protelis/ProtelisDoc/commit/f6d28644143b4cf30443c53837e0fb035f7c137c))
* **deps:** update plugin multijvmtesting to v0.4.12 ([f2057ea](https://github.com/Protelis/ProtelisDoc/commit/f2057eaa8a93107447e5bbe4559a3b21928ea3e6))
* **deps:** update plugin multijvmtesting to v0.4.13 ([29ac969](https://github.com/Protelis/ProtelisDoc/commit/29ac969c4b4ae44da73bbc09ed74d23f7eb3875b))
* **deps:** update plugin multijvmtesting to v0.4.23 ([08ab078](https://github.com/Protelis/ProtelisDoc/commit/08ab0787125cb831e660be142ed6813e78cfe04d))
* **deps:** update plugin multijvmtesting to v0.5.6 ([af0309e](https://github.com/Protelis/ProtelisDoc/commit/af0309edd734b0e19e35fca5e135ea7b1a6dce86))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v1.0.19 ([dd11bda](https://github.com/Protelis/ProtelisDoc/commit/dd11bda5607d63a6df9dcdd6e8e21ca7580d1c68))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v1.0.20 ([a934ff9](https://github.com/Protelis/ProtelisDoc/commit/a934ff96c511a0d318ad2061a78527a1d57d716c))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v1.0.21 ([ef4f845](https://github.com/Protelis/ProtelisDoc/commit/ef4f845176226fb0b8e2a1e0e465f87d420f6e78))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v1.0.22 ([a9b6ba2](https://github.com/Protelis/ProtelisDoc/commit/a9b6ba2c36d5b1779f7d7aa890c587330e232c96))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v1.0.23 ([0062cf8](https://github.com/Protelis/ProtelisDoc/commit/0062cf889a0b316108895bafae34e1bf1b91aa76))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v1.0.25 ([74c5c42](https://github.com/Protelis/ProtelisDoc/commit/74c5c424b34f712d83b15badefd527b416271173))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v1.1.14 ([220ee54](https://github.com/Protelis/ProtelisDoc/commit/220ee54ff34ed60d7e895ae09589acb11e8c16c9))
* **deps:** update plugin publishoncentral to v2.0.13 ([b1ebe8a](https://github.com/Protelis/ProtelisDoc/commit/b1ebe8ab399c7b923db3ae40a74ad1585483d5d1))
* **deps:** update plugin publishoncentral to v2.0.6 ([6e2ca6b](https://github.com/Protelis/ProtelisDoc/commit/6e2ca6b69a1d2324db1fa0c80f7c1904ab360e15))
* **deps:** update plugin publishoncentral to v2.0.7 ([0ce67d0](https://github.com/Protelis/ProtelisDoc/commit/0ce67d0bac15257a7964d3b6b5c78bade046e03b))
* **deps:** update plugin publishoncentral to v2.0.8 ([7ce398f](https://github.com/Protelis/ProtelisDoc/commit/7ce398f20c5ac0a07e578124d7d0145e7068a894))
* **deps:** update plugin publishoncentral to v2.0.9 ([812f859](https://github.com/Protelis/ProtelisDoc/commit/812f859ace3489d0ca1d1d92d7ab876553553266))
* **deps:** update plugin publishoncentral to v5.0.18 ([b557123](https://github.com/Protelis/ProtelisDoc/commit/b557123b85a216c1d84cbe8807b3f3027028da3e))
* **deps:** update plugin tasktree to v2.1.1 ([2082e7a](https://github.com/Protelis/ProtelisDoc/commit/2082e7a8a3aadb6286f276426e5c2d629bfaeecf))


### Build and continuous integration

* add a dry-deploy test and upgrade to publish-on-central v5 ([87e23b7](https://github.com/Protelis/ProtelisDoc/commit/87e23b7b7a2bb4f4fbf6577b52fada518a272ace))
* **deps:** update actions/checkout action to v3.1.0 ([8a3aa25](https://github.com/Protelis/ProtelisDoc/commit/8a3aa25b8c4db07f0de91337f54dbe43bf47996e))
* **deps:** update actions/checkout action to v3.6.0 ([3887d8a](https://github.com/Protelis/ProtelisDoc/commit/3887d8ab00437a5fc95f7114216e1bbb02aa04fa))
* **deps:** update actions/checkout action to v4 ([97ef091](https://github.com/Protelis/ProtelisDoc/commit/97ef09108341c128779a9fa2be2738cdd61b0c8b))
* **deps:** update danysk/action-checkout action to v0.2.14 ([db69d85](https://github.com/Protelis/ProtelisDoc/commit/db69d8573a6809f63503d14aa23840dfc56d81a0))
* **deps:** update danysk/action-checkout action to v0.2.3 ([24f3302](https://github.com/Protelis/ProtelisDoc/commit/24f33022f01520bf7df119684c6ef50d40653911))
* **deps:** update danysk/build-check-deploy-gradle-action action to v2.1.10 ([26c79b1](https://github.com/Protelis/ProtelisDoc/commit/26c79b16fd95931fee14d69bf21086d3018887e6))
* **deps:** update danysk/build-check-deploy-gradle-action action to v2.1.11 ([46cce5e](https://github.com/Protelis/ProtelisDoc/commit/46cce5e0462ecd92e47235dfa0a8146704647e7b))
* **deps:** update danysk/build-check-deploy-gradle-action action to v2.1.12 ([d011caa](https://github.com/Protelis/ProtelisDoc/commit/d011caae8c2f5397e9effab83c83b60064935624))
* **deps:** update danysk/build-check-deploy-gradle-action action to v2.1.13 ([8fef0d8](https://github.com/Protelis/ProtelisDoc/commit/8fef0d8b933536f3a8de237707136dc5c53def5c))
* **deps:** update danysk/build-check-deploy-gradle-action action to v2.1.14 ([bcb6392](https://github.com/Protelis/ProtelisDoc/commit/bcb6392e956d677fc1a0c9c8aa1677b30edfd95f))
* **deps:** update danysk/build-check-deploy-gradle-action action to v2.1.26 ([a6ca042](https://github.com/Protelis/ProtelisDoc/commit/a6ca042880db105c958accb8f0f1c23beba67b9b))
* **deps:** update danysk/build-check-deploy-gradle-action action to v2.1.26 ([d483626](https://github.com/Protelis/ProtelisDoc/commit/d4836267d77ac804280506fbf79970deb043b05a))
* **deps:** update danysk/build-check-deploy-gradle-action action to v2.1.4 ([eee99ed](https://github.com/Protelis/ProtelisDoc/commit/eee99ed60d5c15465c9a2f018929c18580556b1d))
* **deps:** update danysk/build-check-deploy-gradle-action action to v2.1.5 ([8d2d557](https://github.com/Protelis/ProtelisDoc/commit/8d2d557001be8edd47ed9cf6c5769b6bcebe8614))
* **deps:** update danysk/build-check-deploy-gradle-action action to v2.2.10 ([d60fcca](https://github.com/Protelis/ProtelisDoc/commit/d60fccacb0abf5d29a66a409fd68ce3857b479ec))
* **editorconfig:** remove unused ktlint configuration `disabled_rules` ([88a6be5](https://github.com/Protelis/ProtelisDoc/commit/88a6be55b506375a92ab386c58689dacfeedfae5))
* fix the spacing con dry-run check ([3eb4b56](https://github.com/Protelis/ProtelisDoc/commit/3eb4b56230756c64d7d59e132e2d7476892d3a6e))
* make the dry-deploy a requirement to consider a build successful ([0cd0a59](https://github.com/Protelis/ProtelisDoc/commit/0cd0a5927f721eda2360ebeddd38615ac2fbe742))
* **mergify:** enable mergify ([6ef01e2](https://github.com/Protelis/ProtelisDoc/commit/6ef01e24fe6428171a65854f4f52805c1dad54e3))
* **release:** clone with token when releasing ([7c7c0d8](https://github.com/Protelis/ProtelisDoc/commit/7c7c0d815533660ee040346408c66ca6ede3fadb))
* **release:** do not force push annotated tags ([69e5984](https://github.com/Protelis/ProtelisDoc/commit/69e5984a1b73cdfb77ab6f99e7a5c2315a871d5e))
* **renovate:** match every kotlin and dokka update as a core dependency ([35d0793](https://github.com/Protelis/ProtelisDoc/commit/35d0793f9e651f7233d1b3ff0d52c535372c7c60))
* run the dry deploy only on builds from local branches ([17657e7](https://github.com/Protelis/ProtelisDoc/commit/17657e780702c61fea104ab64490d2f69a9c6abb))
* switch to the dispatcher-based infrastructure ([2dfd873](https://github.com/Protelis/ProtelisDoc/commit/2dfd87395d50b6a6f5eeed7d3db6c56c7a04c518))


### General maintenance

* remove duplicated plugin descriptor, prefer the generated one ([faa964c](https://github.com/Protelis/ProtelisDoc/commit/faa964c4cb8359e2aea4da4e9e2a970e3715f6bc))


### Style improvements

* fix the issues raised by newer Ktlint and Detekt ([bd4de8b](https://github.com/Protelis/ProtelisDoc/commit/bd4de8be61d1f4776f250a428bbd1e2d518a439e))
* prefer `check` and `error` over throwing exceptions ([c162e96](https://github.com/Protelis/ProtelisDoc/commit/c162e96b315f0e48a6831cca37a805a932ebffae))
* remove broken log debug print ([5710f0b](https://github.com/Protelis/ProtelisDoc/commit/5710f0bbaf0cb0e0322437f27943cebdf51798fb))
* remove several unneeded regex escapes ([b7cfd46](https://github.com/Protelis/ProtelisDoc/commit/b7cfd46a8294bcbea5a8f2f4a6a348c070a08d0b))

## [3.0.14](https://github.com/Protelis/ProtelisDoc/compare/3.0.13...3.0.14) (2022-08-06)


### Build and continuous integration

* **deps:** update danysk/build-check-deploy-gradle-action action to v2.1.3 ([13c3e5b](https://github.com/Protelis/ProtelisDoc/commit/13c3e5be57abec4bc8031baa3fae586fb320a4a9))


### Dependency updates

* **core-deps:** update dependency gradle to v7.5.1 ([8ae2aea](https://github.com/Protelis/ProtelisDoc/commit/8ae2aea8c549553a088a6f643c74ce4780e37935))
* **deps:** update plugin multijvmtesting to v0.4.9 ([cadcb62](https://github.com/Protelis/ProtelisDoc/commit/cadcb625a5566fd0b804d48ed5bbf4d6378f046f))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v1.0.18 ([396843f](https://github.com/Protelis/ProtelisDoc/commit/396843fc5607ab707c59b4acb18b7a5f11a29894))

## [3.0.13](https://github.com/Protelis/ProtelisDoc/compare/3.0.12...3.0.13) (2022-07-28)


### Bug Fixes

* **deps:** update kotest to v5.4.1 ([a76fad2](https://github.com/Protelis/ProtelisDoc/commit/a76fad23b6a60cf29890777962bfdbecd89a9c48))


### Dependency updates

* **deps:** update kotest to v5.3.2 ([4bb460f](https://github.com/Protelis/ProtelisDoc/commit/4bb460f42cbc127213a59e4a137e61c0fc03c1d2))
* **deps:** update kotest to v5.4.0 ([1890ee1](https://github.com/Protelis/ProtelisDoc/commit/1890ee16203537f2ed91d4cc1e5cc6690ec7c695))
* **deps:** update plugin kotlin-qa to v0.20.4 ([9b3333a](https://github.com/Protelis/ProtelisDoc/commit/9b3333ab3180c51f7c9a121d54a72c35a03fe0c9))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v1.0.16 ([856e622](https://github.com/Protelis/ProtelisDoc/commit/856e622f1b39385376c3e55668b696865eb2a5b5))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v1.0.17 ([ab170b2](https://github.com/Protelis/ProtelisDoc/commit/ab170b2a0b1b83ead4921805fcd4432bb1b7352a))
* **deps:** update plugin publishoncentral to v2.0.5 ([963534e](https://github.com/Protelis/ProtelisDoc/commit/963534ef7d8c95ab441abf747f6b6ee49a752422))

## [3.0.12](https://github.com/Protelis/ProtelisDoc/compare/3.0.11...3.0.12) (2022-07-14)


### Build and continuous integration

* **deps:** update danysk/build-check-deploy-gradle-action action to v2.1.2 ([38b76db](https://github.com/Protelis/ProtelisDoc/commit/38b76db6a2f820dce17b806d3205c7debdcbb8bf))


### Dependency updates

* **core-deps:** update dependency gradle to v7.5 ([606753e](https://github.com/Protelis/ProtelisDoc/commit/606753e2d1ca1fd6eb274f053c0f790651efec29))
* **deps:** update plugin kotlin-qa to v0.20.3 ([bf6c044](https://github.com/Protelis/ProtelisDoc/commit/bf6c044e0771fc20570d6587157469e8dcbc42b7))
* **deps:** update plugin multijvmtesting to v0.4.8 ([01c7132](https://github.com/Protelis/ProtelisDoc/commit/01c7132245a45533c2b5b422f4c72b5d60843ce2))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v1.0.15 ([ecf688f](https://github.com/Protelis/ProtelisDoc/commit/ecf688f975129c01ce6e2f13f2b24790aa62a5d2))
* **deps:** update plugin publishoncentral to v2.0.4 ([30da8c3](https://github.com/Protelis/ProtelisDoc/commit/30da8c37ea8c3f1d16eb3eede9cb1506b96347be))

## [3.0.11](https://github.com/Protelis/ProtelisDoc/compare/3.0.10...3.0.11) (2022-07-12)


### Build and continuous integration

* **deps:** update danysk/build-check-deploy-gradle-action action to v2.1.1 ([e316d97](https://github.com/Protelis/ProtelisDoc/commit/e316d97f4b5cfc5c5fadb5787cad38cfbb6e5d2e))


### Dependency updates

* **core-deps:** update dokka to v1.7.10 ([8a62f6f](https://github.com/Protelis/ProtelisDoc/commit/8a62f6f8cbac0c838089775b4dae0785345beb6d))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.9 ([7ed458c](https://github.com/Protelis/ProtelisDoc/commit/7ed458c4eed958e467ef7c80066489fe7fee5e55))
* **deps:** update node.js to 16.16 ([5b70e1c](https://github.com/Protelis/ProtelisDoc/commit/5b70e1ccfe96c8e6c290091c7a59101f75ba22c2))
* **deps:** update plugin com.gradle.enterprise to v3.10.3 ([534c968](https://github.com/Protelis/ProtelisDoc/commit/534c9680f1e36fdaa7d0e42fdb081e8006e42e5c))
* **deps:** update plugin multijvmtesting to v0.4.6 ([7573233](https://github.com/Protelis/ProtelisDoc/commit/75732334919a32a55e3899fcee9fbdb63be70d66))
* **deps:** update plugin multijvmtesting to v0.4.7 ([430b799](https://github.com/Protelis/ProtelisDoc/commit/430b79929d49e922cec4bbae05c110362364e41c))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v1.0.14 ([857ebb8](https://github.com/Protelis/ProtelisDoc/commit/857ebb876e89c0295fba688081e69816925b9e3c))
* **deps:** update plugin publishoncentral to v2.0.3 ([268e4a7](https://github.com/Protelis/ProtelisDoc/commit/268e4a74d0921514c947dd2f4e6eb36799ef9579))

## [3.0.10](https://github.com/Protelis/ProtelisDoc/compare/3.0.9...3.0.10) (2022-07-07)


### Build and continuous integration

* **deps:** update danysk/build-check-deploy-gradle-action action to v2.0.3 ([1d4304c](https://github.com/Protelis/ProtelisDoc/commit/1d4304c190cced15d5f44c20be662c56673dab77))
* **deps:** update danysk/build-check-deploy-gradle-action action to v2.1.0 ([ba1d722](https://github.com/Protelis/ProtelisDoc/commit/ba1d722c080a24a325118e9920eb6259758a6b80))


### Dependency updates

* **core-deps:** update kotlin to v1.7.10 ([8d5fb0b](https://github.com/Protelis/ProtelisDoc/commit/8d5fb0bba95df73b4ae776c64c4b5f5ac24984df))
* **deps:** update dependency io.github.classgraph:classgraph to v4.8.148 ([e7b20b4](https://github.com/Protelis/ProtelisDoc/commit/e7b20b4ca4669691fe538539de0148fabea9c515))
* **deps:** update dependency io.github.classgraph:classgraph to v4.8.149 ([65a3a3e](https://github.com/Protelis/ProtelisDoc/commit/65a3a3e7e577b6603c49f1dd4b11ae52350308aa))
* **deps:** update plugin gradlepluginpublish to v1 ([2860017](https://github.com/Protelis/ProtelisDoc/commit/2860017eee31ea2bdaa270e54320f333f75abeb3))
* **deps:** update plugin multijvmtesting to v0.4.4 ([f1e911b](https://github.com/Protelis/ProtelisDoc/commit/f1e911b6b686e914406ab2db2b4e1edbf473d78d))
* **deps:** update plugin multijvmtesting to v0.4.5 ([00e063d](https://github.com/Protelis/ProtelisDoc/commit/00e063d00c287a144cc204a9332755a109adc4cf))
* **deps:** update plugin publishoncentral to v2 ([dca219b](https://github.com/Protelis/ProtelisDoc/commit/dca219b0380e0ed02c4f67b0dc5c9465da9542e3))

## [3.0.9](https://github.com/Protelis/ProtelisDoc/compare/3.0.8...3.0.9) (2022-06-19)


### Dependency updates

* **core-deps:** update dokka to v1.7.0 ([d570f7a](https://github.com/Protelis/ProtelisDoc/commit/d570f7a68f63c550d006a06f318db808af510661))
* **deps:** update plugin multijvmtesting to v0.4.3 ([b42142d](https://github.com/Protelis/ProtelisDoc/commit/b42142d4875f745a4d7184cd5dee2fb579867e5b))
* **deps:** update plugin publishoncentral to v0.8.3 ([7cf50c4](https://github.com/Protelis/ProtelisDoc/commit/7cf50c48119450fb298fe09efa9c0c7e3b632e18))
* **deps:** update plugin publishoncentral to v1 ([b637492](https://github.com/Protelis/ProtelisDoc/commit/b63749267a94754c0f2fac72dc3e84fbf83ac864))

## [3.0.8](https://github.com/Protelis/ProtelisDoc/compare/3.0.7...3.0.8) (2022-06-11)


### Build and continuous integration

* **deps:** update danysk/build-check-deploy-gradle-action action to v1.2.14 ([17911aa](https://github.com/Protelis/ProtelisDoc/commit/17911aaa2398a05df459c1e45db9b9e920b084eb))
* **deps:** update danysk/build-check-deploy-gradle-action action to v1.2.15 ([a2ff4dd](https://github.com/Protelis/ProtelisDoc/commit/a2ff4dd952c6c2a5ca3f0d39daf2c8bc5325c220))
* **deps:** update danysk/build-check-deploy-gradle-action action to v1.2.16 ([453709b](https://github.com/Protelis/ProtelisDoc/commit/453709bd1417b4653a99e6533c148011b50dc3ee))
* **deps:** update danysk/build-check-deploy-gradle-action action to v2 ([d2d9c06](https://github.com/Protelis/ProtelisDoc/commit/d2d9c0625e3884dfe8223df095513cd00e4e52dd))
* **deps:** update danysk/build-check-deploy-gradle-action action to v2.0.1 ([46ac5d6](https://github.com/Protelis/ProtelisDoc/commit/46ac5d65360a188d7d700e1954b0afbdf1b03be3))
* **deps:** update danysk/build-check-deploy-gradle-action action to v2.0.2 ([33fee27](https://github.com/Protelis/ProtelisDoc/commit/33fee279f165eba13d34607dceed6c8b0326a834))


### Dependency updates

* **core-deps:** update kotlin to v1.7.0 ([c207032](https://github.com/Protelis/ProtelisDoc/commit/c207032489c348c5e933e5b3cc7a937b919f244d))
* **deps:** update dependency io.github.classgraph:classgraph to v4.8.147 ([b3dea0b](https://github.com/Protelis/ProtelisDoc/commit/b3dea0b0e9727587923d89bd222b44f5e8ee70c2))
* **deps:** update dependency org.mockito:mockito-core to v4.6.0 ([28a9259](https://github.com/Protelis/ProtelisDoc/commit/28a9259dc2a28f263706c6bef2621b030d61bc0c))
* **deps:** update dependency org.mockito:mockito-core to v4.6.1 ([1f1793e](https://github.com/Protelis/ProtelisDoc/commit/1f1793ef55f2d95bff1fd4ecfc7c979cc3798943))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.6 ([ec169c0](https://github.com/Protelis/ProtelisDoc/commit/ec169c0c0e808056cf0c9fe2e1de5a26f14de706))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.7 ([a4b0f3f](https://github.com/Protelis/ProtelisDoc/commit/a4b0f3ff86194606102e5612382e80a28edf6c70))
* **deps:** update dependency semantic-release-preconfigured-conventional-commits to v1.1.8 ([7c88738](https://github.com/Protelis/ProtelisDoc/commit/7c887387b84d0c5533d387447417be7fecedd194))
* **deps:** update io.kotest to v5.3.0 ([987c7b8](https://github.com/Protelis/ProtelisDoc/commit/987c7b85f474acf81bc3727c8df472ad41396bc4))
* **deps:** update node.js to 16.15 ([3d9b70e](https://github.com/Protelis/ProtelisDoc/commit/3d9b70e5825e0a83d35e050d93ecb6c39cc26623))
* **deps:** update plugin com.gradle.enterprise to v3.10.1 ([3af92ab](https://github.com/Protelis/ProtelisDoc/commit/3af92ab0a23bf2b41e7f305f736c968b943fe304))
* **deps:** update plugin com.gradle.enterprise to v3.10.2 ([006d238](https://github.com/Protelis/ProtelisDoc/commit/006d23812540f1dacc113411139daf9ba6e3d69d))
* **deps:** update plugin kotlin-qa to v0.17.0 ([a0b47c0](https://github.com/Protelis/ProtelisDoc/commit/a0b47c013cd3306a35097a55aff8b8a42d11444a))
* **deps:** update plugin kotlin-qa to v0.18.0 ([898c310](https://github.com/Protelis/ProtelisDoc/commit/898c31016ea9fcff1be3adccfb39e5fde13f6ad6))
* **deps:** update plugin kotlin-qa to v0.19.0 ([076f10f](https://github.com/Protelis/ProtelisDoc/commit/076f10fd718a80267fcfaccd0ec2cbf0206dd3ad))
* **deps:** update plugin kotlin-qa to v0.19.1 ([fdfed73](https://github.com/Protelis/ProtelisDoc/commit/fdfed736c6d0037d8c5f102f69ae08cde21d1b38))
* **deps:** update plugin multijvmtesting to v0.3.7 ([c76bcb5](https://github.com/Protelis/ProtelisDoc/commit/c76bcb5baf1f5703057e9a6059f40d1f013435f0))
* **deps:** update plugin multijvmtesting to v0.4.0 ([2ea8f97](https://github.com/Protelis/ProtelisDoc/commit/2ea8f97ad3ee24a1a92f97c09cbadcf552b6d1b4))
* **deps:** update plugin multijvmtesting to v0.4.1 ([6832c34](https://github.com/Protelis/ProtelisDoc/commit/6832c344812bb8841220a1d06bc9dfe54741f4d8))
* **deps:** update plugin multijvmtesting to v0.4.2 ([079cdf2](https://github.com/Protelis/ProtelisDoc/commit/079cdf20871c907ba70d80622413dfc5cc80bf3e))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v1.0.10 ([09add57](https://github.com/Protelis/ProtelisDoc/commit/09add573fdfa24fd2473bc8ac9056d82872818e4))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v1.0.11 ([a56a8a8](https://github.com/Protelis/ProtelisDoc/commit/a56a8a8025698b66f7b5f4f309bb4599595ad711))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v1.0.12 ([604cfe1](https://github.com/Protelis/ProtelisDoc/commit/604cfe122e2f4bfff7912a6fcc06d0809e391095))
* **deps:** update plugin publishoncentral to v0.7.19 ([f9277e7](https://github.com/Protelis/ProtelisDoc/commit/f9277e724a97caf7ca2d290ac676e155fb793123))
* **deps:** update plugin publishoncentral to v0.8.0 ([d066bef](https://github.com/Protelis/ProtelisDoc/commit/d066befabe9529554d9117f2e41dac2c8d8b82c9))
* **deps:** update plugin publishoncentral to v0.8.2 ([94ba926](https://github.com/Protelis/ProtelisDoc/commit/94ba926075ba01fb0bdcaeec9281f5575a02d1b1))

### [3.0.7](https://github.com/Protelis/ProtelisDoc/compare/3.0.6...3.0.7) (2022-04-25)


### Build and continuous integration

* **deps:** update actions/checkout action to v3.0.2 ([9e16933](https://github.com/Protelis/ProtelisDoc/commit/9e1693330db4883fe94cee2fca6b6e233c41f003))
* **deps:** update danysk/build-check-deploy-gradle-action action to v1.2.13 ([1d7f934](https://github.com/Protelis/ProtelisDoc/commit/1d7f934768a5649c63104012a0f16fd6e86577b9))


### Dependency updates

* **core-deps:** update org.jetbrains.dokka to v1.6.21 ([39a6dc8](https://github.com/Protelis/ProtelisDoc/commit/39a6dc8afd7930a9e432aa1fc10988d8e5f505aa))
* **deps:** update dependency org.mockito:mockito-core to v4.5.0 ([1f19dd1](https://github.com/Protelis/ProtelisDoc/commit/1f19dd17a995e4844ff829b0ead7019b1758c53c))
* **deps:** update dependency org.mockito:mockito-core to v4.5.1 ([566e764](https://github.com/Protelis/ProtelisDoc/commit/566e764bbab8d23ed864d837913516e4ca13eb14))
* **deps:** update plugin kotlin-qa to v0.16.1 ([69f7bdf](https://github.com/Protelis/ProtelisDoc/commit/69f7bdf8e895f98008faaa47136d278c28556b90))
* **deps:** update plugin kotlin-qa to v0.16.2 ([f41128e](https://github.com/Protelis/ProtelisDoc/commit/f41128e4b9619ff615c7879a5c358077cb02f1f5))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v1.0.9 ([316800c](https://github.com/Protelis/ProtelisDoc/commit/316800c3118bab112b95c1b045f784c4474d2f57))
* **deps:** update plugin publishoncentral to v0.7.18 ([89a4248](https://github.com/Protelis/ProtelisDoc/commit/89a4248867663e5c60b0c404013a1b8c521950d3))

### [3.0.6](https://github.com/Protelis/ProtelisDoc/compare/3.0.5...3.0.6) (2022-04-19)


### Build and continuous integration

* **deps:** update actions/checkout action to v3.0.1 ([07edaf8](https://github.com/Protelis/ProtelisDoc/commit/07edaf8b8be71c7c499c3c97c499ee67ef062457))


### Dependency updates

* **core-deps:** update dependency org.jetbrains.kotlin:kotlin-compiler-embeddable to v1.6.21 ([4e7ef31](https://github.com/Protelis/ProtelisDoc/commit/4e7ef3143fa407c996cdfdda1af6dc289b0210ff))
* **deps:** update dependency io.github.classgraph:classgraph to v4.8.145 ([a7e5ff9](https://github.com/Protelis/ProtelisDoc/commit/a7e5ff938ef1a30bb339af48f5c19b85fcef4135))
* **deps:** update dependency io.github.classgraph:classgraph to v4.8.146 ([b2d6065](https://github.com/Protelis/ProtelisDoc/commit/b2d606533ad9d177076f375d8c1e349dcbce7822))
* **deps:** update plugin com.gradle.enterprise to v3.10 ([f845a78](https://github.com/Protelis/ProtelisDoc/commit/f845a7888562c55091ff5ee9a91f7a13060da9df))
* **deps:** update plugin kotlin-qa to v0.15.1 ([7e836b0](https://github.com/Protelis/ProtelisDoc/commit/7e836b0fc5c0aa2a29e54578a7573504e872e6fc))
* **deps:** update plugin kotlin-qa to v0.16.0 ([5bf4d76](https://github.com/Protelis/ProtelisDoc/commit/5bf4d76786efd598210b96cf837f5551deb51a81))
* **deps:** update plugin multijvmtesting to v0.3.6 ([f0e3d8a](https://github.com/Protelis/ProtelisDoc/commit/f0e3d8a25db86ffebe172394e86b318a108bbd7d))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v1.0.8 ([b77728d](https://github.com/Protelis/ProtelisDoc/commit/b77728d3207fea846466e8c7d2e2f8b9f25217fe))
* **deps:** update plugin publishoncentral to v0.7.17 ([6cc3cc5](https://github.com/Protelis/ProtelisDoc/commit/6cc3cc5aa67d4c50c765ae705f732998646f4655))

### [3.0.5](https://github.com/Protelis/ProtelisDoc/compare/3.0.4...3.0.5) (2022-04-14)


### Build and continuous integration

* **deps:** update danysk/build-check-deploy-gradle-action action to v1.2.10 ([f7078d0](https://github.com/Protelis/ProtelisDoc/commit/f7078d03b461b29edb90bc9c2657f2a1a036ecc5))
* **deps:** update danysk/build-check-deploy-gradle-action action to v1.2.12 ([f5064d3](https://github.com/Protelis/ProtelisDoc/commit/f5064d3eb50100bcdb64bf92ba85564df10aba54))


### Dependency updates

* **core-deps:** update org.jetbrains.dokka to v1.6.20 ([9bc2736](https://github.com/Protelis/ProtelisDoc/commit/9bc2736884edcbdf0a5e38484842988f9136641e))
* **deps:** update io.kotest to v5.2.3 ([65239e2](https://github.com/Protelis/ProtelisDoc/commit/65239e2f438ede447de865a0d02a0c1e81c9a028))
* **deps:** update plugin kotlin-qa to v0.14.2 ([bc27bb5](https://github.com/Protelis/ProtelisDoc/commit/bc27bb505f6b08403abecaee1a9178c1f062e88b))
* **deps:** update plugin kotlin-qa to v0.15.0 ([cb26abe](https://github.com/Protelis/ProtelisDoc/commit/cb26abe540a5a092308ca09d471922e5bf60bbdc))
* **deps:** update plugin multijvmtesting to v0.3.5 ([323bcf4](https://github.com/Protelis/ProtelisDoc/commit/323bcf466375216643ce882f5f94d85f50e6fe63))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v1.0.7 ([c393eb2](https://github.com/Protelis/ProtelisDoc/commit/c393eb20e76a14f7950910ce09cbf6baed9577eb))
* **deps:** update plugin publishoncentral to v0.7.16 ([2a380c4](https://github.com/Protelis/ProtelisDoc/commit/2a380c40cc2b6c241a7cce318ab2d12df4669f43))

### [3.0.4](https://github.com/Protelis/ProtelisDoc/compare/3.0.3...3.0.4) (2022-04-01)


### Build and continuous integration

* **deps:** update danysk/build-check-deploy-gradle-action action to v1.2.8 ([5945e61](https://github.com/Protelis/ProtelisDoc/commit/5945e61552d73d2babb19bfc963f263729c8bc12))
* **deps:** update danysk/build-check-deploy-gradle-action action to v1.2.9 ([7cfa58b](https://github.com/Protelis/ProtelisDoc/commit/7cfa58b5df147852bfc854b96b4c7290e16afdd6))


### Dependency updates

* **core-deps:** update dependency org.jetbrains.kotlin:kotlin-compiler-embeddable to v1.6.20 ([103fe36](https://github.com/Protelis/ProtelisDoc/commit/103fe3628796298e15f1872c971619118c30885d))
* **deps:** update plugin kotlin-qa to v0.14.1 ([9267b5c](https://github.com/Protelis/ProtelisDoc/commit/9267b5c54668fc6334297392e278021bc58983e0))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v1.0.6 ([7a20157](https://github.com/Protelis/ProtelisDoc/commit/7a2015752ffbcd02c0767ce489714177163507d0))
* **deps:** update plugin publishoncentral to v0.7.15 ([55fc8c6](https://github.com/Protelis/ProtelisDoc/commit/55fc8c6d30157f2647cff10ae411988db7207b29))

### [3.0.3](https://github.com/Protelis/ProtelisDoc/compare/3.0.2...3.0.3) (2022-03-31)


### Build and continuous integration

* **deps:** update danysk/build-check-deploy-gradle-action action to v1.2.7 ([16300af](https://github.com/Protelis/ProtelisDoc/commit/16300afc3b92473dcf63d26fb45c4407faf64075))


### Dependency updates

* **core-deps:** update dependency gradle to v7.4.2 ([9adc2a0](https://github.com/Protelis/ProtelisDoc/commit/9adc2a08193bc78de5c261c0b2a81cc4703b5778))
* **deps:** update dependency io.github.classgraph:classgraph to v4.8.143 ([07def02](https://github.com/Protelis/ProtelisDoc/commit/07def026e814c3a2758bff4f9cf02389e359d79f))
* **deps:** update io.kotest ([3dad124](https://github.com/Protelis/ProtelisDoc/commit/3dad124ee15e684a1a537e4a28ff4078c05cb9d6))
* **deps:** update io.kotest to v5.2.1 ([16e5b9a](https://github.com/Protelis/ProtelisDoc/commit/16e5b9ae51580228bc56854f64fe44e759f745a0))
* **deps:** update io.kotest to v5.2.2 ([560a968](https://github.com/Protelis/ProtelisDoc/commit/560a9684e2f924232bea202a6da1b3bd402e23e5))
* **deps:** update plugin com.gradle.enterprise to v3.9 ([7dfb83d](https://github.com/Protelis/ProtelisDoc/commit/7dfb83de4b6213dfa8d4db9842adafdd76eea12b))
* **deps:** update plugin gradlepluginpublish to v0.21.0 ([f440c2d](https://github.com/Protelis/ProtelisDoc/commit/f440c2d79140d07971bb4b1003c6677de190a564))
* **deps:** update plugin kotlin-qa to v0.12.1 ([01ac01d](https://github.com/Protelis/ProtelisDoc/commit/01ac01db3b28909d5249b27c3f81be9af2ddc761))
* **deps:** update plugin kotlin-qa to v0.13.0 ([78604a6](https://github.com/Protelis/ProtelisDoc/commit/78604a66b9184163790c044b219d07682c0a76e6))
* **deps:** update plugin kotlin-qa to v0.14.0 ([88d7ecc](https://github.com/Protelis/ProtelisDoc/commit/88d7ecc83c708b91b0f728c0f519cf0278ea42c6))
* **deps:** update plugin publishoncentral to v0.7.14 ([41ecd7a](https://github.com/Protelis/ProtelisDoc/commit/41ecd7a11437ecafcbf066d1907d39e200625963))

### [3.0.2](https://github.com/Protelis/ProtelisDoc/compare/3.0.1...3.0.2) (2022-03-10)


### Build and continuous integration

* **deps:** update actions/checkout action to v3 ([a96ae22](https://github.com/Protelis/ProtelisDoc/commit/a96ae228ebfddb6289ab65dd29b741037631998b))
* **deps:** update danysk/build-check-deploy-gradle-action action to v1.2.6 ([7f6c100](https://github.com/Protelis/ProtelisDoc/commit/7f6c100b15a8626a4e9e26c9bdee936d5e3bda80))
* never attempt parallel releases ([ce5ed67](https://github.com/Protelis/ProtelisDoc/commit/ce5ed671c9af40729dbf0ef85b0cad3e581effb1))


### Dependency updates

* **core-deps:** update dependency gradle to v7.4.1 ([f02dd44](https://github.com/Protelis/ProtelisDoc/commit/f02dd44dcb5a4cf049c1af2951f557f5fc157fdd))
* **deps:** update dependency org.mockito:mockito-core to v4.4.0 ([5b4ba0f](https://github.com/Protelis/ProtelisDoc/commit/5b4ba0fc8e7064777de6c446e25f54f3c57c2ed4))
* **deps:** update plugin com.gradle.enterprise to v3.8.1 ([9d368a6](https://github.com/Protelis/ProtelisDoc/commit/9d368a65e84dc0f5cb332370d947321a823990a4))
* **deps:** update plugin gradlepluginpublish to v0.20.0 ([10446a6](https://github.com/Protelis/ProtelisDoc/commit/10446a6709ae8f7f260f939f8f20e9146a483e4f))
* **deps:** update plugin kotlin-qa to v0.12.0 ([b8e46e4](https://github.com/Protelis/ProtelisDoc/commit/b8e46e4e2ca23ee9ff80c5990da03effecf59e9d))
* **deps:** update plugin org.danilopianini.gradle-pre-commit-git-hooks to v1.0.5 ([54ca1bf](https://github.com/Protelis/ProtelisDoc/commit/54ca1bfee28d48d4c303168a6e130a7331837c84))

### [3.0.1](https://github.com/Protelis/ProtelisDoc/compare/3.0.0...3.0.1) (2022-03-05)


### Bug Fixes

* **release:** fix GitHub maven repo name ([fcd58a1](https://github.com/Protelis/ProtelisDoc/commit/fcd58a1c694c757f34c43d8a9652693af7a1fdd2))


### Build and continuous integration

* **release:** do not run the release on forks ([8117844](https://github.com/Protelis/ProtelisDoc/commit/81178445a88b01c63cebc9d08134cd755320b655))

## [3.0.0](https://github.com/Protelis/ProtelisDoc/compare/2.0.0...3.0.0) (2022-03-05)


### ⚠ BREAKING CHANGES

* major change to all internals

### Refactoring

* major change to all internals ([da6d142](https://github.com/Protelis/ProtelisDoc/commit/da6d1420bd91f627f1ae4836bf3461da97c2d117))

## [2.0.0](https://github.com/Protelis/ProtelisDoc/compare/1.0.3...2.0.0) (2022-03-05)


### ⚠ BREAKING CHANGES

* rename the task into 'protelisdoc'

### Features

* rename the task into 'protelisdoc' ([b3709ba](https://github.com/Protelis/ProtelisDoc/commit/b3709baf86b8dd2e7284de5c78e5ac88390340e6))


### Bug Fixes

* defer the protelisdoc task configuration until after project evaluation ([97cb57e](https://github.com/Protelis/ProtelisDoc/commit/97cb57ea84717a1c81c7f0b50b3bcd6e45aa55f1))

### [1.0.3](https://github.com/Protelis/ProtelisDoc/compare/1.0.2...1.0.3) (2022-03-05)


### Bug Fixes

* always add the Kotlin standard library in the protelisdoc configuration ([0fbe137](https://github.com/Protelis/ProtelisDoc/commit/0fbe13725cdd541744a93dce368b8352e502abaa))


### Tests

* test compatibility with the gradle toolchains ([e99a40b](https://github.com/Protelis/ProtelisDoc/commit/e99a40ba3d99e71972b20f8f01d003864627db73))

### [1.0.2](https://github.com/Protelis/ProtelisDoc/compare/1.0.1...1.0.2) (2022-03-05)


### Bug Fixes

* remove disturbing println ([2096d2f](https://github.com/Protelis/ProtelisDoc/commit/2096d2f679c8e9af550031b459b3853fe0261e93))

### [1.0.1](https://github.com/Protelis/ProtelisDoc/compare/1.0.0...1.0.1) (2022-03-05)


### Bug Fixes

* **release:** generate a release ([7b8e483](https://github.com/Protelis/ProtelisDoc/commit/7b8e483e7067c13667f54b51a0320b4614dc716f))


### Dependency updates

* **core-deps:** update kotlin to 1.5.31 ([59ddc98](https://github.com/Protelis/ProtelisDoc/commit/59ddc98b6afbce709368cb07f4c60d4a5cfb5123))
* **core-deps:** update plugin dokka to v1.6.10 ([b7174a6](https://github.com/Protelis/ProtelisDoc/commit/b7174a68eac90c7dc0561b66a3568f5e677f0170))
* **core-deps:** update plugin kotlin-jvm to v1.6.10 ([06a7ce5](https://github.com/Protelis/ProtelisDoc/commit/06a7ce534b53b977f5e7af68499d2723745464eb))
* **deps:** update plugin com.gradle.enterprise to v3.6.4 ([0ff4f44](https://github.com/Protelis/ProtelisDoc/commit/0ff4f4418a0cf8bf85ec3a0683c6ff6398adc957))


### Build and continuous integration

* **deps:** update danysk/build-check-deploy-gradle-action action to v1.2.4 ([c4d5020](https://github.com/Protelis/ProtelisDoc/commit/c4d50207c8976dd8c19fda8e9f675a8d607d286b))
* enable renovate ([92e59ee](https://github.com/Protelis/ProtelisDoc/commit/92e59ee91a26ee5ee661d315e14501456a425859))
* only run the highest priority workflow ([364d147](https://github.com/Protelis/ProtelisDoc/commit/364d147df9a8b383c266e3a4a1003cabf7979a79))
* **renovate:** include forks ([7cf7d0e](https://github.com/Protelis/ProtelisDoc/commit/7cf7d0eca9677dff7b13de212028b242de590685))

## [1.0.0](https://github.com/Protelis/ProtelisDoc/compare/0.4.2...1.0.0) (2022-03-05)


### ⚠ BREAKING CHANGES

* rename root project

### Features

* **ci:** enable semantic release ([6e044d0](https://github.com/Protelis/ProtelisDoc/commit/6e044d025ab01943f409f8782c2d76f5445afe72))


### Bug Fixes

* remove unneeded cast ([0d1e4df](https://github.com/Protelis/ProtelisDoc/commit/0d1e4df321587a768869176b01140d61c0e41f98))


### Refactoring

* rename root project ([04e22d8](https://github.com/Protelis/ProtelisDoc/commit/04e22d85ce035979636c82733031ce6c7c08b9d0))


### Tests

* switch to kotest ([3ca4354](https://github.com/Protelis/ProtelisDoc/commit/3ca4354f2f29bdb1cc657569bf45ab343f91d18e))


### Style improvements

* replace some expressions with more idiomatic ones ([5653423](https://github.com/Protelis/ProtelisDoc/commit/5653423cd105b674d108bf301118e73809300deb))


### General maintenance

* enable secure hashes ([e94bf5c](https://github.com/Protelis/ProtelisDoc/commit/e94bf5c66aa4176ad39fefbc7c9f3d5df1f73f59))


### Dependency updates

* **deps:** update Gradle to 7.4 ([2725771](https://github.com/Protelis/ProtelisDoc/commit/2725771ae3ba9f8d2d587f4f73697bb15ab453be))
* **deps:** update publishOnCentral to 0.7.13 ([d4c5d30](https://github.com/Protelis/ProtelisDoc/commit/d4c5d30c59d17ed720c7cec332f98724f6a29652))


### Build and continuous integration

* cleanup unused scripts ([d8d5f01](https://github.com/Protelis/ProtelisDoc/commit/d8d5f01560d28ac9d4d735bc1164483a4b07df73))
* delete automerge ([5658fe8](https://github.com/Protelis/ProtelisDoc/commit/5658fe8a745ef8febf24aa7e4b3e6218d8bdb589))
* disable cronjob ([0502fa7](https://github.com/Protelis/ProtelisDoc/commit/0502fa7af0251ef3d2ee6e0f34ce408670996eb3))
* drop refreshVersions ([970e467](https://github.com/Protelis/ProtelisDoc/commit/970e46738c87e699467527c478835b06922e55c4))
* enable multi-jvm testing ([4ea27a4](https://github.com/Protelis/ProtelisDoc/commit/4ea27a4ea163757a1444d0fd21f7d6b9d5dc67f8))
* enable the QA ([efd630d](https://github.com/Protelis/ProtelisDoc/commit/efd630da567be51639bc19c2763fe261248e8254))
* improve test task configuration ([31cecc8](https://github.com/Protelis/ProtelisDoc/commit/31cecc83d84e17470e194e8b45a14cd292ebb225))
* move dokka to the catalog ([035e398](https://github.com/Protelis/ProtelisDoc/commit/035e3981dc32cf26659a1aa961ce04d814874a81))
* move gitsemver to the catalog ([8d93527](https://github.com/Protelis/ProtelisDoc/commit/8d93527009c2a0b46e783b68c6cdc16e7c0b5ecc))
* move kotlin to the catalog ([1e3007b](https://github.com/Protelis/ProtelisDoc/commit/1e3007b6fc547861291fc39de42e5baa4c14588e))
* move publish-on-central to the catalog ([8ff81bd](https://github.com/Protelis/ProtelisDoc/commit/8ff81bd0999ba7e3e78769da3cd15e0528dd5786))
* move the gradle-plugin-publish-plugin to the catalog ([c03b7e2](https://github.com/Protelis/ProtelisDoc/commit/c03b7e2f774053b478da8b7ed5df55edc4014311))
* suppress instable API usage warning ([779f366](https://github.com/Protelis/ProtelisDoc/commit/779f366aecc44d11d7ca8f9a35cdbc78cc78da2d))
* temporarily disable the QA ([ec982ea](https://github.com/Protelis/ProtelisDoc/commit/ec982eae0e1ea7f621dbfa8875cbab31b0c3c271))
