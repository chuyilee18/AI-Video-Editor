# AI Video Editor

自动生成 TikTok 风格短视频。

支持：

- 自动剪辑
- 自动字幕
- 自动配乐
- 自动封面

## 项目结构

```text
AI-Video-Editor/
├── agents/                    # 各专业 Agent 的规则与资源
│   ├── director/              # 素材分析与故事线规划
│   ├── editor/                # 镜头编排、节奏和转场
│   ├── subtitle/              # 字幕识别、校对与排版
│   ├── music/                 # 配乐选择与节奏匹配
│   ├── cover/                 # 封面画面与文案规划
│   └── qa/                    # 导出前质量检查
│       ├── prompts/           # Agent 提示词
│       ├── configs/           # Agent 配置
│       └── templates/         # Agent 输出模板
├── videos/
│   ├── raw/                   # 原始素材（禁止覆盖）
│   ├── selected/              # 已筛选素材
│   └── exported/              # 视频导出文件
├── assets/                    # 音乐、字体、Logo 等资源
├── prompts/                   # 项目级通用提示词
├── scripts/                   # 自动化处理脚本
├── config/                    # 项目级配置
├── output/
│   ├── analysis/              # 素材分析结果
│   ├── subtitles/             # 字幕文件
│   ├── timeline/              # 剪辑时间线
│   ├── logs/                  # 流程运行日志
│   ├── drafts/                # 视频草稿
│   └── final/                 # 审核通过的最终视频
└── docs/                      # 工作流和项目文档
```

每个 `agents/<name>/` 目录均包含职责说明 `README.md`，以及独立的
`prompts/`、`configs/` 和 `templates/` 子目录。

## 输入与输出

- 将原始视频素材放入 `videos/raw/`。项目不会修改、覆盖或删除该目录中的文件。
- 素材分析、时间线、字幕、草稿和运行日志分别输出到 `output/analysis/`、
  `output/timeline/`、`output/subtitles/`、`output/drafts/` 和 `output/logs/`。
- 通过检查、可以发布的视频输出到 `output/final/`。
- 默认导出规格为 1080 × 1920、9:16、30 fps、H.264 视频、AAC 音频和 MP4 格式。
- 同名文件不得静默覆盖；请使用日期和递增版本号区分不同产物。

完整目录用途、命名规则、支持格式及原始素材保护规则，请参阅
[`docs/io-specification.md`](docs/io-specification.md)。

系统模块和数据流见 [`docs/architecture.md`](docs/architecture.md)。项目执行规则、任务路线、
风格约定和长期默认值分别记录在 `AGENTS.md`、`TASKS.md`、`STYLE_GUIDE.md` 和 `MEMORY.md`。
