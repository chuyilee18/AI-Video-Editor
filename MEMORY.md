# 项目长期约定

- 原始素材目录：`videos/raw/`，任何脚本或 Agent 都不得修改、移动、重命名或删除其中的文件。
- 默认成片：1080 × 1920、9:16、30 fps、H.264 视频、AAC 音频、MP4 封装。
- 中间产物分别写入 `output/analysis/`、`output/timeline/`、`output/subtitles/`、`output/drafts/` 和 `output/logs/`。
- 只有审核通过的成片可以进入 `output/final/`。
- 输出文件使用小写英文、数字、下划线、日期和递增版本号；不得静默覆盖同名文件。
- 配置以 `config/settings.json` 和 `config/workflow.yaml` 为准；输入输出细则见 `docs/io-specification.md`。
- 不提交密钥、隐私素材、原始视频或生成的视频文件。

## 长期开发原则

1. **单一职责**：每个 Agent 和模块只负责一类任务，通过明确的数据契约协作。
2. **固定输入输出**：所有阶段使用 `docs/io-specification.md` 和配置文件规定的路径，不临时散落产物。
3. **禁止覆盖原始素材**：`videos/raw/` 永远只读，任何派生结果都写入其他目录。
4. **重要修改通过 Git 提交**：先检查改动，再用含义明确的提交记录保存重要变更；未经用户确认不擅自提交。
5. **先稳定后扩展**：先让 V1 流程稳定、可恢复、可验证，再增加平台、Agent 或高级效果。
