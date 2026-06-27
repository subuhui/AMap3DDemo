# AMap Android API 3DMap Demo

这是一个高德地图 Android SDK 3D 地图的开发示例项目，涵盖了地图显示、与地图交互、在地图上绘制、获取地图数据、出行路线规划、地图计算工具等多个功能模块。

## 项目特点

- **全方位演示**：包含了 3D 地图 SDK 的核心功能。
- **隐私合规**：已集成高德地图最新的隐私合规接口，确保应用符合监管要求。
- **权限优化**：在用户同意隐私协议后，直接触发权限申请，提升用户体验。
- **现代化配置**：适配 Android 14 (API 34)，支持最新的 Android 系统特性。

## 快速开始

### 1. 环境准备

- Android Studio Flamingo 或更高版本。
- Android SDK 34 (Compile SDK)。
- 一台 Android 5.0 (API 21) 以上的 Android 设备。

### 2. 获取 API Key

1. 登录 [高德开放平台控制台](https://console.amap.com/dev/index)。
2. 创建一个 Android 应用，并添加 Key。
3. 获取 Key 的 `SHA1` 指纹和 `Package Name`。

### 3. 配置项目

在 `app/src/main/AndroidManifest.xml` 中替换您的 API Key：

```xml
<meta-data
    android:name="com.amap.api.v2.apikey"
    android:value="您的高德地图API Key" />
```

### 4. 运行项目

1. 使用 Android Studio 打开项目。
2. 等待 Gradle 同步完成。
3. 连接 Android 设备，点击 **Run** 按钮。

## 功能列表

### 1. 创建地图
- 显示地图、地图多实例、室内地图。

### 2. 与地图交互
- 缩放控件、定位按钮、指南针、比例尺、地图 Logo 位置改变。
- 地图图层切换（标准、卫星、夜间）。
- 手势操作（缩放、旋转、拖拽、倾斜）。
- 监听地图事件（点击、长按、拖拽）。

### 3. 在地图上绘制
- 绘制点（Marker）、信息窗口（InfoWindow）、点动画。
- 绘制线（实线、虚线、多彩线、大地曲线、导航箭头）。
- 绘制几何图形（圆、矩形、多边形）。
- 热力图、地面覆盖物（GroundOverlay）、OpenGL 绘制。

### 4. 获取地图数据
- POI 搜索（关键字、周边、ID、沿途）。
- 输入提示（InputTips）、地理编码与逆地理编码。
- 行政区划查询、天气查询。

### 5. 出行路线规划
- 驾车、步行、公交、骑行、货车路径规划。

### 6. 地图工具
- 坐标转换、距离计算、判断点是否在多边形内。
- 离线地图下载与管理。
- 轨迹纠偏、平滑移动。

## 注意事项

- **隐私合规**：请务必在调用地图 SDK 任何接口前，先调用隐私合规相关接口。本项目已在 `MainActivity.java` 中提供了示例。
- **存储权限**：由于 Android 10 以上对分区存储的限制，某些旧版接口可能会受到影响，本项目已进行适配。

## 许可证

本项目遵循 Apache 2.0 许可证。
