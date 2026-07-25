# 漫剧制作百科实施计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 在仓库中交付一套面向零基础个人创作者的横屏中长篇漫剧制作百科、可复制模板、完整虚构示例和可执行的文档验证工具。

**Architecture:** `README.md` 是读者入口；`MANJU_PRODUCTION_ENCYCLOPEDIA.md` 是连续阅读的主手册；`templates/` 保存可复制的生产文件；`examples/episode-01-demo/` 展示镜头 ID 如何贯穿剧本、分镜和提示词；`references/` 管理可替换的开源和 API 工具。PowerShell 验证脚本检查内部链接、关键章节和 CSV 表头。

**Tech Stack:** Markdown、CSV、Mermaid、PowerShell、Git、GitHub。

---

## 文件结构

| 文件 | 职责 |
|---|---|
| `README.md` | 阅读路径、仓库地图、快速开始和免责声明。 |
| `MANJU_PRODUCTION_ENCYCLOPEDIA.md` | 全流程百科、流程图、提示词方法、分镜类型、工具双路线、质量门禁。 |
| `templates/00-project-bible.md` | 系列项目圣经和资产命名规范。 |
| `templates/01-character-bible.md` | 人物视觉、声音、行为和连续性设定。 |
| `templates/02-episode-outline.md` | 分集大纲、节拍和时长预算。 |
| `templates/03-screenplay.md` | 可拍摄场景剧本与台词时长表。 |
| `templates/04-shot-list.csv` | 可导入表格软件的镜头表。 |
| `templates/prompts/*.md` | 静帧、图生视频、文生视频、配音和字幕提示词。 |
| `templates/checklists/*.md` | 前期、连续性和交付质检表。 |
| `examples/episode-01-demo/*` | 完整虚构首集的剧本、镜头和提示词示例。 |
| `references/open-source-and-api-tools.md` | 工具选择矩阵、许可审查清单和链接。 |
| `scripts/validate-docs.ps1` | 自动检查文档路径、链接、章节和 CSV 表头。 |

## Task 1: 编写仓库入口

**Files:**
- Create: `README.md`

- [ ] **Step 1: 写入读者路径与仓库地图**

在 `README.md` 写明目标读者、推荐阅读顺序、每个目录的职责、如何从模板开始制作 1-3 分钟样片，以及中长篇横屏主线与竖屏适配的关系。

- [ ] **Step 2: 链接检查**

Run: `rg -n '^#|\]\(' README.md`

Expected: 包含仓库标题、快速开始、目录和内部 Markdown 链接。

- [ ] **Step 3: 提交入口文档**

Run: `git add README.md; git commit -m "docs: add encyclopedia entrypoint"`

Expected: Git 创建只包含 `README.md` 的提交。

## Task 2: 编写全流程主手册

**Files:**
- Create: `MANJU_PRODUCTION_ENCYCLOPEDIA.md`

- [ ] **Step 1: 写入章节骨架**

章节依次为：总览与术语、设备/API 决策、项目圣经、故事与剧本、人物美术设定、分镜体系、动态分镜、提示词方法、图像和视频生成、声音字幕、剪辑交付、跨集管理、预算与排期、质量与授权、常见故障、竖屏适配。

- [ ] **Step 2: 写入每章的生产操作**

每章必须包含输入、输出、本地路线、API 路线、人工决策点、至少一个提示词或表格引用、质量门禁和失败修复。加入 Mermaid 总流程图、角色资产流和镜头状态流。

- [ ] **Step 3: 章节完整性检查**

Run: `rg -n '^## ' MANJU_PRODUCTION_ENCYCLOPEDIA.md`

Expected: 所有 16 个章节均可被列出。

- [ ] **Step 4: 提交主手册**

Run: `git add MANJU_PRODUCTION_ENCYCLOPEDIA.md; git commit -m "docs: add production encyclopedia"`

Expected: Git 创建只包含主手册的提交。

## Task 3: 编写项目前期模板

**Files:**
- Create: `templates/00-project-bible.md`
- Create: `templates/01-character-bible.md`
- Create: `templates/02-episode-outline.md`
- Create: `templates/03-screenplay.md`

- [ ] **Step 1: 写入项目圣经模板并提交**

模板包含受众、类型、母题、集数、时长、画幅、风格规则、资产 ID、版本、发布限制和授权日志。

Run: `git add templates/00-project-bible.md; git commit -m "docs: add project bible template"`

- [ ] **Step 2: 写入人物设定模板并提交**

模板包含外观锚点、服装状态、表情、动作习惯、人物弧、关系、声线、禁用变化、参考图和镜头连续性记录。

Run: `git add templates/01-character-bible.md; git commit -m "docs: add character bible template"`

- [ ] **Step 3: 写入分集大纲模板并提交**

模板包含冷开场、节拍、转折、悬念、场景、时长、资产需求和跨集钩子。

Run: `git add templates/02-episode-outline.md; git commit -m "docs: add episode outline template"`

- [ ] **Step 4: 写入剧本模板并提交**

模板包含场景标题、画面动作、对白、音效、画外信息、预计时长、镜头 ID 和审校栏。

Run: `git add templates/03-screenplay.md; git commit -m "docs: add screenplay template"`

## Task 4: 编写镜头与提示词模板

**Files:**
- Create: `templates/04-shot-list.csv`
- Create: `templates/prompts/still-image.md`
- Create: `templates/prompts/image-to-video.md`
- Create: `templates/prompts/text-to-video.md`
- Create: `templates/prompts/voice.md`
- Create: `templates/prompts/subtitle.md`

- [ ] **Step 1: 写入镜头表 CSV 并提交**

CSV 必须含 `episode_id,scene_id,shot_id,duration_sec,frame,angle,camera_move,action,dialogue,asset_ids,keyframe,prompt_file,status,selected_take,notes` 表头和一行注释性样例数据。

Run: `git add templates/04-shot-list.csv; git commit -m "docs: add shot list template"`

- [ ] **Step 2: 逐个写入图像与视频提示词模板并提交**

静帧模板固定划分风格、主体锚点、构图、光线、动作、约束和负向提示；图生视频模板只描述单一动作与镜头运动；文生视频模板包含时长和物理连续性限制。

按如下顺序执行独立检查与提交：

Run: `rg -n '^#|^##|\[.*\]' templates/prompts/still-image.md; git add templates/prompts/still-image.md; git commit -m "docs: add still image prompt template"`

Run: `rg -n '^#|^##|\[.*\]' templates/prompts/image-to-video.md; git add templates/prompts/image-to-video.md; git commit -m "docs: add image to video prompt template"`

Run: `rg -n '^#|^##|\[.*\]' templates/prompts/text-to-video.md; git add templates/prompts/text-to-video.md; git commit -m "docs: add text to video prompt template"`

- [ ] **Step 3: 逐个写入声音与字幕模板并提交**

配音模板覆盖音色授权、情绪、语速、停顿和输出命名；字幕模板覆盖转写、词级对齐、换行、ASS 样式和人工校对。

按如下顺序执行独立检查与提交：

Run: `rg -n '^#|^##|\[.*\]' templates/prompts/voice.md; git add templates/prompts/voice.md; git commit -m "docs: add voice prompt template"`

Run: `rg -n '^#|^##|\[.*\]' templates/prompts/subtitle.md; git add templates/prompts/subtitle.md; git commit -m "docs: add subtitle prompt template"`

## Task 5: 编写质量门禁模板

**Files:**
- Create: `templates/checklists/preproduction.md`
- Create: `templates/checklists/continuity.md`
- Create: `templates/checklists/delivery.md`

- [ ] **Step 1: 编写前期检查表并提交**

检查剧本锁定、分镜、样片、资产授权、设备、备份和预算。

Run: `git add templates/checklists/preproduction.md; git commit -m "docs: add preproduction checklist"`

- [ ] **Step 2: 编写连续性检查表并提交**

检查人物锚点、服装、道具、时间线、画幅、镜头方向、声音和版本关联。

Run: `git add templates/checklists/continuity.md; git commit -m "docs: add continuity checklist"`

- [ ] **Step 3: 编写交付检查表并提交**

检查分辨率、帧率、响度、字幕、安全区、封面、归档和平台授权。

Run: `git add templates/checklists/delivery.md; git commit -m "docs: add delivery checklist"`

## Task 6: 编写完整虚构首集示例

**Files:**
- Create: `examples/episode-01-demo/README.md`
- Create: `examples/episode-01-demo/screenplay.md`
- Create: `examples/episode-01-demo/shot-list.csv`
- Create: `examples/episode-01-demo/prompt-pack.md`

- [ ] **Step 1: 写入示例说明并提交**

说明该示例为虚构横屏古风悬疑漫剧，明确每个文件如何通过 `EP01_SCxx_SHxx` 镜头 ID 相互关联。

Run: `git add examples/episode-01-demo/README.md; git commit -m "docs: add episode demo overview"`

- [ ] **Step 2: 写入剧本与镜头表并分别提交**

剧本需要 3 个场景、约 90 秒、清晰的冲突和悬念；镜头表需要与剧本镜头 ID 一一对应，并标注景别、动作、时长、资产和状态。

Run: `git add examples/episode-01-demo/screenplay.md; git commit -m "docs: add episode demo screenplay"`

Run: `git add examples/episode-01-demo/shot-list.csv; git commit -m "docs: add episode demo shot list"`

- [ ] **Step 3: 写入提示词包并提交**

为至少三个镜头提供静帧、图生视频、配音和字幕操作提示，引用同一角色锚点和资产 ID。

Run: `git add examples/episode-01-demo/prompt-pack.md; git commit -m "docs: add episode demo prompt pack"`

## Task 7: 编写工具参考与验证脚本

**Files:**
- Create: `references/open-source-and-api-tools.md`
- Create: `scripts/validate-docs.ps1`

- [ ] **Step 1: 写入工具矩阵并提交**

列出本地与 API 选项：LLM、ComfyUI、Wan2.1、图像模型、TTS、ASR、剪辑和转码。每项写明适用工序、运行模式、优点、限制、成本/显存提醒、许可或服务条款检查点和官方链接。

Run: `git add references/open-source-and-api-tools.md; git commit -m "docs: add tool reference matrix"`

- [ ] **Step 2: 编写验证脚本并提交**

脚本需递归读取 Markdown，验证相对 Markdown 链接目标存在、主手册有 16 个预期章节、两个 CSV 均含完整表头，并以非零退出码报告错误。

Run: `git add scripts/validate-docs.ps1; git commit -m "chore: add documentation validator"`

- [ ] **Step 3: 运行全量验证**

Run: `powershell -ExecutionPolicy Bypass -File scripts/validate-docs.ps1`

Expected: 输出所有通过的检查，进程退出码为 0。

## Task 8: 最终仓库审查与发布

**Files:**
- Modify: `README.md`

- [ ] **Step 1: 补齐最终文档计数和导航**

根据实际文件添加模板、示例和参考资料的精确链接，不添加尚不存在的链接。

- [ ] **Step 2: 运行格式、链接、CSV 和 Git 审查**

Run: `git diff --check; powershell -ExecutionPolicy Bypass -File scripts/validate-docs.ps1; git status --short`

Expected: 无空白错误，验证脚本退出码 0，工作树只显示本任务的最后 README 修改。

- [ ] **Step 3: 提交最终导航并推送**

Run: `git add README.md; git commit -m "docs: finalize encyclopedia navigation"`

Run: `git push origin codex/manju-production-encyclopedia`

Expected: 所有逐文件提交与最终导航提交推送到用户指定仓库。

## 计划自检

- 规格中的主手册、模板、示例、工具参考、链接和 CSV 验证均有对应任务。
- 每个新文档都设置了独立提交步骤；验证脚本覆盖主手册章节、内部链接和 CSV 表头。
- 计划中没有未定义的文件路径、占位符或未声明的工具。
