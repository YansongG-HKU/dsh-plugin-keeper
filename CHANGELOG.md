# Changelog

All notable changes to `dsh-plugin-keeper` are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow [SemVer](https://semver.org/).

## [0.2.7] — 2027-01-01

- 对齐 DeepSeek Harness 0.4.0-rc.2（Desktop）：`engines.dsh` 由 `^0.3.0-rc.2` 升到 `^0.4.0-rc.2`，package.json 与运行时版本常量同步到 0.2.7；0.4.0-rc.2 桌面运行时该插件行 active（rows>0、fiberPhase=active），本地回归 104/104 通过。
- `SERVICE_VERSION` 与 package.json 同步；手写 client.js 无版本常量，本版未改。
- 同步远端许可证变更：LICENSE、README 与 package.json 的 license 更新为 MITNC-1.0（`SEE LICENSE IN LICENSE`）。

## [0.2.6] — 2026-12-15

- 对齐 DeepSeek Harness 0.3.0-rc.2（Desktop）：`engines.dsh` 由 `^0.3.0-rc.1` 升到 `^0.3.0-rc.2`，`SERVICE_VERSION`（lib/service.js）与 package.json 同步到 0.2.6（手写 client.js 无版本常量、本版未改）；0.3.0-rc.1 → 0.3.0-rc.2 的唯一升级项是自动电脑操作从可选组合包移入内置插件设置（cua-bundle-retired），本插件未使用该组合包或相关配置，其余公开扩展点无变化；0.3.0-rc.2 桌面运行时该插件行 active，本地回归 104/104 通过。
- 发布前复核：`createKeeperService()` 返回值里的 `version` 字段从陈旧的 `0.2.2` 改为引用 `SERVICE_VERSION`（0.2.6），不再与 package.json / CHANGELOG 漂移。

## [0.2.5] — 2026-12-13

- 对齐 DeepSeek Harness 0.3.0-rc.1（Desktop，React 19 Client）：`engines.dsh` 收紧为 `^0.3.0-rc.1`，运行时常量与 README 兼容性说明同步到本版；Host/Client 公开扩展点在 0.2.2-rc.5 → 0.3.0-rc.1 之间没有本插件依赖的破坏性变化，本地回归 104/104 通过。

## [0.2.4] — 2026-12-02

- 新增 `.github/workflows/release-gate.yml` 与 `scripts/verify-release.mjs`：tag 推送时校验 package.json / 运行时常量 / CHANGELOG 三处版本一致。
- 新增 `npm run verify:release` 本地入口；无行为变更。
## [0.2.3] — 2026-12-02

- 新增 SERVICE_VERSION 运行时常量（与 package.json 同步），供生命周期引擎做版本漂移检测；行为不变，测试全绿。

## [0.2.2] — 2026-11-19

### Changed

- Align with DeepSeek Harness 0.2.2-rc.5: `engines.dsh` raised to `>=0.2.2-rc.5`; the Host API surface (tools.register / systemPrompt.section / webServer.register) is unchanged. 104/104 tests pass; the README compatibility line now names 0.2.2-rc.5.

## [0.2.1] — 2026-11-15

### Changed

- Align with DeepSeek Harness 0.2.2-rc.3: `engines.dsh` raised to `>=0.2.2-rc.3`; the Host API surface (tools.register / systemPrompt.section / webServer.register) is unchanged. 104/104 tests pass.

## [0.2.0] — 2026-11-07

### Changed

- Renamed the plugin and its repository: the title is now 插件管家 / “Plugin Keeper”, and the package, module id, GitHub repository and install spec are `dsh-plugin-keeper`.
- Internal identity follows the new name everywhere: panel id, loopback route prefix `/plugin-keeper`, request header `x-plugin-keeper`, client locale namespace `dshPluginKeeper`, and the default ledger directory `$DSH_HOME/plugin-keeper`.
- Plugins-page tab label and empty-state wording updated to match the keeper identity.
- Version bumped to 0.2.0 so DSH profiles pick the renamed bundle up as a distinct release.

### Verified

- Same pipeline, same gates: 104/104 tests pass on Node 24; `node --check index.js` and `node --check client.js` clean.

### Notes

- No behavioural change. Records are not migrated automatically: if you want to keep a ledger from a pre-rename install, copy that ledger directory into `$DSH_HOME/plugin-keeper` before opening the panel.

## [0.1.1] — 2026-11-06

### Added

- First public repository release.

### Changed

- Declared `engines.dsh: ">=0.2.2-rc.1"`; README gains repository link, GitHub install path and a 0.2.2 compatibility note.

### Verified

- 104/104 unit tests pass on Node 24; host tools (`tools.register`, `systemPrompt.section`, `webServer.register`, `workingDirectory`) unchanged in DSH 0.2.2-rc.1.
- Known soft degradation: `profileContext.dir` is no longer public in 0.2.2, so the L4 install-directory digest check falls back to "unknown profile directory" (no error, install flow unaffected; set `DSH_PROFILE_DIR` to restore the exact check).
