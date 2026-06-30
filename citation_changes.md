# Citation Formatting Changes — Before/After Summary

All instances where `\cite{}` format was modified across main.tex.

## 1. Security Proofs — Removed "Adapted from" duplication

| # | Line | Before | After | Reason |
|---|------|--------|-------|--------|
| 1 | 576 | `\textbf{sIND-CDA Game...} Adapted from~\cite{Li2024Make}, Appendix~B.1. $\mathcal{A}$ additionally receives` | `\textbf{sIND-CDA Game...} $\mathcal{A}$ additionally receives` | 删除了重复的 Adapted from，定理声明(L572)已引用一次 |
| 2 | 578 | `\textbf{sIND-CHA Game...} Adapted from~\cite{Li2024Make}, Appendix~B.1. $\mathcal{A}$ additionally` | `\textbf{sIND-CHA Game...} $\mathcal{A}$ additionally` | 同上 |

## 2. Introduction — Parenthetical venue tags removed

| # | Line | Before | After | Reason |
|---|------|--------|-------|--------|
| 3 | 59 | `the SP scheme \cite{Li2024Make} (S\&P'24) partitions` | `Li et al.~\cite{Li2024Make} partition` | 引用前无作者名 + 括号内容删除 |
| 4 | 59 | `RevokAll \cite{RevokAll2025} (TIFS'25) enforces` | `RevokAll~\cite{RevokAll2025} enforces` | 括号内容删除 |

## 3. Related Work — Parenthetical venue tags removed

| # | Line | Before | After | Reason |
|---|------|--------|-------|--------|
| 5 | 81 | `The SP scheme \cite{Li2024Make} (S\&P'24) partitions` | `Li et al.~\cite{Li2024Make} partition` | 引用前无作者名 + 括号内容删除 |
| 6 | 81 | `RevokAll \cite{RevokAll2025} (TIFS'25) achieves` | `RevokAll~\cite{RevokAll2025} achieves` | 括号内容删除 |

## 4. Performance Evaluation — "SP" → "Li et al."

| # | Line | Before | After | Reason |
|---|------|--------|-------|--------|
| 7 | 682 | `the traditional pairing-based scheme SP~\cite{Li2024Make} relies` | `the traditional pairing-based scheme of Li et al.~\cite{Li2024Make} relies` | 标准作者名格式 |
| 8 | 684 | `the SP~\cite{Li2024Make} scheme only supports` | `the scheme of Li et al.~\cite{Li2024Make} only supports` | 标准作者名格式 |
| 9 | 757 | `The conventional scheme SP~\cite{Li2024Make} relies heavily` | `The conventional scheme of Li et al.~\cite{Li2024Make} relies heavily` | 标准作者名格式 |

## 5. Tables — "SP" → "Li et al."

| # | Line | Before | After | Reason |
|---|------|--------|-------|--------|
| 10 | 697 | `SP'24~\cite{Li2024Make} & $\times$ (Pairing)` | `Li et al.~\cite{Li2024Make} & $\times$ (Pairing)` | 标准作者名格式 |
| 11 | 774 | `SP~\cite{Li2024Make} & $(2|S|+6)T_{exp}` | `Li et al.~\cite{Li2024Make} & $(2|S|+6)T_{exp}` | 标准作者名格式 |
| 12 | 806 | `SP~\cite{Li2024Make} & $2|\mathbb{G}|` | `Li et al.~\cite{Li2024Make} & $2|\mathbb{G}|` | 标准作者名格式 |

## 6. No Change Needed — Verified Correct

| Line | Current Text | Reason |
|------|-------------|--------|
| 83 | `\cite{Li2024Make, RevokAll2025, TABE2024, SSIDB2024, AACS2025}` | 聚合引用，上下文已用 "all existing hardware-assisted schemes" 指代，无需作者名 |
| 83 | `\cite{Li2024Make}---where TEE compromise` | 已嵌入 "claimed by \cite{Li2024Make}" 结构，英语语法正确 |
| 572 | `adapted from~\cite{Li2024Make}` | 唯一保留的一次 Adapted from，位于安全定义节开头，上下文合理 |
| 655 | `an open direction~\cite{Li2024Make}` | CCA rationale 部分的免责声明，引用 SP'24 作为参考，上下文合理 |
