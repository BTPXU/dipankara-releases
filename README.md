![燃灯 · 一个助手，三台设备。电脑、手机和手表上的应用界面。](assets/poster.webp)

**燃灯（Dipankara）** 是一款智能助手。只用电脑就能聊天、查资料、交办任务。配对后，你还可以对手表说出需求，让电脑处理，再用手机接收文件。

## 下载燃灯

**[微软电脑](https://github.com/BTPXU/dipankara-releases/releases/download/v2.0.0/Dipankara-Windows-v2.0.0-Setup.exe)**　·　**[苹果电脑](https://github.com/BTPXU/dipankara-releases/releases/download/v2.0.0/Dipankara-Mac-v2.0.0.dmg)**　·　**[安卓手机](https://github.com/BTPXU/dipankara-releases/releases/download/v2.0.0/Dipankara-Android-v2.0.0.apk)**　·　**[安卓手表](https://github.com/BTPXU/dipankara-releases/releases/download/v2.0.0/Dipankara-Watch-v2.0.0.apk)**

[v2.0.0 版本说明](https://github.com/BTPXU/dipankara-releases/releases/tag/v2.0.0)　·　[苹果电脑备用包](https://github.com/BTPXU/dipankara-releases/releases/download/v2.0.0/Dipankara-Mac-v2.0.0.app.zip)

苹果电脑的兼容性仍待验证，苹果手机版暂未发布。

### 第一次使用

1. **在电脑上试聊。** 安装后打开「对话」，点头像选角色，发一条文字消息。
2. **还没接入模型？** 打开「设置 → 模型设置」，为当前角色填好服务商提供的连接信息，再发一条消息。[查看配置顺序](https://wairc.cc/docs/#settings-order)
3. **按需连接手机或手表。** 打开电脑上的「设备连接」，让每台设备分别与电脑配对。[查看配对步骤](https://wairc.cc/docs/#device-pairing)

[完整指南](https://wairc.cc/docs/#start)　·　[角色分工](#角色分工)　·　[操作演示](#操作演示)　·　[系统全图](#系统全图)　·　[开源计划](#开源计划)

## 角色分工

在「设置 → 角色设置」里，可以分别修改两位对话角色的名字、称呼和头像。**日常角色和公会会长都能聊天**，要请多人协作时，把任务交给会长。

| 你要做什么 | 谁来处理 |
| --- | --- |
| 日常对话 | [日常角色](https://wairc.cc/docs/#role-companion)结合当前对话和允许使用的资料回答，需要时调用工具。 |
| 发起委托 | [公会会长](https://wairc.cc/docs/#role-chair)接收目标和附件，记下你指定的成员，再交给总管。 |
| 跟进、验收 | [冒险者公会总管](https://wairc.cc/docs/#role-supervisor)安排成员、汇总进展并核对成果。 |
| 执行任务 | [冒险者](https://wairc.cc/docs/#role-adventurer)按分工执行，在原任务里提交进度、结果和依据。 |
| 接收成果 | [信使](https://wairc.cc/docs/#role-messenger)投递已核对的文字、语音或文件，并回报接收状态。 |
| 制作作品 | [梦之队成员](https://wairc.cc/docs/#role-team)可以接话，也可把制作需求交给边缘系统，调用制作工具。 |
| 人物通话 | [手机梦宙角色](https://wairc.cc/docs/#role-phone-participant)出场后，可以在接通的通话里和你对话。 |

**试一次公会委托**

把两份资料发给会长，请成员分别核对日期和金额，最后把差异表发到手机。打开原任务卡就能看每位成员的进度，补充要求也在这里回复。[查看完整办事流程](https://wairc.cc/docs/#guild-workflow)

## 操作演示

画面里的角色名和消息仅用于演示。点小图放大，展开分组查看操作细节。

### 一条降温提醒怎样送到手机？

手表开启环境感知，电脑根据收到的信息判断是否需要提醒，手机收到消息。

<p align="center">
  <a href="assets/devices/watch.gif"><img width="32%" src="assets/devices/watch.gif" alt="手表开启环境感知"></a>
  <a href="assets/devices/desktop.gif"><img width="32%" src="assets/devices/desktop.gif" alt="电脑分析变化"></a>
  <a href="assets/devices/phone.gif"><img width="32%" src="assets/devices/phone.gif" alt="手机收到添衣提醒"></a>
</p>

[手表采集设置](https://wairc.cc/docs/#watch-sensors)　·　[感知、记忆与知识库](https://wairc.cc/docs/#desktop-context-details)　·　[消息与投递](https://wairc.cc/docs/#device-messages)

<details>
<summary><strong>角色与语音</strong>　切换角色、按住说话、查看回复</summary>

[![选择对话角色后按住说话，松开查看转写与回复。](assets/voice/voice.webp)](https://wairc.cc/docs/#conversation)

<p align="center">
  <a href="assets/voice/switch-role.webp"><img width="32%" src="assets/voice/switch-role.webp" alt="点头像切换角色"></a>
  <a href="assets/voice/hold-talk.webp"><img width="32%" src="assets/voice/hold-talk.webp" alt="按住说话，输入栏显示正在听"></a>
  <a href="assets/voice/reply.webp"><img width="32%" src="assets/voice/reply.webp" alt="松开查看语音转写和当前角色的回复"></a>
</p>

[切换与通话](https://wairc.cc/docs/#conversation)　·　[声音设置](https://wairc.cc/docs/#device-audio)

</details>

<details>
<summary><strong>边缘与公会</strong>　接收作品、打开模型、查看成员回报</summary>

[![边缘系统交付作品，公会任务卡展示成员进度。](assets/guild/tasks.webp)](https://wairc.cc/docs/#guild-workflow)

<p align="center">
  <a href="assets/guild/receipt.webp"><img width="32%" src="assets/guild/receipt.webp" alt="任务卡收到作品文件"></a>
  <a href="assets/guild/model.webp"><img width="32%" src="assets/guild/model.webp" alt="转动模型查看内部结构"></a>
  <a href="assets/guild/guild.webp"><img width="32%" src="assets/guild/guild.webp" alt="查看公会成员各自的回报"></a>
</p>

[边缘系统与作品](https://wairc.cc/docs/#edge-workflow)　·　[公会委托与验收](https://wairc.cc/docs/#guild-workflow)

</details>

<details>
<summary><strong>梦宙</strong>　人物入场、登船出海、海上观鲸</summary>

[![手机人物入场与电脑海上场景。](assets/dream/dream.webp)](https://wairc.cc/docs/#dream-universe-workflow)

<p align="center">
  <a href="assets/dream/night.webp"><img width="32%" src="assets/dream/night.webp" alt="手机上的夜景和人物入场"></a>
  <a href="assets/dream/boat.webp"><img width="32%" src="assets/dream/boat.webp" alt="从船头看向海面"></a>
  <a href="assets/dream/whale.webp"><img width="32%" src="assets/dream/whale.webp" alt="鲸跃出水面"></a>
</p>

[梦宙与设备](https://wairc.cc/docs/#dream-universe-workflow)　·　[手机场景设置](https://wairc.cc/docs/#phone-dream-settings)

</details>

## 系统全图

[![三端设备、对话角色、任务分派与成果交付的关系图。点图打开交互版。](assets/architecture.svg)](https://wairc.cc/docs/#flow-all)

[打开可缩放全图](https://wairc.cc/docs/#flow-all)　·　[设备连接](https://wairc.cc/docs/#flow-devices)　·　[角色交接](https://wairc.cc/docs/#flow-roles)　·　[媒体与新闻](https://wairc.cc/docs/#flow-media)　·　[工具与技能](https://wairc.cc/docs/#flow-skills)

## 开源计划

**整理完全部项目数据后，我们将公开燃灯的完整源码，包括网关系统。**

目前这里提供安装包和演示。下载应用请使用上方的[设备安装包](#下载燃灯)。[了解网关如何连接设备](https://wairc.cc/docs/#device-gateway)
