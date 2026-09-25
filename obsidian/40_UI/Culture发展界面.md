---
project: NewEra
type: implementation
status: current
scope: UI
aliases: [实现-UI, Culture SubTab, 已获节点面板, 节点悬浮窗]
---

# Culture 发展界面

当前实现：

```text
Source/UI/EraSubtab.cs
Source/UI/EraNodeTooltip.cs
Source/Patch/PatchCultureWindow.cs
```

UI 负责 **展示 Culture 研究状态与已获节点**，当前不提供玩家主动选择研究节点的交互。

## 注入

Harmony Postfix：

```text
CultureWindow.showTopPartInformation
```

NewEra 克隆一个原版 `WindowMetaTab` 作为 Culture 发展页入口，放在“主要信息”附近，并使用：

```text
ui/Icons/iconKnowledge
```

不挂 `startShowingWindow`，因为该方法声明位置与 Harmony 查找方式在第一阶段曾导致补丁失败。

## 当前状态区

当前展示：

| 项 | 数据 |
| --- | --- |
| 当前研究 | `SlotNodeId` 对应节点；空槽显示“待选择” |
| 经验进度 | `Xp / EraCost.GetEffective(SlotRequiredXp, XP_ADJUST)` |
| 上一年获得经验 | `LastGain` |
| 核心人口 | `LastCorePop / LastTotalPop` |
| 已获节点数 | Bronze / Silver / Gold 分时代计数 |

注意：“待选择”只是空槽文案。当前系统没有玩家选节点按钮；年度系统会在有合法候选时自动随机入槽。

## 已获节点面板

当前行为：

- 只显示已经获得的节点
- 按 Bronze / Silver / Gold 分组
- 空组不创建
- 时代主要通过描边色区分
- 专精节点保留描边呼吸动画
- 普通节点关闭呼吸动画并常亮

节点按钮复用：

```text
ui/culture_window_elements/CultureTraitButton
```

布局高度由代码按网格行数计算，不依赖 `ContentSizeFitter` 自动追高。

## Tooltip

自定义 Tooltip 类型：

```text
id = newera_node
prefab_id = tooltips/tooltip_trait
```

当前映射：

| 原槽位 | NewEra 内容 |
| --- | --- |
| 名字 | 节点名，时代色 |
| 图标 | 节点图标 |
| 稀有度文字 | 节点时代 |
| 星级 | 关闭 |
| IconedText | 标签，最多四个 |
| Species | 关闭 |
| 描述 | 专精标记 + 简述 |
| 属性行 | `base_stats`；空时隐藏 |
| 底部描述 | `_info_2`；缺键隐藏 |

Tooltip 回调必须完整重写可能残留的状态，因为原版不会自动清空全部槽位。

## 当前技术取舍

- 内容宽度使用 `rect.width`，不是拉伸锚点下不可靠的 `sizeDelta.x`。
- 自建区域设置明确宽度 / `flexibleWidth`。
- 克隆 `CultureTraitButton` 后主动 `create()` 再绑定 NewEra hover。
- `IconOutline` 生成不可读贴图时可能抛异常，当前捕获后仍使用已有描边外观。

更完整的运行时陷阱记录在 `60_开发参考/踩坑记录.md`。

## 当前 UI 不证明业务功能已完成

Tooltip 已有 `base_stats` 展示槽位，不代表 Culture 节点属性效果已经注入 Actor。

时代计数 / 时代色存在，也不代表完整 Era 状态系统已实现。

## 修改时检查

```text
10_文明发展/文明发展循环.md
20_节点系统/节点表.md
30_时代与专精/时代与专精.md
50_技术实现/已知问题与技术债.md
60_开发参考/踩坑记录.md
```
