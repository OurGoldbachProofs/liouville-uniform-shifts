# 全移位一致二点 Chowla 估计 · Uniform two-point Liouville correlations

**项目首次验收**　[上游任务 #10732](https://github.com/CGandGameEngineLearner/goldbach-proofs/pull/10732)于北京时间 2026-12-14 01:48:09 首次合入。全球优先权还需与同期二元 Elliott 定理的位移范围逐项比较。

**数学影响力自评 · 四大刊级潜力**　结论同时控制从 1 到 N 的全部位移，包括随 N 变化的最坏位移。逐个固定 h 的消去估计不能直接推出这种一致性。结论限于二点相关。 此分档仅供选题参考，不代表获奖、录用或同行评议结论。

**上游仓库**　[CGandGameEngineLearner/goldbach-proofs](https://github.com/CGandGameEngineLearner/goldbach-proofs) · [原始证明](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/de916b56f3f918f45982ef25b9b99208d664fdeb/lean/Conjectures/Goldbach/ChowlaLiouvilleUniformShifts.lean) · [本仓 Lean 入口](Conjectures/Goldbach/ChowlaLiouvilleUniformShifts.lean)


[@gfhdhytghd](https://github.com/gfhdhytghd) 的证明首次通过上游任务 `L-goldbach-chowla-liouville-uniform-shifts` 的核验并合入 `main`。首杀时间按 GitHub 记录的首次合入时刻计算。全球首证优先权尚未确认。

| 上游事件 | 北京时间（UTC+8） | 证据 |
|---|---|---|
| 生成验收提交（Git 作者时间） | 2026-12-14 01:47:58 | [`de916b56f3`](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/de916b56f3f918f45982ef25b9b99208d664fdeb) |
| 首次合入主分支 | **2026-12-14 01:48:09** | [PR #10732](https://github.com/CGandGameEngineLearner/goldbach-proofs/pull/10732) |

[![Lean proof and axioms](https://github.com/OurGoldbachProofs/liouville-uniform-shifts/actions/workflows/lean.yml/badge.svg)](https://github.com/OurGoldbachProofs/liouville-uniform-shifts/actions/runs/49195318485) · [主仓验收](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/de916b56f3f918f45982ef25b9b99208d664fdeb) · [公理检查](Audit.lean)

令 $\lambda(n)=(-1)^{\Omega(n)}$，其中素因子按重数计。对每个 $\varepsilon>0$，存在同一个 $N_0$，使所有 $N\ge N_0$ 和所有 $1\le h\le N$ 同时满足

$$
\left|\sum_{n=1}^N\lambda(n)\lambda(n+h)\right|\le\varepsilon N.
$$

**Theorem.** The two-point Liouville correlation is $o(N)$ uniformly for every integer shift $1\le h\le N$. The threshold depends only on $\varepsilon$.

## 一致性与证明

[OpenAI 成果目录第 007 项](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/overview.tex) 陈述固定仿射形式的对数节省。这里允许每个 $N$ 重新选择最坏的 $h$，没有给出相同的对数速率。仅比较公开主陈述，尚未排除已有方法或更一般定理蕴含这个一致界。

[CuOuter](Conjectures/Goldbach/ChowlaLiouvilleUniformShifts/CuOuter.lean) 将社区反射和的因子分拆改写到移动移位，取移位的公共倍数作为辅助尺度，再合并 [典型项](Conjectures/Goldbach/ChowlaLiouvilleUniformShifts/CuTypical.lean) 和 [例外项](Conjectures/Goldbach/ChowlaLiouvilleUniformShifts/CuAtypical.lean)。

## 核验与引用 · Verification and citation

| 记录 | 证据 |
|---|---|
| 任务 | `L-goldbach-chowla-liouville-uniform-shifts` · [gpt-6.3-astra](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/de916b56f3f918f45982ef25b9b99208d664fdeb) |
| 验收提交的 Git 作者时间 | 2026-12-14 01:47:58 +0800 |
| 主仓 verify_proof | `job_f4aa2c5d8c7c84435defbc97` · [de916b56f3f918f45982ef25b9b99208d664fdeb](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/de916b56f3f918f45982ef25b9b99208d664fdeb) |
| 独立构建 | [Linux CI 日志与状态](https://github.com/OurGoldbachProofs/liouville-uniform-shifts/actions/runs/49195318485) · [检查脚本](.github/workflows/lean.yml) |

包含主仓 [GRH 证明源码](Migrated/lsernau/grh-lean/grh_show_term/src)、[归属说明](Migrated/lsernau/grh-lean/grh_show_term/ATTRIBUTION.md) 和 [NOTICE](Migrated/lsernau/grh-lean/grh_show_term/NOTICE)。顶层没有 GRH 假设参数，实际公理依赖以独立检查为准。 [来源清单](SOURCES.md) 逐文件链接原始版本。合入时间取自 GitHub merged_at，未以此推断首次公开推送或独立 CI 完成时间。

```sh
git clone https://github.com/OurGoldbachProofs/liouville-uniform-shifts.git
cd liouville-uniform-shifts
lean --version
lake exe cache get
lake build
lake env lean Audit.lean
```

Lean 4.36.0 · [Mathlib 锁定版本](lake-manifest.json)。独立 CI 复用 Mathlib 缓存，从源码编译项目，再对主定理和关键输入运行 `#check` 与 `#print axioms`，只接受 `propext`、`Classical.choice`、`Quot.sound`。构建与公理检查均成功后才算独立复核通过。

引用建议：@gfhdhytghd 等主仓贡献者，*全移位一致二点 Chowla 估计 · Uniform two-point Liouville correlations*，OurGoldbachProofs 整理，2026，证明版本 `de916b56f3f918f45982ef25b9b99208d664fdeb`。[Apache-2.0](LICENSE)。
