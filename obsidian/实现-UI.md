---
tags: [新纪元/实现, 新纪元/UI]
aliases: [subtab, 已获节点面板, 悬浮窗]
---

# 实现-UI

`Source/UI/EraSubtab.cs` + `Source/Content/EraNodeTooltip.cs`。开发规范见项目里的 `Prompts/UI.md`。

## 注入位置

在原版 `CultureWindow` 的 `Background/Tabs` 里克隆一个原版 `WindowMetaTab`，排在「主要信息」正下方（锚定那个 tab 的兄弟序号 +1，不用绝对序号）。图标换成 `ui/Icons/iconKnowledge`。

注入时机是 `CultureWindow.showTopPartInformation` 的 Harmony Postfix。**不能挂 `startShowingWindow`**——那个只声明在泛型基类上，见 [[参考-踩坑记录]]。

原版标签条里有两个名为 `space` 的空占位节点（纯视觉分簇），插入新入口会让标签条变长，所以顺手收掉一段补偿：只收「有趣的生物」上方那一段（判据是空槽下面紧跟的可见 tab 是谁），「王国 ↔ 名字字形」那段保留。

## 内容区

宽度取 `transform_content.rect.width` 减 30 收窄留白，`flexibleWidth = 0` 防止被父布局撑满。

五行状态用原版 `ui/KeyValueFieldStats` 预制体实例化（字体、行高、奇偶底色都由预制体带好），加一条自绘的经验条：

| 行 | 内容 |
| --- | --- |
| 当前研究 | 节点名 + 时代，槽位空时「待选择」 |
| 经验条 | 当前 / 实际所需，条上叠加文字，填充比例用 `anchorMax.x` |
| 上一年获得的经验 | `LastGain` |
| 核心人口 | 上一年结算实际采用的口径 / 总人口 |
| 已获节点 | 青铜 / 白银 / 黄金 三个数字，用时代色着色；专精算进所在时代 |

## 已获节点面板

按时代分组，**只显示已获得的节点**——不做原版特质那套「未解锁显示黑框」。空分组不建，不放组名（时代靠图标描边色区分）。

每组一块深色内陷底框（复用原版键值行的九宫格背景压暗），图标格铺在里面，`GridLayoutGroup.padding` 留 5 像素让图标不贴框边。

节点图标直接实例化原版 `ui/culture_window_elements/CultureTraitButton`，拿到与特质面板一致的外框与倾斜效果。克隆后必须做四件事，见 [[参考-踩坑记录]]。

描边用原版 `IconOutline`，颜色按时代取；**专精保留呼吸动画，普通节点关掉动画并把 alpha 拉满**。

分组与图标格的高度自己算（列数 = 可用宽度 / 单元格，行数向上取整），不用 `ContentSizeFitter`——父布局组 `childControlHeight` 是关的，读的是子节点当前 rect 高度，交给 Fitter 会差一帧。

## 节点悬浮窗

自己向 `AssetManager.tooltips` 注册一个 `TooltipAsset`（id `newera_node`），**复用原版特质悬浮窗预制体** `tooltips/tooltip_trait`。槽位映射：

| 原版槽位 | 节点用途 |
| --- | --- |
| 名字 | 节点名，时代色 |
| 图标 | 节点图标。外框两层都关掉：`IconBG` 的 `Image` 禁用组件、`LegendaryBG` 整个节点关掉 |
| 稀有度文字 | 时代名，时代色 |
| 稀有度星级 | 不用，关掉 |
| 生物统计行 `IconedText` | 标签，最多四个，两行两列，填充顺序上左→下左→上右→下右，各用标签色 |
| 物种图标行 `Species` | 不用，关掉 |
| 描述 | 专精行（时代色，最上）+ 简述 |
| 属性行 | 效果（`base_stats`，本阶段为空自动隐藏） |
| 底部描述 | 氛围文本 `_info_2`，缺键自动隐藏 |

**这些槽位每次回调都必须无条件写一遍**——`Tooltip` 只在显示前重置描述与属性行，名字、图标、稀有度文字、星级、底光、`Species` 的开关状态都不会重置，漏写就会残留上一次显示的内容。

不复用原版 `"tip"` 类型，是因为它会把描述当本地化键去查，拼好的多行文本查不到会往日志刷 `missing text` 报错。自己的回调用 `setDescription`，它不做本地化，直接吃最终字符串。
