# WearBridge

任何非三星 Android 手机上的 Galaxy Watch 功能：Galaxy Watch 与手机之间的双向勿扰/睡眠模式同步、小米时钟 ↔ 手表闹钟同步，另有三星健康到小米运动健康后台无头自动静默同步、Health Monitor（ECG/血压）区域解锁、三星智能穿戴与智能卡解锁，以及手表厂商伪装。

## 功能

- **双向勿扰同步**：手表进入睡眠模式或打开勿扰 → 手机勿扰；手机勿扰 → 手表跟随
- **小米时钟 ↔ 手表闹钟同步**：实时同步小米时钟闹钟列表到手表原生闹钟 App，支持响铃双向联动、手表端关闭/贪睡、开关/改时/删除手机闹钟
- 可配置勿扰级别（仅优先打扰 / 仅闹钟 / 完全静音）、唤醒防抖和回声过滤
- 尊重手动修改：你自己打开的勿扰不会被模块关闭
- 在手表插件进程内切换勿扰，HyperOS/MIUI 冻结桌面 App 时仍然有效
- **三星健康 → 小米运动健康后台自动静默同步**：自动监听手表数据写入，全程后台无头增量同步睡眠、心率、血氧、步数等 10 项数据，支持 `JobScheduler` 定时兜底
- 三星健康（中国区账号）与 Samsung Health Monitor（ECG/血压）区域解锁
- 手表厂商伪装，Galaxy Wearable 设备/区域解锁及通知/短信修复
- 三星智能卡（Pay Gear）设备解锁、更新检测绕过与国行账号登录/令牌回调修复

## 安装

1. 从本仓库的 [Releases](https://github.com/Xposed-Modules-Repo/cn.com.nameidi.wearbridge/releases) 下载 APK 安装（**Android 14+（API 34）**，libxposed API 102）
2. 在 LSPosed 中启用 WearBridge，勾选推荐作用域后重启手机
3. 打开 WearBridge 检查权限和功能开关

## 应用 ID 变更（0.4.0 → 0.5.0+）

本仓库使用应用 ID `cn.com.nameidi.wearbridge`。旧的 `com.alfred.wearbridge` 0.4.0 会被 Android 识别为另一个应用：请先卸载旧版，再安装新版，并在 LSPosed 中重新勾选作用域。

## 源码与反馈

[WearBrigde 源码与反馈](https://github.com/799953468/WearBrigde) · GPL-3.0
