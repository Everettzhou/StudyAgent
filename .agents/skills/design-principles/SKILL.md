---
name: design-principles
description: 在知序 StudyAgent 里做方案取舍、改学习记录/授权/排程/阅读上下文，或所有者纠正了做法时使用。纯问答且不改行为时可跳过。
---

# 设计原则

在两种以上做法之间做选择时使用本技能。原则来自 `PRODUCT.md`、`README.md` 与当前代码。本仓库 git 历史只有导入提交，**没有**可核对的「所有者在方案之间如何选择」记录。因此下列原则全部是 **草稿**，需所有者确认或改写。

做决定后，用一句话点名塑造该决定的原则（可多条）。所有者纠正你时，把纠正理由追加为一条新原则，并标 **草稿**，直到所有者确认。

## 原则

1. **本地保存原文，摘要不能替换历史。** 课件、笔记、作答、对话原文留在本机；压缩上下文只增加已核验摘要。例：`tests/completion.test.ts` 中 “working summaries preserve originals”。
2. **未授权就不把课程内容送出本机。** 课程需 `cloud === true` 才向模型发送必要文字或页图；关闭授权仍可本地阅读、OCR、记录和排程。例：`server/app.ts` 的 `consent()`，`tests/reader.test.ts` 的 “local-only course is not sent through reader chat”。
3. **掌握度只承认已确认的独立证据。** 提示后答对、看解析、蒙对、未说明完成方式、未确认批改，都不算独立掌握；陌生题与原题分开。例：`server/core.ts` 的 `mastery()`，`tests/core.test.ts`。
4. **看不清、对不上、核验失败时标待确认，不猜。** 模糊题干、缺答案、引用对不上原文、摘要核验失败，都停在待核对，不写入正式学习证据。例：`tests/papers.test.ts` 的 “unclear grading does not create evidence”；`server/research.ts` 的引用校验。
5. **用户已填的值优先，缺项再补全。** 题量、来源、范围、时长等显式输入不被模型默认覆盖；含糊请求先追问，不出卷。例：`tests/completion.test.ts` 的 “G10 smart completion preserves all explicitly supplied settings”。
6. **写操作带版本，冲突就停，能撤销。** 编辑带 `version`；智能体改计划/课表要检查冲突；锁定项与重大删除要确认。例：`server/db.ts` 的 `Store.put`，`tests/workspace.test.ts` 的 agent writes / locked plans。
7. **智能体只动自己的学习安排，不碰学校系统。** 自动调整限于 `agentOwned` 任务；用户锁定的计划保持不变；课表导入先预览，不替用户提交选课。例：`PRODUCT.md` 固定产品决策；`server/learning.ts` 的 `syncLearning`。
8. **展示可以重排，存储的原文不改写。** 分式、根号、上标只影响屏幕与 PDF；含糊的 `a/b+c` 不擅自改数学含义。例：`shared/math-layout.ts` 文件头注释，`tests/math.test.ts`。
9. **遗忘与纠正优先于召回和旧备份。** 被遗忘的来源不能经引用快照回到上下文；恢复备份时与当前遗忘规则合并。例：`server/db.ts` 的 `restore`，`tests/personal-memory.test.ts` 的 “correction wins and forget prevents restoration from backup”。
10. **没测到的就写没测到。** 模拟模型、合成材料和窄屏截图，都不能写成真实模型准确率、真机或真实教务验收。例：`README.md`「测试与已知未完成项」，`PRODUCT.md`「实施状态」。

## 使用方式

1. 先读与改动相关的原则和对应文件，再选方案。
2. 在回复里写出：`原则：<序号或短名> — <为何选这条路>`。
3. 若两条原则冲突，选更保护学习证据与原文的那条，并写明冲突。
4. 所有者纠正后，在本文件末尾追加：

```markdown
11. **<短名>。** <所有者给出的理由>。例：<文件或对话中的具体纠正>。**草稿**
```

## 所有者纠正记录

（尚无。有纠正时按上面格式追加。）
