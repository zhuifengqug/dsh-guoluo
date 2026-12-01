# v1.5.0 — 把插件配置暴露成设置页分区

## 问题

G 反馈「设置页并没有看到蜾蠃的设置」。插件有 5 个 Config 叶子（素材根、档案根、REA 路径、Chromium 路径、REA 超时），`settings.describe()` 里也确实有 `ns === 'guoluo'` 的表单定义，但设置页里就是没有这一栏。

## 根因

DSH 设置页的每一栏都由 **client 半端注册 `settings.section` 槽位**才有页面，Host 侧的 Config schema 只负责存值和校验，不会自己长出一栏。对照同机的 `dsh-dragonfly`，它的 `client.js` 在 `apply()` 里注册了三处：`main`、`settings.section`、`sidebar.panellist`；而 `蜾蠃/client.js` 只注册了 `main` 和 `sidebar.panellist`，缺的正是 `settings.section`。

## 改动

`client.js`：

- `apply()` 里新增 `reg('settings.section', () => slots.register({ name: 'settings.section', id: 'guoluo', order: 70, label: '蜾蠃' }, SettingsSection))`。
- 新组件 `SettingsSection`：`GET /api/guoluo/settings` 读、`POST` 写，五个字段渲染成输入框，带「重新读取」「保存」两个按钮和一个说明脚注（素材根与档案根必须互不包含、工作台本体在侧栏）。样式只用 `--dsw-alias-*` 变量，类名沿用 `data-gl-*` 前缀。

`index.js`：

- `settingsService(ctx)` 取宿主 `settings` 服务（没有就整体降级，不给页面塞假数据）；`settingsView()` 从 `describe({})` 里按 `ns` 找自己那一栏，返回 `{revision, applies, value, user, fields}`；`settingsPatch()` 只认那五个键。
- 校验：数字必须是 10000–1800000 的整数；文本 trim 后必须是绝对路径（`/^(?:[A-Za-z]:[\\/]|[/\\])/u`）。不合格返回 400 且不落盘。
- 写走 `service.update(ns, patch, revision)` 带乐观锁，冲突回 409 让人重读。
- 存成功后就地重建 `projectService` 与 `workbench`（`reload()`），避免「设置改了但工具还在用旧配置」。
- 没有 settings 服务的宿主返回 501，说明「工具照常能用，但没有地方存设置」。

## 为什么这么设计

- **设置页只改 Config 叶子。** 素材根、档案根这类东西是工作流的输入，必须在界面上能改；但工作台的只读投影、验收拍板都不该塞进设置页。
- **保存即生效。** 与其要求重启，不如保存后重建服务实例；重建只是重新绑目录，不触碰任何磁盘状态。
- **绝对路径校验放在服务端。** 前端只负责提示，真正的边界在 `settingsPatch`，这样 `/api/guoluo/settings` 和设置页共用同一套判断。

## 验收

- 聚焦用例 32/32 通过（`tests/client.test.mjs` 9 条、`tests/workbench-route.test.mjs` 8 条、`tests/dossier.test.mjs` 8 条、`tests/workbench.test.mjs` 5 条等）。
- 三环境全开（`GUOLUO_TEST_UNITY_V9`、`GUOLUO_TEST_IL2CPP`、`GUOLUO_TEST_REA`）`npm run test:serial`：**217 tests / 217 pass / 0 fail / 0 skipped**，147.1 s。
- 打包 36 个文件、143.1 kB，`npm pack` 出的 tgz SHA-256 `7C5FCC34…65416C24`。
- 隔离 `DSH_HOME` 冷启动 smoke 退出 0：`tools: 20`、`preset: guoluo-rebuild`、`workbench.status: ready`、`derived.settings: 3`（POST 写入后 revision 由 2 变 3），REA 6.8.0 可用、linkedRea 已校验。

## 边界

设置页负责的是 5 个 Config 叶子，不是工作台本身。工作台在侧栏「复刻工作台」，设置页只放一个入口提示。另外这一版没有做「路径可用性预检」——填了不存在的目录要等到真正跑盘点时才报错，属于下一刀。
