# 汉堡王公开菜单 V2

官方自取基准 `2026-12-12-chengdu-yidu` 来自 2026 年 12 月 12 日微信小程序「汉堡王+ → 自助点餐 → 到店取餐」成都驿都天街门店。`manifest.meituan` 单独登记同日美团微信小程序华熙店团购 `2026-12-12-chengdu-huaxi-meituan`。默认假设可分别购买，两个渠道一起求解。运行文件的金额均以人民币整数分表示。未做结算或实时库存核验。

## 六份运行文件

| 文件 | 内容 |
| --- | --- |
| [manifest.json](manifest.json) | 数据集编号、日期、时区、门店和渠道 |
| [catalog/products.json](catalog/products.json) | 65 个商品，分属 22 个商品组，记录品类和提示属性 |
| [catalog/skus.json](catalog/skus.json) | 87 个具体规格，记录商品归属、可比分量和双份装关系 |
| [prices/official.json](prices/official.json) | 80 条普通单买报价，其中 14 条另有需确认资格的用卡报价 |
| [offers/official.json](offers/official.json) | 44 张套餐卡，含 30 张默认启用的普通套餐、11 张国王卡套餐、3 张周末随心搭 |
| [offers/meituan.json](offers/meituan.json) | 28 张华熙店团购报价，默认参与混合求解，保留各券的使用条件 |

运行时只加载这些文件。独立维护此目录，以 Git 提交号区分更新。旧版 `data/` 和[成都高新创合中心首版归档](../archive/2026-12-10-chengdu-gaoxin-chuanghe/README.md)不参与本期求解。

## 商品与单点价

- 商品按 `category → groupId → productId → skuId` 组织。名称变化沿用原编号。只允许在同一商品组内自动换品。大皇堡、双层大皇堡、三层大皇堡各自独立，薯霸王小中大同属一个商品。普通可乐、无糖可乐分属同组不同商品。分组由项目维护。
- `portion.rank` 区分大小档位，`portion.unit` 和 `amount` 只用于同单位的实物比较。鸡块按块、洋葱圈按个，互相不能换算。没有用售价、层数推断汉堡重量。温度和糖分只用于提示，普通可乐、雪碧的 `regular` 为项目标注，未做配料表核验。
- 每个已核价规格在单点价表中只出现一次。`soloFen` 取普通整份价，固定价签用 `basis: "fixed"`，其余用 `"variant"`。只作估值时可设 `canBuySolo: false`。套餐里的 7 个未同名单点规格保留原名和独立编号，不填价格行，不可作为有价需求。未将无糖可乐(小)与无糖可口可乐(小)直接合并。
- `cardPriceFen` 是额外的用卡报价。读入后以 `card:<skuId>` 表示，默认关闭。确认一款不会放开其他杯型，也不会改变参考单价。
- 10 款双份装单独登记。整包可以作为目标规格购买，也能通过 `pairOf` 生成一笔 `pack:<skuId>` 购买，按整包价满足两份相同需求。玩味双拼派 4 个按两份 2 个装处理。10 块鸡块保留为一份独立规格。双份装与单份分组，防止半份被当成整包。

## 官方套餐与选配

- 全局唯一的 `id` 用于筛选。普通套餐以 `priceFen` 为起始搭配价。`items` 为固定食品，重复编号保留份数。自选组按页面顺序分别保留，`choose` 指要选几份，每个 `foodId` 取对应组选项的 `extraFen`，每选一份收一次加价。标明选量时按明示数量，其余按完整已选清单判断。过滤五条礼物和周边，不把开卡赠品计入食品。
- 可重复的组选 `allowRepeat: true`。选项 `maxQuantity` 是每份套餐、每组内允许求解器选取的最大份数。已试配的按观察到的重复数量开放，其他项暂按一次。例如欢聚桶可选 3 份果香鸡排堡、4 份中薯和 3 杯中可乐。这一保守范围可能漏掉其他实际可选搭配。
- 用 `limit` 表示整份套餐限购，用 `discount: { priceFen, limit }` 表示优惠次数用完仍可原价购买，二者互斥。当前没有已核实的整单限购次数，未设置时按可重复购买处理。每个报价独立，尚未建模跨券共享额度。
- 国王卡的 10 个用卡公式可在复核表核对。周末双人分享餐只有实测 11450 分，未拆分折扣。11 张卡均带 `requirements` 和 `disabled: true`。由调用方根据用户确认选择启用，不自动判断持卡状态、时段或门店。
- 随心搭的 `activity.options` 保留每档 32 条活动单项价，`payPercent` 为应付百分比。5 件档折前 7100 分的实测金额为 4610 分，通用舍入规则尚未核实，`rounding` 保留为空。只把 `quotes` 中 5 组完整报价编译为可选搭配。可按父活动编号或单条报价编号确认。未用低价搭配的价格计算任选组合。周五至周日正餐、参与门店及节假日条件由用户判断。
- 官方渠道共 70 项额外购买选择，含 41 张常规计价套餐、5 组周末实测、10 个双份装和 14 个咖啡卡价。加上 28 张美团报价后共读取 98 项。默认启用 40 项官方报价和 28 项美团报价，另有 80 个普通单点。使用 `solve` 按组选配，避免一次性枚举全店笛卡尔积。

## 华熙店美团与混合求解

- [团购复核表](review/meituan.json)记录 58 张券。21 张完整对应，7 张只保留已核实的选项，保持固定商品和每组必选数量不变。这 7 张的最优结果仅覆盖保留的选项。另 30 张因选量、复选、次卡或规格问题暂缓。报价使用稳定的 `id`，本次 M 编号和 `sourceRow` 仅用于查证。
- [商品对应表](review/meituan-skus.json)按 99 个原始名称记录依据。在 392 行固定商品和选项中，325 行关联到 47 个规格。只有 `skuId` 参与选配，`candidateSkuId` 仅供复核。可对照[列表](evidence/meituan/listing.json)、[结构化详情](evidence/meituan/combos.json)、[页面原文](evidence/meituan/raw_details.json)和[头图与退款表](evidence/meituan/observations.json)。
- `priceFen` 取采集时的详情价，已包含页面展示的优惠。升级按所选数量收取 `extraFen`。`requirements` 记录列表价、神券、会员、门店、日期、时段和其他须知。调用方需核对实际价格、资格及核销条件，程序不自动认定可用。
- 每张券均注明团购用户不可同时享受商家其他优惠。混合求解按独立购买计价，官方折扣不会再次作用于美团报价。不能用跨店价差推断同店节省金额。会员资格、核销时段、共享神券额度和实际价格由用户核对。
- [manifest.json](manifest.json) 的 `meituan.defaultOfferLimit` 默认值 1 表示每种美团报价按一份模拟。调高可重复使用同一价格，调低会更早转向其他报价。设为 `null` 可去掉模拟上限。若某份报价有明确的 `limit`，优先按该值执行。未在原始证据中推定平台限购数。
- `readMenu(root)` 默认混合购买。第二个参数可传 `includeMeituan: false` 回放官方自取，`confirmedOfferIds` 确认官方优惠资格，`disabledOfferIds` 排除不可用报价，`priceOverridesFen` 按具体报价编号修改本次底价。选配费用、限购和单点基准不变。禁用优先。用户设置无需写入公开数据。
- 用 `readMenu(root, { confirmedMeituanId: 'meituan.huaxi.double-stack' })` 可独立核验 M06。此时只返回原价券一份，所有规格设为 `canBuySolo: false`，官方价格只作估值。单券验算不能和个人设置、官方活动确认混用。

## 来源与复核

[菜单列表](evidence/listing.json)保留 14 个分类和 104 次展示。复核表的 `sourceRow` 从 1 开始，对应证据文件的 `items[sourceRow - 1]`。行号和本轮 S、C 编号不作为跨版本主键。

- [单点复核表](review/singles.json)对应[单点证据](evidence/singles.json)。每个规格都可追溯到页面价签或实际选中后的底部金额。
- [套餐复核表](review/combos.json)对应[套餐证据](evidence/combos.json)。保留原组号、固定份数、选择组索引、条件、无单点价的食品和不计价的赠品。`repeat_sampled` 表示仅已观察到的选项允许重复，`observed_quotes_only` 表示只按实测整组报价购买。

## 校验与回滚

从相邻的 BurgerKing 项目根目录执行。日常编辑先运行第一条。其余命令用于对照这版冻结快照和回放订单，人工更新后应同步新的证据与预期。

```powershell
node tools/menu-v2/read.js ../burgerking-calculator-data/v2
node tools/menu-v2/yidu.js --check ../burgerking-calculator-data/v2
node tools/test-menu-v2.js ../burgerking-calculator-data/v2
node tools/menu-v2/audit.js ../burgerking-calculator-data/v2
node tools/menu-v2/test-meituan-access.js ../burgerking-calculator-data/v2
node tools/menu-v2/audit-meituan.js ../burgerking-calculator-data/v2
node tools/menu-v2/test-preferences.js ../burgerking-calculator-data/v2
node tools/menu-v2/test-recommend.js ../burgerking-calculator-data/v2
node tools/menu-v2/audit-mixed.js ../burgerking-calculator-data/v2
node tools/menu-v2/audit-mixed.js ../burgerking-calculator-data/v2 --no-member
```

归档首版使用 `../burgerking-calculator-data/archive/2026-12-10-chengdu-gaoxin-chuanghe` 作为目录。回放旧门店时直接改读取路径。正式更新应一并提交商品、价格、套餐和证据，分别核对各渠道的门店与适用范围。保留私人套餐、个人价格和个人筛选在本地。
