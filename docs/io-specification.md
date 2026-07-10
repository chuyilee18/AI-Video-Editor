# 输入与输出规范

本文档定义 AI Video Editor 的素材输入、中间产物和最终视频输出约定。所有自动化脚本和 Agent 都应遵守本规范。

## 输入目录

### `videos/raw/`

- 存放未经处理的原始视频素材。
- 原始素材是只读输入，不得由脚本或 Agent 修改、重命名、移动或删除。
- 需要加工素材时，应读取原文件并把新产物写入相应的 `output/` 子目录。
- 空目录使用 `.gitkeep` 保留；实际媒体文件不应提交到 Git。

## 输出目录

### 中间输出

| 目录 | 用途 |
| --- | --- |
| `output/analysis/` | 素材分析结果，例如镜头信息、标签、评分和剪辑建议 |
| `output/timeline/` | 剪辑时间线、镜头清单和时间轴交换文件 |
| `output/subtitles/` | 字幕识别、校对和导出的字幕文件 |
| `output/drafts/` | 尚未通过验收的视频草稿 |
| `output/logs/` | 脚本运行、错误和质量检查日志 |

### 最终输出

`output/final/` 只存放已经通过检查、可用于发布的最终视频。中间产物和未审核草稿不得放入该目录。

## 文件命名规则

统一使用以下格式：

```text
<project>_<content>_<stage>_<YYYYMMDD>_v<NN>.<extension>
```

规则如下：

- 使用小写英文字母、数字和下划线，不使用空格。
- `<project>` 表示项目或系列名称。
- `<content>` 简要描述内容主题。
- `<stage>` 使用 `analysis`、`timeline`、`subtitle`、`draft` 或 `final`。
- 日期使用 `YYYYMMDD` 格式。
- 版本号从 `v01` 开始递增，禁止用覆盖旧文件的方式更新版本。

示例：

```text
travel_tokyo_analysis_20260710_v01.json
travel_tokyo_subtitle_20260710_v02.srt
travel_tokyo_final_20260710_v03.mp4
```

## 支持的视频格式

输入视频支持以下常用格式：

- MP4（`.mp4`，推荐）
- QuickTime（`.mov`）
- Matroska（`.mkv`）
- WebM（`.webm`）
- AVI（`.avi`）
- MPEG Transport Stream（`.m4v`、`.mts`、`.m2ts`）

能否正确读取仍取决于本机 FFmpeg 是否包含对应的解码器。输出统一使用 MP4。

## 默认导出参数

| 参数 | 默认值 |
| --- | --- |
| 宽度 | 1080 px |
| 高度 | 1920 px |
| 画面比例 | 9:16 |
| 帧率 | 30 fps |
| 视频编码 | H.264 |
| 音频编码 | AAC |
| 封装格式 | MP4 |

以上默认值来自 `config/settings.json`。如任务需要不同参数，应通过任务配置显式覆盖，不应直接改写原始素材。

## 原始素材保护规则

1. 严禁修改、覆盖、移动、重命名或删除 `videos/raw/` 中的文件。
2. 严禁将任何输出路径设置为 `videos/raw/`。
3. 所有派生文件必须写入 `output/` 下对应目录。
4. 同名输出已存在时，应递增版本号或停止并报告冲突，不得静默覆盖。
5. 执行任何批量处理前，应验证输入路径与输出路径不是同一位置。
