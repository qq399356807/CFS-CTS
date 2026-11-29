# CFS-CTS Core 0.1.4 — 验证报告

验证运行：[GitHub Actions #45756097725](https://github.com/qq399356807/CFS-CTS/actions/runs/45756097725)  
验证提交：`bce3c0603a02d69a10b5b58cd630b5b394489bdd`  
完成时间：2026-11-26 04:35:06 UTC

## 验证环境与汇总

- GitHub Actions 矩阵：Python 3.11、3.12、3.13 × Ubuntu、Windows、macOS。
- 共 9 个矩阵任务；9/9 均成功。
- 每个矩阵任务均运行同一 `python run_tests.py` 确定性对抗测试套件。
- 单次套件汇总：**45 PASS / 0 FAIL / 0 BLOCKED / 0 INCONCLUSIVE**。
- CI 工作流还执行源码编译检查及 24 项 SHA-256 源码校验。

以下为 0.1.4 运行器登记的 45 个测试用例。状态来自该次 CI 运行；矩阵任务成功并且各任务执行相同测试套件。

| ID | 测试 | 状态 |
|---|---|---|
| CORE-01 | UTC rollback | **PASS** |
| CORE-02 | UTC jump | **PASS** |
| CORE-03 | event deletion | **PASS** |
| CORE-04 | content tamper | **PASS** |
| CORE-05 | event reorder | **PASS** |
| CORE-06 | local ledger+anchor rebuild | **PASS** |
| CORE-07 | simulated reboot | **PASS** |
| SEC-01 | concurrent writes | **PASS** |
| SEC-02 | duplicate event ID | **PASS** |
| SEC-03 | partial write/crash tail | **PASS** |
| SEC-04 | JSONL truncation | **PASS** |
| SEC-05 | anchor rollback boundary | **PASS** |
| SEC-06 | missing parent | **PASS** |
| SEC-07 | oversized event | **PASS** |
| SEC-08 | Unicode/canonicalization | **PASS** |
| SEC-09 | duplicate batch submit is idempotent | **PASS** |
| SEC-10 | invalid clock input | **PASS** |
| SEC-11 | lock failure is fail-closed | **PASS** |
| SEC-12 | intermediate anchor checkpoint tamper | **PASS** |
| SEC-13 | conflicting batch retry rejected | **PASS** |
| SEC-14 | incomplete batch retry rejected | **PASS** |
| SEC-15 | batch causal ordering enforced | **PASS** |
| SEC-16 | batch lock failure is fail-closed | **PASS** |
| SEC-17 | historical anchor prefix mismatch rejected | **PASS** |
| SEC-18 | anchor checkpoint sequence range enforced | **PASS** |
| SEC-19 | valid historical anchor prefixes accepted | **PASS** |
| SEC-20 | boolean sequence and incomplete event schema rejected | **PASS** |
| SEC-21 | empty anchor and malformed rows fail closed | **PASS** |
| SEC-22 | append refuses corrupt existing ledger history | **PASS** |
| SEC-23 | single append validates causal edge collections | **PASS** |
| SEC-24 | anchor rejects malformed checkpoint records | **PASS** |
| SEC-25 | batch append rejects duplicate related references | **PASS** |
| SEC-26 | anchor append rejects corrupt existing history | **PASS** |
| SEC-27 | integrity checker rejects malformed anchor version type | **PASS** |
| SEC-28 | integrity checker rejects tampered batch metadata | **PASS** |
| SEC-29 | anchor refuses corrupt ledger snapshots | **PASS** |
| SEC-30 | integrity checker bounds untrusted batch size | **PASS** |
| SEC-31 | anchor rejects negative ledger sequence in existing history | **PASS** |
| SEC-32 | anchor rejects unsupported ledger versions | **PASS** |
| SEC-33 | ledger and anchor reject duplicate JSON object keys | **PASS** |
| SEC-34 | single append returns canonical persisted payload | **PASS** |
| SEC-35 | anchor rejects unknown checkpoint fields | **PASS** |
| SEC-36 | symlinked ledger, anchor, and lock files rejected | **PASS** |
| SEC-37 | non-regular ledger, anchor, and lock files rejected | **PASS** |
| SEC-38 | short storage writes completed and fsync failures surfaced | **PASS** |

> CORE-06 的 PASS 仅表示测试确认了本地账本与模拟锚点可被同权限主体同时重建的边界；它不是抵御该类攻击的安全保证。当前没有配置独立管理的外部锚点。

## 风险与未实现

- 本地模拟锚点与账本处于同一信任边界；同权限攻击者可以同时改写二者。
- 没有独立管理的远程锚点或可信外部时间戳服务。
- SHA-256 未使用密钥，不能抵御可改写账本的攻击者。
- 批量追加提供重试幂等性，但不构成断电或文件系统故障下的原子事务；不完整批次需保留现场并进行取证审查，不会自动修复。
- 文件锁与 fsync 的保证依赖操作系统、文件系统和部署环境。
- 父目录 symlink traversal 未被固定；部署时必须使用可信且受访问控制的父目录。
- 本报告是原型软件的自动化验证记录，不是生产安全认证，也不构成独立安全审计。
