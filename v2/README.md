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

后端的[菜单读取器](https://github.com/Neko1t/burgerking-calculator-app/blob/master/tools/menu-v2/read.js)只加载这六份文件。原始证据放在 [evidence/](evidence/)，逐行对应关系和暂缓原因放在 [review/](review/)。旧版 `data/` 和[成都高新创合中心首版归档](../archive/2026-12-10-chengdu-gaoxin-chuanghe/README.md)不参与本期求解。

### 为什么 44 张官方套餐和 28 份团购会显示 98 项报价？

应用按可单独选择或改价的报价计数。3 张周末活动卡展开为 5 组实测搭配，单点表还会生成双份装和咖啡卡价。

| 报价来源 | 读入 | 默认启用 |
| --- | ---: | ---: |
| 官方普通套餐 | 30 | 30 |
| 国王卡套餐 | 11 | 0 |
| 周末随心搭实测报价 | 5 | 0 |
| 双份装按两份单品使用 | 10 | 10 |
| 咖啡卡价 | 14 | 0 |
| 美团团购 | 28 | 28 |
| 合计 | **98** | **68** |

另有 80 个普通单点。默认关闭的官方报价需要用户逐项确认资格。团购详情中标有会员价或已含神券的报价也会参与默认试算，用户可在套餐库中改价或禁用。

## 商品与单点价

- 商品按 `category → groupId → productId → skuId` 组织。名称变化沿用原编号。只允许在同一商品组内自动换品。大皇堡、双层大皇堡、三层大皇堡各自独立，薯霸王小中大同属一个商品。普通可乐、无糖可乐分属同组不同商品。分组由项目维护。
- 清单默认优先原款，可调整规格或换同组商品。勾选「就要这款」或点击「这款别换」后，该行全部份数按原 `skuId` 保留。「这几款都行」允许每份从明确选中的规格里挑一款，单点参考价取这些规格的中位数。套餐里的 `foodId` 也引用 `skuId`。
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

## 华熙店美团与混合求解

- [团购复核表](review/meituan.json)记录 58 张券。21 张完整对应，7 张只保留已核实的选项，保持固定商品和每组必选数量不变。这 7 张的最优结果仅覆盖保留的选项。另 30 张因选量、复选、次卡或规格问题暂缓。报价使用稳定的 `id`，本次 M 编号和 `sourceRow` 仅用于查证。
- [商品对应表](review/meituan-skus.json)按 99 个原始名称记录依据。在 392 行固定商品和选项中，325 行关联到 47 个规格。只有 `skuId` 参与选配，`candidateSkuId` 仅供复核。可对照[列表](evidence/meituan/listing.json)、[结构化详情](evidence/meituan/combos.json)、[页面原文](evidence/meituan/raw_details.json)和[头图与退款表](evidence/meituan/observations.json)。
- `priceFen` 取采集时的详情价，已包含页面展示的优惠。升级按所选数量收取 `extraFen`。`requirements` 记录列表价、神券、会员、门店、日期、时段和其他须知。调用方需核对实际价格、资格及核销条件，程序不自动认定可用。
- 每张券均注明团购用户不可同时享受商家其他优惠。混合求解按独立购买计价，官方折扣不会再次作用于美团报价。不能用跨店价差推断同店节省金额。会员资格、核销时段、共享神券额度和实际价格由用户核对。
- [manifest.json](manifest.json) 的 `meituan.defaultOfferLimit` 默认值 1 表示每种美团报价按一份模拟。可设为正整数，调高可重复使用同一价格，调低会更早转向其他报价。设为 `null` 可去掉模拟上限。若某份报价有明确的 `limit`，优先按该值执行。停用某张券请直接禁用该报价。模拟上限不代表平台实际限购数。
- `readMenu(root)` 默认混合购买。第二个参数可传 `includeMeituan: false` 回放官方自取，`confirmedOfferIds` 确认官方优惠资格，`disabledOfferIds` 排除不可用报价，`priceOverridesFen` 按具体报价编号修改本次底价。选配费用、限购和单点基准不变。禁用优先。用户设置无需写入公开数据。
- 在应用仓的本地脚本中，用 `readMenu(root, { confirmedMeituanId: 'meituan.huaxi.double-stack' })` 可独立核验 M06。此时只返回一份按采集详情价计费的券，所有规格设为 `canBuySolo: false`，官方价格只作估值。单券验算不能和个人设置、官方活动确认混用。公开推荐接口不接受 `confirmedMeituanId`。

## 来源与复核

[菜单列表](evidence/listing.json)保留 14 个分类和 104 次展示。复核表的 `sourceRow` 从 1 开始，对应证据文件的 `items[sourceRow - 1]`。行号和本轮 S、C 编号不作为跨版本主键。

- [单点复核表](review/singles.json)对应[单点证据](evidence/singles.json)。每个规格都可追溯到页面价签或实际选中后的底部金额。
- [套餐复核表](review/combos.json)对应[套餐证据](evidence/combos.json)。保留原组号、固定份数、选择组索引、条件、无单点价的食品和不计价的赠品。`repeat_sampled` 表示仅已观察到的选项允许重复，`observed_quotes_only` 表示只按实测整组报价购买。

## 更新菜单

1. 按渠道核对门店、采集日期、商品原名、价签、必选数量、可否重复和加价。保存公开菜单证据前，去掉头像、手机号、会员号、订单信息、兑换码和带身份凭据的链接。不要提交登录凭据、网络抓包、私人价格或本机套餐。
2. 先更新 `evidence/` 和 `review/`。逐条记录哪些选项已核实、哪些暂缓以及原因。无法确认的金额或数量保留待核，避免按列表起价推算未核实的组合。
3. 按商品、规格、单点价、套餐的顺序更新运行表。同一对象沿用稳定编号。新对象分配新编号，避免原有的个人改价或禁用设置指向另一款。同步 `manifest.json` 的来源、日期及 `meituan.offerCount`，核对各表的 `sourceRow`。
4. 按下节校验后，将同一版运行表、复核表和证据一起提交。更换门店或采集批次时，将需要保留回放的旧版完整目录放到 `archive/<原数据集编号>/`。

## 校验与回滚

按[本机目录约定](../README.md#在本机使用)准备两个仓库。在**应用仓根目录**执行，路径参数指向数据仓。日常维护先检查六份运行文件的格式、编号关联和计价规则。

```powershell
node tools/menu-v2/read.js ../burgerking-calculator-data/v2
```

复核 2026 年 12 月 12 日这版数据时，再运行以下命令。`yidu.js --check` 会将 17 份 JSON 与应用仓内的冻结证据及转换结果逐一比较。更换快照后应根据新证据更新对应校验和回放预期，保留历史记录。

```powershell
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

本版官方和混合回放各覆盖 486 笔三件套。美团单券检查对 28 张券逐张回放相同的 486 笔需求。`--no-member` 排除 8 张会员报价。回放验证数据和计算结果，实际核销仍需现场确认。

复核历史门店时单独读取归档目录。

```powershell
node tools/menu-v2/read.js ../burgerking-calculator-data/archive/2026-12-10-chengdu-gaoxin-chuanghe
```

发布时记录应用和数据各自的 Git 提交号，在新目录准备完整版本。让后端的 `BK_MENU_DIR` 指向该版六份文件所在目录，再重启或按[服务说明](https://github.com/Neko1t/burgerking-calculator-app/blob/master/backend/README.md)切换目录链接并重新加载。可在 `GET /api/v1/menu` 核对 `manifest` 与 `menuVersion`。后者由后端结合运行表、读取规则和客户端容量限制计算，和 Git 提交号分开记录。回滚时切回上一份已验证的完整目录并重新加载，避免运行中逐个覆盖文件。
