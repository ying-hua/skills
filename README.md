# Agent Skills

按类别分享的 [Agent Skills](https://agentskills.io/specification)，包含指令、脚本和参考文档，
不依赖 Copilot 专用 API 或运行时。

## 视频技能

| Skill | 简介 |
| --- | --- |
| [ae-camera-text-stops](video-skills/ae-camera-text-stops/SKILL.md) | 用 After Effects 原生摄像机制作可编辑的文字演示运镜：停住读字、快速换位，视频和光标连续播放，默认仅横屏；最终 MP4 抽帧核对后直接交付，不再打开编辑器预览。 |
| [science-video-kit](https://github.com/ying-hua/claude-science-video) | 已迁到独立仓库 [claude-science-video](https://github.com/ying-hua/claude-science-video)：程序化制作讲解视频的 Python 工具箱。 |
| [ai-tools-video](video-skills/ai-tools-video/SKILL.md) | 为抖音「AI工具 · 一天一个超实用的网站」系列生成剪映草稿初版和封面：转写配音、看录屏、生成带片头/背景/音效/BGM、快速放大镜头、字幕的剪映草稿，并用 PPT 模板出封面。 |
| [science-video-aesthetics](video-skills/science-video-aesthetics/SKILL.md) | 科普短视频的审美与叙事方法：把知识放进一个有场景、角色、环境生命和声音的活世界里讲，而不是白板式图解；含开场钩子、脚本结构、21 种已验证画风笔法与更多风格灵感、惊艳自检和一个完整范例。与工具无关，可搭配 science-video-kit。 |

## 使用前需提供什么

使用 `ae-camera-text-stops` 做划词或光标演示时，需提供**自己的原始录屏**，能看见实际文字、
鼠标或选区变化。推荐未二次加速、未人为冻结的原片，保留自然停顿；音轨可选。
可给 agent 可访问的本地文件绝对路径，或其工具支持的附件；无须上传到 GitHub、
公开仓库或任何云端，所有媒体分析和处理均在本地完成。

还需说明要聚焦的文字或区域，以及镜头顺序，可用文字描述或示意图。
不必自己填写像素坐标、精确帧号或全部 JSON 字段；agent 应根据真实录屏分析文字、光标和选区时机，
不能按时长等分猜测，再从原片一次性生成连续匀速的本地 MP4，供 `job.media` 使用。

Skill 是工具和说明，**不附带用户素材，不自动录制，也不自动生成划词源片**。
`assets\job.example.json` 只有占位媒体相对路径；单独下载 skill 不会获得视频或直接渲染。
未提供素材时，agent 应先请求源文件或可访问的本地路径，不能声称已构建或交付。
不要把真实录屏、用户 AEP 工程或导出文件放进本仓库。

## 安装与运行环境

类别目录只是仓库组织方式，不保证各 agent 自动发现。安装时，将**整个**
`ae-camera-text-stops` 目录复制或链接到所用 agent 支持的技能位置，不能只复制 `SKILL.md`。
下面是 Windows PowerShell 示例，请将 `<agent-skill-root>` 替换为该 agent 的实际技能根目录；
若目标已存在，先自行检查和备份，不覆盖已有安装。

```powershell
git clone https://github.com/ying-hua/skills.git
$skillRoot = "<agent-skill-root>"
$destination = Join-Path $skillRoot "ae-camera-text-stops"
if (Test-Path -LiteralPath $destination) {
    throw "Skill destination already exists; inspect and back it up before installing."
}
New-Item -ItemType Directory -Path $skillRoot -Force | Out-Null
Copy-Item -LiteralPath ".\skills\video-skills\ae-camera-text-stops" -Destination $destination -Recurse
```

**格式通用不等于运行环境通用。** Agent 需支持 Agent Skills（或能读取这些指令），
并获授权执行本地 Python 和 AE 脚本。本技能的工作流面向 Windows/PowerShell，
需要 Adobe After Effects（AE 2025 已验证）、Python 3、`ffmpeg` 和 `ffprobe`。
构建器依赖 AE 内置 H.264 15 Mbps 输出模板，不保证其他 AE 版本提供该模板；
成片检查与抽帧额外需要 `opencv-python-headless`（安装时包含 `numpy` 依赖）。
具体命令、工程保护和检查边界见 [SKILL.md](video-skills/ae-camera-text-stops/SKILL.md)
及 [workflow.md](video-skills/ae-camera-text-stops/references/workflow.md)。

## science-video-kit

已迁到独立仓库：<https://github.com/ying-hua/claude-science-video>。安装方式、运行环境和用法见那里的 README，本仓库不再保留它的副本。


## science-video-aesthetics

纯文档 skill（另附一个范例项目的源码），不需要额外依赖。告诉 agent 一个主题，它会先写"世界设定"
（舞台、概念→实物映射、角色、环境生命、声音景观），再写脚本、选风格、做主视觉关口和交付前自检。
风格按主题选最合适的，可以重复使用。

推荐和 `science-video-kit` 一起安装：前者决定拍什么、怎么讲，后者负责渲染、音频和压制。
范例 `assets/examples/hotelling/` 依赖 Python 3、numpy、scipy、pycairo、Pillow、ffmpeg 和 Windows 字体（华文琥珀、微软雅黑、Rubik），
其他系统需改 `gfx.py` 顶部的字体路径；运行它需要自备一个 `bgm.mp3` 放在项目上一级目录。
