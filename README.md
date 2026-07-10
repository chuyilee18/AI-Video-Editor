# AI-Video-Editor# AI Video Editor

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
