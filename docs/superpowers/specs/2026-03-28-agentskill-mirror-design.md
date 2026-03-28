# findskill.top 镜像 agentskill.sh 设计文档

日期：2026-03-28

## 1. 背景

当前站点是一个静态 skills 目录站，核心能力是收录、筛选、展示技能卡片。目标不是在现有页面上做小修，而是把站点整体改造成接近 `agentskill.sh` 的 marketplace 形态：

- 首页是“可发现、可判断、可安装”的技能市场
- 技能详情页以 `Source / Quality / Security` 三 tab 为核心
- `Install / Codex / Creators / Skillsets / Reviews / Submit` 都按原站页面骨架重做
- 品牌保留为 `findskill.top`
- 中英双语并重，保留中英两套路由输出

本轮用户明确接受“近似镜像规格”路线，允许整体重做，不受当前站点结构约束。

## 2. 已确认的固定决策

- 视觉和交互都要高度对齐 `agentskill.sh`
- 站点定位从“技能目录”升级为“技能市场 + 安装入口 + 评分/信任体系”
- 允许按目标形态重构，不要求兼容现有首页布局
- 保留现有品牌，不替换成 `agentskill.sh`
- 中英双语同等重要
- 平台安装入口需要保留，但首期允许部分动作为占位
- 评分体系必须规则化呈现，不只是文案标签

## 3. 目标信息架构

### 3.1 顶层导航

顶栏结构对齐原站：

- 品牌
- 全局搜索
- `Install`
- `Readme`
- `Browse`
- 主题切换
- `Sign in`

`Browse` 下承接：

- `Skills`
- `Skillsets`
- `Creators`
- `Reviews`
- 平台落地页入口

### 3.2 目标路由

主路由树按镜像方案定义为：

- `/`：首页 + 主技能流
- `/@owner/skill-name`：技能详情 `Source`
- `/@owner/skill-name/quality`：技能详情 `Quality`
- `/@owner/skill-name/security`：技能详情 `Security`
- `/install`
- `/readme`
- `/quality`
- `/security`
- `/skillsets`
- `/creators`
- `/reviews`
- `/submit`
- `/claude-code`
- `/codex`
- `/cursor`
- 其他平台页按同样规则扩展

现有站点中的 `/for/claude-code`、`/for/codex`、`/for/cursor` 不再作为主路由；实现时应迁移到根级平台路由，并保留旧地址跳转。

### 3.3 双语策略

- 中文继续作为默认站点输出
- 英文保留在 `/en/*`
- 中文与英文必须共享相同 IA、页面顺序、组件密度、评分呈现方式
- 详情页、平台页、列表页都需要中英对等页面，不允许只翻译首页

## 4. 全局外壳

全站统一沿用原站的高密度暗色 marketplace shell：

- 顶栏高度较低，搜索框居中占主要空间
- 导航是工具型，不做大面积 marketing hero 导航
- 页面背景偏暗，卡片层级依赖细边框、轻阴影、弱对比色块
- Footer 采用多列链接区，而不是简化页脚

Footer 信息架构对齐原站，至少覆盖：

- `How To`: Install, Readme, Submit, Quality, Security, Blog, Docs
- `Browse`: Skills, Agents/Plugins（如保留）, Skillsets, Creators, Reviews
- `Platforms`: Claude Code, Codex, Cursor 等
- `Company / Community`: About、GitHub、Twitter/X、RSS 等

## 5. 首页与主列表

## 5.1 首页模块顺序

首页模块顺序固定为：

1. 顶栏
2. Hero
3. 三块分类区：
   - `Skills by Role`
   - `Skillsets`
   - `Skills by Platform`
4. 中部推广/说明卡
5. 产品导航行
6. `Top / Trending / Hot / Latest`
7. 主技能列表
8. Footer

## 5.2 Grid / List 双模式

这是首页最关键的联动规则，已被用户明确确认：

- `Grid view`
  - 上方三块分类区为三列并排
  - 每一列内部是垂直列表
  - 下方 skills 列表为一行三卡
- `List view`
  - 上方三块分类区改为一行一块
  - 下方 skills 列表改为一行一卡

切换视图时，顶部三块分类区和底部 skills 列表必须同步切换，不能只切一个区域。

## 5.3 首页卡片要求

技能卡片对齐原站：

- 标题 + owner
- 简短描述
- 平台 / 标签
- 评分信息
- `Quality` 与 `Security` 必须是并列 badge，不是单一总分

首页不是纯筛选器页面，而是 marketplace feed，因此必须保留：

- 趋势排序 tabs
- 平台和角色心智入口
- 信任信号前置展示

## 6. 技能详情页与信任体系

## 6.1 详情页总结构

详情页采用两栏布局：

- 左栏：标题、描述、安装区、tab 导航、tab 内容
- 右栏：安装快捷卡、GitHub Stars、评分、标签、仓库信息等固定元信息

安装区顺序固定：

1. `Install this skill`
2. `/learn @owner/skill-name`
3. `secured` 标识
4. `Copy install prompt for AI agents`
5. `Download skill`

## 6.2 三个 tab

详情页头部下方必须直接出现三 tab：

- `Source`
- `Quality`
- `Security`

其中：

- `Quality` tab 带质量分 badge，例如 `83`
- `Security` tab 带安全分 badge，例如 `25`
- tab 是详情页主导航，不是附属卡片
- 推荐用真实路由切换，而不是仅本地状态切换：
  - `/@owner/skill-name`
  - `/@owner/skill-name/quality`
  - `/@owner/skill-name/security`

## 6.3 Source tab

`Source` 页签内容对齐原站：

- 文件树 / 文件列表
- `SKILL.md` 等文件项
- Comments 区
- 右侧保留安装、评分、仓库、标签、rate、add to skillset 等元信息

`Source` tab 的重点是“来源可见”，不是 README 长文页。

## 6.4 Quality tab

`Quality` 页签内容固定包含：

- 顶部质量分摘要卡
- 总分文案，例如 `83/100`
- Reviewed 日期
- 维度分解：
  - `Discovery`
  - `Implementation`
  - `Structure`
  - `Expertise`
- `Structural Checks`
- `Design Pattern`
- 底部 `Reviewed on ... / How scoring works`

呈现方式应接近原站的评分解释卡，而不是自制 dashboard。

## 6.5 Security tab

`Security` 页签内容固定包含：

- 顶部安全分摘要卡
- 审计日期
- 风险总数与严重等级汇总
- `Categories Tested`
- `Security Issues`
- 每个 issue 包含：
  - severity
  - 分类名
  - 行号
  - 说明
  - 代码片段 / 源片段

安全内容要像审计报告，不像普通提醒列表。

## 6.6 全站质量 / 安全页面

除详情页 tab 外，保留全站级 `/quality` 与 `/security` 页面。它们承担聚合浏览作用：

- 排行
- 分布
- 说明评分方法
- 支持按得分发现高质量或高风险技能

这两页未单独做第二轮视觉确认，但必须保留在 IA 中，并沿用原站 aggregate dashboard 语义。

## 7. 其他页面族

## 7.1 Install

`/install` 必须是窄栏文档页，不是大 marketing landing page。

页面顺序：

1. 标题：`Teach your agent anything with /learn`
2. 中部插图/视觉说明
3. `/learn` 使用说明
4. 示例命令块
5. `Why Use the /learn Command?`
6. `How to Install the /learn Command`
7. 平台网格
8. 当前平台的安装方案内容

## 7.2 平台落地页

如 `/codex`、`/claude-code`、`/cursor`，都采用窄栏文档页结构。

共同模式：

- 平台 icon + 标题
- 顶部 install card，强调 `Install any skill with /learn`
- `Install the /learn Command`
- `Manual Installation`
- 平台如何使用 skills
- `Popular <platform> Skills` 或类似列表

平台页是 install 页的垂直化版本，不需要自创全新结构。

## 7.3 Creators

`/creators` 不是作者列表页，而是“创作者发布入口 / 价值页”。

页面顺序：

1. 居中 hero
2. `Connect GitHub` / `Explore the dashboard`
3. `Why publish on agentskill.sh`
4. 逐条价值说明
5. 指标示例卡
6. `For teams and companies`
7. `How it works`
8. `Instant sync with webhooks`
9. 底部 CTA

视觉上比 install 页更居中，但仍保持克制的文档型排版。

## 7.4 Skillsets

`/skillsets` 是列表页，不是营销页。

页面结构：

- 顶部标题与副标题
- `Create a Skillset` 按钮
- 搜索框
- `Community Skillsets`
- 三列卡片网格

单个 skillset 卡片包含：

- owner
- skillset 名称
- 描述
- skills 数量
- `Quality` 分数
- `Security` 分数

## 7.5 Reviews

`/reviews` 是时间流列表页。

每条 review 为两段式结构：

- 左侧：评论者头像、昵称、星级、时间、评论内容
- 右侧：被评论 skill 的小卡片

被评论 skill 卡片需展示：

- owner / skill 名
- 简述
- rating / review count
- security badge

## 7.6 Submit

`/submit` 是导入页，不是投稿页。

页面结构：

- 顶部标题与一句说明
- `GitHub Repository / Direct URL` segmented control
- 仓库或 URL 输入框
- `Analyze & Import`
- `Is this your skill?`
- ownership 说明
- `Keep it in sync`
- webhook URL 与说明

这个页面必须偏工具化和表单化，不能做成宣传页。

## 8. 交互与状态规则

### 8.1 搜索

- 顶栏全局搜索保留 `⌘K` 心智
- 首页、skillsets 页允许局部搜索框
- 搜索结果样式需与主列表一致

### 8.2 视图与排序

- 首页支持 `Grid view / List view`
- 排序 tabs 至少支持 `Top / Trending / Hot / Latest`
- 首页视图切换建议持久化到本地存储

### 8.3 评分 badge

- `Quality` 和 `Security` 分开显示
- 列表卡、skillset 卡、详情 tab、review 侧卡统一使用同一套 badge 语义
- 颜色与原站一致：高分偏绿，普通偏黄，风险偏红

### 8.4 可占位的动作

首期可以保留入口占位的动作：

- `Sign in`
- `Connect GitHub`
- `Analyze & Import`
- `Add to skillset`
- 评分提交

但这些入口的按钮、页面位置、表单壳子、提示语必须存在，不能省略。

## 9. 实施边界

本设计文档定义的是“目标站点外观和 IA”，不是要求首个提交一次性做完所有真实后端能力。

首个实施阶段可以接受：

- 页面和路由先完整重建
- 评分与安全分先使用已有数据或静态生成
- 账号、导入、评论、真实安装更新等行为先做占位
- 平台页先静态输出

但以下内容不能弱化：

- 页面层级
- Grid/List 联动
- 详情页三 tab 结构
- `Quality / Security` 作为核心信任信号的视觉位置
- 其余页面族的页面类型和排版骨架

## 10. 与现有仓库的关系

当前仓库现有输出仍以静态站生成为主。为了贴近目标站点，允许做以下结构调整：

- 重做首页和详情模板
- 新增根级平台路由
- 补齐 `install / creators / skillsets / reviews / submit / quality / security`
- 保留中英两套路由生成
- 对旧 `for/*` 页面做迁移或跳转

这次改造应以目标体验优先，不以复用旧模板为第一原则。

## 11. 验收标准

当以下条件同时满足时，视为设计达标：

- 首页在视觉密度、模块顺序、视图切换逻辑上与 `agentskill.sh` 同类
- 详情页采用 `Source / Quality / Security` 三 tab，而非分离 dashboard
- Skillsets / Reviews / Submit / Install / Codex / Creators 的页面类型与原站一致
- 全站从“目录站”升级为“marketplace + trust + install”心智
- 品牌仍为 `findskill.top`
- 中英页面结构对等

## 12. 已确认的视觉参考

本轮用户已确认以下草图方向：

- 首页与主列表：[brainstorm-homepage-mirror.html](../../../brainstorm-homepage-mirror.html)
- 详情页与信任 tab：[brainstorm-detail-trust.html](../../../brainstorm-detail-trust.html)
- 其余页面族：[brainstorm-growth-pages.html](../../../brainstorm-growth-pages.html)

这些草图不是最终代码，但可作为实现阶段的结构基线。
