# 如何贡献 · Contributing

欢迎使用中文或英文。请先查看目标项目的 README、现有讨论和测试说明。对于 Fork，请确认改动应提交到当前仓库还是上游项目。

Chinese and English are welcome. Read the target project's README and check existing discussions and test instructions. For a fork, check whether the change belongs upstream.

## 开始之前 · Before coding

- 先给出一个最小示例，说明当前行为和预期结果。较大的接口或数据模型改动建议先讨论。
- Start with a small example of the current and expected behavior. Discuss large API or schema changes early.
- 只使用虚构或脱敏数据。漏洞请通过目标项目的 Security 页面私下报告。
- Use synthetic or redacted data. Report vulnerabilities privately through the project's Security page.

## 提交修改 · Pull requests

1. 从最新默认分支创建短期分支，每个 PR 解决一个问题。<br>
   Branch from the current default branch. Keep each PR focused on one problem.
2. 补充能暴露问题的测试，记录验证命令与结果，注明未验证的部分。<br>
   Add a test that demonstrates the problem. Include commands, results and any gaps.
3. 如果涉及数据变更，请说明粒度、唯一键、历史回填、兼容性和回滚办法。<br>
   For data changes, document the grain, unique key, backfill, compatibility and rollback.
