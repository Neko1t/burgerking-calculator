# 汉堡王性价比计算器 · 公共菜单

[选餐助手](https://github.com/Neko1t/burgerking-calculator-app)的独立数据仓库。后端从本机 [v2/](v2/) 加载商品、规格、单点基准价和套餐。客户端通过后端取菜单，用户的个人价格、禁用记录和自建套餐不写入这里。

## 当前快照

[2026 年 12 月 12 日 · 成都](v2/manifest.json) 的价格来自两个门店。官方自取单点价用于比较，官方套餐、美团团购和单点可以组合试算。**下单前请核对实际门店、时间、优惠资格和到手价。**

| 来源 | 采集范围 | 参与计算的内容 |
| --- | --- | --- |
| 汉堡王+ · 成都驿都天街 | 47 张单点卡、44 张套餐卡 | [80 个单点基准价](v2/prices/official.json)及[44 张套餐卡](v2/offers/official.json)，其中 30 张套餐默认启用 |
| 美团 · 汉堡王（华熙店） | [58 份团购详情](v2/evidence/meituan/combos.json) | [28 份可计算报价](v2/offers/meituan.json)，其中 7 份只开放已核实的选项，另有 [30 份暂缓](v2/review/meituan.json) |

完整目录有 65 种商品、87 个规格。7 个规格只在套餐中核实，缺少单点基准价。当前默认每种美团报价按 1 份模拟，实际限购和跨渠道使用条件以核销时为准。

## 在本机使用

准备 Git 和 Node.js 24，首次搭建时在同一父目录下执行以下命令。GitHub 上的数据仓名为 `burgerking-calculator`，请保留第二条命令末尾的本地目录名，方便后端按默认路径找到菜单。

```powershell
git clone https://github.com/Neko1t/burgerking-calculator-app.git
git clone https://github.com/Neko1t/burgerking-calculator.git burgerking-calculator-data
Set-Location burgerking-calculator-app
node tools/menu-v2/read.js ../burgerking-calculator-data/v2
```

已有仓库可以跳过对应的克隆命令，在应用仓根目录运行最后一条命令检查菜单。当前快照应显示 `offers: 98`、`enabled: 68`，这两个数均不含普通单点。自定义目录时把后端的 `BK_MENU_DIR` 指向包含 `manifest.json` 的目录，并为检查命令显式传入该路径。

- [启动应用与推荐服务](https://github.com/Neko1t/burgerking-calculator-app/blob/master/README.md)
- [维护 V2 数据、核验报价与回滚](v2/README.md)
- [历史自取快照 · 成都高新创合中心](archive/2026-12-10-chengdu-gaoxin-chuanghe/README.md)

旧版 [data/](data/) 仅作历史保留。更新本仓后，需要在后端加载新快照，刷新客户端页面不会触发后端拉取 Git 数据。
