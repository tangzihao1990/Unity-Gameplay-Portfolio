# Unity Gameplay Portfolio · 游戏系统策划作品

唐子浩 / Alan · Unity 2022.3 · Windows x64

[进入 Releases 下载完整试玩包](https://github.com/tangzihao1990/Unity-Gameplay-Portfolio/releases) · [查看音效选型及试听](audio/)

若 Releases 下载暂不可用，可以通过仓库的 Code → Download ZIP 一次下载全部内容，解压后双击 `Assemble-Demos.cmd`。脚本在 `PlayableDemos/` 中还原两个原始 ZIP，并校验 SHA-256；不连接网络、不安装软件。

## 深潮 TideLock (1.1.1)

以深海观测站为背景的第一人称解谜原型。设计钥匙与踏板的状态关系、五舱任务、声音提示、错误恢复及分组存档。

- 下载 `TideLock-1.1.1-Windows-x64.zip`
- 完整解压，运行 `TideLock.exe`。预计首次游玩 10–20 分钟。

## 裂隙之刃 Rift Blade (0.5.1)

动作战斗与首领挑战原型。包括四段普攻、闪避反击、破甲窗口、半血过载、必杀与音效反馈。

- 下载 `RiftBlade-0.5.1-Windows-x64.zip`
- 完整解压，运行 `RiftBlade.exe`。

### 打击音效的选择与取舍

下载 [RiftBlade-Audio-Design.zip](audio/RiftBlade-Audio-Design.zip)，按编号试听。

| 试听文件 | 内容 |
| --- | --- |
| 01-selected-swing.wav | 最终选用的破风声 |
| 02-selected-impact.wav | 最终选用的金属撞击声 |
| 03-combo-AB-old-vs-new.wav | 旧版和新版四连斩 A/B 对比；旧版重建与新版离线混音，峰值对齐 |
| 04-v0.5-live-combat.wav | 0.5 实机录音 |
| 05-v0.5.1-live-combat.wav | 0.5.1 实机录音 |

策划重点是区分空挥与命中、重击和连段的层次，避免配乐遮挡攻击落点。0.5.1 对选中的音色进行裁切、速度和淡出调整，替换 18 条 WAV，并保留此前的版本录音用于对比。

挥砍来源 swosh-34.flac（qubodup / Iwan Gabovitch，文件声明公有领域）。命中来源为提供的 12月20日.mp4 音轨，已确认公开分发权限。更多素材来源、操作与技术说明见包内文件。

游戏策划、选择与迭代需求由本人负责，AI 辅助原型实现和音效处理。发布的文件供试玩和作品评估使用；第三方素材仍遵循各自授权。
