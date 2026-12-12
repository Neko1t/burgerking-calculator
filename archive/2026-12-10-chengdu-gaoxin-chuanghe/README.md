# 汉堡王公开菜单 v2

首版来自 2026 年 12 月 10 日汉堡王+「自助点餐 · 到店取餐」成都高新创合中心的历史菜单。价格为人民币整数分。仅记录当时读到的报价与选项，未核实今天的库存、活动资格或下单结算。

## 如何维护

本目录可以单独交给求解器。手工编辑 JSON，按一次完整的菜单更新做 Git 提交，以提交号标识数据版本。只读取 v2 的六份运行文件，旧版 `data/` 不参与计算。每份表的顶层均为数组，清单为对象。

| 文件 | 用途 |
|---|---|
| [manifest.json](manifest.json) | 版本、采集日期、门店、渠道、时区及金额单位 |
| [catalog/products.json](catalog/products.json) | 商品名称、品类、替换组和可选提示属性 |
| [catalog/skus.json](catalog/skus.json) | 每份具体实物的名称、所属商品及已知分量 |
| [prices/official.json](prices/official.json) | 官方单点参考价和单买资格 |
| [offers/official.json](offers/official.json) | 可求解的官方套餐及其适用条件 |
| [offers/meituan.json](offers/meituan.json) | 美团团购套餐，尚无核实记录，当前为空数组 |

1. **新增商品**。分配稳定的 `productId` 和 `skuId`，名称改动沿用原编号。所有规格必须关联一个商品，所有商品必须有 `category` 和 `groupId`。只在同一组内自动换品。大皇堡和小皇堡是不同商品，薯霸王小中大是一个商品的三个规格。分组是项目维护者的判断。
2. **登记实物**。规格名称保留件数、口味和杯型，不能从价格推算大小。已知同组可比分量可填 `portion.unit`、`amount`，或填由小到大连续递增的 `rank`。首批只有三款汽水和薯霸王标了小、中、大三级。不同鸡类小食的件数不能直接当作相等的重量。
3. **调整单点价格**。仅改 `prices/official.json`。每个 `skuId` 至多一条正整数 `soloFen`，`basis` 取明确固定价 `fixed` 或已核规格价 `variant`。只供估值时可填 `canBuySolo: false`。缺少确切报价时不写该行。禁止用起价、对比价或套餐加购价补单点价。
4. **调整套餐**。在对应渠道文件内维护全局唯一 `id`、`name`、`platform`、基础价 `priceFen` 和内容。固定商品 `items` 列出 SKU 编号，重复出现表示多件。自选组 `groups` 填必选数量 `choose`、选项 `options`，每项使用 SKU 编号 `foodId` 和加价 `extraFen`。只有已核实允许重复才写 `allowRepeat: true`。每个组的选项按独立规则计价，互斥组合不能擅自做笛卡尔积。
5. **记录限制**。整个套餐限购用 `limit`，优惠次数有限但原价可续购用 `discount: { priceFen, limit }`，两者互斥。首批快照未记录限购次数，缺省时求解器按可重复购买计算，真实上限仍待确认。时段、排除日、堂食和门店说明放入 `requirements` 并设 `disabled: true`，由使用者确认后选用。仅设置 `disabled: true` 可停用普通套餐。不要把私人优惠或用户筛选结果写入公共库。

饮品的 `attributes.sugar` 与 `temperature` 只用于提示。无糖、0 糖、冰和热按商品名标记。普通可口可乐和雪碧按常规款人工标注为 `regular`，没有配料表核验。未标冰的咖啡不推断冷热。规格属性可逐字段覆盖商品属性，无糖与含糖款要使用不同商品号。

## 本期覆盖与待核实项

首版登记 43 个商品、14 个商品组和 39 个实际出现的规格。42 张单点商品卡之外还出现了套餐独有的双层牛肉芝士堡。只有列表卡、没有明确实物信息时先保留商品，不虚构规格。单点有 9 个固定价和 12 个已核规格价。其余 18 个已登记规格无单点价，其中 3 个只在经典小食折叠选项中可见。

| 套餐 | 录入边界 |
|---|---|
| 双层厚堡三件套 | 21.90 元果香鸡堡配置，换双层牛肉芝士堡加 3 元，固定中薯和中可乐 |
| 经典小食三件套 | 22.90 元，仅鸡条、中薯、中可乐默认搭配。折叠组未采全 |
| 随心配 1+1 | 工作日、排除法定节假日和早餐、参与门店、堂食。默认关闭。确认后 A 区 10 选 1、B 区 11 选 1，按 12.90 元和各项加价推导 110 种组合。没有逐一结算 |
| 随心配 2+2 | 暂不参与。25.80 元为列表起价，默认结算和重复规则均待核实 |

所有 `sourceRow` 从 1 开始，指向对应证据文件的 `items[sourceRow - 1]`。原始名称、菜单分类、双价签、售罄、截断、加购及未展开选项均保留在证据里。复核表的 `priceLabel` 只做对照，不能直接计价。

- [单点复核表](review/singles.json) 对应 [42 张原始卡](evidence/singles.json)。`pricedSkuIds` 为已定价规格。未核实的 23 张起价标记 `starting_price`，另 6 张咖啡双价签标记 `dual_price`。
- [套餐复核表](review/combos.json) 对应 [41 张原始卡](evidence/combos.json)。只有含 `offerId` 的记录已进入套餐表。37 张缺明细，含 10 张国王卡及 2 张售罄。另有 1 张随心配 2+2 暂缓。每张卡可以有多个问题。

| 复核代码 | 含义 |
|---|---|
| `no_detail`、`king_card` | 需补套餐内容、实价或会员资格 |
| `truncated_name`、`truncated_option` | 名称被界面截断，不能据此匹配完整商品 |
| `no_confirmed_base`、`repeat_unknown` | 默认配置价格或重复选择规则未核实 |
| `usage_conditions`、`add_ons_excluded` | 有使用条件，或暂不计算可选加购 |
| `sampled_only`、`default_only` | 仅开放采样配置或默认搭配 |

## 校验

在相邻的 BurgerKing 项目根目录运行 `node tools/menu-v2/read.js ../burgerking-calculator-data/v2` 校验运行表。首版还可运行 `node tools/menu-v2/export.js --check ../burgerking-calculator-data/v2` 逐文件对照快照，以及 `node tools/test-menu-v2.js ../burgerking-calculator-data/v2` 回放订单。后续人工更新使用运行表校验，首版对照只针对历史版本。
