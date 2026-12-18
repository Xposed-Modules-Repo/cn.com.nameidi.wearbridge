# WearBridge

把三星手机专属的 Galaxy Watch 全生态能力带到小米 / 非三星 Android 手机：双向勿扰睡眠与影院模式、闹钟/倒计时/世界时钟/日历联动、21 类健康数据静默桥接、9 项三星生态解锁、手表录音/相机/HyperOS 实况通知桥接、手表电量焦点通知、Root Wi-Fi 同步与进程保活。

## 核心功能

- **双向勿扰、睡眠、影院模式与戴表静音**：手表进入睡眠/影院模式或开启勿扰 → 手机勿扰；手机勿扰 → 手表跟随；支持戴表熄屏自动静音手机、勿扰级别（仅优先打扰 / 仅闹钟 / 完全静音）、醒来防抖、回传抑制与尊重手动修改
- **闹钟、倒计时、世界时钟与日历增强**：小米时钟 ↔ Galaxy Watch 闹钟双向同步与响铃/改时/删除控制；倒计时双向同步与手表 **Now Bar 实时读秒卡片**；世界时钟城市同步；三星日历中国节假日与跨配置增强
- **21 类健康数据后台无头静默同步（三星健康 → 小米运动健康）**：覆盖核心体征（心率、血氧、压力、步数、热量、楼层、站立、活动、中高强度）、运动与 GPS 轨迹、体成分与血压、体温与恢复（皮温、趋势、静息心率、训练负荷、VO2 Max、能量得分）以及夜间睡眠（含阶段/HRV）/小睡/异常告警，支持事件监听自动触发与定时兜底
- **9 项三星生态解锁**：手表厂商伪装、Galaxy Wearable 设备与地区解锁、Samsung Health Monitor（ECG2 / IHRN / 血压 / 睡眠呼吸暂停）地区与 Root/签名绕过及可选 22 岁年龄解除、三星健康地区与进阶解锁（睡眠指导+ / 心脏健康 / Health Connect 等）、三星智能卡去更新检测与国行账号登录/数据库修复
- **手表生态工具**：HyperOS 实况焦点通知 ↔ 手表 Now Bar 桥接；手表录音机 Wi-Fi Direct 高速传输与自动导入小米录音机；手表遥控小米相机（实验性）
- **遥测、Root Wi-Fi 同步、进程保活与应用内更新**：手表电量/佩戴/连接遥测与充电 HyperOS 焦点通知/断连提醒；Root 读取个人 Wi-Fi 配置同步至手表（凭据不落盘不写日志）；Root 一键进程防杀与定期拉活；双更新通道与应用内 APK 下载安装

## 支持的手表插件与作用域

在 LSPosed 中启用 **WearBridge** 并按需勾选以下 **8 个作用域包名**（无需勾选模块自身 `cn.com.nameidi.wearbridge`）：

| 目标包名 | 作用说明 |
|---|---|
| `com.samsung.wearable.watchuniteplugin` | Galaxy Watch8 / Ultra 插件 |
| `com.samsung.wearable.watch7plugin` | Galaxy Watch7 插件 |
| `com.samsung.android.waterplugin` | Galaxy Watch4 / 5 / 6 / FE 插件 |
| `com.samsung.android.samsungpay.gear` | 可选：三星智能卡去更新与账号修复 |
| `com.samsung.android.shealthmonitor` | 可选：SHM 地区/Root 解锁与可选年龄限制解除 |
| `com.sec.android.app.shealth` | 可选：三星健康地区/进阶解锁与 21 类健康数据导出 |
| `com.mi.health` | 可选：静默写入 21 类健康数据至小米运动健康 |
| `com.android.deskclock` | 可选：小米时钟闹钟、倒计时与世界时钟同步 |

## 安装

1. 从本仓库的 [Releases](https://github.com/Xposed-Modules-Repo/cn.com.nameidi.wearbridge/releases) 下载最新 APK 安装（**Android 14+（API 34）**，libxposed API 102+）
2. 在 LSPosed 中启用 WearBridge，勾选对应手表插件及所需作用域后重启手机
3. 打开 WearBridge 完成权限检查（支持 Root 一键修复）；使用实况通知桥接需授予「通知使用权」

## 应用 ID 变更（0.4.0 → 0.5.0+）

本仓库使用应用 ID `cn.com.nameidi.wearbridge`。旧的 `com.alfred.wearbridge` 0.4.0 会被 Android 识别为另一个应用：请先卸载旧版，再安装新版，并在 LSPosed 中重新勾选作用域。

## 源码与反馈

[WearBrigde 源码与反馈](https://github.com/799953468/WearBrigde) · GPL-3.0
