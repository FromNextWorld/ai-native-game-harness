# 移除 README 开发动态与社区板块

- Task ID: `remove-readme-community-20261217`
- 状态：完成
- 分支与 worktree：`task/remove-readme-community-20261217` / 隔离临时克隆（基于 `origin/main`）
- 目标：按主人要求移除 `README.md` 中的「开发动态与社区」（小红书主页链接与 QQ 群信息）段落及无其他引用的群二维码图片。
- 允许修改：
  - `README.md`
  - `docs/assets/xiaotangyuan-qq-group.jpg`（删除）
  - `docs/coordination/claims/remove-readme-community-20261217.md`
- 共享热点：`README.md`（按主人指令仅删除「开发动态与社区」段落，其余共享热点未修改）
- 不修改：`site/index.html`（避免未经主人确认触发 GitHub Pages 部署，其 `#community` 区块保留待确认）、源码、配置、锁文件、`docs/coordination/STATUS.md` 及其他图片资源。
- 验证：`git grep` 确认 `xiaotangyuan-qq-group` 在其它已跟踪文件中无引用；`git diff --check` 通过；合入后在线核验远端 `main` 的 `README.md`。
- 交接：纯文档与无引用二维码图片清理，不涉及构建、安装器或真实游戏运行，无遗留后台进程。
