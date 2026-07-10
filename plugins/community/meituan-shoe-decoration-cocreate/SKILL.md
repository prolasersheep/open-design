---
name: meituan-shoe-decoration-cocreate
description: 首次只做 poster.hero.3x4 的闭环候选生成，不改全页与其他槽位。
od:
  mode: utility
  scenario: meituan-shoe-decoration-cocreate
---

# 美团鞋服装修协同创作（首闭环）

本插件是 Open Design 原生工作流插件，不实现画布/编辑器，不接触美团后台。
边界：默认只支持 `poster.hero.3x4` 的第一轮闭环，未显式确认不得改其他槽位。

## 一、触发与输入

- 运营在真实首页预览点击或圈选携带稳定 `data-od-id` 的目标槽位。
- 操作上下文要求包括：
  - 选中槽位 `slotId`（优先使用点选元数据）
  - 当前图片素材路径
  - 槽位上下文（父模板、跳转/日期信息、保留区域）
  - 用户自然语言需求（换季/天气/商品指令）

## 二、只读配置文件（每次闭环必须先读）

- `DESIGN.md`
- `design-contract.md`
- `implementation-handoff.md`
- `MEITUAN_RULES.json`
- `NET_SENSE_RUBRIC.json`
- `STORE_TEMPLATE.json`
- `master/template-manifest.json`
- `asset-lineage.json`
- `validation-report.json`

## 三、第一闭环硬约束（强制）

1. 仅处理 `poster.hero.3x4`。
2. 仅修改被选中的槽位范围。
3. 选中范围外不改版、不改图、不改链接。
4. 原始模型产物先写入 `outputs/<run-id>/raw/`，不得覆盖旧素材。
5. 必须经 Imagician 收口：
   - 尺寸：`1200x1600`
   - 比例：3:4
   - 格式：`jpg/jpeg/png`
   - 体积：≤ `2MB`
6. 质量门槛：
   - `MEITUAN_RULES.json` 约束项全部通过（比例、尺寸、格式、文件体积、内部名称、展示日期、跳转与槽位上限）
   - `NET_SENSE_RUBRIC.json` 任一项低于 3 分即淘汰
   - 五项均不低于 3 分但平均分低于 4 分时，只能保留为候选，不能标记为推荐采用版
   - AI 自评不能代替真实的 360px 目视复核或运营确认
   - 生成结束后的默认状态必须是 `pending-visual-review`；不得根据提示词符合度直接写 `passed=true`
   - 每个分项必须写独立可见证据，禁止五项无理由同分
   - 中文主副标题必须逐字可读；字体加载失败、方框字、乱码或过小文字直接淘汰
   - 安全区应来自构图留白；禁止用大面积不透明白色蒙层把主体压灰
7. 缺失最近 14 天内有来源的趋势证据或 24h 天气证据时标注为“未验证候选”。
8. 未通过任一项失败则不更新预览清单；保留原素材。
9. 必须记录实际处理器来源；没有 Imagician MCP 工具调用证据时，不得把本地 Pillow、SIPS 或其他回退写成 Imagician。

## 四、执行流程

### 1. 输入归一化

- 解析用户命令：换季/天气/商品方向。
- 从 `STORE_TEMPLATE.json` 获取 `poster.hero.3x4` 模块定义。
- 从槽位上下文读取需要保留的：
  - 商品/Logo/价格
  - 文字安全区
  - 点击区域与跳转目标

### 2. 候选生成

- 只允许调用 Open Design 媒体层（不直连供应商 API）。
- 根据用户意图选择：
  - 文生图
  - 参考图编辑
  - 局部重绘
- 生成后命名入库：`outputs/<run-id>/raw/<run-id>-poster-3x4-raw.(png|jpg)`。
- 生成模型只负责主体画面；中文营销文案优先由可验证的排版层写入，且必须确认本机 CJK 字体真实加载。字体不可用时中止，不得回退为方框字。

### 3. Design File 图层排版

- 为目标槽位维护固定尺寸 Design File，而不是把文字交给图片模型：主图、商品细节、温度、标题、副标题和利益点分别使用稳定 `data-od-id`。
- 用户点图片时只续改图片层；点标题时只改文案层；整套换季才更新同一活动的全部图层。
- 使用浏览器原生 CJK 字体渲染精确中文，不用大面积不透明蒙层制造安全区。
- 从 Open Design 项目原生路由以目标像素展平位图，保留可编辑 Design File 作为源文件。

### 4. 收口与校验

- 通过 Imagician MCP 做：resize/crop/format/compress。
- Imagician 不负责文字排版或图层合成；它只处理 Design File 展平后的位图。
- 调用后必须在血缘中记录 MCP 工具名或任务证据；调用失败时将工作流标记为不合规并停止采用，不得静默改用临时脚本后继续宣称完成。
- 生成最终件：`outputs/<run-id>/final/<run-id>-poster-3x4-final.jpg`（或 png）。
- 并行生成：
  - `outputs/<run-id>/final/mobile-preview-360.png`（360px 首屏）
  - `outputs/<run-id>/final/side-by-side-review.png`（候选对比视图）
- 向 `validation-report.json.runs` 追加本次记录，并更新 `latestRunId`。记录包含：
  - 模型、提示词、参考图、run-id
  - slotId、store、季节、天气、素材来源
  - 尺寸/比例/格式/体积/日期/跳转/上限校验结果
  - 5 项网感评分与拒绝原因
  - 每项评分的画面证据、实际处理器和工具调用证据
  - 360px 预览中的精确中文可读性结果

### 5. 血缘与可追溯

- 向 `asset-lineage.json.assets` 追加条目：
  - `parentAssetId`
  - `referenceImage`
  - `prompt`
  - `model`
  - `slotId`
  - `store`
  - `season`
  - `weather`
  - `scores`
  - `acceptanceState`

### 6. 人工确认闸口

- 将候选放入“预览候选清单”而非直接覆盖已确认清单。
- Agent 只能先写 `pending-visual-review` 或 `rejected`；只有真实查看 360px 预览、确认无硬拒绝信号后，才可写 `validated`。
- 明确返回：
  - 失败项（若有）
  - 建议修正方向
  - 是否通过技术/网感门槛
- 仅在运营明确确认后才更新正式预览引用。

## 五、禁止项

- 不登录美团后台，不发布，不删除，不覆盖已确认文件。
- 不自动采用候选。
- 不扩展到多槽位。
- 不发散到其他模块的改造。

## 六、首轮产出要求（固定）

- 目标槽位：`poster.hero.3x4`
- 结果目录：
  - `outputs/<run-id>/raw/`
  - `outputs/<run-id>/final/`
- 质量输出：
  - 5 项网感评分
  - 360px 宽手机预览
  - 并排候选图
  - `validation-report.json`
  - `asset-lineage.json`

完成后提示运维/运营选择下一步：

- 采用本候选并更新预览清单
- 仅保留为候选供复测
- 放弃并重跑

## 只读状态机

- `pending`: 已生成 raw，等待收口
- `pending-visual-review`: 技术收口完成，等待真实 360px 目视复核
- `validated`: 规则与网感通过，待运营确认
- `ready_for_preview_adoption`: 运营确认可更新 Open Design 预览；不代表已上传或发布美团后台
- `rejected`: 未通过任一硬门槛
