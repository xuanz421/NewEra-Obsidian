---
project: NewEra
type: reference
status: current
scope: WorldBox API
aliases: [参考-原版API速查, 原版API, API速查]
---

# WorldBox API 速查

本页记录 NewEra 第一阶段已经实际使用或核对过的原版类与成员。

> 修改技术实现前，仍应回到 `.GameSource` 核对当前声明，不要把本页当作永远不会变化的官方 API 文档。

## Culture 与 Actor

| 用途 | API |
| --- | --- |
| Culture 列表 | `World.world.cultures.list`（`CultureManager : MetaSystemManager<Culture, CultureData>`） |
| Culture 成员 | `culture.units`（`List<Actor>`）、`culture.countUnits()` |
| 是否已销毁 | `culture.isRekt()` / `actor.isRekt()`（扩展方法，null 也返回 true） |
| Intelligence | `actor.intelligence` ≡ `(int)actor.stats["intelligence"]`，最终值 |
| Culture id | `culture.getID()` |

核心人口系统使用方式见 [[核心发展人口]]。

## 时间

| 用途 | API |
| --- | --- |
| 当前年份 | `Date.getCurrentYear()` |
| 当前月份 | `Date.getCurrentMonth()` |
| 世界时间 | `World.world.getCurWorldTime()` |
| 是否读档中 | `SmoothLoader.isLoading()` |

年度使用方式见 [[年度结算]]。

## 存档自定义数据

`CultureData` 的祖先 `BaseSystemData` 提供：

```text
custom_data_int
custom_data_long
custom_data_float
custom_data_bool
custom_data_string
custom_data_flags
```

这些容器是懒创建的。

推荐访问方式：

```text
data.get(key, out val, default)
data.set(key, val)
```

不要在无法保证容器已初始化时直接索引字典。

NewEra 当前存档键见 [[项目结构与持久化]]。

## Asset 体系

| 用途 | API |
| --- | --- |
| 资产基类 | `Asset`：`id`、`create()`、`isTemplateAsset()` |
| 资产库 | `AssetLibrary<T>`：`add`、`get`、`getSimple`、`has`、`list`、`dict`、`t` |
| 生命周期 | `init()` → `post_init()` → `linkAssets()` |
| 本地化接口 | `ILocalizedAsset.getLocaleID()`、`IDescriptionAsset.getDescriptionID()` |
| 键名约定 | `typed_id + "_" + id`；描述加 `_info`，第二段加 `_info_2` |
| 图标加载 | `SpriteTextureLoader.getSprite(path)` |
| 颜色 | `Toolbox.makeColor(hex)`、`Toolbox.coloredString(text, hex)` |

`SpriteTextureLoader.getSprite(path)` 会按路径缓存结果，包括 null。

NewEra 节点资产与标签资产见 [[项目结构与持久化]]、[[节点标签]]。

## CultureWindow 与 Tab

| 用途 | API |
| --- | --- |
| Culture 窗口 | `CultureWindow : WindowMetaGeneric<Culture, CultureData>` |
| 当前 Culture | `meta_object` |
| Tab 容器 | `window.scroll_window.tabs`（`WindowMetaTabButtonsContainer`） |
| Tab 容器成员 | `_tabs`、`addTabContent`、`showTab`、`refillTabsWithContent` |
| 单个 Tab | `WindowMetaTab`：`tab_elements`、`tab_action`、`container`、`_canvas_group`、`toggleActive` |
| 内容容器 | `window.scroll_window.transform_content`、`_bg_rect` |
| 键值行预制体 | `Resources.Load<KeyValueField>("ui/KeyValueFieldStats")` |
| 特质按钮预制体 | `Resources.Load<Transform>("ui/culture_window_elements/CultureTraitButton")` |

实际 UI 使用见 [[Culture发展界面]]。

## Tooltip

| 用途 | API |
| --- | --- |
| 注册类型 | `AssetManager.tooltips.add(new TooltipAsset { id, prefab_id, callback })` |
| 回调签名 | `TooltipShowAction(Tooltip, string, TooltipData)` |
| 显示 | `Tooltip.show(object, type, TooltipData)` |
| 绑定控件 | `Image` + `Button` + `TipButton` |
| 写文本 | `tooltip.name`、`setDescription`、`setBottomDescription`、`addDescription` |
| 属性行 | `BaseStatsHelper.showBaseStats(...)` |
| 自定义数据 | `TooltipData.custom_data_string` |

注意 `Tooltip.name` 是一个 `Text` 字段，会遮蔽 `UnityEngine.Object.name`。

`TooltipData` 使用后会进入回收流程，不应长期持有。

## 复用特质按钮时的重要组件

### AugmentationButton

常用成员：

- `create()`
- `image`
- `locked_bg`
- `_outline`
- `_shadow`
- `is_editor_button`
- `showOutline(ContainerItemColor)`

### IconOutline

常用成员：

- `show(container)`
- `_image`
- `parent_image`

其预制体带有 `FadeInOutAnimation` 呼吸动画。

具体运行时陷阱见 [[踩坑记录]]。

## 随机

NewEra 当前使用：

```text
Randy.rnd
```

原版常见加权抽取方式是按 `rate` 重复向 pot 添加对象后 `GetRandom()`。

NewEra 节点池为了支持小数权重与减少重复对象，改用浮点轮盘，详见 [[节点获取与前置]]。
