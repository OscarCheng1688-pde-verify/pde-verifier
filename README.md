# pde-verifier

PDE 夜间实验室审查助手的独立验证工作流。审查助手通过 `workflow_dispatch` 触发 `verify.yml`：在干净环境中检出被审仓库的指定提交，用本仓库的 `check-lean.sh` 构建 Lean 项目，检查禁用写法和每个声明依赖的公理，结果作为 `verify-report` 上传。

本仓库由 `setup-verifier.sh` 自动维护，请不要手动修改。
