# 两轮电动摩托车仪表投屏方案

**简体中文** · [English](README.en.md)　｜　[获取 App](https://oou.net/zh/downloads) · [硬件 SDK 文档](https://oou.net/zh/docs/hardware) · [接入咨询](https://oou.net/zh/contact)

在手机上选好目的地，骑行时从仪表看路线、转向和剩余距离。**万里畅行 App** 负责规划路线和生成导航画面，**硬件 SDK** 接入现有仪表固件。整车厂和仪表厂可以保留自己的表盘设计，决定地图、车速和电量各占多少屏幕空间。

[![万里畅行 App 与横屏仪表同步显示路线，提示 10 米后右转](assets/navigation.jpg)](https://oou.net/zh)

**[观看 16 秒联动演示 ↗](https://oou.net/zh)**　从车况回传到导航投屏，同一条路线在七款仪表上以不同布局呈现。演示使用模拟路线和车况。

## 仪表上可以显示什么

| 显示方式 | 骑手看到的内容 | 仪表需要具备的能力 |
| --- | --- | --- |
| [导航投屏](https://oou.net/zh/docs/navigation-projection) | 地图、当前位置和路线，可在地图旁保留车速与电量 | 接收并解码手机生成的视频。优先使用 Wi-Fi，蓝牙视频需单独开通和适配 |
| [转向提示（HUD）](https://oou.net/zh/docs/navigation) | 例如“前方 280 米右转进入湖滨路” | 通过蓝牙或 Wi-Fi 接收方向、距离和路名，由仪表本地绘制，无需视频解码器 |
| [手机屏幕镜像](https://oou.net/zh/docs/screen-projection) | 用户授权共享的手机屏幕内容 | 需要视频解码和系统录屏授权。iOS 后台屏幕广播需要 Wi-Fi |

<p align="center">
  <img src="assets/instrument-alpine-day.png" width="49%" alt="晴山日间仪表，右上角显示下一次转向">
  <img src="assets/instrument-ring-night.png" width="49%" alt="流光夜间仪表，转向提示位于圆形速度表右侧">
</p>

「晴山」把下一次转向放在右上角，「流光」把它放在速度表旁。两款 LVGL 仪表使用同一组模拟数据，布局由仪表端决定。

导航投屏期间可同时显示 HUD。切换到手机镜像前需先结束导航，受系统保护的内容无法共享。

## 万里畅行 App

面向 Android 和 iOS，提供中文和英文界面。骑手可以用同一个 App 管理车辆、发起导航和回看行程。

<p align="center">
  <img src="assets/app-home-day.webp" width="27%" alt="车辆首页，显示电量、预计续航和累计里程">
  &nbsp;
  <img src="assets/app-navigation-day.webp" width="27%" alt="手机地图上的模拟导航路线">
  &nbsp;
  <img src="assets/app-dial-night.webp" width="27%" alt="夜间车辆首页，显示锁车、鸣笛和导航入口">
</p>

- **车况与控车**　查看电量、预计续航、累计里程和车辆异常。支持的车型可锁车、解锁、鸣笛寻车或打开座桶。具备低功耗蓝牙（BLE）感应解锁功能的车型还可校准解锁距离。
- **路线与提醒**　出发前在手机上搜索目的地、选择路线偏好，途中从仪表查看地图或转向提示。开启通知共享后，兼容仪表可显示新消息。来电和音乐控制取决于手机权限及车端适配。
- **行程回顾**　到达后可回看导航期间由手机定位记录的路线、里程和用时。

[查看 App 功能](https://oou.net/zh/app) · [获取 App](https://oou.net/zh/downloads)

## 硬件 SDK 如何接入现有仪表

硬件 SDK 提供 **C99 接口**，处理设备连接、配对认证、协议收发和投屏参数协商。厂商沿用现有的无线驱动、显示界面和车辆控制器。仪表把车况回传给 App，收到控车指令后由车辆控制器执行，再把实际结果返回手机。

| 产品需求 | 推荐连接方式 | 实现要点 |
| --- | --- | --- |
| 小屏仪表显示路口提示、同步车况 | [单蓝牙](https://oou.net/zh/docs/bluetooth-only) | 通过 GATT 传输数据，仪表绘制箭头、距离和路名 |
| 彩屏仪表显示导航地图或手机画面 | [单 Wi-Fi](https://oou.net/zh/docs/wifi-only) | 按硬件能力接入 H.264 或 MJPEG 解码器，协商画面尺寸和帧率 |
| 投屏时保留蓝牙控车和感应解锁 | [蓝牙 + Wi-Fi](https://oou.net/zh/docs/dual-channel) | 蓝牙优先处理控车，Wi-Fi 优先传输画面，感应解锁使用 BLE |

还可接入[车况与故障上报](https://oou.net/zh/docs/vehicle-state)、[导航语音](https://oou.net/zh/docs/audio)、[仪表样式切换](https://oou.net/zh/docs/instrument)和[固件升级（OTA）](https://oou.net/zh/docs/ota)。具体功能由车型授权、板级驱动和手机系统共同决定，详见[功能对照表](https://oou.net/zh/docs/capabilities)。

### 从哪里开始

- **已有仪表固件**　按[接入指南](https://oou.net/zh/docs/start-here)集成开发包中的 `examples/device`，接好通信、存储和显示接口。完成[首次配对](https://oou.net/zh/docs/quick-start)后，在 App 切换到夜间模式，确认仪表同步变更主题。
- **评估开发板**　查看 [ESP32-P4 开源参考工程](https://github.com/oounet/moto-esp32p4-example)，了解 Wi-Fi 配对、视频接收、HUD 绘制和仪表切换。工程中的车辆数据为模拟值。
- **已有品牌 App**　可选用独立的 [APP SDK](https://oou.net/zh/app-sdk) 接入手机端功能。直接使用万里畅行 App 的项目只需集成仪表端的硬件 SDK。

## 获取开发包与合作

硬件 SDK 以目标平台静态库、公开头文件、接入示例和文档交付，设备授权另行提供。本仓库公开方案介绍和演示图片，SDK 核心为闭源实现。

通过 **[官网接入咨询](https://oou.net/zh/contact)** 或邮件 **[bd@oou.net](mailto:bd@oou.net)** 联系我们。请注明主控芯片、操作系统和编译器、屏幕分辨率、无线与视频解码能力，以及希望实现的功能，方便我们评估适配方案。
