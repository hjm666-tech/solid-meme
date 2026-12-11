# Tuza codegree-eight 完整闭合报告

**日期：** 2026-12-11

**基础论文：** Scott Schubr, *Local reductions at edge codegrees eight and
nine for Tuza's conjecture*, Zenodo DOI `10.5281/zenodo.24764111`.

## 1. 结果

在基础论文给定的 common-neighbor graph 与 contact-family 模型中，原论文
留下的 18 个 codegree-eight 根类型已经全部补全：

```text
256, 298, 300, 301, 318, 362, 365, 371, 394,
401, 409, 411, 412, 417, 418, 419, 422, 423
```

因此 codegree-eight census 从

\[
406/424
\]

提升为

\[
424/424.
\]

同一项目的 codegree-nine census 已从

\[
15465/15471
\]

提升为

\[
15471/15471.
\]

两者合计补全基础论文中的全部 24 个缺口根类型，即 18 个
codegree-eight 类型和 6 个 codegree-nine 类型。

## 2. 证明与证书模型

本工作使用 full reducible-edge reduction。对一个指定局部图，证书由
三元组 \((F,\mathcal P,X)\) 组成，其中：

- \(F\) 是删除边集；
- \(\mathcal P\) 是边不交三角形 packing；
- \(X\) 是 edge cover；
- \(X\) 击中所有与 \(F\) 相交的三角形；
- packing 中不属于 \(F\) 的边均在 \(X\) 中；
- \(|X|\le 2|\mathcal P|\)。

删除边和覆盖边可以取指定局部图中的任意边，不再局限于 endpoint
spokes。这是补全原论文遗留 contact cases 的关键模型扩展。

对 codegree-eight，先枚举两侧 contact types，再把所有可能的实际局部
边集去重。每个唯一局部图单独生成精确 reduction 证书。验证器从
certificate mask 重建实际边集和诱导三角形，再逐条检查 packing、
deletion 和 cover 条件，不调用 MILP 搜索器。

## 3. 数据规模

除 root 298 外，17 个常规根类型合计包含：

- `140706` 个原始 hard contact states；
- `974838734` 个原始双侧 contact pairs；
- `218193` 个唯一局部图；
- `218193` 个 exact reduction certificates；
- `0` 个未解局部图。

各根类型的规模如下：

| root | raw states | raw pairs | unique graphs |
|---:|---:|---:|---:|
| 256 | 4,310 | 9,290,205 | 6,196 |
| 300 | 7,298 | 26,634,051 | 11,172 |
| 301 | 6,080 | 18,486,240 | 9,301 |
| 318 | 1,205 | 726,615 | 1,874 |
| 362 | 11,148 | 62,144,526 | 19,652 |
| 365 | 27,224 | 370,586,700 | 36,944 |
| 371 | 1,769 | 1,565,565 | 3,236 |
| 394 | 2,510 | 3,151,305 | 4,311 |
| 401 | 3,434 | 5,897,895 | 6,035 |
| 409 | 13,191 | 87,007,836 | 18,742 |
| 411 | 16,754 | 140,356,635 | 27,031 |
| 412 | 12,378 | 76,613,631 | 20,633 |
| 417 | 3,981 | 7,926,171 | 7,134 |
| 418 | 15,409 | 118,726,345 | 21,725 |
| 419 | 7,277 | 26,481,003 | 13,912 |
| 422 | 6,178 | 19,086,931 | 9,411 |
| 423 | 560 | 157,080 | 884 |

Root 298 使用另一套模板证书：

- `194` 个原始 hard contact states；
- `34171` 个双侧 contact-pair orbits；
- `44` 个授权 reduction templates；
- `34171/34171` 个 orbits 全部由模板覆盖；
- 独立 verifier 为 `PASS`。

## 4. 独立验证

发布包中的以下命令会按固定顺序重放全部 18 个根类型：

```powershell
python verify_all_codegree8.py
```

最终输出必须包含：

```json
{"codegree_eight_roots": 18, "result": "PASS"}
```

每个常规根类型也可以单独检查：

```powershell
python verify_codegree8_root.py --root 365
```

验证路径只依赖 Python 标准库。SciPy/HiGHS 仅在重新搜索 reduction
证书时使用。

## 5. 进步性

相对于基础论文，本工作的具体进步是：

1. 把 codegree-eight 的 `406/424` 提升到 `424/424`；
2. 把 codegree-nine 的 `15465/15471` 提升到 `15471/15471`；
3. 对每个原本未覆盖的根类型给出可执行的 contact-family 分类；
4. 对 17 个常规根类型的 218,193 个唯一局部图给出逐图 exact
   certificates；
5. 对 root 298 给出 44 个可复用 templates，覆盖全部 34,171 个 pair
   orbits；
6. 提供搜索器与 verifier 分离的公开复现包。

这不是只复现原论文计数。原论文明确只覆盖 406 个 codegree-eight 类型
和 15,465 个 codegree-nine 类型；本工作补齐了其列出的全部 24 个缺口。

## 6. 范围限制

本工作不应被表述为已经独立证明以下结论：

- Tuza 猜想的完整解决；
- 新的 Tuza 一般上界系数；
- 一个从公理到结论全部形式化的 Lean 证明；
- 已经独立复核完整 \(\Delta\le11\) 论文链条中的每一个前置引理。

本工作证明的是：在基础论文定义的 common-neighbor 与 contact-family
模型中，24 个未覆盖局部根类型现在都有可独立重放的 reduction 证书。

## 7. 文件

- `codegree8_manifest.json`：18 个证书文件的大小、SHA-256 和对象数；
- `verify_all_codegree8.py`：统一重放入口；
- `complete_<root>_certificates.json`：根类型证书；
- `complete_298_certificates.json`：root 298 模板证书；
- `general_reduction.py`：full reducible-edge reduction 的生成与纯验证逻辑。
