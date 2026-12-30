# AI Film Workflow Skills

**11 个给 Codex 用的中文影视制作 Skill**，覆盖选材、剧本盲读、分镜、生成、剪辑和交接。每个都能单独使用。

比如一场戏里，观众提前从玻璃反光看见了本该最后出现的人。你可以用 `film-cinematography` 改机位，用 `film-review` 判断现有素材能否救回来，再用 `film-production` 只预算需要补拍的部分。

[快速试用](#快速试用) · [安装](#安装) · [选一个技能](#选一个技能) · [完整示例](examples/last-bus.md) · [常见问题](#常见问题)

## 快速试用

不用账号接入或视频素材。下载本仓库，在 Codex 中打开解压后的目录，复制下面这段话。

```text
请阅读 skills/film-director/SKILL.md，按其中方法为下面这场戏拆分镜。
末班车即将关门。女孩站在车内，看见车外的父亲向她挥手。
她笑着挥回去。车开了，父亲才摊开手，掌心是她落下的钥匙。
全场 12 秒，横屏，无对白。给出每镜起止、动作和声音。
最后两秒才让观众认出钥匙。只给方案，不生成视频。
```

检查结果时看三点。各镜时长相加是否为 12 秒？前面有没有反光或钥匙声泄题？最后一镜能不能看清钥匙在谁手里？

继续看 [《末班车》从分镜到审片](examples/last-bus.md)，包含示范输出、追问和返修判断。

## 安装

### 让 Codex 帮你安装

在自己的影视项目里给 Codex 发这句话。也可以把“全部 11 个”改为技能名。

```text
请从 https://github.com/xuefuzbn/AI-Film-Workflow-Skills 获取 skills 目录下全部 11 个技能，
逐个放进当前项目的 .agents/skills/。已有同名目录先跳过并列出来。
检查每个技能目录下都有 SKILL.md。不要改动剧本、素材或其他配置。
```

### 手动安装

1. 点击本页上方 **Code → Download ZIP**，解压后打开 `skills`。
2. 把需要的 `film-*` 文件夹复制到你的项目根目录下的 `.agents/skills/`。目录不存在时创建。已有同名技能时先比对。
3. 在该项目新开 Codex 会话，输入 `$film-director` 加具体任务。也可以直接指定文件路径。

正确的目录结构如下。注意不要多套一层 `skills`。

```text
你的项目/
├── .agents/
│   └── skills/
│       ├── film-director/
│       │   └── SKILL.md
│       └── film-review/
│           └── SKILL.md
└── 剧本.md
```

## 选一个技能

点击技能名可查看完整指令。安装后，在示例前加上 `$` 和技能名，并附上自己的材料。

| 你手上有什么 | 选哪个 | 可以这样问 |
|---|---|---|
| 采访和事件记录 | [film-story-research](skills/film-story-research/SKILL.md) | 找出双方自保如何让事情变糟，给我三个可拍动作。 |
| 两版剧本 | [film-blind-read](skills/film-blind-read/SKILL.md) | 匿名处理两版结尾，设计不泄题的盲读问卷。 |
| 超时的剧本 | [film-runtime-cut](skills/film-runtime-cut/SKILL.md) | 从 8 分钟减到 7 分钟，逐段算净省时间，保留结尾反应。 |
| 已选剧本 | [film-director](skills/film-director/SKILL.md) | 把这场争执拆成分镜，给听者留出反应时间。 |
| 机位草图 | [film-cinematography](skills/film-cinematography/SKILL.md) | 比较车内外两个机位，检查玻璃反射会不会泄题。 |
| 定妆与入景图 | [film-style-continuity](skills/film-style-continuity/SKILL.md) | 对照角色参考，找出反打后换手和衣领变化。 |
| 镜头表和报价 | [film-production](skills/film-production/SKILL.md) | 检查组拍与单拍是否重复预算，列出缺失参考。 |
| 可灵任务或参数 | [film-kling](skills/film-kling/SKILL.md) | 核查中断任务，优先取回已有结果，不重新提交。 |
| 对白和原轨 | [film-dialogue-match](skills/film-dialogue-match/SKILL.md) | 排查接话不自然的原因，优先保留原声。 |
| 样片或剪辑单 | [film-review](skills/film-review/SKILL.md) | 找到第一次误读，设计只改一个剪点的对照。 |
| 版本记录和回单 | [film-production-handoff](skills/film-production-handoff/SKILL.md) | 把已生成、已选用和已入剪分开，给下一位剪辑师列清单。 |

## 常见问题

**需要按顺序跑完 11 个吗？** 不需要。写剧本可从选材、盲读、压时开始。已有样片可直接审片，再决定是调剪点、补对白还是重新设计镜头。

**怎么把上一步交给下一个 Skill？** 在同一会话指明“沿用上面已选的 B 版分镜”。跨会话时带上版本、镜号、已选文件和未解决问题。选定稿与试验稿分开标注。

**为什么没有直接生成视频？** 本仓库只包含 Markdown 工作流和示例。可灵操作需要你自己的平台入口和授权。实际看图、听音、剪片也依赖当前环境的工具和素材。只想要方案时可以明确说“只做离线预检”。

**模拟盲读能代替真人试映吗？** 模型反馈适合发现潜在误读。报告应标明来源，不能把模拟席次当成真实观众比例。

**如何反馈问题？** 欢迎用 Issues 描述所用技能、脱敏后的输入、期望和实际结果。请勿贴出未公开剧本、账号凭据或私有素材链接。
