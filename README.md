# Dipankara

**[官方网站 · wairc.cc](https://wairc.cc/)**　·　[使用指南](https://wairc.cc/docs/)　·　[下载与版本](#下载与版本)　·　[全球漫游](https://wairc.cc/gateway/)

**用声音记录整个世纪，并完成一切。**

用手表说出需求，让电脑处理，到手机查收。你可以和角色聊天、查资料，也可以把任务交给梦之队和边缘系统，或委托冒险者公会分头办理。

> **燃灯 2.0 已发布**　[下载电脑版](https://github.com/BTPXU/dipankara-releases/releases/download/v2.0/Dipankara-2.0.0-Setup.exe)　·　[下载安卓手机版](https://github.com/BTPXU/dipankara-releases/releases/download/v2.0/android-phone-2.0.apk)　·　[下载安卓手表版](https://github.com/BTPXU/dipankara-releases/releases/download/v2.0/android-watch-2.0.apk)

[三端演示](#三端接力)　·　[第一次使用](#第一次使用)　·　[角色分工](#角色分工)　·　[系统全图](https://wairc.cc/docs/#flow-all)

## 三端接力

手表开启环境感知，电脑结合设备数据和环境声音判断变化，手机收到降温提醒。以下动图使用演示数据，点击可放大。

| ① 手表开启感知 | ② 电脑判断变化 | ③ 手机收到提醒 |
| :---: | :---: | :---: |
| [![点手表上的环境感知按钮](assets/devices/watch.gif)](assets/devices/watch.gif) | [![电脑查看传感器数据并生成提醒](assets/devices/desktop.gif)](assets/devices/desktop.gif) | [![手机弹出降温信息卡](assets/devices/phone.gif)](assets/devices/phone.gif) |

[手表感知设置](https://wairc.cc/docs/#watch-sensors) · [电脑感知与记忆](https://wairc.cc/docs/#desktop-context-details) · [手机消息接收](https://wairc.cc/docs/#device-messages)

## 第一次使用

先装电脑版。手机和手表按需选择，各自连接电脑。到[官网按设备下载](https://wairc.cc/app/#downloads)，只取对应设备的安装包。

1. **[电脑安装](https://wairc.cc/docs/#desktop-permissions)**　使用 64 位微软系统，支持 Windows 10（1809 及以上）和 Windows 11。双击安装包，分别选好程序和资料位置。2.0 默认放在安装包旁边，请选长期保留的位置，以免清理下载目录时误删资料。装好后在开始菜单搜索 Dipankara（燃灯）。
2. **[发第一条消息](https://wairc.cc/docs/#settings-order)**　在电脑「设置 → 模型设置」选角色，填服务商提供的地址、模型名和密钥，保存后回「对话」发一条文字。收到回复后，保持电脑运行，打开「网络与设备」。
3. **[安卓手机安装](https://wairc.cc/docs/#phone-permissions)**　手机版支持安卓 8.0 及以上的 32 位和 64 位 ARM（常见手机处理器）系统。点下载通知或从「下载」打开手机版安装包，点「安装」。打开燃灯，连到电脑所在网络，在「设置 → 设备连接」选「仅本地」。看到「消息接收正常」后试发文字。
4. **[安卓手表安装](https://wairc.cc/docs/#watch-permissions)**　手表本身需运行安卓 8.0 或更新版本，支持 arm64-v8a（64 位安卓应用），并允许自行安装应用。只支持 32 位应用的手表装不了本版。在表上下载手表版，或将手表版文件传到表上。用表上的文件管理打开并安装，从应用列表打开燃灯，进入「连接与运行 → 连接方式」选「本地」。分别看「消息」和「声音」是否已连上。

**手表打开后黑屏？** 先点亮并解锁屏幕。已进入燃灯的黑底主屏时，在同一位置 **3 秒内轻点三下** 进设置。要说话，允许麦克风并打开「声音与模型 → 语音输入」。如果连系统表盘都不亮，先检查电量。

| [如何进出梦宙](https://wairc.cc/docs/#dream-universe-workflow) | 进入 | 退出 |
|---|---|---|
| 电脑 | 在快捷栏点「梦宙」，找不到可点「＋」添加 | 再点一次「梦宙」 |
| 手机 | 从聊天页进「设置 → 快捷控制 → 梦宙」 | 点一下左下角电源图标回聊天 |
| 手表 | 燃灯主屏连点三下，点「快捷控制」右侧的「梦宙」 | 连点屏幕左下角电源图标三下回设置 |

同一网络先按[本地配对说明](https://wairc.cc/docs/#device-pairing)连接。要在外面连接家里的电脑时，再[申请全球漫游](https://wairc.cc/gateway/)，在电脑「网络与设备」保存跨网密钥，点「下发密钥到在线设备」。

## 更多实机操作

<details>
<summary><strong>角色与语音</strong>　切换角色、按住说话、查看回复</summary>

[![选择对话角色后按住说话，松开查看转写与回复。](assets/voice/voice.webp)](https://wairc.cc/docs/#conversation)

<p align="center">
  <a href="assets/voice/switch-role.webp"><img width="32%" src="assets/voice/switch-role.webp" alt="点头像切换角色"></a>
  <a href="assets/voice/hold-talk.webp"><img width="32%" src="assets/voice/hold-talk.webp" alt="按住说话，输入栏显示正在听"></a>
  <a href="assets/voice/reply.webp"><img width="32%" src="assets/voice/reply.webp" alt="松开查看语音转写和当前角色的回复"></a>
</p>

[切换与通话](https://wairc.cc/docs/#conversation) · [声音设置](https://wairc.cc/docs/#device-audio)

</details>

<details>
<summary><strong>边缘与公会</strong>　接收作品、打开模型、查看成员回报</summary>

[![边缘系统交付作品，公会任务卡展示成员进度。](assets/guild/tasks.webp)](https://wairc.cc/docs/#guild-workflow)

<p align="center">
  <a href="assets/guild/receipt.webp"><img width="32%" src="assets/guild/receipt.webp" alt="任务卡收到作品文件"></a>
  <a href="assets/guild/model.webp"><img width="32%" src="assets/guild/model.webp" alt="转动模型查看内部结构"></a>
  <a href="assets/guild/guild.webp"><img width="32%" src="assets/guild/guild.webp" alt="查看公会成员各自的回报"></a>
</p>

[边缘系统与作品](https://wairc.cc/docs/#edge-workflow) · [公会委托与验收](https://wairc.cc/docs/#guild-workflow)

</details>

## 角色分工

在「设置 → 角色设置」里，可以分别修改两位对话角色的名字、称呼和头像。**日常角色和公会会长都能聊天**，要请多人协作时，把任务交给会长。

| 想做什么 | 谁来处理 |
| --- | --- |
| 日常对话 | [日常角色](https://wairc.cc/docs/#role-companion)结合当前对话和允许使用的资料回答，需要时调用工具。 |
| 发起委托 | [公会会长](https://wairc.cc/docs/#role-chair)接收目标和附件，记下你指定的成员，再交给总管。 |
| 跟进验收 | [冒险者公会总管](https://wairc.cc/docs/#role-supervisor)安排成员、汇总进展并核对成果。 |
| 执行任务 | [冒险者](https://wairc.cc/docs/#role-adventurer)按分工执行，在原任务里提交进度、结果和依据。 |
| 接收成果 | [信使](https://wairc.cc/docs/#role-messenger)投递已核对的文字、语音或文件，并回报接收状态。 |
| 交办任务 | [梦之队成员](https://wairc.cc/docs/#role-team)可以接话，也可把制作需求交给边缘系统，调用制作工具。 |
| 人物通话 | [手机梦宙角色](https://wairc.cc/docs/#role-phone-participant)出场后，可以在接通的通话里和你对话。 |

**试一次公会委托**

把两份资料发给会长，请成员分别核对日期和金额，最后把差异表发到手机。打开原任务卡就能看每位成员的进度，补充要求也在这里回复。[查看完整办事流程](https://wairc.cc/docs/#guild-workflow)

## 系统全图

[![三端设备、对话角色、任务分派与成果交付的关系图。点图打开交互版。](assets/architecture.svg)](https://wairc.cc/docs/#flow-all)

[打开可缩放全图](https://wairc.cc/docs/#flow-all) · [设备连接](https://wairc.cc/docs/#flow-devices) · [角色交接](https://wairc.cc/docs/#flow-roles) · [媒体与新闻](https://wairc.cc/docs/#flow-media) · [工具与技能](https://wairc.cc/docs/#flow-skills)

## 下载与版本

[官网设备页](https://wairc.cc/app/#downloads)　·　[2.0 发布说明](https://github.com/BTPXU/dipankara-releases/releases/tag/v2.0)　·　[历史发布记录](https://github.com/BTPXU/dipankara-releases/releases)

### 历史安装包

以下安装包已从官网下架。日期按北京时间显示。

| 设备 | 历史文件 | 发布日期 |
| --- | --- | --- |
| 微软电脑 | ~~在线安装包~~ | 2026-08-22 |
| 安卓手机 | ~~安卓手机安装包~~ | 2026-08-22 |
| 安卓手表 | ~~安卓手表安装包~~ | 2026-08-22 |
| 苹果电脑 | ~~苹果电脑安装包~~ | 2026-08-22 |
| 苹果电脑 | ~~苹果电脑备用压缩包~~ | 2026-08-22 |

## 开源计划

项目资料整理完成后，计划公开 Dipankara 的源码，包括网关系统。这里提供操作演示和版本记录。[了解设备连接](https://wairc.cc/docs/#device-gateway)
