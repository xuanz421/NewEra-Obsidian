---
tags: [新纪元/参考]
aliases: [原版API, 速查]
---

# 参考-原版API速查

用到的原版类与成员。反编译源码在 `.GameSource`，改动前先在那里核对，不要凭记忆猜。

## 文化与角色

| 用途 | API |
| --- | --- |
| 文化列表 | `World.world.cultures.list`（`CultureManager : MetaSystemManager<Culture, CultureData>`） |
| 文化成员 | `culture.units`（`List<Actor>`）、`culture.countUnits()` |
| 是否已销毁 | `culture.isRekt()` / `actor.isRekt()`（扩展方法，null 也返回 true） |
| 智力 | `actor.intelligence` ≡ `(int)actor.stats["intelligence"]`，最终值 |
| 文化 id | `culture.getID()` |

## 时间

| 用途 | API |
| --- | --- |
| 当前年份 | `Date.getCurrentYear()` |
| 当前月份 | `Date.getCurrentMonth()` |
| 世界时间 | `World.world.getCurWorldTime()` |
| 读档中 | `SmoothLoader.isLoading()` |

## 存档自定义数据

`BaseSystemData`（`CultureData` 的祖先）提供五个懒创建容器：`custom_data_int/long/float/bool/string` + `custom_data_flags`。

**必须用方法而不是索引器**：`data.get(key, out val, default)` / `data.set(key, val)`。容器为空时直接索引会崩。

## 资产体系

| 用途 | API |
| --- | --- |
| 资产基类 | `Asset`（`id`、`create()`、`isTemplateAsset()`） |
| 资产库 | `AssetLibrary<T>`：`add`、`get`、`getSimple`、`has`、`list`、`dict`、`t`（最后添加的） |
| 生命周期 | `init()` → `post_init()` → `linkAssets()` |
| 本地化接口 | `ILocalizedAsset.getLocaleID()`、`IDescriptionAsset.getDescriptionID()` |
| 键名约定 | `typed_id + "_" + id`，描述加 `_info`，第二段描述加 `_info_2` |
| 图标 | `SpriteTextureLoader.getSprite(path)`（按路径缓存，null 也缓存） |
| 颜色 | `Toolbox.makeColor(hex)`、`Toolbox.coloredString(text, hex)` |

## 窗口与标签

| 用途 | API |
| --- | --- |
| 文化窗口 | `CultureWindow : WindowMetaGeneric<Culture, CultureData>`，`meta_object` 取当前文化 |
| 标签容器 | `window.scroll_window.tabs`（`WindowMetaTabButtonsContainer`）：`_tabs`、`addTabContent`、`showTab`、`refillTabsWithContent` |
| 单个标签 | `WindowMetaTab`：`tab_elements`、`tab_action`、`container`、`_canvas_group`、`toggleActive` |
| 内容容器 | `window.scroll_window.transform_content`、`_bg_rect` |
| 键值行预制体 | `Resources.Load<KeyValueField>("ui/KeyValueFieldStats")`，字段 `name_text`、`value`、`icon`、`background` |
| 特质按钮预制体 | `Resources.Load<Transform>("ui/culture_window_elements/CultureTraitButton")` |

## 悬浮窗

| 用途 | API |
| --- | --- |
| 注册类型 | `AssetManager.tooltips.add(new TooltipAsset { id, prefab_id, callback })` |
| 回调签名 | `TooltipShowAction(Tooltip, string, TooltipData)` |
| 显示 | `Tooltip.show(object, type, TooltipData)` |
| 挂到控件 | `Image` + `Button` + `TipButton`，`tipButton.setHoverAction(...)` |
| 写内容 | `tooltip.name`（是 `Text`，遮蔽了 `Object.name`）、`setDescription`、`setBottomDescription`、`addDescription` |
| 属性行 | `BaseStatsHelper.showBaseStats(stats_description, stats_values, baseStats)` |
| 传自定义数据 | `TooltipData.custom_data_string`（每次新建，`Dispose` 会回收） |

## 特质按钮组件（复用时）

`AugmentationButton`：`create()`（幂等）、`image`、`locked_bg`、`_outline`、`_shadow`、`is_editor_button`、`showOutline(ContainerItemColor)`。

`IconOutline`：`show(container)`、`_image`、`parent_image`；自带 `FadeInOutAnimation` 呼吸动画。

## 随机

`Randy.rnd`（`System.Random`）。原版加权抽取的 idiom 是 `list.AddTimes(rate, item)` 再 `GetRandom()`。

## 相关

- [[参考-踩坑记录]] —— 上面这些 API 的使用陷阱
