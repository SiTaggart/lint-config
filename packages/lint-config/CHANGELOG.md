# Change Log

## 3.0.0

### Major Changes

- [#756](https://github.com/SiTaggart/lint-config/pull/756) [`8cfbe7d`](https://github.com/SiTaggart/lint-config/commit/8cfbe7d01a59541097659ee469094ff23ec281b5) Thanks [@renovate](https://github.com/apps/renovate)! - Raise the `@nkzw/oxlint-config` peer from `^2.0.1` to `^4.0.0`. v4 requires `oxlint` `>=1.94.0`, so the `oxlint` and `@oxlint/plugins` peers move from `^1.88.0` to `^1.94.0`.

  v4 enables the overlapping anti-slop checks as `quality/` rules. `defineConfig()` keeps those `quality/` rules and does not also enable the vendored copies. Overrides and disable comments for those checks use the `quality/` name, for example `quality/no-unknown-type-aliases`. Anti-slop rules the preset does not ship stay on, including `anti-slop/no-runtime-typeof` with `allowInTypeGuards: true`.

### Minor Changes

- [#749](https://github.com/SiTaggart/lint-config/pull/749) [`ec0eebe`](https://github.com/SiTaggart/lint-config/commit/ec0eebebc40c31f4cde26850081348860fbb2260) Thanks [@renovate](https://github.com/apps/renovate)! - Pin peer dependencies to exact versions. Consumers must install these versions.

  - `@nkzw/oxlint-config` from `^4.0.0` to `4.2.1`
  - `@oxlint/plugins` from `^1.94.0` to `1.98.0`
  - `oxfmt` from `^0.83.0` to `0.83.0`
  - `oxlint` from `^1.94.0` to `1.98.0`
  - `oxlint-tsgolint` from `^7.0.2004` to `7.1.2000`

### Patch Changes

- [#762](https://github.com/SiTaggart/lint-config/pull/762) [`5b7bceb`](https://github.com/SiTaggart/lint-config/commit/5b7bceb1342d3af5fd3b09b85909a916f8ae4876) Thanks [@renovate](https://github.com/apps/renovate)! - Raise the `oxfmt` peer range from `^0.82.0` to `^0.83.0`.

- [#758](https://github.com/SiTaggart/lint-config/pull/758) [`bc34efc`](https://github.com/SiTaggart/lint-config/commit/bc34efc6e045f500e7b9422545161f8cfe6f2632) Thanks [@renovate](https://github.com/apps/renovate)! - Raise the `oxfmt` peer range from `^0.80.0` to `^0.82.0`.

- [#762](https://github.com/SiTaggart/lint-config/pull/762) [`5b7bceb`](https://github.com/SiTaggart/lint-config/commit/5b7bceb1342d3af5fd3b09b85909a916f8ae4876) Thanks [@renovate](https://github.com/apps/renovate)! - Turn `options.typeCheck` off when `defineConfig()` sets `typeAware: false`. `@nkzw/oxlint-config` 4.2 enables type checking, and Oxlint rejects type checking without type-aware linting.

## 2.0.0

### Major Changes

- [#746](https://github.com/SiTaggart/lint-config/pull/746) [`124cc87`](https://github.com/SiTaggart/lint-config/commit/124cc8735ea6612ae3ab37497e57adb6d592ec07) Thanks [@SiTaggart](https://github.com/SiTaggart)! - Replace the Biome config with oxlint and oxfmt configs and the anti-slop oxlint plugin.

  Removed:

  - The `./biome` export.
  - The `@biomejs/biome` peer dependency.

  Added exports:

  - `./oxlint`: `defineConfig()` and the `stylex` fragment. It enables `@nkzw/oxlint-config`, every anti-slop rule, a ban on React's `useEffect` and `useLayoutEffect`, and type-aware rules.
  - `./oxfmt`: the oxfmt config object.
  - `./oxfmt.json`: the same oxfmt config as JSON.
  - `./anti-slop`: the anti-slop oxlint plugin, vendored from `dmmulroy/anti-slop`. `defineConfig()` enables `anti-slop/no-runtime-typeof` with `allowInTypeGuards: true`. The rule's own default is `false`.

  Added peer dependencies:

  - `oxlint`
  - `oxfmt`
  - `oxlint-tsgolint`
  - `@nkzw/oxlint-config`
  - `@oxlint/plugins`

  Formatting moves from Biome's single quotes and `es5` trailing commas to oxfmt's double quotes and `all` trailing commas. Line width stays at 100.

  To migrate, delete `biome.json` and `@biomejs/biome`. Install the five peers. Add an `oxlint.config.ts` that exports `defineConfig()` and an `oxfmt.config.ts` that re-exports `@sitaggart/lint-config/oxfmt`. Run `oxfmt` once to reformat. The package README has the full setup.

### Minor Changes

- [#753](https://github.com/SiTaggart/lint-config/pull/753) [`398fa8f`](https://github.com/SiTaggart/lint-config/commit/398fa8f3361035e02b685eb68858516f4f994a54) Thanks [@SiTaggart](https://github.com/SiTaggart)! - Load the shared oxlint config from the project's `oxlint.config.ts` by exporting `defineConfig()`, then run `oxlint`. The shared ignore patterns then apply from the project root. The React `useEffect` and `useLayoutEffect` ban is the `react-effect-ban` plugin, at error.

### Patch Changes

- [#751](https://github.com/SiTaggart/lint-config/pull/751) [`e2fe339`](https://github.com/SiTaggart/lint-config/commit/e2fe3397d656a908a2c1a3e2b141fa526bb07cc5) Thanks [@renovate](https://github.com/apps/renovate)! - Raise the `oxfmt` peer range from `^0.73.0` to `^0.80.0`.

## 1.1.1

### Patch Changes

- [#738](https://github.com/SiTaggart/lint-config/pull/738) [`eacaba2`](https://github.com/SiTaggart/lint-config/commit/eacaba2409e8b71a1e915b57f59f0dd387722c66) Thanks [@renovate](https://github.com/apps/renovate)! - Update dependencies

## 1.1.0

### Minor Changes

- [#730](https://github.com/SiTaggart/lint-config/pull/730) [`50db70e`](https://github.com/SiTaggart/lint-config/commit/50db70eca92f1cc2608aec5f26a40f15a7552651) Thanks [@renovate](https://github.com/apps/renovate)! - Update non-major dependencies, including the Biome peer to 2.5.10.

## 1.0.4

### Patch Changes

- [#704](https://github.com/SiTaggart/lint-config/pull/704) [`7e4f64a`](https://github.com/SiTaggart/lint-config/commit/7e4f64aa201766cf0d6bc44f965270ce850db000) Thanks [@renovate](https://github.com/apps/renovate)! - Update the `@biomejs/biome` peer dependency to `2.4.16`.

## 1.0.3

### Patch Changes

- [#700](https://github.com/SiTaggart/lint-config/pull/700) [`ed65a3a`](https://github.com/SiTaggart/lint-config/commit/ed65a3a43e0a1635b9299b8dc55405b4d6407046) Thanks [@renovate](https://github.com/apps/renovate)! - fix: minor biome dep update

## 1.0.2

### Patch Changes

- [#686](https://github.com/SiTaggart/lint-config/pull/686) [`1f028d2`](https://github.com/SiTaggart/lint-config/commit/1f028d25af4623f9d733d3c5ef1f96b430a07529) Thanks [@renovate](https://github.com/apps/renovate)! - Update @biomejs/biome peerDependency from 2.0.0-beta.6 to 2.3.8

## 1.0.1

### Patch Changes

- [#681](https://github.com/SiTaggart/lint-config/pull/681) [`eb12489`](https://github.com/SiTaggart/lint-config/commit/eb124899b35b57d0e4813c64691149f32b1aa26a) Thanks [@SiTaggart](https://github.com/SiTaggart)! - fix: ignore generated files by default

## 1.0.0

### Major Changes

- [#665](https://github.com/SiTaggart/lint-config/pull/665) [`b141e2a`](https://github.com/SiTaggart/lint-config/commit/b141e2a59a0d11ee6873ea6eb9351ab0fbfacbf2) Thanks [@renovate](https://github.com/apps/renovate)! - First release using Biome

All notable changes to this project will be documented in this file.
See [Conventional Commits](https://conventionalcommits.org) for commit guidelines.

# [0.7.0](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.6.24...@sitaggart/eslint-config@0.7.0) (2023-08-05)

### Bug Fixes

- **deps:** update all non-major dependencies ([a142845](https://github.com/SiTaggart/lint-config/commit/a142845f7961f854b65cc90e7206676fe10e09ae))
- **deps:** update all non-major dependencies ([2745cc6](https://github.com/SiTaggart/lint-config/commit/2745cc6d6ae3e251d8cab97ba0d49aa2d6fd9d4f))
- **deps:** update all non-major dependencies ([24aee32](https://github.com/SiTaggart/lint-config/commit/24aee321dc037769e9ff8fd1e423ca20b974dac3))
- **deps:** update all non-major dependencies ([9255b8e](https://github.com/SiTaggart/lint-config/commit/9255b8e48311439d299c50efaa6e23c96954934c))
- **deps:** update all non-major dependencies ([34922a7](https://github.com/SiTaggart/lint-config/commit/34922a7c3405f69e7e0d5e98faf8c7e5033b8c92))
- **deps:** update all non-major dependencies ([b21e31f](https://github.com/SiTaggart/lint-config/commit/b21e31fb764c5f1dac53d2b5131403dd88c0e702))
- **deps:** update all non-major dependencies ([90f9d23](https://github.com/SiTaggart/lint-config/commit/90f9d23a69fb1f60743de4e89c2e046bff37a086))
- **deps:** update all non-major dependencies ([041e522](https://github.com/SiTaggart/lint-config/commit/041e52253ae78231724b9cd21a71354b3b9bb78b))
- **deps:** update all non-major dependencies ([742636f](https://github.com/SiTaggart/lint-config/commit/742636f4d2162ce0df15c917ab626acef5d06e22))
- **deps:** update all non-major dependencies ([9ce0cd3](https://github.com/SiTaggart/lint-config/commit/9ce0cd337e5f41d3e9b8f5823a22e5c4a3e27322))
- **deps:** update all non-major dependencies ([a66834e](https://github.com/SiTaggart/lint-config/commit/a66834e65850da49f6c8153f34c63d617ba39f31))
- **deps:** update all non-major dependencies ([2c1338a](https://github.com/SiTaggart/lint-config/commit/2c1338a7bd000c9ce505c76d28883d0ddec71602))
- **deps:** update dependency eslint-plugin-unicorn to v45 ([#625](https://github.com/SiTaggart/lint-config/issues/625)) ([ab21c04](https://github.com/SiTaggart/lint-config/commit/ab21c0409f480550ee8b116c2c651ce88ba606b7))
- **deps:** update dependency eslint-plugin-unicorn to v46 ([#651](https://github.com/SiTaggart/lint-config/issues/651)) ([0e055c5](https://github.com/SiTaggart/lint-config/commit/0e055c50cd1cdafb11306170137bf57b6038f55b))

### Features

- latest version of all packages ([ef3966c](https://github.com/SiTaggart/lint-config/commit/ef3966c4a379a37e546ff2f1d6c276cd34fc8c1a))

## 0.6.24 (2022-10-30)

### Bug Fixes

- **deps:** update all non-major dependencies ([#621](https://github.com/SiTaggart/lint-config/issues/621)) ([b8cca72](https://github.com/SiTaggart/lint-config/commit/b8cca7283e257fa522b7f08041556a8c1927ed27))

## 0.6.23 (2022-10-23)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.6.22 (2022-10-16)

### Bug Fixes

- **deps:** update all non-major dependencies ([603c445](https://github.com/SiTaggart/lint-config/commit/603c445e36bb084a02e117737aeccba6e5f208a8))

## 0.6.21 (2022-10-09)

### Bug Fixes

- **deps:** update dependency eslint-plugin-unicorn to v44 ([ec6dbff](https://github.com/SiTaggart/lint-config/commit/ec6dbff62d7e34c2fe46d9fe8438c1bf45390bf3))

## 0.6.20 (2022-10-02)

### Bug Fixes

- **deps:** update all non-major dependencies ([03f88ca](https://github.com/SiTaggart/lint-config/commit/03f88ca52fe88935d4d2911dff33414376d59b44))

## 0.6.19 (2022-09-25)

### Bug Fixes

- **deps:** update all non-major dependencies ([8c4cd94](https://github.com/SiTaggart/lint-config/commit/8c4cd9427d8fb419ff2ad48b6881eb1cc50eaf66))

## 0.6.18 (2022-09-18)

### Bug Fixes

- **deps:** update all non-major dependencies ([a6b36e4](https://github.com/SiTaggart/lint-config/commit/a6b36e4f2f9e33527ac6cd049dddd2cfe95b23e3))

## 0.6.17 (2022-09-11)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.6.16 (2022-08-28)

### Bug Fixes

- **deps:** update all non-major dependencies ([0cc1a17](https://github.com/SiTaggart/lint-config/commit/0cc1a170a4a8dfd0546be16cd5367245371710f9))

## 0.6.15 (2022-08-21)

### Bug Fixes

- **deps:** update all non-major dependencies ([c3da4dd](https://github.com/SiTaggart/lint-config/commit/c3da4dda6d51ab735319cb3e478187880a653316))

## 0.6.14 (2022-08-14)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.6.13 (2022-07-03)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.6.12 (2022-06-12)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.6.11 (2022-06-05)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.6.10 (2022-05-29)

### Bug Fixes

- **deps:** update dependency eslint-config-airbnb-typescript to v17 ([f2e7fd7](https://github.com/SiTaggart/lint-config/commit/f2e7fd7d751949add2fe1a854030bf0d7047f043))

## 0.6.9 (2022-01-16)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.6.8 (2022-01-09)

### Bug Fixes

- **deps:** update all non-major dependencies ([2694195](https://github.com/SiTaggart/lint-config/commit/2694195f77a2d9a83e227613b25540117b35d427))

## 0.6.7 (2022-01-02)

### Bug Fixes

- **deps:** update dependency eslint-plugin-promise to v6 ([#579](https://github.com/SiTaggart/lint-config/issues/579)) ([b971786](https://github.com/SiTaggart/lint-config/commit/b9717869c5f8c2589424d304060c2bf3b4853b04))

## 0.6.6 (2021-12-26)

### Bug Fixes

- **deps:** update all non-major dependencies ([87d0aa4](https://github.com/SiTaggart/lint-config/commit/87d0aa4b8452a62489fd27dc48d58999a5cc173f))

## 0.6.5 (2021-12-19)

### Bug Fixes

- **deps:** update all non-major dependencies ([e61e787](https://github.com/SiTaggart/lint-config/commit/e61e787283bcfc5af31fadf268f6eb4bdd62b7e1))

## 0.6.4 (2021-12-12)

### Bug Fixes

- **deps:** update dependency eslint-config-airbnb to v19 ([#571](https://github.com/SiTaggart/lint-config/issues/571)) ([07cfe8c](https://github.com/SiTaggart/lint-config/commit/07cfe8cc4ba5802deef64605d669406dae86d7c1))

## 0.6.3 (2021-12-05)

### Bug Fixes

- **deps:** update all non-major dependencies ([9830fc1](https://github.com/SiTaggart/lint-config/commit/9830fc1dcc68b96b72d4b1ec0de62e3a9f8f86a3))

## 0.6.2 (2021-11-28)

**Note:** Version bump only for package @sitaggart/eslint-config

## [0.6.1](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.6.0...@sitaggart/eslint-config@0.6.1) (2021-09-08)

### Bug Fixes

- eslint config exports ([0426ce5](https://github.com/SiTaggart/lint-config/commit/0426ce5bcae649a1da3115288122df731919d0cd))

# [0.6.0](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.243...@sitaggart/eslint-config@0.6.0) (2021-09-07)

### Features

- move to yarn 3 ([#540](https://github.com/SiTaggart/lint-config/issues/540)) ([8263c51](https://github.com/SiTaggart/lint-config/commit/8263c513f585614f2ec20571b651f837161b22bf))

## 0.5.243 (2021-08-29)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.242 (2021-08-15)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.241 (2021-08-08)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.240 (2021-08-01)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.239 (2021-07-25)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.238 (2021-07-18)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.237 (2021-07-11)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.236 (2021-07-04)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.235 (2021-06-27)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.234 (2021-06-20)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.233 (2021-06-06)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.232 (2021-05-30)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.231 (2021-05-23)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.230 (2021-05-16)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.229 (2021-05-09)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.228 (2021-05-02)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.227 (2021-04-25)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.226 (2021-04-18)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.225 (2021-04-11)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.224 (2021-04-04)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.223 (2021-03-28)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.222 (2021-03-21)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.221 (2021-03-14)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.220 (2021-03-07)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.219 (2021-03-07)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.218 (2021-03-07)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.217 (2021-03-07)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.216 (2021-03-07)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.215 (2021-03-07)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.214 (2021-03-07)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.213 (2021-03-07)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.212 (2021-03-07)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.211 (2021-03-07)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.210 (2021-02-24)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.209 (2021-02-24)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.208 (2021-02-24)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.207 (2021-02-24)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.206 (2021-02-24)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.205 (2021-02-24)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.204 (2021-02-23)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.203 (2021-02-23)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.202 (2021-02-23)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.201 (2021-02-23)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.200 (2021-02-23)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.199 (2021-02-23)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.198 (2021-02-23)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.197 (2021-02-23)

### Bug Fixes

- **deps:** update dependency eslint-config-prettier to v8 ([#383](https://github.com/SiTaggart/lint-config/issues/383)) ([2ec051c](https://github.com/SiTaggart/lint-config/commit/2ec051cf0845f27f2a00e94d2d2645bd72957185))

## 0.5.196 (2021-02-23)

### Bug Fixes

- **deps:** update dependency eslint-plugin-unicorn to v28 ([#376](https://github.com/SiTaggart/lint-config/issues/376)) ([e44bee6](https://github.com/SiTaggart/lint-config/commit/e44bee629353d1edf4437f86154cc6ee2740f0e2))

## 0.5.195 (2021-02-23)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.194 (2021-02-23)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.193 (2021-02-23)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.192 (2021-02-22)

### Bug Fixes

- **deps:** update typescript-eslint monorepo to v4.15.2 ([5b3636b](https://github.com/SiTaggart/lint-config/commit/5b3636b586040b94b2cde7b8c84e2e12a26d83e2))

## 0.5.191 (2021-02-22)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.190 (2021-02-17)

### Bug Fixes

- **deps:** update dependency eslint-plugin-jest to v24.1.5 ([5380660](https://github.com/SiTaggart/lint-config/commit/538066038fdf181e8f0e60123c8e91f85dafffd7))

## 0.5.189 (2021-02-17)

### Bug Fixes

- **deps:** update dependency eslint-plugin-jest to v24.1.4 ([5eeca94](https://github.com/SiTaggart/lint-config/commit/5eeca94ac8d9ec97eab7639b00b90678d05eb3d7))

## 0.5.188 (2021-02-15)

### Bug Fixes

- **deps:** update typescript-eslint monorepo to v4.15.1 ([b64513c](https://github.com/SiTaggart/lint-config/commit/b64513c97575c22cc4366b136b88d9e823e14071))

## 0.5.187 (2021-02-13)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.186 (2021-02-10)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.185 (2021-02-10)

### Bug Fixes

- **deps:** update dependency eslint-plugin-promise to v4.3.1 ([92e3194](https://github.com/SiTaggart/lint-config/commit/92e3194eed6e74f2df7640173e0795bdca03e37d))

## 0.5.184 (2021-02-09)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.183 (2021-02-08)

### Bug Fixes

- **deps:** update typescript-eslint monorepo to v4.15.0 ([e71b551](https://github.com/SiTaggart/lint-config/commit/e71b551b29b4cbe978648210320b4d6e7ae485d7))

## 0.5.182 (2021-02-06)

### Bug Fixes

- **deps:** update dependency eslint-config-airbnb-typescript to v12.3.1 ([c57e5b2](https://github.com/SiTaggart/lint-config/commit/c57e5b2fb69f1929a37d655b225d40647a7da838))

## 0.5.181 (2021-02-01)

### Bug Fixes

- **deps:** update typescript-eslint monorepo to v4.14.2 ([2eccc11](https://github.com/SiTaggart/lint-config/commit/2eccc11a59668db99aeed02e6dead939109c9786))

## 0.5.180 (2021-01-31)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.179 (2021-01-25)

### Bug Fixes

- **deps:** update typescript-eslint monorepo to v4.14.1 ([beee0df](https://github.com/SiTaggart/lint-config/commit/beee0df6ef8f703db4690797b398c5d4ce049f24))

## 0.5.178 (2021-01-18)

### Bug Fixes

- **deps:** update dependency eslint-config-prettier to v7.2.0 ([7f5b5e4](https://github.com/SiTaggart/lint-config/commit/7f5b5e46f00d55d199f17125ec427216731fc855))

## 0.5.177 (2021-01-18)

### Bug Fixes

- **deps:** update typescript-eslint monorepo to v4.14.0 ([187908d](https://github.com/SiTaggart/lint-config/commit/187908dd27e49710b20526af20055068d2971ccf))

## 0.5.176 (2021-01-16)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.175 (2021-01-16)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.174 (2021-01-11)

### Bug Fixes

- **deps:** update typescript-eslint monorepo to v4.13.0 ([879e482](https://github.com/SiTaggart/lint-config/commit/879e482ab9c6e8da39b4f3cb7c8ea76247e4c24b))

## 0.5.173 (2021-01-07)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.172 (2021-01-04)

### Bug Fixes

- **deps:** update dependency eslint-plugin-prettier to v3.3.1 ([257f3f3](https://github.com/SiTaggart/lint-config/commit/257f3f3889f27ee6b2cff4b63458b2e8c47122cf))

## 0.5.171 (2021-01-04)

### Bug Fixes

- **deps:** update typescript-eslint monorepo to v4.12.0 ([68c6644](https://github.com/SiTaggart/lint-config/commit/68c664401a37694e5dcb7faef13508fe95f299d9))

## 0.5.170 (2021-01-02)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.169 (2020-12-30)

### Bug Fixes

- **deps:** update dependency eslint-plugin-react to v7.22.0 ([5190088](https://github.com/SiTaggart/lint-config/commit/5190088f77ead8e2080b66ef38665d51f104f7c3))

## 0.5.168 (2020-12-28)

### Bug Fixes

- **deps:** update typescript-eslint monorepo to v4.11.1 ([843fa71](https://github.com/SiTaggart/lint-config/commit/843fa71f9cc69f347d80a952bf906953b74490d7))

## 0.5.167 (2020-12-21)

### Bug Fixes

- **deps:** update typescript-eslint monorepo to v4.11.0 ([43ae978](https://github.com/SiTaggart/lint-config/commit/43ae978aa3d9888104a0956d1dba4148c1df3dc8))

## 0.5.166 (2020-12-19)

### Bug Fixes

- **deps:** update dependency eslint-config-prettier to v7.1.0 ([12f1833](https://github.com/SiTaggart/lint-config/commit/12f1833173ea1a255cf311c702d7afeefb30c9f0))

## 0.5.165 (2020-12-19)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.164 (2020-12-14)

### Bug Fixes

- **deps:** update typescript-eslint monorepo to v4.10.0 ([73d78a7](https://github.com/SiTaggart/lint-config/commit/73d78a7c6d3d9b5648fa3167554556b3835e63a4))

## 0.5.163 (2020-12-14)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.162 (2020-12-14)

### Bug Fixes

- **deps:** update dependency eslint-config-prettier to v7 ([#340](https://github.com/SiTaggart/lint-config/issues/340)) ([4bea9f1](https://github.com/SiTaggart/lint-config/commit/4bea9f17a33194a4b83c4d5d26e64f8baa037b8a))

## 0.5.161 (2020-12-14)

### Bug Fixes

- **deps:** update dependency eslint-plugin-prettier to v3.3.0 ([ae0cd1f](https://github.com/SiTaggart/lint-config/commit/ae0cd1f8f299b8a56367c4932f731c0b94708834))

## 0.5.160 (2020-12-13)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.159 (2020-12-11)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.158 (2020-12-07)

### Bug Fixes

- **deps:** update typescript-eslint monorepo to v4.9.1 ([5093235](https://github.com/SiTaggart/lint-config/commit/509323511546117da63ef6266d4ccfe89dccee39))

## 0.5.157 (2020-12-07)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.156 (2020-12-05)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.155 (2020-12-05)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.154 (2020-12-03)

### Bug Fixes

- **deps:** update dependency eslint-plugin-prettier to v3.2.0 ([d643b79](https://github.com/SiTaggart/lint-config/commit/d643b794e4ea501972dc011b7dc286cbea694d90))

## 0.5.153 (2020-11-30)

### Bug Fixes

- **deps:** update typescript-eslint monorepo to v4.9.0 ([886f143](https://github.com/SiTaggart/lint-config/commit/886f1433035957321093bc6ba481ed5f88327455))

## 0.5.152 (2020-11-28)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.151 (2020-11-23)

### Bug Fixes

- **deps:** update typescript-eslint monorepo to v4.8.2 ([948c911](https://github.com/SiTaggart/lint-config/commit/948c91164233d4eb7a37f5d577265a045533fef8))

## 0.5.150 (2020-11-21)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.149 (2020-11-20)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.148 (2020-11-19)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.147 (2020-11-18)

### Bug Fixes

- **deps:** update dependency eslint-config-standard to v16.0.2 ([f44bd0e](https://github.com/SiTaggart/lint-config/commit/f44bd0e7dcbdd37af359941e84e786993a90118b))

## 0.5.146 (2020-11-17)

### Bug Fixes

- **deps:** update typescript-eslint monorepo to v4.8.1 ([b3cc4b1](https://github.com/SiTaggart/lint-config/commit/b3cc4b1e5adb2e99e370821e2ac809f6a7f962e5))

## 0.5.145 (2020-11-16)

### Bug Fixes

- **deps:** update typescript-eslint monorepo to v4.8.0 ([0bce1ee](https://github.com/SiTaggart/lint-config/commit/0bce1eeb8af78857b77dcef4fb90d824e03da10e))

## 0.5.144 (2020-11-12)

### Bug Fixes

- **deps:** update dependency eslint-plugin-jest to v24.1.3 ([848e4ed](https://github.com/SiTaggart/lint-config/commit/848e4ed155b885177ce2c560a3479093210991e5))

## 0.5.143 (2020-11-12)

### Bug Fixes

- **deps:** update dependency eslint-plugin-jest to v24.1.2 ([b604965](https://github.com/SiTaggart/lint-config/commit/b6049655c8751ef7a81633b16cd291a9de098cc8))

## 0.5.142 (2020-11-12)

### Bug Fixes

- **deps:** update dependency eslint-plugin-jest to v24.1.1 ([19d9f4b](https://github.com/SiTaggart/lint-config/commit/19d9f4b03085401967e2bf6355802d0281937621))

## 0.5.141 (2020-11-10)

### Bug Fixes

- **deps:** update dependency eslint-plugin-standard to v4.1.0 ([e271d3c](https://github.com/SiTaggart/lint-config/commit/e271d3c0e17b6ff78249780a9ff4bd96b0a92943))

## 0.5.140 (2020-11-09)

### Bug Fixes

- **deps:** update typescript-eslint monorepo to v4.7.0 ([9081d83](https://github.com/SiTaggart/lint-config/commit/9081d834ae315662a04fef091b9c001597e3c716))

## 0.5.139 (2020-11-07)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.138 (2020-11-06)

### Bug Fixes

- **deps:** update dependency eslint-config-airbnb to v18.2.1 ([02eabad](https://github.com/SiTaggart/lint-config/commit/02eabadc12b1ee04348e6c644aac158e5e40fe84))

## 0.5.137 (2020-11-02)

### Bug Fixes

- **deps:** update typescript-eslint monorepo to v4.6.1 ([7129e2d](https://github.com/SiTaggart/lint-config/commit/7129e2dcf9b637836928e36f53de0e8d48ad46ea))

## 0.5.136 (2020-11-02)

### Bug Fixes

- **deps:** update dependency eslint-config-standard-jsx to v10 ([#318](https://github.com/SiTaggart/lint-config/issues/318)) ([78e6631](https://github.com/SiTaggart/lint-config/commit/78e663155deaedd1e7388a5370d065fc479caf3f))

## 0.5.135 (2020-11-02)

### Bug Fixes

- **deps:** update dependency eslint-config-standard to v16 ([#317](https://github.com/SiTaggart/lint-config/issues/317)) ([dac640f](https://github.com/SiTaggart/lint-config/commit/dac640f0e631b008eea1da5f991bcc4098a6e5ca))

## 0.5.134 (2020-10-28)

### Bug Fixes

- **deps:** update dependency eslint-config-standard to v15.0.1 ([e5ea462](https://github.com/SiTaggart/lint-config/commit/e5ea462d5e9b8bb1f84e770273b7621317e04381))

## 0.5.133 (2020-10-27)

### Bug Fixes

- **deps:** update dependency eslint-config-prettier to v6.15.0 ([5db2161](https://github.com/SiTaggart/lint-config/commit/5db2161f03610e6209c9e16593dd669bb43191c1))

## 0.5.132 (2020-10-27)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.131 (2020-10-27)

**Note:** Version bump only for package @sitaggart/eslint-config

## 0.5.130 (2020-10-26)

### Bug Fixes

- **deps:** update dependency eslint-plugin-jsx-a11y to v6.4.1 ([f8f2836](https://github.com/SiTaggart/lint-config/commit/f8f2836f2baca3e2ef2bb3d69f5e99bb23f2ecff))

## 0.5.129 (2020-10-26)

### Bug Fixes

- **deps:** update typescript-eslint monorepo to v4.6.0 ([d6de5b5](https://github.com/SiTaggart/lint-config/commit/d6de5b5f3c424bd275f084f4551b4b4e1a53ae67))

## 0.5.128 (2020-10-26)

**Note:** Version bump only for package @sitaggart/eslint-config

## [0.5.127](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.126...@sitaggart/eslint-config@0.5.127) (2020-10-26)

### Bug Fixes

- **deps:** update dependency eslint-config-standard to v15 ([#308](https://github.com/SiTaggart/lint-config/issues/308)) ([ee489e3](https://github.com/SiTaggart/lint-config/commit/ee489e34d1015bf6c2c54eb0ab2b0a426dbb2c88))

## [0.5.126](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.125...@sitaggart/eslint-config@0.5.126) (2020-10-26)

### Bug Fixes

- **deps:** update dependency eslint-config-standard-jsx to v9 ([#307](https://github.com/SiTaggart/lint-config/issues/307)) ([ccfa1a2](https://github.com/SiTaggart/lint-config/commit/ccfa1a227c94af2fcc781b722c88f59ffde88e71))

## [0.5.125](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.124...@sitaggart/eslint-config@0.5.125) (2020-10-26)

### Bug Fixes

- **deps:** update dependency eslint-plugin-jsx-a11y to v6.4.0 ([9b2749e](https://github.com/SiTaggart/lint-config/commit/9b2749e13deafbd23af9c3585b6b71b8d63d925d))

## [0.5.124](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.123...@sitaggart/eslint-config@0.5.124) (2020-10-24)

### Bug Fixes

- **deps:** update dependency eslint-plugin-unicorn to v23 ([#296](https://github.com/SiTaggart/lint-config/issues/296)) ([05617e9](https://github.com/SiTaggart/lint-config/commit/05617e91aaa9b6c58f53e8b56f8628808cf08662))

## [0.5.123](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.122...@sitaggart/eslint-config@0.5.123) (2020-10-22)

### Bug Fixes

- **deps:** update dependency eslint-plugin-standard to v4.0.2 ([5b8e803](https://github.com/SiTaggart/lint-config/commit/5b8e803dbd005498754e5662299e35701789212a))

## [0.5.122](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.121...@sitaggart/eslint-config@0.5.122) (2020-10-21)

### Bug Fixes

- **deps:** update dependency eslint-config-prettier to v6.14.0 ([eefd0c8](https://github.com/SiTaggart/lint-config/commit/eefd0c8196ef284580766f3f942f85f317f023ae))

## [0.5.121](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.120...@sitaggart/eslint-config@0.5.121) (2020-10-20)

### Bug Fixes

- **deps:** update dependency eslint-plugin-react-hooks to v4.2.0 ([e214cbb](https://github.com/SiTaggart/lint-config/commit/e214cbb0eb86c5683661432a7db79abf76ae9518))

## [0.5.120](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.119...@sitaggart/eslint-config@0.5.120) (2020-10-20)

### Bug Fixes

- **deps:** update dependency eslint-plugin-react to v7.21.5 ([c227674](https://github.com/SiTaggart/lint-config/commit/c227674249848888b5c6afdb0518f1d97d0bc3aa))

## [0.5.119](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.118...@sitaggart/eslint-config@0.5.119) (2020-10-16)

### Bug Fixes

- **deps:** update dependency eslint-config-prettier to v6.13.0 ([f6ac449](https://github.com/SiTaggart/lint-config/commit/f6ac449e33dd6e957093cb163c2ec6912984f7b7))

## [0.5.118](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.117...@sitaggart/eslint-config@0.5.118) (2020-10-09)

### Bug Fixes

- **deps:** update dependency eslint-plugin-react to v7.21.4 ([cc17dd6](https://github.com/SiTaggart/lint-config/commit/cc17dd6fcbe5846177f64e878d00043457492d88))

## [0.5.117](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.116...@sitaggart/eslint-config@0.5.117) (2020-10-06)

### Bug Fixes

- **deps:** update dependency eslint-plugin-jest to v24.1.0 ([9114478](https://github.com/SiTaggart/lint-config/commit/91144782f0ad35be31f3b18e91e260169f2c139c))

## [0.5.116](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.115...@sitaggart/eslint-config@0.5.116) (2020-10-02)

### Bug Fixes

- **deps:** update dependency eslint-plugin-react to v7.21.3 ([770a6c2](https://github.com/SiTaggart/lint-config/commit/770a6c210f16c8af1c8c0a060a834e1e396bea66))

## [0.5.115](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.114...@sitaggart/eslint-config@0.5.115) (2020-09-28)

### Bug Fixes

- **deps:** update dependency eslint-plugin-cypress to v2.11.2 ([b46bf8d](https://github.com/SiTaggart/lint-config/commit/b46bf8df39f3a2530c82f429776d3a052f96b860))

## [0.5.114](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.113...@sitaggart/eslint-config@0.5.114) (2020-09-28)

### Bug Fixes

- **deps:** update dependency eslint-plugin-import to v2.22.1 ([f7839b8](https://github.com/SiTaggart/lint-config/commit/f7839b86dcd900ccf7bdc89110b94d781f9060cf))

## [0.5.113](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.112...@sitaggart/eslint-config@0.5.113) (2020-09-26)

### Bug Fixes

- **deps:** update dependency eslint-plugin-jest to v24 ([#267](https://github.com/SiTaggart/lint-config/issues/267)) ([8401e08](https://github.com/SiTaggart/lint-config/commit/8401e08d2bc09d246a6b55f5c4ba33545fe81840))

## [0.5.112](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.111...@sitaggart/eslint-config@0.5.112) (2020-09-25)

### Bug Fixes

- **deps:** update dependency eslint-config-prettier to v6.12.0 ([dceb1d5](https://github.com/SiTaggart/lint-config/commit/dceb1d542290badfa9fb7c60e58e5cb013c22f67))

## [0.5.111](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.110...@sitaggart/eslint-config@0.5.111) (2020-09-25)

### Bug Fixes

- **deps:** update dependency eslint-plugin-react to v7.21.2 ([96143b1](https://github.com/SiTaggart/lint-config/commit/96143b102db7b47ab8b22f22f05dcebfedc64049))

## [0.5.110](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.109...@sitaggart/eslint-config@0.5.110) (2020-09-24)

### Bug Fixes

- **deps:** update dependency eslint-plugin-react to v7.21.1 ([568f2e2](https://github.com/SiTaggart/lint-config/commit/568f2e2226275dc181fafef12b0e26ebaf3bceb0))

## [0.5.109](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.108...@sitaggart/eslint-config@0.5.109) (2020-09-23)

### Bug Fixes

- **deps:** update dependency eslint-plugin-react to v7.21.0 ([5a4919d](https://github.com/SiTaggart/lint-config/commit/5a4919d2f0244db6382024c96cadf4e61fe907b3))

## [0.5.108](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.107...@sitaggart/eslint-config@0.5.108) (2020-09-23)

### Bug Fixes

- **deps:** update dependency eslint-plugin-unicorn to v22 ([#278](https://github.com/SiTaggart/lint-config/issues/278)) ([f02457e](https://github.com/SiTaggart/lint-config/commit/f02457efea906afab1373f0a16f9815ea877eaae))

## [0.5.107](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.106...@sitaggart/eslint-config@0.5.107) (2020-09-11)

### Bug Fixes

- **deps:** update dependency eslint-plugin-react-hooks to v4.1.2 ([80518b0](https://github.com/SiTaggart/lint-config/commit/80518b018c1d2b91fc743dfd338074114c053c7e))

## [0.5.106](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.105...@sitaggart/eslint-config@0.5.106) (2020-09-10)

### Bug Fixes

- **deps:** update dependency eslint-plugin-react-hooks to v4.1.1 ([cb0884b](https://github.com/SiTaggart/lint-config/commit/cb0884b71ba910fb65ec1083c1c043562676195e))

## [0.5.105](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.104...@sitaggart/eslint-config@0.5.105) (2020-08-29)

### Bug Fixes

- **deps:** update dependency eslint-plugin-unicorn to v21 ([#239](https://github.com/SiTaggart/lint-config/issues/239)) ([365995c](https://github.com/SiTaggart/lint-config/commit/365995c2588ee8327d5d92f9805da6ed7362ac75))

## [0.5.104](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.103...@sitaggart/eslint-config@0.5.104) (2020-08-17)

### Bug Fixes

- **deps:** update dependency eslint-plugin-react-hooks to v4.1.0 ([2abff09](https://github.com/SiTaggart/lint-config/commit/2abff092e1ca3c048817e0962d78b9a1143f3949))

## [0.5.103](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.102...@sitaggart/eslint-config@0.5.103) (2020-08-12)

### Bug Fixes

- **deps:** update dependency eslint-plugin-react to v7.20.6 ([0ca4273](https://github.com/SiTaggart/lint-config/commit/0ca42736fcd8b1986edbad6856329ddd82938352))

## [0.5.102](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.101...@sitaggart/eslint-config@0.5.102) (2020-07-30)

### Bug Fixes

- **deps:** update dependency eslint-plugin-jest to v23.20.0 ([943202f](https://github.com/SiTaggart/lint-config/commit/943202fdc190916aa70e9803929b43842f3da76f))

## [0.5.101](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.100...@sitaggart/eslint-config@0.5.101) (2020-07-28)

### Bug Fixes

- **deps:** update dependency eslint-plugin-react to v7.20.5 ([91f4123](https://github.com/SiTaggart/lint-config/commit/91f41230f1e4cb45dd595f1ab0b973cf4af2b9c4))

## [0.5.100](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.99...@sitaggart/eslint-config@0.5.100) (2020-07-27)

### Bug Fixes

- **deps:** update dependency eslint-plugin-jest to v23.19.0 ([b2cd05e](https://github.com/SiTaggart/lint-config/commit/b2cd05ec5d55070e8a0acfb57b8d151fc1289717))

## [0.5.99](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.98...@sitaggart/eslint-config@0.5.99) (2020-07-27)

### Bug Fixes

- **deps:** update dependency eslint-plugin-react to v7.20.4 ([fe0a00e](https://github.com/SiTaggart/lint-config/commit/fe0a00e582b42fac8b416d76e391ecc4f0fb381f))

## [0.5.98](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.97...@sitaggart/eslint-config@0.5.98) (2020-07-26)

### Bug Fixes

- **deps:** update dependency eslint-plugin-jest to v23.18.2 ([9c0a9c2](https://github.com/SiTaggart/lint-config/commit/9c0a9c237afc2d19d282d46a96248f02f9cd4acd))

## [0.5.97](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.96...@sitaggart/eslint-config@0.5.97) (2020-07-26)

### Bug Fixes

- **deps:** update dependency eslint-plugin-jest to v23.18.1 ([abce257](https://github.com/SiTaggart/lint-config/commit/abce2572f58d3c920d03631b1afc5654631cfb1a))

## [0.5.96](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.95...@sitaggart/eslint-config@0.5.96) (2020-07-13)

### Bug Fixes

- **deps:** update dependency eslint-plugin-react-hooks to v4.0.8 ([a802bf7](https://github.com/SiTaggart/lint-config/commit/a802bf727eea365c69f6d3e8eb79762c9a3c730e))

## [0.5.95](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.94...@sitaggart/eslint-config@0.5.95) (2020-07-10)

### Bug Fixes

- **deps:** update dependency eslint-plugin-react-hooks to v4.0.7 ([bf2672a](https://github.com/SiTaggart/lint-config/commit/bf2672a90163d3f45c30589eb2fcd16be717e0fa))

## [0.5.94](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.93...@sitaggart/eslint-config@0.5.94) (2020-07-07)

### Bug Fixes

- **deps:** update dependency eslint-plugin-react-hooks to v4.0.6 ([854aea2](https://github.com/SiTaggart/lint-config/commit/854aea22862544f09b30b4896aad7e391e9eef5c))

## [0.5.93](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.92...@sitaggart/eslint-config@0.5.93) (2020-07-05)

### Bug Fixes

- **deps:** update dependency eslint-plugin-jest to v23.18.0 ([97eb89f](https://github.com/SiTaggart/lint-config/commit/97eb89fb920a9a5babc299435636413a14ead1f5))

## [0.5.92](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.91...@sitaggart/eslint-config@0.5.92) (2020-06-30)

### Bug Fixes

- **deps:** update dependency eslint-plugin-react to v7.20.3 ([1558652](https://github.com/SiTaggart/lint-config/commit/15586520d06052098410f7c4ac3ce1988aac8412))

## [0.5.91](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.90...@sitaggart/eslint-config@0.5.91) (2020-06-30)

### Bug Fixes

- **deps:** update dependency eslint-plugin-react-hooks to v4.0.5 ([6d407f6](https://github.com/SiTaggart/lint-config/commit/6d407f6890730c977a003f5ec43b8af077fb454b))

## [0.5.90](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.89...@sitaggart/eslint-config@0.5.90) (2020-06-29)

### Bug Fixes

- **deps:** update dependency eslint-plugin-react to v7.20.2 ([2075882](https://github.com/SiTaggart/lint-config/commit/2075882d9987979f0bac105bab721c5d1dd1daad))

## [0.5.89](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.88...@sitaggart/eslint-config@0.5.89) (2020-06-28)

### Bug Fixes

- **deps:** update dependency eslint-plugin-react to v7.20.1 ([9dd4a6b](https://github.com/SiTaggart/lint-config/commit/9dd4a6bca09a08aef4158d33abb5259e1f988b05))

## [0.5.88](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.87...@sitaggart/eslint-config@0.5.88) (2020-06-27)

### Bug Fixes

- **deps:** update dependency eslint-plugin-import to v2.22.0 ([884e287](https://github.com/SiTaggart/lint-config/commit/884e2870ae7a1098fdfccdda008a54728d0c0d77))

## [0.5.87](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.86...@sitaggart/eslint-config@0.5.87) (2020-06-23)

### Bug Fixes

- **deps:** update dependency eslint-plugin-jest to v23.17.1 ([3883941](https://github.com/SiTaggart/lint-config/commit/38839416b946404d37b3bea7057df01d1bb36f9e))

## [0.5.86](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.85...@sitaggart/eslint-config@0.5.86) (2020-06-23)

### Bug Fixes

- **deps:** update dependency eslint-plugin-jest to v23.17.0 ([fff77b2](https://github.com/SiTaggart/lint-config/commit/fff77b2e0dbdca795ba01f211cc19a78c1c15edd))

## [0.5.85](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.84...@sitaggart/eslint-config@0.5.85) (2020-06-21)

### Bug Fixes

- **deps:** update dependency eslint-plugin-jest to v23.16.0 ([bb4d608](https://github.com/SiTaggart/lint-config/commit/bb4d60805c2b304b3ca66238d2efaa3673633a04))

## [0.5.84](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.83...@sitaggart/eslint-config@0.5.84) (2020-06-21)

### Bug Fixes

- **deps:** update dependency eslint-plugin-jest to v23.14.0 ([43196a2](https://github.com/SiTaggart/lint-config/commit/43196a21696ef3cdf31c7d96a1247962eb8978c5))

## [0.5.83](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.82...@sitaggart/eslint-config@0.5.83) (2020-06-19)

### Bug Fixes

- **deps:** update dependency eslint-plugin-jsx-a11y to v6.3.1 ([123d55c](https://github.com/SiTaggart/lint-config/commit/123d55cb480b4ebe18c1284bf1654af2bf880e54))

## [0.5.82](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.81...@sitaggart/eslint-config@0.5.82) (2020-06-18)

### Bug Fixes

- **deps:** update dependency eslint-config-airbnb to v18.2.0 ([4fb4e2a](https://github.com/SiTaggart/lint-config/commit/4fb4e2a7a0c4fb504efd5c5cd32e90cd88537e6d))

## [0.5.81](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.80...@sitaggart/eslint-config@0.5.81) (2020-06-18)

### Bug Fixes

- **deps:** update dependency eslint-plugin-jsx-a11y to v6.3.0 ([d8a7f2e](https://github.com/SiTaggart/lint-config/commit/d8a7f2e37da9f7920bab2b5e61f7a02f33fcfb61))

## [0.5.80](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.79...@sitaggart/eslint-config@0.5.80) (2020-06-15)

### Bug Fixes

- **deps:** update dependency eslint-plugin-prettier to v3.1.4 ([0c438b4](https://github.com/SiTaggart/lint-config/commit/0c438b46049eb30fbf80e2a317d24d87f9c3f125))

## [0.5.79](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.78...@sitaggart/eslint-config@0.5.79) (2020-06-10)

### Bug Fixes

- **deps:** update dependency eslint-plugin-import to v2.21.2 ([d239ca7](https://github.com/SiTaggart/lint-config/commit/d239ca701e61b506986067c607cdf30dcf08615e))

## [0.5.78](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.77...@sitaggart/eslint-config@0.5.78) (2020-06-08)

### Bug Fixes

- **deps:** update dependency eslint-plugin-import to v2.21.1 ([014f1d5](https://github.com/SiTaggart/lint-config/commit/014f1d565d31feeae16e79b15fa35ff9538f4012))

## [0.5.77](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.76...@sitaggart/eslint-config@0.5.77) (2020-06-08)

### Bug Fixes

- **deps:** update dependency eslint-plugin-import to v2.21.0 ([d32368e](https://github.com/SiTaggart/lint-config/commit/d32368ee9671fb1c31404f31f309046df51878cf))

## [0.5.76](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.75...@sitaggart/eslint-config@0.5.76) (2020-05-28)

### Bug Fixes

- **deps:** update dependency eslint-plugin-cypress to v2.11.1 ([c6baf4a](https://github.com/SiTaggart/lint-config/commit/c6baf4a161153153b2b7da6cddd34ed5074c0a67))

## [0.5.75](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.74...@sitaggart/eslint-config@0.5.75) (2020-05-27)

### Bug Fixes

- **deps:** update dependency eslint-plugin-unicorn to v20.1.0 ([2cb4f1a](https://github.com/SiTaggart/lint-config/commit/2cb4f1ac7aecba5a24223555b053441adf79744e))

## [0.5.74](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.73...@sitaggart/eslint-config@0.5.74) (2020-05-27)

### Bug Fixes

- **deps:** update dependency eslint-plugin-react-hooks to v4.0.4 ([c9c86b0](https://github.com/SiTaggart/lint-config/commit/c9c86b0c18358f09ba5262244195d74846b53227))

## [0.5.73](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.72...@sitaggart/eslint-config@0.5.73) (2020-05-27)

### Bug Fixes

- **deps:** update dependency eslint-plugin-jest to v23.13.2 ([c778376](https://github.com/SiTaggart/lint-config/commit/c7783760b72fbf5122d8c74dd5d8313671bf0942))

## [0.5.72](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.71...@sitaggart/eslint-config@0.5.72) (2020-05-26)

### Bug Fixes

- **deps:** update dependency eslint-plugin-react-hooks to v4.0.3 ([b900f73](https://github.com/SiTaggart/lint-config/commit/b900f733006e37d08986c1c54553f634ac9b9b84))

## [0.5.71](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.70...@sitaggart/eslint-config@0.5.71) (2020-05-25)

### Bug Fixes

- **deps:** update dependency eslint-plugin-eslint-comments to v3.2.0 ([e7689b3](https://github.com/SiTaggart/lint-config/commit/e7689b3aa40e20baf0b02ae8b63652274b291679))

## [0.5.70](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.69...@sitaggart/eslint-config@0.5.70) (2020-05-23)

### Bug Fixes

- **deps:** update dependency eslint-plugin-unicorn to v20 ([#183](https://github.com/SiTaggart/lint-config/issues/183)) ([1d0da28](https://github.com/SiTaggart/lint-config/commit/1d0da284648ed14dae19d913144668d8f84bd2d6))

## [0.5.69](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.68...@sitaggart/eslint-config@0.5.69) (2020-05-17)

### Bug Fixes

- **deps:** update dependency eslint-plugin-jest to v23.13.1 ([4984bde](https://github.com/SiTaggart/lint-config/commit/4984bded3fa94a6b999ac44d3a913baea98b27c8))

## [0.5.68](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.67...@sitaggart/eslint-config@0.5.68) (2020-05-16)

### Bug Fixes

- **deps:** update dependency eslint-plugin-jest to v23.13.0 ([cb15417](https://github.com/SiTaggart/lint-config/commit/cb154175bddb1271b769b1b4146d37106652971d))

## [0.5.67](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.66...@sitaggart/eslint-config@0.5.67) (2020-05-13)

### Bug Fixes

- **deps:** update dependency eslint-plugin-react-hooks to v4.0.2 ([4a2eb12](https://github.com/SiTaggart/lint-config/commit/4a2eb1262c6f1ddd462b9cbae0bd979da77f7a81))

## [0.5.66](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.65...@sitaggart/eslint-config@0.5.66) (2020-05-13)

### Bug Fixes

- **deps:** update dependency eslint-plugin-react to v7.20.0 ([e6dfd5f](https://github.com/SiTaggart/lint-config/commit/e6dfd5f4c3df5181451d02733a6acdc876e22fbd))

## [0.5.65](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.64...@sitaggart/eslint-config@0.5.65) (2020-05-12)

### Bug Fixes

- **deps:** update dependency eslint-plugin-jest to v23.11.0 ([3fb3547](https://github.com/SiTaggart/lint-config/commit/3fb3547909864f0922642706595f372764cd839d))

## [0.5.64](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.63...@sitaggart/eslint-config@0.5.64) (2020-05-12)

### Bug Fixes

- **deps:** update dependency eslint-plugin-react-hooks to v4.0.1 ([9921e15](https://github.com/SiTaggart/lint-config/commit/9921e15d9fd588ab8b5bf4121ea88de43a2922d8))

## [0.5.63](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.62...@sitaggart/eslint-config@0.5.63) (2020-05-10)

### Bug Fixes

- **deps:** update dependency eslint-plugin-react-hooks to v4 ([#171](https://github.com/SiTaggart/lint-config/issues/171)) ([9ff8b72](https://github.com/SiTaggart/lint-config/commit/9ff8b7271962ac95420828a0bf9358a65b75ac65))

## [0.5.62](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.61...@sitaggart/eslint-config@0.5.62) (2020-05-09)

### Bug Fixes

- **deps:** update dependency eslint-plugin-jest to v23.10.0 ([eec81b3](https://github.com/SiTaggart/lint-config/commit/eec81b306456606ade0fc6ee2a91d4f631acafd6))

## [0.5.61](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.60...@sitaggart/eslint-config@0.5.61) (2020-05-04)

### Bug Fixes

- **deps:** update dependency eslint-plugin-jest to v23.9.0 ([738b427](https://github.com/SiTaggart/lint-config/commit/738b42746cf0f8ab609079c5410e968cd041d684))

## [0.5.60](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.59...@sitaggart/eslint-config@0.5.60) (2020-05-02)

### Bug Fixes

- **deps:** update dependency eslint-plugin-unicorn to v19 ([#169](https://github.com/SiTaggart/lint-config/issues/169)) ([0126b9c](https://github.com/SiTaggart/lint-config/commit/0126b9c7b2b8c562c6941ea157add30b53d86ac1))

## [0.5.59](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.58...@sitaggart/eslint-config@0.5.59) (2020-04-21)

### Bug Fixes

- **deps:** update dependency eslint-config-prettier to v6.11.0 ([908a37f](https://github.com/SiTaggart/lint-config/commit/908a37fd49f12e268e16ab9a81a4dca89d8526fa))

## [0.5.58](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.57...@sitaggart/eslint-config@0.5.58) (2020-04-13)

### Bug Fixes

- **deps:** update dependency eslint-plugin-prettier to v3.1.3 ([c454077](https://github.com/SiTaggart/lint-config/commit/c454077be598c798a77ae631c010d1c0038e05ef))

## [0.5.57](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.56...@sitaggart/eslint-config@0.5.57) (2020-03-29)

### Bug Fixes

- remove arrow-parens rule as prettier 2.0 does this by default now ([ed5a6b9](https://github.com/SiTaggart/lint-config/commit/ed5a6b96a3740bc83f48a090113a939112a1448f))

## [0.5.56](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.55...@sitaggart/eslint-config@0.5.56) (2020-03-29)

### Bug Fixes

- **deps:** update dependency eslint-plugin-unicorn to v18 ([#153](https://github.com/SiTaggart/lint-config/issues/153)) ([d4b1bbb](https://github.com/SiTaggart/lint-config/commit/d4b1bbba11e52af2bccf68c23627d56bfa841768))

## [0.5.55](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.54...@sitaggart/eslint-config@0.5.55) (2020-03-29)

### Bug Fixes

- **deps:** update dependency eslint-plugin-react-hooks to v3 ([#154](https://github.com/SiTaggart/lint-config/issues/154)) ([8b71ead](https://github.com/SiTaggart/lint-config/commit/8b71ead4ee92849337140a5f9e564310becc93a1))

## [0.5.54](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.53...@sitaggart/eslint-config@0.5.54) (2020-03-29)

### Bug Fixes

- **deps:** update dependency eslint-plugin-import to v2.20.2 ([f560cc9](https://github.com/SiTaggart/lint-config/commit/f560cc97afc3973b2db382b69a4a5f5aaf154662))

## [0.5.53](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.52...@sitaggart/eslint-config@0.5.53) (2020-03-28)

### Bug Fixes

- **deps:** update dependency eslint-plugin-node to v11.1.0 ([9d0a238](https://github.com/SiTaggart/lint-config/commit/9d0a2381bc563c6341fca801e6b24d8b6dcab926))

## [0.5.52](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.51...@sitaggart/eslint-config@0.5.52) (2020-03-22)

### Bug Fixes

- **deps:** update dependency eslint-config-prettier to v6.10.1 ([8134429](https://github.com/SiTaggart/lint-config/commit/8134429d69b2bc87e934d0a69e3c1829a3f43562))

## [0.5.51](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.50...@sitaggart/eslint-config@0.5.51) (2020-03-20)

### Bug Fixes

- **deps:** update dependency eslint-config-standard to v14.1.1 ([fda1258](https://github.com/SiTaggart/lint-config/commit/fda1258afdbeb6d7b4b1dc41c99eb3fd86d38329))

## [0.5.50](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.49...@sitaggart/eslint-config@0.5.50) (2020-03-19)

### Bug Fixes

- **deps:** update dependency eslint-plugin-react-hooks to v2.5.1 ([e1fc873](https://github.com/SiTaggart/lint-config/commit/e1fc873cf57078bf3792370ffc0b2cdd422dfa51))

## [0.5.49](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.48...@sitaggart/eslint-config@0.5.49) (2020-03-14)

### Bug Fixes

- **deps:** update dependency eslint-plugin-unicorn to v17 ([#143](https://github.com/SiTaggart/lint-config/issues/143)) ([4226187](https://github.com/SiTaggart/lint-config/commit/42261877927fb587effa2adbf151ef0aedf0e8f9))

## [0.5.48](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.47...@sitaggart/eslint-config@0.5.48) (2020-03-13)

### Bug Fixes

- **deps:** update dependency eslint-config-airbnb to v18.1.0 ([0f1157f](https://github.com/SiTaggart/lint-config/commit/0f1157ffc6f870a8befe6845e5c2f61bd20565d4))

## [0.5.47](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.46...@sitaggart/eslint-config@0.5.47) (2020-03-06)

### Bug Fixes

- **deps:** update dependency eslint-plugin-react to v7.19.0 ([8081e2e](https://github.com/SiTaggart/lint-config/commit/8081e2ea260ae19b16072dae375fa6cf108b7783))

## [0.5.46](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.45...@sitaggart/eslint-config@0.5.46) (2020-03-06)

### Bug Fixes

- **deps:** update dependency eslint-plugin-jest to v23.8.2 ([e43ed82](https://github.com/SiTaggart/lint-config/commit/e43ed8201051194329979c9efb7b0a18a25686c5))

## [0.5.45](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.44...@sitaggart/eslint-config@0.5.45) (2020-03-02)

### Bug Fixes

- **deps:** update dependency babel-eslint to v10.1.0 ([#136](https://github.com/SiTaggart/lint-config/issues/136)) ([fcb9d4a](https://github.com/SiTaggart/lint-config/commit/fcb9d4afd0a7efdee96b7061849f32fe43ff2a36))

## [0.5.44](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.43...@sitaggart/eslint-config@0.5.44) (2020-02-29)

### Bug Fixes

- **deps:** update dependency eslint-plugin-jest to v23.8.1 ([6eca604](https://github.com/SiTaggart/lint-config/commit/6eca6045028b4fea746e7004d4c795d14bc50e12))

## [0.5.43](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.42...@sitaggart/eslint-config@0.5.43) (2020-02-26)

### Bug Fixes

- **deps:** update dependency eslint-plugin-react-hooks to v2.5.0 ([59a09bc](https://github.com/SiTaggart/lint-config/commit/59a09bc328243c31771f732dc3ebc09129e2aa71))

## [0.5.42](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.41...@sitaggart/eslint-config@0.5.42) (2020-02-23)

### Bug Fixes

- **deps:** update dependency eslint-plugin-jest to v23.8.0 ([0068ba5](https://github.com/SiTaggart/lint-config/commit/0068ba5f139856f8d0019b8cc260d56a9a0e9a33))

## [0.5.41](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.40...@sitaggart/eslint-config@0.5.41) (2020-02-19)

### Bug Fixes

- **deps:** update dependency eslint-plugin-cypress to v2.10.3 ([25968b1](https://github.com/SiTaggart/lint-config/commit/25968b1d48b4ebb8dc0d6bf2d8b1f2f4a886e099))

## [0.5.40](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.39...@sitaggart/eslint-config@0.5.40) (2020-02-18)

### Bug Fixes

- **deps:** update dependency eslint-plugin-cypress to v2.10.2 ([4d0a79c](https://github.com/SiTaggart/lint-config/commit/4d0a79c171e7a69ea248e377303cc79f33167ad0))

## [0.5.39](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.38...@sitaggart/eslint-config@0.5.39) (2020-02-17)

### Bug Fixes

- **deps:** update dependency eslint-plugin-react-hooks to v2.4.0 ([ab765f8](https://github.com/SiTaggart/lint-config/commit/ab765f8e5fbc1edbb4a7d23ed5af3534fdf8960b))

## [0.5.38](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.37...@sitaggart/eslint-config@0.5.38) (2020-02-14)

### Bug Fixes

- **deps:** update dependency eslint-plugin-cypress to v2.10.1 ([590fe35](https://github.com/SiTaggart/lint-config/commit/590fe35c1278f9d9d41c644e73c63a5804c3a596))

## [0.5.37](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.36...@sitaggart/eslint-config@0.5.37) (2020-02-14)

### Bug Fixes

- **deps:** update dependency eslint-plugin-cypress to v2.10.0 ([908d8dc](https://github.com/SiTaggart/lint-config/commit/908d8dca0e59ed4452ada2a002f87a76dd06e96d))

## [0.5.36](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.35...@sitaggart/eslint-config@0.5.36) (2020-02-12)

### Bug Fixes

- **deps:** update dependency eslint-plugin-unicorn to v16.1.1 ([1f56713](https://github.com/SiTaggart/lint-config/commit/1f56713bf49484fae13ee8dec039d4f3631ea84a))

## [0.5.35](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.34...@sitaggart/eslint-config@0.5.35) (2020-02-12)

### Bug Fixes

- **deps:** update dependency eslint-plugin-unicorn to v16 ([#112](https://github.com/SiTaggart/lint-config/issues/112)) ([64b25d6](https://github.com/SiTaggart/lint-config/commit/64b25d68faba1cdb05965bcb91acb79ef50bcad4))

## [0.5.34](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.33...@sitaggart/eslint-config@0.5.34) (2020-02-07)

### Bug Fixes

- **deps:** update dependency eslint-plugin-jest to v23.7.0 ([0cb633d](https://github.com/SiTaggart/lint-config/commit/0cb633d102a91d78a626d03644acc717e2c9111e))

## [0.5.33](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.32...@sitaggart/eslint-config@0.5.33) (2020-02-05)

### Bug Fixes

- **deps:** update dependency eslint-plugin-cypress to v2.9.0 ([d126d05](https://github.com/SiTaggart/lint-config/commit/d126d05fd6250981a197b8b2696e3cbf55b4bcdb))

## [0.5.32](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.31...@sitaggart/eslint-config@0.5.32) (2020-02-03)

### Bug Fixes

- **deps:** update dependency eslint-plugin-react to v7.18.3 ([d5ab279](https://github.com/SiTaggart/lint-config/commit/d5ab279cf935a7a29a2069686b86f32bb69d125e))

## [0.5.31](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.30...@sitaggart/eslint-config@0.5.31) (2020-02-02)

### Bug Fixes

- **deps:** update dependency eslint-plugin-import to v2.20.1 ([4e22eb3](https://github.com/SiTaggart/lint-config/commit/4e22eb3af3e339a33269087048c85d6cce952f27))

## [0.5.30](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.29...@sitaggart/eslint-config@0.5.30) (2020-02-02)

### Bug Fixes

- **deps:** update dependency eslint-plugin-react to v7.18.2 ([80569d2](https://github.com/SiTaggart/lint-config/commit/80569d20c24c7c24b47d3a23d50c33dbfa3c0040))

## [0.5.29](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.28...@sitaggart/eslint-config@0.5.29) (2020-02-01)

### Bug Fixes

- **deps:** update dependency eslint-plugin-react to v7.18.1 ([b2ace54](https://github.com/SiTaggart/lint-config/commit/b2ace5464b1d9c4c69ca0e61f4d9be69fac28392))

## [0.5.28](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.27...@sitaggart/eslint-config@0.5.28) (2020-01-28)

### Bug Fixes

- **deps:** update dependency eslint-config-prettier to v6.10.0 ([0601818](https://github.com/SiTaggart/lint-config/commit/0601818f7efbb901b9f40effe56b2930f320310b))

## [0.5.27](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.26...@sitaggart/eslint-config@0.5.27) (2020-01-24)

### Bug Fixes

- **deps:** update dependency eslint-plugin-node to v11 ([#89](https://github.com/SiTaggart/lint-config/issues/89)) ([0a98494](https://github.com/SiTaggart/lint-config/commit/0a984942a858686871d8c4fb81a6c19dbc8504b0))

## [0.5.26](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.25...@sitaggart/eslint-config@0.5.26) (2020-01-16)

### Bug Fixes

- **deps:** update dependency eslint-plugin-react to v7.18.0 ([1ab952f](https://github.com/SiTaggart/lint-config/commit/1ab952f2a030c551bdb0b34657377d0e34f6d09f))

## [0.5.25](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.24...@sitaggart/eslint-config@0.5.25) (2020-01-12)

### Bug Fixes

- **deps:** update dependency eslint-plugin-jest to v23.6.0 ([9bc3919](https://github.com/SiTaggart/lint-config/commit/9bc3919e9cb9bae37b9f98e569c613c82ffd9f1e))

## [0.5.24](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.23...@sitaggart/eslint-config@0.5.24) (2020-01-12)

### Bug Fixes

- **deps:** update dependency eslint-plugin-jest to v23.5.0 ([d64e8da](https://github.com/SiTaggart/lint-config/commit/d64e8dae793dfe2c9ce464b5ba067730f47f70ba))

## [0.5.23](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.22...@sitaggart/eslint-config@0.5.23) (2020-01-11)

### Bug Fixes

- **deps:** update dependency eslint-plugin-import to v2.20.0 ([09979f6](https://github.com/SiTaggart/lint-config/commit/09979f6d2d8985b47280ebe02af018aa1a28dc05))

## [0.5.22](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.21...@sitaggart/eslint-config@0.5.22) (2020-01-10)

### Bug Fixes

- **deps:** update dependency eslint-plugin-jest to v23.4.0 ([4e001be](https://github.com/SiTaggart/lint-config/commit/4e001bee72e247c88e47d631757581d530a186a4))

## [0.5.21](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.20...@sitaggart/eslint-config@0.5.21) (2020-01-04)

### Bug Fixes

- **deps:** update dependency eslint-plugin-jest to v23.3.0 ([2d5e7df](https://github.com/SiTaggart/lint-config/commit/2d5e7dffd8d5463c45a7525738ae814d038e6723))

## [0.5.20](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.19...@sitaggart/eslint-config@0.5.20) (2019-12-28)

### Bug Fixes

- **deps:** update dependency eslint-plugin-jest to v23.2.0 ([b197dea](https://github.com/SiTaggart/lint-config/commit/b197dea24339dd779f56968976862c51dd1e8ab9))

## [0.5.19](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.18...@sitaggart/eslint-config@0.5.19) (2019-12-27)

### Bug Fixes

- **deps:** update dependency eslint-config-prettier to v6.9.0 ([34d4b9d](https://github.com/SiTaggart/lint-config/commit/34d4b9d512f5558c6f45c3cbf7180501ed138d86))

## [0.5.18](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.17...@sitaggart/eslint-config@0.5.18) (2019-12-25)

### Bug Fixes

- **deps:** update dependency eslint-config-prettier to v6.8.0 ([8c7f300](https://github.com/SiTaggart/lint-config/commit/8c7f3005e271397fad20bdaeeac71ef931a65249))

## [0.5.17](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.16...@sitaggart/eslint-config@0.5.17) (2019-12-23)

### Bug Fixes

- **deps:** update dependency eslint-plugin-unicorn to v15.0.1 ([92f0906](https://github.com/SiTaggart/lint-config/commit/92f09066d0b0eba99966fd4861b3d2f9a2048312))

## [0.5.16](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.15...@sitaggart/eslint-config@0.5.16) (2019-12-22)

### Bug Fixes

- **deps:** update dependency eslint-plugin-unicorn to v15 ([#85](https://github.com/SiTaggart/lint-config/issues/85)) ([b9ff9bb](https://github.com/SiTaggart/lint-config/commit/b9ff9bb152ac8204784a18283a3c679fd63e9160))

## [0.5.15](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.14...@sitaggart/eslint-config@0.5.15) (2019-12-16)

### Bug Fixes

- **deps:** update dependency eslint-plugin-cypress to v2.8.1 ([716a997](https://github.com/SiTaggart/lint-config/commit/716a997b7d59b6a3c995b9021260f0914e04b4eb))

## [0.5.14](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.13...@sitaggart/eslint-config@0.5.14) (2019-12-15)

### Bug Fixes

- **deps:** update dependency eslint-plugin-prettier to v3.1.2 ([50699a8](https://github.com/SiTaggart/lint-config/commit/50699a8e1dbd117164ede0f96f882e24b13d045c))

## [0.5.13](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.12...@sitaggart/eslint-config@0.5.13) (2019-12-13)

### Bug Fixes

- **deps:** update dependency eslint-plugin-cypress to v2.8.0 ([4ab8b43](https://github.com/SiTaggart/lint-config/commit/4ab8b43d9fa22d5cf5c39f6ca3308d7fdfaaa03e))

## [0.5.12](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.11...@sitaggart/eslint-config@0.5.12) (2019-12-09)

### Bug Fixes

- **deps:** update dependency eslint-plugin-import to v2.19.1 ([13457ca](https://github.com/SiTaggart/lint-config/commit/13457ca278ace9908ac2fa8d9bcafb96efd7ddbe))

## [0.5.11](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.10...@sitaggart/eslint-config@0.5.11) (2019-11-30)

### Bug Fixes

- **deps:** update dependency eslint-plugin-jest to v23.1.1 ([82523d4](https://github.com/SiTaggart/lint-config/commit/82523d46c018da653f47b60ab0c9152f78d01fe2))

## [0.5.10](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.9...@sitaggart/eslint-config@0.5.10) (2019-11-30)

### Bug Fixes

- **deps:** update dependency eslint-plugin-unicorn to v14.0.1 ([a1d78a8](https://github.com/SiTaggart/lint-config/commit/a1d78a814bd41e67f5137374406b0ac9b6d004d7))

## [0.5.9](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.8...@sitaggart/eslint-config@0.5.9) (2019-11-29)

### Bug Fixes

- **deps:** update dependency eslint-plugin-jest to v23.1.0 ([fc0644d](https://github.com/SiTaggart/lint-config/commit/fc0644d4ac72cbd78f9d5ca080782c23c25d201a))

## [0.5.8](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.7...@sitaggart/eslint-config@0.5.8) (2019-11-29)

### Bug Fixes

- **deps:** update dependency eslint-plugin-unicorn to v14 ([#70](https://github.com/SiTaggart/lint-config/issues/70)) ([db6a978](https://github.com/SiTaggart/lint-config/commit/db6a978cf8e2939422a73906d068c91c8d33fbed))

## [0.5.7](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.6...@sitaggart/eslint-config@0.5.7) (2019-11-29)

### Bug Fixes

- **deps:** update dependency eslint-plugin-react to v7.17.0 ([9074a24](https://github.com/SiTaggart/lint-config/commit/9074a242cfd0b05dff4464ceed37c4f1cca1299f))

## [0.5.6](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.5...@sitaggart/eslint-config@0.5.6) (2019-11-27)

### Bug Fixes

- **deps:** update dependency eslint-plugin-jest to v23.0.5 ([a57efa9](https://github.com/SiTaggart/lint-config/commit/a57efa9bb3be8a5eadc12fa80dde452a5dd40875))

## [0.5.5](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.4...@sitaggart/eslint-config@0.5.5) (2019-11-19)

### Bug Fixes

- **deps:** update dependency eslint-config-prettier to v6.7.0 ([49c2239](https://github.com/SiTaggart/lint-config/commit/49c22394481081ea8a9d20ff80115ea1bd7d9c36))

## [0.5.4](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.3...@sitaggart/eslint-config@0.5.4) (2019-11-17)

### Bug Fixes

- **deps:** update dependency eslint-config-prettier to v6.6.0 ([8d91f1f](https://github.com/SiTaggart/lint-config/commit/8d91f1f4584cb701d3a09c11115243e7adcb52db))

## [0.5.3](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.2...@sitaggart/eslint-config@0.5.3) (2019-11-15)

### Bug Fixes

- **deps:** update dependency eslint-plugin-react-hooks to v2.3.0 ([935770e](https://github.com/SiTaggart/lint-config/commit/935770e47f4c6ef94e38cd0e6e30b30ebb08e17d))

## [0.5.2](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.1...@sitaggart/eslint-config@0.5.2) (2019-11-14)

### Bug Fixes

- **deps:** update dependency eslint-plugin-jest to v23.0.4 ([c0dbcc3](https://github.com/SiTaggart/lint-config/commit/c0dbcc3da2f3e6a40cf72d79799b5b19c3bb6da4))

## [0.5.1](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.5.0...@sitaggart/eslint-config@0.5.1) (2019-11-08)

### Bug Fixes

- **deps:** update dependency eslint-plugin-jest to v23.0.3 ([2df6440](https://github.com/SiTaggart/lint-config/commit/2df644073337fd16bdb84861ef732a1af1673251))

# [0.5.0](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.4.0...@sitaggart/eslint-config@0.5.0) (2019-11-03)

### Features

- make sure test devDeps aren't counted ([8df730d](https://github.com/SiTaggart/lint-config/commit/8df730df66d711ee5c7d0ac2a045cbda7cbcbaf6))

# [0.4.0](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.3.6...@sitaggart/eslint-config@0.4.0) (2019-11-02)

### Features

- use cypress recommended ([1ee353b](https://github.com/SiTaggart/lint-config/commit/1ee353b47d5235a719b1bf068069933afb1794ce))

## [0.3.6](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.3.5...@sitaggart/eslint-config@0.3.6) (2019-10-28)

### Bug Fixes

- **deps:** update dependency eslint-plugin-jest to v23.0.2 ([0fcc339](https://github.com/SiTaggart/lint-config/commit/0fcc3390f9b4b05627e94b653b53c2b2868b09f2))

## [0.3.5](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.3.4...@sitaggart/eslint-config@0.3.5) (2019-10-28)

### Bug Fixes

- **deps:** update dependency eslint-plugin-jest to v23.0.1 ([d1d3cf6](https://github.com/SiTaggart/lint-config/commit/d1d3cf69d2f992d33c695afcb3248a03ce19c51e))

## [0.3.4](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.3.3...@sitaggart/eslint-config@0.3.4) (2019-10-28)

### Bug Fixes

- remove dup prettier and ts rules from js config ([cd8fc93](https://github.com/SiTaggart/lint-config/commit/cd8fc93ff1fc3b1c8b153e3c4945e1dc0157825f))

## [0.3.3](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.3.2...@sitaggart/eslint-config@0.3.3) (2019-10-28)

### Bug Fixes

- remove curly brace rule ([ce8deb9](https://github.com/SiTaggart/lint-config/commit/ce8deb9926499c0c44bde745d26adfd48bf60962))

## [0.3.2](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.3.1...@sitaggart/eslint-config@0.3.2) (2019-10-28)

### Bug Fixes

- no-extraneous-dependencies rule ([d80eeba](https://github.com/SiTaggart/lint-config/commit/d80eebafa230fe8dbb68359061cb29aea7ba9ff7))

## [0.3.1](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.3.0...@sitaggart/eslint-config@0.3.1) (2019-10-28)

### Bug Fixes

- **deps:** update dependency eslint-plugin-jest to v23 ([#43](https://github.com/SiTaggart/lint-config/issues/43)) ([ca9ddf5](https://github.com/SiTaggart/lint-config/commit/ca9ddf53b8771c9ffccdc8dd33cd35fc624b78fb))

# [0.3.0](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.2.14...@sitaggart/eslint-config@0.3.0) (2019-10-28)

### Features

- update base rules for js and ts ([924cc21](https://github.com/SiTaggart/lint-config/commit/924cc21cc1d07bf3fc2c345c5d0a0228f73a0bf0))

## [0.2.14](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.2.13...@sitaggart/eslint-config@0.2.14) (2019-10-27)

### Bug Fixes

- **deps:** update dependency eslint-plugin-jest to v22.21.0 ([b282713](https://github.com/SiTaggart/lint-config/commit/b2827135b3f2236139ddd594a2c64368618bf1b5))

## [0.2.13](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.2.12...@sitaggart/eslint-config@0.2.13) (2019-10-27)

### Bug Fixes

- remove react config and make ts or js a single install' ([ab759d9](https://github.com/SiTaggart/lint-config/commit/ab759d91dc7e5668070b1583ab087841ec221e18))

## [0.2.12](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.2.11...@sitaggart/eslint-config@0.2.12) (2019-10-26)

### Bug Fixes

- **deps:** update dependency eslint-config-prettier to v6.5.0 ([9861228](https://github.com/SiTaggart/lint-config/commit/9861228))

## [0.2.11](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.2.10...@sitaggart/eslint-config@0.2.11) (2019-10-26)

### Bug Fixes

- **deps:** update dependency eslint-plugin-jest to v22.20.1 ([7460a25](https://github.com/SiTaggart/lint-config/commit/7460a25))

## [0.2.10](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.2.9...@sitaggart/eslint-config@0.2.10) (2019-10-22)

### Bug Fixes

- **deps:** update dependency eslint-plugin-jest to v22.20.0 ([adfca2a](https://github.com/SiTaggart/lint-config/commit/adfca2a))

## [0.2.9](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.2.8...@sitaggart/eslint-config@0.2.9) (2019-10-19)

### Bug Fixes

- missing eslint dep from airbnb config ([07a80bb](https://github.com/SiTaggart/lint-config/commit/07a80bb))

## [0.2.8](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.2.7...@sitaggart/eslint-config@0.2.8) (2019-10-19)

### Bug Fixes

- missing dep for airbnb eslint config ([9495658](https://github.com/SiTaggart/lint-config/commit/9495658))

## [0.2.7](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.2.6...@sitaggart/eslint-config@0.2.7) (2019-10-17)

### Bug Fixes

- **deps:** update dependency eslint-plugin-jest to v22.19.0 ([#27](https://github.com/SiTaggart/lint-config/issues/27)) ([52c43dd](https://github.com/SiTaggart/lint-config/commit/52c43dd))

## [0.2.6](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.2.5...@sitaggart/eslint-config@0.2.6) (2019-10-17)

### Bug Fixes

- **deps:** update dependency eslint-plugin-unicorn to v12.1.0 ([#26](https://github.com/SiTaggart/lint-config/issues/26)) ([ab99c85](https://github.com/SiTaggart/lint-config/commit/ab99c85))

## [0.2.5](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.2.4...@sitaggart/eslint-config@0.2.5) (2019-10-07)

### Bug Fixes

- **deps:** update dependency eslint-config-prettier to v6.4.0 ([#22](https://github.com/SiTaggart/lint-config/issues/22)) ([f390808](https://github.com/SiTaggart/lint-config/commit/f390808))

## [0.2.4](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.2.3...@sitaggart/eslint-config@0.2.4) (2019-10-05)

### Bug Fixes

- **deps:** update dependency eslint-plugin-unicorn to v12.0.2 ([#19](https://github.com/SiTaggart/lint-config/issues/19)) ([d4797b3](https://github.com/SiTaggart/lint-config/commit/d4797b3))

## [0.2.3](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.2.2...@sitaggart/eslint-config@0.2.3) (2019-09-27)

### Bug Fixes

- **deps:** update dependency eslint-plugin-unicorn to v12 ([#10](https://github.com/SiTaggart/lint-config/issues/10)) ([b5cb483](https://github.com/SiTaggart/lint-config/commit/b5cb483))

## [0.2.2](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.2.1...@sitaggart/eslint-config@0.2.2) (2019-09-27)

### Bug Fixes

- **deps:** update dependency eslint-plugin-cypress to v2.7.0 ([#9](https://github.com/SiTaggart/lint-config/issues/9)) ([6342b8d](https://github.com/SiTaggart/lint-config/commit/6342b8d))

## [0.2.1](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.2.0...@sitaggart/eslint-config@0.2.1) (2019-09-27)

### Bug Fixes

- **deps:** pin dependencies ([#7](https://github.com/SiTaggart/lint-config/issues/7)) ([e9b3b34](https://github.com/SiTaggart/lint-config/commit/e9b3b34))

# [0.2.0](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.1.8...@sitaggart/eslint-config@0.2.0) (2019-09-23)

### Features

- update configs and readmes ([faad2e2](https://github.com/SiTaggart/lint-config/commit/faad2e2))

## [0.1.8](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.1.7...@sitaggart/eslint-config@0.1.8) (2019-09-22)

### Bug Fixes

- **eslint-config:** missing eslint-plugin-unicorn ([fcf2a67](https://github.com/SiTaggart/lint-config/commit/fcf2a67))

## [0.1.7](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.1.6...@sitaggart/eslint-config@0.1.7) (2019-09-22)

### Bug Fixes

- **eslint-config:** missing eslint-plugin-jest ([efb8c92](https://github.com/SiTaggart/lint-config/commit/efb8c92))

## [0.1.6](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.1.5...@sitaggart/eslint-config@0.1.6) (2019-09-22)

### Bug Fixes

- missing plugin for eslint deps ([96c68b2](https://github.com/SiTaggart/lint-config/commit/96c68b2))

## [0.1.5](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.1.4...@sitaggart/eslint-config@0.1.5) (2019-09-18)

### Bug Fixes

- **deps:** update dependency eslint-plugin-prettier to v3.1.1 ([#6](https://github.com/SiTaggart/lint-config/issues/6)) ([fb17b2c](https://github.com/SiTaggart/lint-config/commit/fb17b2c))

## [0.1.4](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.1.3...@sitaggart/eslint-config@0.1.4) (2019-09-16)

**Note:** Version bump only for package @sitaggart/eslint-config

## [0.1.3](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.1.2...@sitaggart/eslint-config@0.1.3) (2019-09-16)

**Note:** Version bump only for package @sitaggart/eslint-config

## [0.1.2](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.1.1...@sitaggart/eslint-config@0.1.2) (2019-09-16)

**Note:** Version bump only for package @sitaggart/eslint-config

## [0.1.1](https://github.com/SiTaggart/lint-config/compare/@sitaggart/eslint-config@0.1.0...@sitaggart/eslint-config@0.1.1) (2019-09-16)

**Note:** Version bump only for package @sitaggart/eslint-config

# 0.1.0 (2019-09-16)

### Features

- initial commit of lint-config packages ([825227f](https://github.com/SiTaggart/lint-config/commit/825227f))
