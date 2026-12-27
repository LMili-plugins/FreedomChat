# FreedomChat — LMili 适配版

- 原仓：https://github.com/e-im/FreedomChat （克隆时版本 `1.7.12`，
  本适配版定为 `1.7.12-lmili.1`）
- 协议：GPL-3.0，保留原仓 `LICENSE` 与署名
- LMili 插件 id：`lmili.freedomchat`
- 只适配 Paper 模块（`paper/`）；fabric 模块未动，CI 只构建 Paper jar。

## 改动

- 新增 `paper/src/main/resources/lmili.json`（进 jar 根）：id
  `lmili.freedomchat`，通用插件声明
  `mainClass: ru.bk.oharass.freedomchat.FreedomChat`，trust `LOCAL`。
- `paper/src/main/resources/plugin.yml`：已有 `folia-supported: true`，
  新增 `mili-supported: true`。
- 调度：Paper 模块无任何调度调用、无自建线程（纯事件/数据包处理，
  grep 复核 `getScheduler`/`runTask`/`Thread`/`Executor` 均无命中），
  因此无需适配层，也未引入 lmili-api 依赖。
- 版本号 `1.7.12` 改为 `1.7.12-lmili.1`（根 `build.gradle.kts`）。
- 新增 CI `.github/workflows/build-release.yml`（删上游 workflow）：
  `bash gradlew --no-daemon :FreedomChat-Paper:build -x test`，发
  `paper/build/libs/FreedomChat-Paper-*.jar`。

## 已知限制（未改，如实记录）

- 上游用 paperweight dev bundle `26.4.1.build.+`（动态版本）编译，
  依赖 NMS 内部结构，LMili 的服务端内部若与 Paper 26.4.1 有差异，
  数据包改写可能失效，需实机验证聊天举报禁用是否生效。
- `api-version: "26.4.1"` 为上游原值，未改。

## 验证

- 本地未跑构建（按流程用 CI 试错）：只做了静态核查——`lmili.json` 位置与
  内容、`mainClass` 为真实主类、workflow YAML 语法、调度调用点 grep 复核。
- CI：`.github/workflows/build-release.yml`，JDK 25，push `main` 与
  `workflow_dispatch` 均用 softprops 发 release jar
  （tag 为 dispatch 输入或 `build-<run_number>`）。
- 未做 LMili 实机运行验证。
