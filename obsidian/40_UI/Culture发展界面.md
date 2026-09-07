---
project: NewEra
type: implementation
status: current
scope: UI
aliases: [实现-UI, Culture SubTab, 已获节点面板, 节点悬浮窗]
---

# Culture 发展界面

当前 UI 负责让玩家查看一个 Culture 的研究状态和已获得节点，不承担玩家主动选择研究目标的功能。

主要实现：

- `Source/UI/EraSubtab.cs`
- `Source/Content/EraNodeTooltip.cs`

项目内 UI 开发规范另见代码仓库 `Prompts/UI.md`。

## 系统边界

本界面展示：

- 当前研究目标
- 当前 / 所需经验
- 上一年获得的经验
- 核心人口统计
- 已获得节点数量与节点图标
- 节点悬浮详情

业务规则仍由对应系统主文档定义：

- 研究循环 → [[文明发展循环]]
- 核心人口 → [[核心发展人口]]
- 成本 → [[研发成本]]
- 时代 / 专精 → [[时代与专精]]
- 节点数据 → [[节点表]]

## SubTab 注入位置

在原版 `CultureWindow` 的 `Background/Tabs` 中克隆一个原版 `WindowMetaTab`，排在“主要信息”正下方。

插入位置使用目标 tab 的兄弟序号 +1，不依赖绝对索引。

图标当前使用：

```text
ui/Icons/iconKnowledge
```

注入时机：

```text
CultureWindow.showTopPartInformation
```

Harmony Postfix。

不能直接挂 `startShowingWindow`，因为该方法只声明在泛型基类，具体原因见 [[踩坑记录]]。

## 原版标签条空位处理

原版标签条中存在名为 `space` 的纯视觉占位节点。

加入新入口后，为避免标签条无意义变长，当前只移除“有趣的生物”上方对应的一段空位补偿；“王国 ↔ 名字字形”之间的分隔保留。

判定不能只看某个 `Graphic` 自身 alpha，需考虑 `CanvasGroup` 造成的整棵子树隐藏。详细运行时陷阱见 [[踩坑记录]]。

## 内容区

宽度使用：

```text
transform_content.rect.width - 30
```

并设置 `flexibleWidth = 0`，防止被父布局继续拉伸。

当前状态区域复用原版 `ui/KeyValueFieldStats`，另加自绘经验条。

| 行 | 内容 |
| --- | --- |
| 当前研究 | 节点名 + 时代；槽位空时显示“待选择” |
| 经验条 | 当前经验 / 实际所需经验，并在条上叠加文字 |
| 上一年获得的经验 | `LastGain` |
| 核心人口 | 上一年实际采用的核心人口 / 总人口 |
| 已获节点 | 青铜 / 白银 / 黄金三个计数；专精计入所属时代 |

经验条填充比例通过 `anchorMax.x` 控制。

## 已获节点面板

### 展示原则

- 按时代分组
- 只显示已经获得的节点
- 不显示未解锁黑框
- 空时代分组不创建
- 不额外显示时代组名，时代通过描边颜色识别

### 容器与布局

每组使用深色内陷背景框，节点图标使用 `GridLayoutGroup` 排布。

`GridLayoutGroup.padding` 保留 5 像素边距。

分组高度按：

```text
列数 = 可用宽度 / 单元格宽度
行数 = ceil(节点数 / 列数)
```

自行计算，不依赖 `ContentSizeFitter`。

原因是父布局组的 `childControlHeight` 关闭，读取的是子节点当前 rect 高度，交给 Fitter 会产生一帧延迟。

### 节点按钮

节点图标复用：

```text
ui/culture_window_elements/CultureTraitButton
```

克隆后必须正确初始化并关闭不适用行为，详细步骤见 [[踩坑记录]]。

描边使用原版 `IconOutline`：

- 颜色按 [[时代与专精]]
- 普通节点关闭呼吸动画并保持常亮
- 专精节点保留呼吸动画

## 节点悬浮窗

向 `AssetManager.tooltips` 注册独立 `TooltipAsset`：

```text
id = newera_node
prefab_id = tooltips/tooltip_trait
```

复用原版特质悬浮窗外观，但由自定义回调填充最终文本。

### 槽位映射

| 原版槽位 | NewEra 用途 |
| --- | --- |
| 名字 | 节点名，时代色 |
| 图标 | 节点图标；关闭原版额外外框 |
| 稀有度文字 | 时代名，时代色 |
| 稀有度星级 | 不使用 |
| `IconedText` | 节点标签，最多四个，两行两列 |
| `Species` | 不使用 |
| 描述 | 专精标记 + 节点简述 |
| 属性行 | 节点效果 `base_stats`；空时隐藏 |
| 底部描述 | `_info_2` 氛围文本；缺键隐藏 |

每次显示都必须无条件重置所有可能残留的槽位，因为原版 Tooltip 不会自动重置全部 UI 状态。

不要复用原版 `"tip"` 类型来显示已经拼好的最终文本；它会再次把文本当本地化键查询。当前回调使用 `setDescription` 直接写最终字符串。

## 修改影响

修改 UI 时优先确认：

- 是否只改变展示，而没有暗中改变业务规则
- 原版预制体生命周期与 CanvasGroup 行为
- 当前节点数据与本地化键是否仍匹配
- [[踩坑记录]] 中已经确认的运行时限制
