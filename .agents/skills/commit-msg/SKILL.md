---
name: xihan-theme-commit-msg
description: 根据 VitepressTheme 当前暂存区生成一行提交信息时使用。适用于“提交信息”“commit msg”“msg”或提交前概括 staged changes；只生成消息，不负责暂存、解决冲突或执行提交。
---

# VitepressTheme 提交信息

## 工作流

1. 运行 `git status --short --branch`，存在未解决冲突时停止并指出冲突，不生成假定已完成的提交信息。
2. 只读取 `git diff --cached --stat`、`git diff --cached` 和最近 20 条提交；未暂存内容不纳入，除非用户明确要求。
3. 暂存区为空时直接说明，不能根据工作区或聊天内容猜消息。
4. 将全部暂存改动归纳为一个意图，输出一行 Conventional Commit。

格式：`<type>: <中文说明>`，与仓库历史一致，scope 可省。允许的 type 为 `feat`、`fix`、`refactor`、`perf`、`docs`、`style`、`test`、`build`、`ci`、`chore`、`revert`。

- 主题样式、正文组件、站点默认配置、机读资产的用户可感知改动用 `feat` / `fix`。
- 只改预览站、README、仓库技能用 `docs` 或 `chore`；只改工作流用 `ci`。
- 发版提交固定写 `build: v<版本>`。

改名或删除主题选项、`defineXiHanConfig` 字段、导出、CSS 类名与配置合并规则时在 type 后加 `!`。

## 写短

- 只写一行标题，不写正文。
- 说明一句话讲这次改动的结果，不超过 40 个字：汉字、字母、数字、标点各算一个，末尾的 `（ADR-NNNN）` 不计。
- 说明里不再出现「：」「；」，除末尾的 ADR 注外不用括号或破折号补充；不罗列文件、成员、取值与改前改后，不写向量与测试的数量、门禁结果，这些写进 `CHANGELOG.md` 或 PR 描述。
- 40 个字写不下时，多半是暂存区混了几件事（先建议拆成几笔），或细节写多了（删到只剩结果），不要加长标题。

不要：`feat: 公告横幅压低高度：桌面 40px、窄屏 36px，文字、按钮与关闭钮随之收小，去掉横幅投影……`

要：`feat: 公告横幅压低高度并去掉投影`

只要求消息时，最终只输出提交标题，不附解释、代码块或候选列表。
