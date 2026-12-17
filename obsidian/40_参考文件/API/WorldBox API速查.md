---
project: NewEra
type: reference
status: current
scope: WorldBox API
aliases: [参考-原版API速查, 原版API, API速查]
---

# WorldBox API 速查

运行基线为 WorldBox 0.51.2。接口对照 NewEra 1.x 历史消费点；修改补丁前在本地 `NewEra/.GameSource/` 核对声明。

## Culture / Actor

| 用途 | API |
| --- | --- |
| Culture 列表 | `World.world.cultures.list` |
| Culture 成员 | `culture.units` |
| Culture 人数 | `culture.countUnits()` |
| 销毁判断 | `culture.isRekt()` / `actor.isRekt()` |
| Intelligence | `actor.intelligence` |
| Culture id | `culture.getID()` |

当前研究系统实际遍历 `culture.units`，过滤 null / rekt，再使用 `actor.intelligence` 排序。

## 城市、王国与日志

| 用途 | 当前 API |
| --- | --- |
| 遍历世界城市 | `World.world.cities.list` |
| 城市当前归属 | `city.culture`、`city.kingdom` |
| 城市建筑与库存 | `city.buildings`、`city.getResourcesAmount(resource)` |
| 王国居民和属城 | `kingdom.units`、`kingdom.getCities()` |
| 城市转入其他王国 | `City.joinAnotherKingdom` |
| 原版世界日志 | `WorldLogMessage`、`db.DBInserter.insertLog(message)` |

目前通过 `CityTechnologyResearch`、`KingdomAdministrationResearch` 与 `EraDevelopmentHistory` 等项目代码消费这些接口。

## 时间 / 加载

| 用途 | API |
| --- | --- |
| 当前年份 | `Date.getCurrentYear()` |
| 当前月份 | `Date.getCurrentMonth()` |
| 世界时间 | `World.world.getCurWorldTime()` |
| 读档中 | `SmoothLoader.isLoading()` |

当前年度系统使用 `Date.getCurrentYear()` 的变化，不自行累计秒数。

## CultureData 自定义数据

`BaseSystemData` 提供：

```text
custom_data_int
custom_data_long
custom_data_float
custom_data_bool
custom_data_string
custom_data_flags
```

NewEra 当前固定使用：

```text
data.get(key, out value, default)
data.set(key, value)
```

不要假设懒创建容器已经存在后直接索引。

## Asset

| 用途 | API |
| --- | --- |
| 基类 | `Asset` |
| 库 | `AssetLibrary<T>` |
| 生命周期 | `init → post_init → linkAssets` |
| 本地化 | `ILocalizedAsset` / `IDescriptionAsset` |
| 图标 | `SpriteTextureLoader.getSprite(path)` |
| 颜色 | `Toolbox.makeColor` / `Toolbox.coloredString` |

当前 NewEra 的 EraNode / EraNodeTagAsset 都走资产库模式。

## CultureWindow / Tab

| 用途 | API |
| --- | --- |
| 窗口 | `CultureWindow` |
| 当前对象 | `meta_object` |
| Tab 容器 | `window.scroll_window.tabs` |
| 单 Tab | `WindowMetaTab` |
| 内容容器 | `window.scroll_window.transform_content` |
| 状态行预制体 | `ui/KeyValueFieldStats` |
| 节点按钮借用 | `ui/culture_window_elements/CultureTraitButton` |

当前补丁目标是 `CultureWindow.showTopPartInformation`。

## Tooltip

| 用途 | API |
| --- | --- |
| 注册 | `AssetManager.tooltips.add(TooltipAsset)` |
| 回调 | `TooltipShowAction` |
| 显示 | `Tooltip.show(...)` |
| 最终描述 | `setDescription(...)` |
| 底部描述 | `setBottomDescription(...)` |
| Stats | `BaseStatsHelper.showBaseStats(...)` |
| 自定义数据 | `TooltipData.custom_data_string` |

注意 `Tooltip.name` 在该类型中是 UI Text 字段，不应按普通 `Object.name` 理解。

## AugmentationButton / IconOutline

复用 CultureTraitButton 时常用：

```text
AugmentationButton.create()
is_editor_button
locked_bg
showOutline(...)
IconOutline.show(...)
FadeInOutAnimation
```

这些 API 的运行时陷阱集中在 `10_新纪元1.0/1.0实现摘记.md`。

## 随机

NewEra 当前随机源：

```text
Randy.rnd
```

候选池用 `NextDouble()` + 浮点轮盘，而不是按整数 rate 复制对象进 pot。
