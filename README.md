<h1 align="center">CFG预设 For CS2</h1>
<h4 align="center">适用于CS2各场景的CFG预设文件</h3>

<div align="center">

[![stars](https://img.shields.io/github/stars/Purp16/CS2-Config-Presets.svg?style=flat&color=green)](https://github.com/Purp16/CS2-Config-Presets)
[![fork](https://img.shields.io/github/forks/Purp16/CS2-Config-Presets.svg?style=flat&color=critical)](https://github.com/Purp16/CS2-Config-Presets)
![license](https://img.shields.io/badge/license-GPL%203-orange.svg?style=flat)
[![donate](https://img.shields.io/badge/$-donate-ff69b4.svg?style=flat)](https://github.com/Purp16/CS2-Config-Presets#捐赠)
[![translation](https://img.shields.io/badge/$-translation-ff69b4.svg?style=flat&color=blueviolet)](https://github.com/Purp16/CS2-Config-Presets#翻译)
[![release](https://img.shields.io/github/release/Purp16/CS2-Config-Presets.svg?style=flat&color=blue)](https://github.com/Purp16/CS2-Config-Presets/releases)

</div>

## 简介

项目始于 2018 年 8 月，这套 CFG 预设涵盖了几乎所有应用的场景，注释详细：

|       使用场景       |       文件名称        |
| :------------------: | :-------------------: |
|       游戏设置       |      `auto.cfg`       |
|       主准星参数     |    `crosshair.cfg`    |
|     手动投掷长线准星 | `crosshair_throw.cfg` |
|       跑图指令       |    `practice.cfg`     |
|      本地 solo       |      `solo.cfg`       |
|      观看 demo       |      `demo.cfg`       |
|      HLAE 设置       |      `hlae.cfg`       |
|   FFmpeg 录制预设    |     `ffmpeg.cfg`      |
|   帧数基准测试设置   |     [fps-benchmark](https://github.com/Purp16/cs2-fps-benchmark)      |

所有的参数都经过详细的测试，按键位置仔细斟酌，确保每个功能的按键都在它用起来最舒服的位置。适用于对 CS2 指令不太熟悉，想要到手即用，节省时间的玩家，亦或是想要参考他人的代码来丰富自己 CFG 的玩家。

下载这套预设之后，根据使用说明，备份设置、简单修改参数、放在正确的位置、设置启动项后即可享受预设带来的便利，一般整个过程不超过 30 分钟。

## 下载

### Github Release

[Releases](https://github.com/Purp16/CS2-Config-Presets/releases)


### HLAE中文站

https://hlae.site

下载地址: https://api.upup.cool/get/cs2-cfg

### 网盘

- 帧数基准测试：https://purp1e.lanzouu.com/b01lzyyef 密码:1fn4
- CFG预设 For CS2：
- 链接：
  - 夸克网盘：https://pan.quark.cn/s/c15bc8be6b76?pwd=GndW 提取码：GndW
  - 蓝奏云：https://purp1e.lanzouu.com/b01lzyyfg 密码:41wc
- CS2 Reshade整合包：https://purp1e.lanzouu.com/b0ny8cdij 密码:9as4


## 用法

见 [使用文档](https://cfg.upup.cool/v2/)

CS2 CFG 放在游戏目录 `game\csgo\cfg`，如：

```
...steamapps\common\Counter-Strike Global Offensive\game\csgo\cfg
```

### CS2 1.42 与新版 HLAE

- **准星**。主准星、投掷长线准星和 Demo 准星使用新版像素单位。可在常用分辨率下微调 `cl_crosshair_length`、`cl_crosshair_thickness` 和 `cl_crosshair_gap`。投掷长线准星需要手动启用，预设默认使用游戏内置投掷准星。
- **跑图**。`H` 切换弹着点和已投掷道具轨迹，逗号切换画中画预览。单回合购买道具达到上限后，可按反斜杠键补给头甲、投掷物和医疗针。输入 `slot12` 选中医疗针后使用。
- **Demo**。TrueView 在 Demo 与客户端版本匹配时开启。遇到旧 Demo 视角异常时，可输入 `cl_demo_predict 0` 关闭，输入 `cl_demo_predict 1` 恢复默认。`mute` 将预设中列出的音乐分项音量调为 0。录屏预设选好后，`PageUp` 应用对应的帧率与播放倍率。
- **HLAE**。建议使用 2.194.0 或更新版本。`L` 查看玩家信息。单引号键关闭全部 CSTV 玩家语音或恢复全部。按玩家槽位选择语音时，可配置 `tv_listen_voice_indices` 和 `tv_listen_voice_indices_h`，或参考官方脚本。 [HLAE 语音示例](https://github.com/advancedfx/advancedfx/wiki/Source2%3Amirv_pov#example)
- **FFmpeg**。需要 HLAE 2.193.0 或更新版本。MP4 使用 `video.mp4`，ProRes 使用 `video.mov`，按 take 和通道分别保存。若要重载录制预设，可停止录制后先运行 `allclear`，再执行 `exec ffmpeg.cfg`。 [HLAE 录制路径](https://github.com/advancedfx/advancedfx/wiki/HLAE-recording-path-reference)

## 翻译

如果你想参与翻译工作，将预设翻译为其他语言，请提交 PR，或在[issues](https://github.com/Purp16/CS2-Config-Presets/issues)中提出。

## 捐赠

捐赠请备注昵称和`CFG捐赠`以便区分：

- 支付宝：

<img src="./img/支付宝.png" alt="Alipay" style="zoom: 80%;" />

- 微信：

<img src="./img/微信.png" alt="Wechat" style="zoom:80%;" />
