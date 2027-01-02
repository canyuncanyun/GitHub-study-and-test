# GitHub 实操训练营 · 网页端通关操作手册

全程不需要安装命令行，在 github.com 网页上即可完成全部 8 关。请在自己的个人练习仓 `<你的用户名>/GitHub-study-and-test` 中操作（通过工作台「一键 Fork 我的练习仓」创建）。

## L0 绑定仓库
1. 打开自己的个人练习仓，点进根目录 `bind-code.txt`。
2. 点击右上角铅笔图标（Edit this file），把整行内容替换为工作台发给你的 6 位绑定码。
3. 页面底部点击 `Commit changes...` → 再点 `Commit changes`（直接提交到 main 即可）。
4. 回到工作台点击「验证绑定」。绑定成功后第 1 步实操即完成。

## L1 Markdown 文档
1. 在个人练习仓页面点击 `Add file` → `Create new file`。
2. 文件名输入 `docs/profile.md`（输入 `docs/` 会自动进入文件夹）。
3. 写入内容，必须包含：一级标题（如 `# 我的学习主页`）、一个外部链接（如 `[GitHub 文档](https://docs.github.com/zh)`）、至少一行列表（如 `- 我的收获`）。
4. 直接 Commit 到 main。然后打开 `README.md`，点击编辑，把 `TODO_你的姓名` 和 `TODO_写一句你的学习目标` 替换为真实内容并 Commit。

## L2 Issue 规范
1. 进入个人练习仓顶部 `Issues` 标签 → `New issue`。
2. 标题写清楚一件事（至少 5 个字），正文写背景说明，并包含至少两行任务清单，例如：
   ```
   - [ ] 完成初稿
   - [ ] 请人评审
   ```
3. 右侧 `Labels` 点选一个标签（如 `enhancement`），然后 `Submit new issue`。

## L3 分支与 Pull Request
1. 打开 `README.md` 点击编辑，在任意位置加一行你的学习笔记。
2. 页面底部 Commit 选项选择 `Create a new branch for this commit and start a pull request`，分支名改为 `feature/my-notes`，点 `Propose changes`。
3. 在 New pull request 页面把标题改为 `docs: 添加我的学习笔记`，正文写至少一句话说明改了什么，点击 `Create pull request`（先不合并也可以，L4 再合并）。

## L4 Review 与合并闭环
1. 打开你刚创建的 Pull Request（确保正文或某条评论里有 `Closes #编号`，例如 L2 建的 Issue 编号 `Closes #1`）。
2. 在下方评论框写一条自审意见（例如「已检查链接可访问、格式无误，同意合并」），点击 `Comment`。
3. 点击 `Merge pull request` → `Confirm merge`（如需删除分支可点 Delete branch）。

## L5 冲突与解决
1. 先点进 `src/config.json` → Edit，直接改在 main 或建分支：为方便演示冲突，我们先在 main 上把 `"version": "1.0.0"` 改为 `"version": "1.1.0"` 并 Commit。
2. 如果你希望完整体验冲突分支流程：
   - 先在 main 改一次 `version` 为 `1.1.0` 并提交；
   - 切换到 `Branch` 下拉框，从 `main` 之前的旧提交建分支，或新建分支 `conflict/version-up` 并把 `"version"` 改成另一个值（如 `2.0.0`）并提交；
   - 向 main 发起该分支的 PR，此时页面会提示 `This branch has conflicts`；
   - 点击 `Resolve conflicts` 按钮，在网页编辑器里**删除 `<<<<<<<`、`=======`、`>>>>>>>` 三行标记**，保留 `"version": "1.1.0"`，点 `Mark as resolved` → `Commit merge` → `Merge pull request`。
3. 最简单达标方式：确保 `conflict/` 或 `fix/` 开头的 PR 被合并且改动过 `src/config.json`，且合并后 `src/config.json` 的 `version` 为 `1.1.0`、文件内没有冲突标记。

## L6 安全防线
1. 编辑根目录 `.gitignore`，另起一行加上 `.env`，Commit。
2. `Add file` → `Create new file`，文件名 `.env.example`，写入示例（不能写真实密钥）：
   ```
   API_BASE_URL=https://example.com/api
   API_KEY=replace_with_your_key
   ```
   Commit。
3. `Add file` → `Create new file`，文件名 `SECURITY.md`，写一段安全说明（例如发现密钥泄露如何处理、不要上传 `.env` 等，20 字以上），Commit。

## L7 Actions 与结业
1. 打开个人练习仓顶部 `Actions` 标签，首次进入 fork 仓库需点击绿色按钮启用工作流（Enable workflows）。
2. 随便修改一次 `src/config.json`（如把 `features` 增加 `"actions"`）并提交到 main，触发 `Camp CI` 工作流运行，等它变成绿色对勾。
3. 新建文件 `FINAL_REPORT.md`，写入你的收获总结（包含「收获总结」或「总结」字样，50 字以上）。推荐通过新分支 + PR（标题 `feat: 结业总结报告`）合并到 main。
4. 回到工作台进入 L7，点击「开始本关考核」完成答题并提交成绩，8 关全部达到及格线即自动结业发证！
