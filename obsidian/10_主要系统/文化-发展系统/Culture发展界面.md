---
project: NewEra
type: implementation
status: current
scope: UI
aliases: [实现-UI, Culture SubTab, 已获节点面板, 节点悬浮窗]
synced: 2026-10-20
---

# Culture 发展界面

当前源码：`Source/UI/EraSubtab.cs`、`EraNodeTooltip.cs`、`EraNodeRank.cs` 与 `Source/Patch/PatchCultureWindow.cs`。本页记录文化窗口；城市界面见 `10_主要系统/城市-科技系统/城市科技界面.md`，发展日志见 `20_其他系统/新系统/发展日志/发展日志.md`。

## 入口与数据

通过 `CultureWindow.showTopPartInformation` 的 Harmony Postfix 注入“新纪元”页签，使用 `EraIcons.Emblem` 自有标识和原版页签结构。当前自动研究，无玩家选题按钮。

| 项目 | 当前数据 |
| --- | --- |
| 当前研究 | `SlotNodeId` 节点名称与时代，空槽显示等待状态 |
| 进度 | `Xp / EraCost.GetForCulture(...)`，与实际达标门槛一致 |
| 反哺 | 适用时显示“城市反哺”／“City feedback” |
| 上一年经验 | `LastGain` |
| 核心人口 | `LastCorePop / LastTotalPop`；尚无统计时从共用类预估 |
| 已获节点 | 按开荒、青铜、白银、黄金分组、显示数量与图标 |

## 已获节点与悬浮

只展示已获节点，空组隐藏。节点格沿用原版特质按钮、底板、倾斜和阴影等交互，不用一套独立卡片样式代替。图纸使用 `blueprints/<id>.png`，成品图另行保留供城市科技使用。

铸造、护甲、武器、房屋、采集工具、市政厅、港口、道路强化、冶炼与炉窑系列在图标右下角显示罗马数字；格子与悬浮一致，不加编号底板或装饰框。

`newera_node` Tooltip 复用原版 `tooltips/tooltip_trait`，显示时代色名称、图标、时代、标签、说明、已有 `base_stats` 属性和可选氛围文本，隐藏不适用的星级／Species 槽位。每次绑定重置可能残留的槽位。普通节点与专精元数据分别显示，不能凭 UI 存在推断专精已开放。

## 本地化与验证边界

中英文键分别维护于 `Locales/cz.csv` 和 `Locales/en.csv`，`cz` 为简体中文。现有双分辨率、节点悬浮、设置、成员属性与反哺进度有受控实机证据，原件见主仓库验收台账；历史悬浮激活等待异常尚无确认根因。

内容宽度、分辨率变化及 Tooltip 状态必须按当前实际实现核查，不继续把早期“只测一次宽度”审计当作已确认的现行缺陷。视觉与交互约束以 `NewEra/Prompts/UI.md` 为准。
