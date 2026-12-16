# Tuza 猜想 codegree 8/9 局部 reduction 完整闭合报告

**日期：** 2026-12-16

**基础论文：** Scott Schubr, *Local reductions at edge codegrees eight
and nine for Tuza's conjecture*, Zenodo DOI `10.5281/zenodo.24764111`.

**公开仓库：** https://github.com/hjm666-tech/solid-meme

## 摘要

在基础论文给定的 common-neighbor graph 与 contact-family 模型中，本项目
补齐了其证书清单中未覆盖的全部 24 个根类型：

- codegree-nine 六个根类型全部闭合：
  \[
  15465/15471\longrightarrow15471/15471;
  \]
- codegree-eight 十八个根类型全部闭合：
  \[
  406/424\longrightarrow424/424.
  \]

总计建立 24 个原缺口根类型的显式局部 reduction 证书，完成两层
state-level reduction、17 个标准根的 111,833,555 个 pair-level
证书，以及 root 298 的 44 个模板证书（覆盖 34,171 个 pair orbits）。

本项目的结果是基础论文 contact-family 模型中的完整有限证书闭合，
不等同于从头形式化完整的最大度 11 定理，也不等同于解决 Tuza 猜想。

## 1. 问题与定义

记 \(\nu(G)\) 为边不交三角形 packing 的最大大小，\(\tau(G)\) 为击中
所有三角形的最小边集大小。Tuza 猜想断言

\[
\tau(G)\le 2\nu(G).
\]

本文沿用基础论文的 reduction 定义。局部图中的边集 \(F\) 称为
reducible，如果存在边集 \(X\) 和边不交三角形 packing \(\mathcal P\)，
满足

\[
|X|\le 2|\mathcal P|,
\qquad
E(\mathcal P)\setminus F\subseteq X,
\]

并且 \(X\) 击中每个与 \(F\) 相交的三角形。证书三元组记为
\((F,\mathcal P,X)\)。

若 \(F\) 是 reducible，则最小边数反例可以通过删除 \(F\) 和局部覆盖
\(X\) 被排除。因此，对有限 common-neighbor graph 与 contact-family
域给出全部 reduction 证书，就能闭合相应的局部 reduction census。

## 2. 基础论文的缺口

原论文复现结果为：

- codegree-8：`406/424`；
- codegree-9：`15465/15471`。

未覆盖的 18 个 codegree-8 根类型为：

```text
256, 298, 300, 301, 318, 362, 365, 371, 394,
401, 409, 411, 412, 417, 418, 419, 422, 423
```

未覆盖的 6 个 codegree-9 根类型为：

```text
32, 1903, 1906, 6186, 10272, 10273
```

## 3. 方法

### 3.1 Full reducible-edge reduction

早期搜索把 deletion 限制在 endpoint spokes。本项目使用完整
reducible-edge 定义：deletion 与 cover 可以取指定局部图中的任意边，
只要求满足 reduction 的三个条件。这一扩展解决了基础搜索遗留的
798 个 codegree-9 cone cases。

### 3.2 Contact-family 域

对 codegree-8，每个 endpoint 有两个 private vertices。一个 contact
state 由

\[
(\text{adjacent},L,R)
\]

表示，其中 \(L,R\) 是两个 private vertex 对 8 个 common vertices
的接触掩码。两侧 contact state 组合确定实际局部图。

验证时两个 endpoint 分别放在 private vertices：

- endpoint 0：`10,11`；
- endpoint 1：`12,13`。

这一 endpoint 标签区分是 coverage check 的关键。只回放生成器自己
保存的图不足以证明 contact-family 完整；验证器必须检查全部实际
contact pairs 或证明状态级层已覆盖全部 pairs。

### 3.3 第一层：leaf reduction

#### Contact-edge leaf

设 endpoint \(u\) 的 private vertex 为 \(p_i\)，contact mask 为 \(M_i\)。
若存在 common vertex \(c\in M_i\)，使 \(c\) 在 \(H[M_i]\) 中孤立，
并且 sibling condition 不产生额外三角形，则 contact edge \(cp_i\)
只属于一个三角形 \((u,c,p_i)\)。取

\[
F=\{cp_i\},\quad
\mathcal P=\{(u,c,p_i)\},\quad
X=\{uc,up_i\}
\]

即为 `1 packing / 2 cover` reduction。

#### Private-edge leaf

若两个 private vertices 邻接，且两个 contact masks 的交为空，则
private edge 只属于 \((u,p_0,p_1)\)，同样给出 `1 packing / 2 cover`
reduction。

第一层在 18 个 codegree-8 缺口的 140,900 个 hard states 中消去

\[
77,518/140,900\approx55.02\%,
\]

剩余 63,382 个 states。

### 3.4 第二层：robust one-triangle reduction

允许 cover 与 deletion 重叠，并限制只使用“当前 state 边 + 普遍核心
边”，从而保持对另一侧任意 contact state 的可传递性。

对给定 cover \(X\)、\(|X|\le2\)，定义 safe edges 为所有 incident
triangles 均被 \(X\) 击中的边。若存在三角形，其不在 \(X\) 中的边全部
为 safe edges，则可构造 exact one-triangle reduction。

第二层又消去

\[
18,446/63,382\approx29.11\%
\]

的第一层例外状态。两层合计消去

\[
(77,518+18,446)/140,900
=95,964/140,900
\approx68.11\%.
\]

剩余 44,936 个 states。

### 3.5 第三层：cover + packing 引理

对剩余 states 的 pair 域，使用以下显式 reduction 构造。

若局部图存在边集 \(X\) 和边不交三角形 packing \(\mathcal P\)，满足：

1. \(X\) 击中局部图中的每个三角形；
2. \(|X|\le2|\mathcal P|\)；

则令

\[
F=E(\mathcal P)\setminus X
\]

（若为空则加入一条任意实际边）。因为 \(X\) 已经击中全部三角形：

- 每条 packed edge 若不在 \(F\)，就在 \(X\) 中；
- 每个与 \(F\) 相交的三角形都被 \(X\) 击中；
- \(|X|\le2|\mathcal P|\)。

所以 \((F,\mathcal P,X)\) 是合法 reduction。

搜索使用确定性的贪心 triangle edge cover 和随机贪心
edge-disjoint packing。找不到时只表示该 heuristic 未找到，不作为
不可约性证明；所有找到的 witness 都经过独立 verifier 精确检查。

### 3.6 位掩码加速

为降低计算和内存占用，把完整 14 顶点局部图的边与三角形预编码为
整数位掩码：

- 每个 pair 的局部边集由 endpoint state masks 生成；
- actual triangles 通过 `triangle_mask & ~edge_mask == 0` 过滤；
- cover 贪心使用 incidence bitsets；
- packing 使用边冲突位掩码；
- 输出采用 JSONL 流式分片。

最终搜索固定为 4 个 `BelowNormal` 优先级进程。

## 4. Codegree-nine 结果

六个根类型：

```text
32, 1903, 1906, 6186, 10272, 10273
```

全部闭合：

| root | bad contacts | two-private pairs |
|---:|---:|---:|
| 32 | 375 | 70,500 |
| 1903 | 56 | 1,596 |
| 1906 | 122 | 7,503 |
| 6186 | 149 | 11,175 |
| 10272 | 16 | 136 |
| 10273 | 86 | 3,741 |
| total | 804 | 94,651 |

此外：

- 6 个 no-private graphs 通过；
- 804 个 one-private cases 全部通过；
- 94,651 个 two-private pairs 全部通过独立 replay。

因此

\[
15465/15471\longrightarrow15471/15471.
\]

## 5. Codegree-eight 结果

### 5.1 State-level 统计

18 个根的状态层统计如下。root 298 主结果使用模板证书，其余状态数
用于完整表。

| root | states | leaf | one-triangle | residual states | residual pairs |
|---:|---:|---:|---:|---:|---:|
| 256 | 4,310 | 2,905 | 625 | 780 | 304,590 |
| 298 | 194 | 188 | 6 | 6 | 模板法见下 |
| 300 | 7,298 | 4,795 | 752 | 1,751 | 1,533,876 |
| 301 | 6,080 | 5,178 | 902 | 0 | 0 |
| 318 | 1,205 | 757 | 270 | 178 | 15,931 |
| 362 | 11,148 | 6,345 | 1,085 | 3,718 | 6,913,621 |
| 365 | 27,224 | 15,400 | 2,805 | 9,019 | 40,675,690 |
| 371 | 1,769 | 737 | 179 | 853 | 364,231 |
| 394 | 2,510 | 1,531 | 583 | 396 | 78,606 |
| 401 | 3,434 | 2,100 | 605 | 729 | 266,085 |
| 409 | 13,191 | 7,067 | 1,530 | 4,594 | 10,554,715 |
| 411 | 16,754 | 9,442 | 2,351 | 4,961 | 12,308,241 |
| 412 | 12,378 | 6,448 | 2,437 | 3,493 | 6,102,271 |
| 417 | 3,981 | 1,599 | 334 | 2,048 | 2,098,176 |
| 418 | 15,409 | 6,750 | 1,924 | 6,735 | 22,683,480 |
| 419 | 7,277 | 3,209 | 779 | 3,289 | 5,410,405 |
| 422 | 6,178 | 2,813 | 1,124 | 2,241 | 2,512,161 |
| 423 | 560 | 254 | 155 | 151 | 11,476 |

17 个标准根的 residual pair 总数为

\[
111,833,555.
\]

### 5.2 Root 298

Root 298 使用模板证书：

- 194 个 one-side hard states；
- 34,171 个 pair orbits；
- 44 个 reusable templates；
- 覆盖 `34171/34171`；
- verifier result: `PASS`。

### 5.3 最终两个根

#### Root 418

- residual states: 6,735；
- residual pairs: 22,683,480；
- 四个 shard 各 5,670,870；
- 全部 certificate `PASS`。

#### Root 365

- residual states: 9,019；
- residual pairs: 40,675,690；
- 四个 shard 为 10,168,923、10,168,923、10,168,922、
  10,168,922；
- 全部 certificate `PASS`。

因此

\[
406/424\longrightarrow424/424.
\]

## 6. 验证

### 6.1 Codegree-nine

```json
{"roots": [32, 1903, 1906, 6186, 10272, 10273], "result": "PASS"}
{"one_private_cases": 804, "result": "PASS"}
```

### 6.2 Root 298

```json
{"root": 298, "pair_orbits": 34171, "templates": 44, "verified": 34171, "result": "PASS"}
```

### 6.3 状态层

```json
{"roots": 18, "verified": 18446, "result": "PASS"}
```

### 6.4 最终根

Root 418：

```text
5,670,870 certificates per shard × 4 = 22,683,480
all PASS
```

Root 365：

```text
10,168,923 + 10,168,923 + 10,168,922 + 10,168,922
= 40,675,690
all PASS
```

最终 batch verifier 与原 `general_reduction.verify` 在前 1,000 条
证书上进行了对拍，结果完全一致。

## 7. 进步性

相对于基础论文，本项目的具体进步为：

1. codegree-eight census 从 `406/424` 提升到 `424/424`；
2. codegree-nine census 从 `15465/15471` 提升到 `15471/15471`；
3. 原论文未覆盖的全部 24 个根类型均获得显式证书；
4. 给出完整 contact-family 覆盖验证，避免只验证自生成图而漏掉
   raw contact pairs；
5. 建立 leaf、robust one-triangle、cover+packing 三层结构 reduction；
6. 提供 111,833,555 个 pair-level 证书、root 298 的 34,171 个
   orbit 覆盖以及完整 codegree-nine 证书；
7. 提供 solver-free replay、位掩码 verifier、公开版本历史与存储
   校验链路。

这不是对原论文计数的复现，而是在其明确列出的全部缺口上完成补齐。

## 8. 范围限制

本项目不声称：

- 从头独立形式化完整最大度 11 证明链；
- 解决 Tuza 猜想；
- 改进 Tuza 猜想的一般上界系数；
- 所有有限搜索都必须由同一模型不可改进；
- 未经同行评审的结论具有最终学术优先权。

## 9. 最终存储与复现

最终全部重数据位于 D 盘：

```text
D:\Tuza_research_2026-12-14
```

最终大小：

- 2,156 个文件；
- 59.760 GB。

C/E 的旧路径均为 Junction：

```text
E:\普瑞军\Tuza_research_2026-12-14
    → D:\Tuza_research_2026-12-14
```

```text
C:\Users\普瑞军\Documents\Codex\2026-12-03\ai-12-ai-3\
work\tuza-codegree-11\source\certificates
    → E → D
```

公开 GitHub release `v2.0.0` 提供最终报告、证书索引和精简审计包。
由于完整原始数据约 59.76 GB，GitHub release 不直接承载全部原始
JSON/JSONL 分片。

## 10. 结论

基础论文 contact-family 模型中留下的 24 个根类型已全部建立显式
局部 reduction 证书：

\[
\boxed{\text{codegree-8: }424/424,\qquad
\text{codegree-9: }15471/15471.}
\]

这完成了当前立项的有限局部 reduction census 研究主体。
