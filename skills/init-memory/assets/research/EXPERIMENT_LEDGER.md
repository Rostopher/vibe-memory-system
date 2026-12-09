---
layer: detail
update_mode: append
role: "科研证据账本 —— 实验协议、可比性边界、产物、结果、解释和 claim boundary"
read_when: "复核实验依据、比较结果、写论文 claim 或判断某条证据是否有效时"
not_for: "当前 TODO / 下一步（-> STATUS），模块进度（-> PROGRESS），实时服务器状态，原始日志"
---

# Experiment Ledger

> 本文件是科研项目的可选详细 owner。它记录可复核证据，不承担当前项目状态。
> 失败、无效和负结果同样保留；需要纠正历史时，追加 superseding entry。

## 使用规则

- 在实验产生可复核的结论时集中记录，不跟随每个局部尝试更新。
- 复杂过程可完整保留；入口按主题索引，不将压缩篇幅作为目标。

- 每个实验使用稳定 ID。
- 记录足以判断可比性的协议字段，不复制全部配置。
- artifact 使用仓库相对路径、稳定 URI 或明确的外部位置。
- 分开写 observation、interpretation 和 claim boundary。
- 当前下一步只链接到 `STATUS.md`，不在本账本维护第二份 TODO。

## Entry Template

### EXP-<ID>: <title>

- 记录时间: <YYYY-MM-DDThh:mm:ss±hh:mm>
- 实验时间: <若与记录时间不同，填已知日期或时段>
- Status: complete | blocked | inconclusive | invalid | superseded
- Question / hypothesis:
- 仓库: <涉及本次实验的仓库>
  - 分支: <branch>
  - PR: <相关 PR 链接，如有>
  - Commit: <实际运行的版本；有未提交改动时另注明基线及差异>
- Protocol:
  - data / split:
  - model / method:
  - seed / repetitions:
  - evaluator / metric:
  - comparability constraints:
- Artifacts:
- Results:
- Interpretation:
- Uncertainty / failure modes:
- Failure / stopping cause and conditions for reopening:
- Applicability / integration state (feasible does not imply integrated):
- Claim boundary:
- Related / supersedes:
