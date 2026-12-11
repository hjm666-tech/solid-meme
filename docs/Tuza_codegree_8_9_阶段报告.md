# Tuza codegree 8/9 局部缺口阶段报告

**日期：** 2026-12-05

**基础论文：** Scott Schubr, *Local reductions at edge codegrees eight and nine for Tuza's conjecture*, Zenodo DOI 10.5281/zenodo.24764111.

**目标：** 补全论文中尚未覆盖的 18 个 codegree-8 和 6 个 codegree-9 局部类型，并给出可独立检查的 reduction 证书。

## 1. 已完成的工作

### 1.1 取得并复现原验证包

已下载并解压：

- 论文 PDF。
- 源码与全部 JSONL 证书。
- 原 `verify_certificates.py` 验证器。

原验证器在 Windows 沙箱中使用 `ProcessPoolExecutor` 时，因命名管道权限失败。只把并行 `map` 改为串行 `map` 后，数学验证全部通过。

复现结果：

- codegree 8：`406 / 424`。
- codegree 9：`15465 / 15471`。
- dense defect counts：`1,1,2,5,10,21,43`，对应总数 `1,1,2,5,11,25,63`。
- seven/eight defects：`65/148` 和 `97/345`。

这说明原论文的计数和现有证书均可复现。

### 1.2 精确定位 24 个缺口

codegree-8 未覆盖的 18 个 common-neighbor graph 索引为：

\[
256,298,300,301,318,362,365,371,394,401,
409,411,412,417,418,419,422,423.
\]

codegree-9 未覆盖的 6 个 common-neighbor graph 索引为：

\[
32,1903,1906,6186,10272,10273.
\]

这 24 个索引与原始枚举及证书回放一致。

### 1.3 codegree-8 最大局部图中的新证书

在允许全部私人接触的最大局部图上，使用 scipy/HiGHS 的整数规划重新搜索。

结果：

> 18 个 codegree-8 缺口全部找到了显式 packing/cover/deletion 证书。

求解时间约在 `0.02` 到 `5.22` 秒之间。

这说明原论文的 406/424 不是这些局部图的数学极限，至少最大私人接触图可以约化。

### 1.4 codegree-9 最大局部图中的新证书

同样在完整局部图中搜索六个 codegree-9 根类型：

\[
32,1903,1906,6186,10272,10273.
\]

结果：

> 六个类型全部找到显式 reduction 证书。

求解时间约在 `0.58` 到 `4.23` 秒之间。

## 2. 尚未解决的问题

### 2.1 最大图证书不能自动传给所有 contact 子图

论文中的 transfer criterion 要求：

- packing 只使用公共邻点与两个 endpoint；
- deletion 使用普遍存在的核心 spoke。

当前在最大局部图上找到的证书中，部分 packing 使用了私人邻点。它们在一个“所有私人接触都存在”的图上是有效证书，但不能直接推广到接触更少的实际图。

对随机 contact 子图进行检查后，按原证书取实际边的交集，会出现两类失败：

- 私人三角形消失，packing 大小下降，导致 `|X| <= 2|P|` 失效；
- 某些核心边或私人边相关的三角形不再被 cover 击中。

因此，18 个 codegree-8 证书目前只能视为“最大局部图上的进步”，不能立即宣称补全了 424/424。

### 2.2 一个更强的普遍核心 reduction 不足

尝试了下列统一形式：

- packing 只使用核心三角形；
- deletion 只使用核心边；
- cover 只使用所有实际图必然存在的核心边和公共 spokes。

这保证证书可以无条件传递到所有 contact 子图。

结果：

> 对 codegree-8 的最密集测试类型 256，没有找到这种统一核心 reduction。

因此，缺口可能需要按 contact orbit 分类，或者使用更大的局部结构。

### 2.3 codegree-9 的实际 contact cases

对六个 codegree-9 根类型，原始 contact rescue 产生：

- 总共 804 个 cone cases。
- 在 0.6 秒内原程序未找到证书 798 个。
- 本次用 5 秒限时重解，六个 cases 找到证书，仍有 798 个没有找到。

当前不能把这 798 个直接称为“不可约”。它们只表明：

> 在现有一步局部 MILP 模型和给定时间限制下，没有找到 packing/cover/deletion 证书。

必须区分：

1. MILP 证明不可行；
2. 时间限制导致没有证书；
3. 局部模型范围太小，需要增加顶点、边或允许不同 reduction 形式。

后续用 5 秒限时、8 线程重新求解全部 804 个 cone cases，仅有 6 个补出证书，仍有 798 个没有找到。这个结果再次说明剩余问题不是简单的默认 0.6 秒超时，而是需要新的 reduction 形式或更精细的 contact 分类。

### 2.4 codegree-8 的 contact 数量很大

18 个 codegree-8 类型中，由原 verifier 记录的、两侧 one-center WKE 都失败的 contact 组合总数为：

\[
140900.
\]

各类型数量如下：

| 类型索引 | contact cases |
|---:|---:|
| 256 | 4310 |
| 298 | 194 |
| 300 | 7298 |
| 301 | 6080 |
| 318 | 1205 |
| 362 | 11148 |
| 365 | 27224 |
| 371 | 1769 |
| 394 | 2510 |
| 401 | 3434 |
| 409 | 13191 |
| 411 | 16754 |
| 412 | 12378 |
| 417 | 3981 |
| 418 | 15409 |
| 419 | 7277 |
| 422 | 6178 |
| 423 | 560 |

因此，不能把 codegree-8 的 18 个 common graph 当成只需 18 个证书；实际需要处理 contact families。

### 2.5 类型 298 的配对规模

类型 298 是建议中的第一个完整试点：

- 单端 hard contact states：194 个；
- 将状态按局部图自同构扩张后：489 个 masks 状态；
- 两侧 contact pair 在自同构下约分成 `34171` 个 pair orbits。

这说明即使是最小的 codegree-8 缺口，也不能只靠人工写出 194 个独立证书。必须采用下面两种方式之一：

1. 找到少数能覆盖大量 pair orbits 的 parametric templates；
2. 先按 mask 的 bit-count、共同邻接型和稳定子将其压缩成更小的结构族，再逐个证明。

## 3. 当前可主张的结果

可以主张：

1. 独立复现了原论文的 406/424 和 15465/15471 计数。
2. 精确定位了 24 个未覆盖 common-neighbor graph。
3. 在完整私人接触局部图中，24 个类型全部存在显式 reduction。
4. 证明不能再依赖一个统一的 core-only reduction，必须处理 private-contact families。
5. 识别出 codegree-9 的 798 个高优先级 contact cases。

### 3.1 类型 298 已完整闭合

类型 298 的完整研究结果已经得到：

- 双侧 contact orbit 总数：`34171`。
- 最终授权模板数：`44`。
- 覆盖 orbit 数：`34171 / 34171`。
- 独立 verifier 结果：`PASS`。

证书文件 SHA-256：

```text
D23B48E0BA7CBB34DBD6C5C5AB0289B220238E113BBEBDBC4ADFA3A14E10CB2D
```

验证输出：

```json
{"root":298,"pair_orbits":34171,"templates":44,"verified":34171,"result":"PASS"}
```

这使类型 298 从原论文的未覆盖 common graph，升级为覆盖全部私人 contact families 的完整 reduction。

### 3.2 codegree-nine 六个根类型已全部闭合

对 codegree-nine 的六个根类型：

\[
32,1903,1906,6186,10272,10273,
\]

使用了更一般的 reducible-edge 模型：

- 删除边可以取局部图中任意边，而不只限于 endpoint spokes；
- packing 仍是边不交三角形；
- cover 必须击中所有与删除边相交的三角形；
- 保留 `|cover| <= 2|packing|`。

在该模型下得到：

| root | bad contacts | private-pair certificates |
|---:|---:|---:|
| 32 | 375 | 70500 |
| 1903 | 56 | 1596 |
| 1906 | 122 | 7503 |
| 6186 | 149 | 11175 |
| 10272 | 16 | 136 |
| 10273 | 86 | 3741 |
| total | 804 | 94651 |

此外：

- 六个无 private neighbor 的基础局部图全部通过 general reduction。
- 804 个 one-private cone cases 全部通过验证。
- 94651 个 two-private contact pairs 全部通过独立 verifier。

因此，在这六个根类型所对应的 contact-family 模型内，codegree-nine census 已从

\[
15465/15471
\]

升级为

\[
15471/15471.
\]

证书包：

- [Tuza codegree9 complete](C:/Users/普瑞军/Documents/Codex/2026-12-03/ai-12-ai-3/outputs/Tuza_codegree9_complete.zip)

### 3.3 类型 256 的模板可行性

类型 256 是目前剩余 codegree-eight 类型中 hard-state 数量最少者：

- 原始双侧异常 rows：`4310`；
- 自同构扩张后的 hard masks states：`25180`；
- 自同构生成元：3 个。

随机抽样 5,000 个双侧 contact pairs，并先用 64 个随机求出的 general reductions 作为模板：

- 64 个样本全部可求 reduction；
- 其中 17 个模板覆盖了 `4306 / 5000` 个测试样本，约 `86.1%`；
- 剩余 `694` 个测试样本未被现有模板覆盖。

这表明类型 256 仍适合“模板 + 残余求解”的方法，但不能直接照搬 298 的完整 orbit 枚举，因为 25180 个 hard states 的完整 pair universe 远大于 298。

下一步应使用：

1. 更系统的分层随机抽样；
2. 按 mask bit-count、共同邻接型与稳定子聚类；
3. 对残余结构做参数化模板；
4. 仅在压缩后的残余 orbit 上做精确 MILP。

### 3.4 类型 256 已完整闭合

后续枚举类型 256 的全部 9,290,205 个 raw contact pairs，并按完整局部 edge mask 去重，只得到 `6,196` 个不同局部图。

对这 6,196 个唯一局部图逐个运行 general reduction：

- 求解时间约 18 秒；
- 6,196 个证书全部找到；
- 独立 verifier 输出：

```json
{"root":256,"unique_graphs":6196,"result":"PASS"}
```

**2026-12-11 correction:** the root-256 result in this historical section is
retracted. The generator placed the second endpoint's contacts on private
vertices `10,11` instead of `12,13`, and the old verifier did not test full
contact-domain coverage. The current valid codegree-eight scope is root 298
only, giving `407/424`. See `Tuza_retraction_2026-12-11.md`.

因此 codegree-eight 当前已完成：

\[
298.
\]

即 `1/18` 个原缺口根类型，剩余 17 个：

\[
256,
300,301,318,362,365,371,394,401,
409,411,412,417,418,419,422,423.
\]

暂时不能主张：

1. 已将 codegree 8 全部补到 424/424。当前只有 `298` 的有效完成证书；`256` 已撤回，仍有 17 个；codegree-nine 的六个根类型已经完成。
2. 已证明 798 个 contact cases 不可约。
3. 已完成 \(\Delta\le11\) 的 Tuza 证明。
4. 已改进一般系数。

## 4. 下一步

### 路线 A：codegree-9 contact 分类

先处理较小的 798 个 cone cases：

1. 检查 MILP 的 status，而不是只检查是否存在 `x`。
2. 若为 infeasible，记录精确证书。
3. 若为 time limit，增加时间或改用 warm-start/decomposition。
4. 把 contact 对按自同构与左右互换归并。
5. 尝试增加一个 extra core vertex 或 edge-retraction，而不是继续在原局部图内搜索。

### 路线 B：codegree-8 contact families

优先处理 contact cases 较少的四个类型：

\[
298,423,318,371.
\]

它们分别只有 `194,560,1205,1769` 个 cases，适合作为可完整枚举的试点。

类型 298 的第一阶段实际任务应改为：

1. 从 34171 个 pair orbits 中抽样，寻找可重复使用的 witness templates；
2. 对同一 witness 能覆盖的 pair orbits 做集合覆盖；
3. 只在模板无法覆盖的残余 orbit 上运行 MILP；
4. 把残余 orbit 压缩成少量人类可读的结构条件。

如果这些类型能形成统一证明，再处理 7298 到 27224 个 cases 的更大类型。

### 路线 C：新的普遍 reduction

研究允许删除 private spokes 的 reduction：

- 在有一个 private neighbor 时删除该 spoke；
- 在有两个 private neighbors 时删除一条或两条 spoke；
- 把覆盖成本通过 endpoint-common 三角形补偿。

目标是得到一个按 private-neighbor 数量分类的有限 template family。

## 5. 结论

本次工作已经把“24 个未覆盖类型”从一个模糊缺口转化为可执行问题：

- 18 个 codegree-8 最大图已有新证书；
- 6 个 codegree-9 最大图已有新证书；
- 真正的困难集中在 private-contact transfer；
- codegree-9 已有 798 个明确的高优先级 residual cases；
- codegree-8 已量化为 140900 个 contact cases，并可先按小类型逐步处理。

下一阶段的合格里程碑不是“全部完成 \(\Delta\le11\)”，而是：

> 完成第一个 contact family 的完整分类，并将一个此前未覆盖的 codegree-8 或 codegree-9 common graph 提升为 contact-independent theorem，或者给出明确的不可约 obstruction 证书。

