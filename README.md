# Daily Check-in

个人 GitHub 贡献图每日签到记录仓库。由 GitHub Actions 定时向 `logs/YYYY-MM.log` 追加一行日期记录并提交，维持每日贡献格。

## 机制

- 定时：每天北京时间 08:30（UTC 00:30，`cron: '30 0 * * *'`）自动运行一次。
- 手动补签：Actions → Daily Check-in → Run workflow。
- 提交作者：账号本人（`github.actor` + GitHub noreply 邮箱），确保计入个人贡献图。
- 频率：每日 1 次，不刷高频提交。

## 绿格可见性

- 仓库设为 Public：贡献格直接公开显示。
- 仓库设为 Private：本人可见；若要对外展示，需在 GitHub 头像 → Your profile → Contribution settings 中勾选 **Include private contributions**（访客仅看到匿名化的每日次数，看不到仓库内容）。

## 停用

Actions → Daily Check-in → 右上角 `...` → Disable workflow；或直接删除本仓库。

## 注意

GitHub Actions 的 schedule 在高负载时可能延迟或被丢弃；若当日未变绿，用 Run workflow 手动补签一次即可。私有仓库连续 60 天无活动会导致定时任务自动停用，届时重新启用工作流即可。
