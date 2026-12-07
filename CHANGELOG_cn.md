# Changelog

[English](./CHANGELOG.md)

## [5.3.0]

* 依赖升级：`shared_preferences` ^2.5.6、`vm_service` ^15.4.0、`vibration` ^3.3.0、`mockito` ^5.8.1
* `analysis_options.yaml` 排除 `build/**`，避免分析生成目录
* 所有 kits 版本同步到 5.3.0

**Kits**

* `flutter_ume_kit_ui_plus`：移除内置的 `third_party/cyclop`，取色器 / 吸管改由包内 `src/color_tools` 实现，新增 `color_utils.dart`、`eye_dropper_layer.dart`；移除 `quiver`、`basics` 依赖
* `flutter_ume_kit_dio_plus`：移除 `freezed` / `json_serializable` / `syntax_highlight` 相关代码生成依赖，`DioConfig` 改为手写不可变类（自带 `copyWith` / `toJson` / `fromJson`）；JSON 语法高亮暂时关闭，超过 10000 字符仍截断显示
* 所有 kit 的 `flutter_ume_plus` 约束放宽为 `">=5.0.0"`（此前 `flutter_ume_kit_dio_plus` 为 `"<=5.2.0"`，会阻塞主包升级）

## [5.2.0]

* 新增可自定义 Logo 尺寸的 `logoSize` 参数
* 修复插件图标尺寸，使其与 Logo 尺寸保持一致

## [5.1.0]

* 新增可自定义浮动按钮大小的 `floatingButtonSize` 参数
* 改进 UMEWidget API，使用更语义化的参数命名

## [5.0.1]

* 更新依赖版本

## [1.1.1+1]

* 更新依赖版本

## [1.1.1]

* #66 [fix] toolbar initial position is incorrect

## [1.1.0+3]

* 修复静态分析问题

## [1.1.0+2]

* 修复静态分析问题

## [1.1.0]

* #76 新增 `UMEWidget.closeActivatedPlugin()`。 Issue #35
* #75 修复重复插入 Overlay 的问题。 Issue #65
* #72 [Android] 迁移 example 到 v2 embedding。

## [1.0.2+1]

* Dart format

## [1.0.2]

* 修复静态分析错误

## [1.0.1]

* 修复 example 工程的 pubspec.yaml 错误

## [1.0.0]

* 适配 Flutter 3 正式版
* 新功能：任意门（Route）

## [1.0.0-dev.0]

* 适配 Flutter 3

## [0.3.0+1]

* 修复版本号错误

## [0.3.0]

* 移除静态方法，更换为壳 Widget
* 允许在 Widget tree 增加自定义嵌套结构组件，从而快速接入新插件
* 修复刷新状态引发的浮窗组件出现多实例的问题
* 修复在 AOT 模式下首次布局异常导致插件不展示的问题

## [0.2.1]

* 移除独立的 MaterialApp Widget

## [0.2.0-dev.0]

* 适配 null-safety

## [0.1.0+1]

* 增加一些 docs comment，修改 pubspec.yaml 的描述信息

## [0.1.0]

* 开源
