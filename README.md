# AI 视频制作工作流

基于  Skill + Seedance 2.0 的完整 AI 视频制作流程，专注于将小说、故事转化为多集视频系列。 在codex/workbuddy等agent直接命令使用则可以。

安装方法： 命令 codex/workbuddy等agent 直接安装这个skill：https://github.com/liangdabiao/Seedance2-Storyboard-Generator

我推荐同时安装 即梦cli:https://jimeng.jianying.com/ai-tool/install?from_page=explore , 这结合起来就可以随心所欲，vibe video，说话就可以生成和编辑视频！例如：

> 利用 Seedance skill 制作 短视频， 故事为： 孟母三迁， 而生图生视频直接使用 即梦cli

> 请利用 edge-tts 给短视频配上旁边，通俗易懂

> 第三段视频和第四段需要增加一个过渡连接的视频

> 30秒的镜头不对，修改为长镜头


本项目参考学习了： 《用 Seedance 2.0 做了 20 集水墨漫剧，聊聊真实体验》北极的树 闲话AI ，感谢作者。

新版本来了！真人短剧版： https://github.com/liangdabiao/seedance-storyboard-generator-realman

可灵超级动画skill: https://github.com/liangdabiao/kling-extreme-performance

真人演员表演级skill: https://github.com/liangdabiao/realistic-portrait-video 

本项目升级DeepSeek Harness工作台：https://github.com/liangdabiao/dsh-seedance-studio

同时基于本项目，我再制作几个风格版本给大家试试：

上美影风格： https://github.com/liangdabiao/smy-seedance-storyboard

乐高大电影风格： https://github.com/liangdabiao/lego-cinematic-remix

汉风工笔绘画视频skill: https://github.com/liangdabiao/han-gongbi-seedance-storyboard

蒸馏特色风格和生成： https://github.com/liangdabiao/glm-image-skills

如果想不需要付费seedance这些，也能够生成免费的视频，我推荐我这个：  https://github.com/liangdabiao/whiteboard-teacher-video

用AI声音克隆 + 视频生成模型， 真人视频和语音。 用AI一键生成 数字人播报视频，甚至连口型和表情都极其逼真: 
https://github.com/liangdabiao/digital-human-koubo

 



## 项目简介

本项目提供了一套完整的 AI 视频制作工作流，通过三件套工具实现从故事到成片的自动化生产：

- **Claude Code/Codex/workbuddy等** - 剧本创作与分镜脚本生成
- **GPT-Image-2、Seedream 、Nana Banana Pro 等** - 角色、场景、道具素材图生成(可选其他生图ai)
- **Seedance 2.0** - 视频生成与延长

## 工作流程

```
构思主题 → 写剧本 → 生成素材描述 → 生图 → 写分镜脚本 → 逐集生成视频
```

### 详细步骤

1. **剧本创作** - 将源材料改编为四幕结构剧本（起承转合）
2. **素材规划** - 创建编号的角色(C)、场景(S)、道具(P)生成提示词
3. **图像生成** - 使用 GPT-Image-2、Seedream 、Nana Banana Pro 等 生成统一风格的视觉素材
4. **分镜脚本** - 生成 Seedance 2.0 时间轴格式提示词
5. **视频生成** - 使用视频延长功能实现各集无缝衔接

## 项目结构

```
写剧本和分镜/
├── .claude/skills/seedance-storyboard-generator/  # 视频脚本生成技能
├── docs/                           # 文档和参考资料
│   ├── 剧本和分镜.md                 # 主要工作流文档
│   ├── 流程.md                      # 流程概述
│   ├── structured-prompt.md        # Seedance 2.0 提示词手册
│   └── 即梦 Seedance 2.0 使用手册.docx  # 官方平台手册
├── 林冲项目/                        # 示例项目：林冲
│   ├── 林教头风雪山神庙_剧本.md     # 完整剧本
│   ├── 林教头风雪山神庙_素材清单.md # 素材生成提示词
│   ├── 林教头风雪山神庙_E0X_分镜.md # 各集分镜脚本
│   └── 使用指南.md                  # 项目使用指南
├── 聂风项目/                        # 示例项目：聂风
├── 项链项目/                        # 示例项目：项链
└── 素材/                            # 生成的图片素材
```

## 文件命名规范

| 文件类型 | 命名格式 | 说明 |
|---------|---------|------|
| 剧本 | `[标题]_剧本.md` | 完整四幕结构剧本 |
| 素材清单 | `[标题]_素材清单.md` | 编号的素材生成提示词 |
| 分镜脚本 | `[标题]_E[集数]_分镜.md` | 单集分镜脚本 |

## 素材编号规范

| 前缀 | 编号范围 | 类型 | 示例 |
|------|---------|------|------|
| C | C01-C99 | 角色（多角度） | C01 林冲·正面全身 |
| S | S01-S99 | 场景/地点 | S01 沧州草料场·雪景 |
| P | P01-P99 | 道具/物品 | P01 长枪 |

## Seedance 2.0 提示词格式

每个分镜脚本包含三部分：

### 1. 素材清单

```
| 素材槽 | 文件 | 说明 |
|--------|------|------|
| 图片1 | C01 | 角色参考 |
| 图片2 | S01 | 场景参考 |
```

### 2. Seedance Prompt（时间轴格式）

```
水墨武侠风格，9:16竖屏，灰白墨黑色调

0-3秒画面：高空俯拍，场景建立
3-6秒画面：镜头推进，主体引入
6-9秒画面：情节发展，冲突展现
9-12秒画面：高潮时刻，情感爆发
12-15秒画面：结尾落版，氛围延续

【声音】配乐风格 + 音效 + 对白
【参考】@图片1 角色，@图片2 场景...
```

### 3. 尾帧描述

记录本集最后一帧画面，用于下一集衔接。

## 视频延长（集数串联）

从第 2 集开始，使用视频延长功能保持连续性：

1. 上传上一集视频作为 @视频1
2. 在提示词开头添加：`将@视频1延长15s`
3. 这样可以创建各集间的无缝过渡

```
片头(新生成) → E1(新生成) → E2(延长E1) → E3(延长E2) → ...
```

可用[续片任务回查与版本记录](docs/续片任务回查.md)记录原任务 ID、续片使用的成片版本，以及人工验收结果。

## 风格一致性

所有素材生成提示词必须以统一的风格前缀开头，例如：

```
Chinese ink wash painting style mixed with anime cel-shading
```

角色辨识度通过不同的颜色方案和视觉标记来区分。

## 重要限制

- **最多 9 张图片** 每次 Seedance 2.0 生成
- **最多 3 个视频**（总时长 15 秒）作为参考
- **敏感词** 可能导致生成失败（如"江湖人士"等）
- **视频编辑** 能力有限，大多数修改需要重新生成
- **指令遵循** 复杂提示词（300+字）可能不一致

## 运镜关键词

| 效果 | 关键词 |
|------|--------|
| 推近 | 推镜头/缓慢推近/急速推进 |
| 拉远 | 拉镜头/逐渐拉远 |
| 左右 | 左摇/右摇/横移 |
| 跟随 | 跟随镜头/跟拍 |
| 环绕 | 环绕镜头/360度旋转 |
| 升降 | 升镜头/降镜头/俯冲 |
| 特效 | 希区柯克变焦/一镜到底 |
| 手持 | 手持晃动 |

## 使用方法

调用自定义技能进行视频脚本生成：

```
❯ seedance   风云中聂风小时候的故事
```

该技能处理：故事分析、四幕剧本结构、素材规划和 Seedance 2.0 格式提示词。

## 参考文档

- `.claude/skills/seedance-storyboard-generator/SKILL.md` - 技能定义和工作流
- `.claude/skills/seedance-storyboard-generator/references/seedance-manual.md` - 完整的 Seedance 2.0 手册
- `.claude/skills/seedance-storyboard-generator/references/故事转视频脚本-转换工具.md` - 故事改编模板

## 示例项目

### 林冲项目

基于《水浒传》林冲风雪山神庙章节改编的 5 集水墨武侠风格视频：

- **风格**：中国水墨武侠风格
- **集数**：5 集，每集 15 秒
- **情感弧线**：孤寂压抑 → 惊疑不定 → 暴风雨前宁静 → 震惊愤怒 → 爆发壮烈

### 聂风项目

基于《风云》聂风篇改编的视频系列。

### 项链项目

基于莫泊桑《项链》改编的短片。

## 常见问题

### Q: 如何处理敏感词问题？

A: Seedance 平台不会明确告知哪个词触发屏蔽。建议使用二分法排查：将提示词分段测试，逐步缩小范围。积累常见敏感词库，在生成时直接规避。

### Q: 如何保证角色一致性？

A: 为每个角色生成多张不同角度和状态的参考图，在分镜脚本中明确指定使用哪张图片作为参考。使用统一的风格前缀。

### Q: 视频延长后过渡不自然怎么办？

A: 在提示词中显式添加转场指令，如"画面渐暗过渡，天色从夜晚转为清晨"。

## 贡献

欢迎提交问题反馈和改进建议。

## 许可

本项目内容仅供学习和参考使用。
