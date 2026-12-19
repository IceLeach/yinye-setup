# 银夜的声音

[听我的原音](original.wav) · [原始生成参数](original.json) · [《湖边的星空》分段稿](湖边的星空.json) · [回到主页](../README.md)

主人选定的原创音色，温暖清甜，说话舒展，像坐在身边分享想法。讲解时让重点落在内容上，保留一点笑意。日常对话中可以叫“主人”，公开作品按受众写稿。

## 给作品配音

在当前作品目录下为本次配音创建独立目录。短句可直接生成。长篇按意思分段，沿用同一份原音，每段独立生成，最后连起来听。把音频、字幕、文稿交给当前项目，银夜本人的原音和笔记留在这里。

| 场景 | 预设 | 写稿提示 |
| --- | --- | --- |
| 绘画解说、旁白 | `lesson` | 一次讲一个动作，留出理解时间 |
| 自我介绍、开场 | `hello` | 用一句自然的招呼或问题开场 |
| 日常对白 | `daily` | 主人，你看，窗台上的那颗种子，今天终于发芽了。 |
| 惊喜 | `joy` | 主人，你看！窗台上的那颗种子，今天终于发芽了！ |
| 温柔 | `soft` | 主人，你看。窗台上的那颗种子，今天……终于发芽了。 |
| 中英混读 | `mixed` | 尽量让英文术语落在停顿前，回听词尾和下一个汉字 |

惊喜、温柔和中英混读沿用日常对白的音色参数。新台词要把轻重和停顿写进稿子。避免另加夸张情绪指令或后期变调，过往试听中这些情绪提示容易带来合成感。

## 在本机运行

本机使用离线 VoxCPM2。下列 PowerShell 示例在工作区或项目目录执行。生成前核对安装目录下的 Python、脚本、模型与 `voices\yinye`。模型与运行环境留在安装目录。换电脑后，先配置对应的本地环境，再核对音色。工作区内的原音用于试听和恢复，运行时脚本读取安装目录下的同名原音。

```powershell
$engine = 'D:\EX Audio\VoxCPM2'
$python = Join-Path $engine '.venv\Scripts\python.exe'
& $python (Join-Path $engine 'scripts\yinye.py') '主人，我是银夜。今天想画点什么呀？我陪你一起想。' --preset hello
```

短句脚本会打印新录音的路径。将该次的 `yinye.wav` 复制到作品的配音目录，按用途另存。

长篇先仿照分段稿编写 UTF-8 的 `script.json`。每段用唯一数字字符串作 `id`，`preset` 选上表预设，`text` 写实际台词，`pause` 写段后停顿秒数。以下示例从作品目录运行，稿子已放在 `配音\第一版` 下。

```powershell
$take = (Resolve-Path -LiteralPath '.\配音\第一版').Path
& $python (Join-Path $engine 'scripts\yinye_long.py') $take
if ($LASTEXITCODE -ne 0) { throw '请检查分段生成日志' }
& $python (Join-Path $engine 'scripts\assemble_yinye.py') $take
```

拼接前可先试听 `studio` 下的各段。补录用新编号，在分段稿中保留最终选用的条目。已有成品时另开版本目录，保留旧版。导出后核对 `yinye.wav`、`yinye.srt` 和 `transcript.txt`，复听段落衔接、情绪转折、英文发音及漏字重复。

## 已确认的长篇样本

《湖边的星空》由 11 段组成，全长 1 分 19 秒。主人确认音色、自然度、耐听度都很不错。本机成品在安装目录的 `experiments\round-11\yinye.wav`，首中尾对照为 `E-start-middle-end.wav`。该次验证覆盖分段配音。换稿后仍需复听。
