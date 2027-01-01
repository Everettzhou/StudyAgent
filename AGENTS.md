# 知序 StudyAgent · Agent 指南

Codex 会自动读取本文件。产品契约见 `PRODUCT.md`，用户说明与版本记录见 `README.md`。决策原则见 `$design-principles`，成功度量见 `$project-goals`。标了 **草稿** 的条目是推断，需仓库所有者确认。

## 项目是什么

知序是面向 Windows 的本地学习工作台（当前 `package.json` 版本 `0.1.11`）：课件问答、错题与掌握度、练习/试卷、每日计划与课表、论文阅读、学习伙伴。原始资料和学习记录存在本机 SQLite 与文件库。模型与搜索只处理经课程授权的任务内容。手机仅在同一局域网访问自己的电脑。

`PRODUCT.md` 的「实施状态」仍写 0.1.8，以 `package.json` / `README.md` 的 0.1.11 为准。**草稿：** 所有者确认后应把 `PRODUCT.md` 版本对齐。

## 目录与主入口

| 路径 | 作用 |
| --- | --- |
| `src/` | React 19 界面。`src/main.tsx` 是主壳与多数页面；阅读、练习、论文、伙伴、课表等拆在同目录组件里。 |
| `server/` | 本地 HTTPS 服务与领域逻辑。`app.ts` 路由与任务；`db.ts` SQLite；`desktop.ts` Electron；`cli.ts` 命令行。 |
| `shared/` | 前后端共用：`math-layout.ts`、`selection.ts`、`navigation.ts`。 |
| `tests/` | `node:test` 用例，由 `scripts/test.mjs` 用 esbuild 打成 CJS 再跑。 |
| `scripts/` | `build.mjs`、`test.mjs`、`ui-smoke.mjs`。 |
| `index.html` / `vite.config.ts` / `tsconfig.json` | 前端入口与 TypeScript（`strict: true`）。 |
| `build/`、`public/` | 应用图标。 |
| `package.json` 的 `"build"` 字段 | electron-builder：Windows NSIS，输出 `release/0.1.11/`。 |

运行后生成、且已被 `.gitignore` 忽略：`node_modules/`、`dist/`、`dist-server/`、`release/`、`data/`、`test-results/`、`evidence/`、`output/`。`README.md` 提到的 `evidence/`、`VERIFICATION.txt` 不在本仓库中。

默认端口 `43127`。CLI 数据目录默认 `data/`，可用 `STUDY_DATA_DIR`、`STUDY_PORT`；密钥用 `STUDY_API_KEY` / `STUDY_SEARCH_KEY`。桌面数据在 `%APPDATA%/ZhixuStudyAgent`。

## 安装、运行、构建、测试

需要 Node 22.13+（`README.md`）。本仓库未声明 `engines`。在仓库根目录：

```bash
npm ci
npm test
npm run build
```

- `npm test`：编译并运行 `tests/*.test.ts`。2027-01-01 在 Linux / Node v24.24.0 上实测 **131 通过、0 失败**。
- `npm run build`：`tsc --noEmit && vite build && node scripts/build.mjs`，产出 `dist/` 与 `dist-server/{cli,desktop}.cjs`。同日实测通过。
- `npm run serve`：需先 build。`node dist-server/cli.cjs`。同日用 `STUDY_PORT=43128` 启动后，`https://127.0.0.1:43128/` 返回 200。
- `npm start`：需先 build。`electron .`。同日在本 Linux 环境进程能拉起；产品目标仍是 Windows。
- `npm run test:ui`：需先 build，且 Electron 能开窗口。Playwright 走一遍建课、录题、计划、导入和 390×844 布局。同日实测打印 `UI_SMOKE_PASS`。
- `npm run package`：`npm run build && electron-builder --win nsis --x64`。面向 Windows。本 Linux 环境两次均失败（先缺 `node_modules/electron/dist`，下载后又无法把 `electron.exe` 重命名为 `知序学习助手.exe`）。不要把这次失败写成 Windows 打包已坏，也不要声称打包成功。

`npm ci` 在本环境装了 506 个包。随后 `npm audit` 报告 21 项（2 critical / 7 high）。未改依赖。

没有 lint / format 脚本，也没有 GitHub Actions。

## 编码约定（从现有代码观察）

- TypeScript + ESM 源码；服务端打包为 CJS。路径别名未使用。
- 用户可见文案、错误信息、测试名用中文。测试用 `node:test` + `node:assert/strict`，数据目录用 `mkdtempSync`，模型用本地假 `ai.call`。
- 记录经 `Store.put` 写入，带 `kind` / `id` / `version` / `updated`。更新传入 `expected` 版本；冲突抛「版本冲突，请刷新后重试」。
- HTTP 写操作检查 Origin 与会话（`server/app.ts`）。课程云端发送走 `consent()`，要求 `course.cloud === true`。
- 界面请求走 `src/main.tsx` 的 `api()`，POST `/api/...`。
- 数学展示改 `shared/math-layout.ts` 与 KaTeX，不改写已存储的题干/答案原文。
- 风格不统一：`src/main.tsx` 偏双引号与空格，后期模块偏单引号、少空格、`any` 较多。新代码跟随所改文件，不借机全库格式化。**草稿。**
- 新测试必须把文件名加进 `scripts/test.mjs` 的 entryPoints 与 `--test` 列表，否则不会跑到。

## 禁止事项

- 不把 API Key、搜索 Key、证书私钥、配对令牌写入源码、安装包、日志或报告。备份不得带出凭据与会话（见 `tests/integration.test.ts`）。
- 不在未授权课程上把课件/图片/记忆发给模型。不把模拟接口结果写成真实模型准确率。不把浏览器窄屏截图写成手机真机验收。
- 不自动删除原始课件、笔记、作答与学习记录；摘要不能替换原文。遗忘规则优先于旧备份回放。
- 模糊识别、未知错因、看过答案、提示后答对、蒙对，不当成独立掌握。人工确认前的模型批改不产生正式掌握证据。
- 不替用户登录或改学校教务系统。不把未配置的 Brave Search 说成已联网。引用次数、同行评审、撤稿状态不编造。
- 学习伙伴脚本按现有实现视为本机权限、非沙箱；导入 Skill 本身不运行代码。
- 不提交 `data/`、`.env`、真实学习库、`*.pem` / `*.key`。不把个人正式数据或账号 Key 用于测试。

## 完成定义

声称改动完成前：

1. `npm test` 全部通过。
2. `npm run build` 通过（含 `tsc --noEmit`）。
3. 改了界面或桌面启动路径时，再跑 `npm run test:ui`。
4. 新增行为补上 `tests/` 用例，并登记到 `scripts/test.mjs`。
5. 对照 `$design-principles` 点名所用原则；对照 `$project-goals` 说明影响了哪条度量。没测到的数字写「待测」。
6. 需要 Windows 安装包时，在 Windows 上跑 `npm run package`；其他系统只报告未能打包。

## 仓库技能

Codex 从仓库根目录的 `.agents/skills/<name>/SKILL.md` 发现技能（需 YAML 的 `name` 与 `description`）。本仓库提供：

- `$design-principles`：`.agents/skills/design-principles/SKILL.md`
- `$project-goals`：`.agents/skills/project-goals/SKILL.md`

所有者计划自行安装、不要把下列第三方技能 vendoring 进本仓库（来源 [obra/superpowers](https://github.com/obra/superpowers)）：

- `systematic-debugging`
- `verification-before-completion`
- `writing-plans`
- `test-driven-development`
