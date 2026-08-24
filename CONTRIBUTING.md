# RimLetter 贡献指南

> 面向外部贡献者：如何利用**热补丁系统**提交 bug 修复，以及哪些 bug 能补、哪些不能。
> 维护者向的完整补丁规范见 [`docs/patches-guide.md`](docs/patches-guide.md)，系统设计见 [`docs/superpowers/specs/2026-08-18-patch-system-design.md`](docs/superpowers/specs/2026-08-18-patch-system-design.md)。

## 项目与版本语义

RimLetter 是 Electron 桌面应用（主进程 + 渲染层），仓库 [NothingCooker/rimletter](https://github.com/NothingCooker/rimletter)，默认分支 `master`。

版本语义（自 v1.0.0 起）：

| 版本 | 用途 |
|---|---|
| **热补丁**（`patches/`，不发版） | **常规 bug** 修复，客户端启动时静默拉取应用，秒级生效 |
| `1.0.x` 补丁版本 | **恶性 bug**：启动即崩、数据丢失、安全漏洞、原生层/渲染层无法热修 |
| minor（`1.1.0` 起） | 新功能 |

因此：**提交修复前先判断走哪条通道**——能热补的走热补丁（无需发版、用户无需升级），不能热补的走 PR + 发版。

---

## 一、热补丁系统是怎么工作的

- 客户端启动时通过 GitHub API 把 `master` 分支解析为最新 commit SHA，再按**不可变 `@sha`** 从 jsDelivr（回退 raw.githubusercontent）拉取累积全量清单 `patches/manifest.json` 与补丁文件。
- 每个补丁做 **sha256 校验**后由补丁引擎应用；**崩溃熔断**：连续 2 次异常启动自动禁用最近补丁（下次启动即回滚）。
- 补丁是 **CommonJS 模块**，导出 `apply(ctx)`；`ctx.patchModule(relPath, mutator)` 在**主进程 require 缓存**里原地替换目标模块导出对象的属性。
- 清单是**累积全量**：新装旧版安装包的用户也会一次应用全部历史补丁——「下载旧版本也没有 bug」。

## 二、✅ 什么 bug 可以用热补丁修复

**判断标准：修复点落在「主进程 require 的 CommonJS 模块导出对象」的方法/属性上，且调用方是对象访问（非解构导入）。**

典型目标模块（`src/main/`）：

| 模块 | 典型可补场景 |
|---|---|
| `rules.js` | 规则引擎判定逻辑、阈值/回落门槛默认值 |
| `letters.js` | 信格式化、音效回退、消失时长（已有示例：空标题回退） |
| `config.js` | 默认配置、旧配置迁移 |
| `sensors.js` | 传感器读数修正、挂载点/盘符枚举规则 |
| `api.js` | HTTP API 行为、参数校验 |
| `monitor.js` | 轮询逻辑、恢复播报开关 |
| `updater.js` / `speedtest.js` / `market.js` / `autostart.js` | 更新/测速/市场/自启行为修正 |
| 任意主进程模块 | 「禁用某功能」类兜底开关补丁 |

示例（`patches/fix-001-empty-letter-label.js`）：

```js
// @id fix-001-empty-letter-label
// @title 信标题为空时回退为紧急度名
// @minVersion 1.0.0
// @maxVersion 1.0.99
// @platforms win32,linux
module.exports = {
  apply(ctx) {
    if (ctx.patched('fix-001-empty-letter-label')) return; // 幂等自检
    ctx.patchModule('src/main/letters.js', (exports) => {
      const orig = exports.formatLetter;
      exports.formatLetter = function (severity, label, description, extra, dismissMs) {
        const safeLabel = (typeof label === 'string' && label.trim()) ? label : String(severity == null ? '' : severity);
        return orig(severity, safeLabel, description, extra, dismissMs);
      };
    });
  }
};
```

## 三、❌ 什么 bug 不能用热补丁（走 PR + 发版）

| 场景 | 原因 |
|---|---|
| **渲染层**（`src/renderer/**`：`overlay.js`、`ui.css`、`settings.js` 等覆盖层/设置窗逻辑） | 页面直接 `<script>` 加载，主进程不 require，`patchModule` 无法作用 |
| **应用启动即崩溃** | 补丁引擎都跑不起来 |
| **原生层 / Electron 本身 / 安装包（electron-builder 产物）** | 不在 JS 模块作用域内 |
| **数据丢失类、安全漏洞** | 需要用户尽快升级，不能靠静默补丁 |
| 需要**新增渲染层 UI** 的修复 | 同上，渲染层热修能力 v1 未支持 |

以上场景请走**常规 PR 流程**：fork → 改代码 → 提交 PR → 维护者合并后随版本发布（恶性 bug 升 `1.0.x`，新功能进 minor）。

**拿不准时**：在 PR/issue 里说明你的修复位于主进程还是渲染层，维护者会帮你确认通道。

---

## 四、提交一个热补丁的完整流程

```bash
# 1. 写补丁文件 patches/<id>.js（头部注释即元数据，见上示例）
#    @id 必须全局唯一且与 apply 内 ctx.patched('...') 一致
#    @minVersion 默认当前最新正式版；@maxVersion 默认当前大版本上限（如 1.0.99）

# 2. 在 test/patches.test.js 里加行为测试（补丁单测会进 CI）
#    参考现有 fix-001 测试：构造 ctx → apply → 断言修复后的行为

# 3. 重新生成清单（sha256 变了必须更新，否则客户端校验失败）
npm run build:manifest

# 4. 本地全量测试（必须全绿）
npm test

# 5. 提交并推送（或提交 PR）
git add patches/ test/patches.test.js patches/manifest.json
git commit -m "patch: <标题>"
git push
```

推送后触发 `patches.yml` 轻量 CI（补丁单测 + manifest 一致性校验），**不触发全量构建**。

**客户端生效**：下次启动自动拉取应用，无需用户升级、无需发版、无需打 tag。

## 五、补丁编写硬性约束（违反则静默无效或 CI 失败）

1. **幂等**：`apply` 开头必须 `ctx.patched(id)` 自检，已应用直接返回。
2. **调用方必须对象访问**：应用代码禁止解构导入（如 `const { formatLetter } = require(...)` 会让补丁替换不生效）；补丁内引用目标函数也要通过 `exports.xxx`。
3. **目标模块导出必须是对象**：`module.exports = function` 这类直接导出无法原地替换。
4. **`apply` 不得抛错**：建议全程 try/catch；抛错该补丁失败，不影响启动与其它补丁，但修复不生效。
5. **只改 `patches/`、`test/patches.test.js`、`patches/manifest.json`**：**不要**改 `package.json` 版本、不要打 tag、不要动 electron-builder 产物——补丁不经过自动更新通道。
6. **元数据完整**：`@id`、`@title`、`@minVersion`、`@maxVersion` 必须；`@platforms` 建议明确（如 `win32,linux`）。

## 六、回滚与禁用（用户侧兜底）

- **自动**：补丁打崩应用 → 连续 2 次异常启动后引擎自动禁用最近补丁（`config.patch.crashThreshold` 可调）。
- **手动**：`config.json` 的 `patch.enabled = false` 整体关闭；或 `userData/patch-state.json` 的 `disabled` 数组加补丁 id。
- 补丁本身有问题时，维护者发布一个「禁用补丁」的新补丁即可，无需发版。

## 七、更多资料

- 维护者向完整规范：[`docs/patches-guide.md`](docs/patches-guide.md)
- 系统设计：[`docs/superpowers/specs/2026-08-18-patch-system-design.md`](docs/superpowers/specs/2026-08-18-patch-system-design.md)
- 示例补丁：[`patches/fix-001-empty-letter-label.js`](patches/fix-001-empty-letter-label.js)
- 补丁引擎实现：[`src/main/patcher.js`](src/main/patcher.js)
