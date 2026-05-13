# HelloAnime

[English README](./README.md)

HelloAnime 是一个可复用 skill，用于把参考图、既有美术方向或自然语言创意需求，整理成日式 2D 动漫番剧风格的结构化提示词。

它不是把资料简单压成“通用 anime prompt”，而是尽量保留原始母版里的设计理念、模块边界、提示词结构和视觉约束，用来支撑角色、场景、道具、分镜和视频生成的一致性。

## 功能

- 从参考素材中反推动画番剧风格锚点
- 生成可复用的角色、场景、道具和分镜提示词
- 在不丢失识别锚点的前提下扩展衍生版本
- 保持整套输出服从统一的日式番剧视觉语法
- 保留导演层面的光影、色调、节奏和氛围约束
- 当任务包含真实提示词产出时，在当前项目目录下同步保存 `.txt` 文件

## 包含模块

### 全局母版规则

- `references/prefix.md`
  - 全局风格基因
  - 色彩系统
  - 类型模块
  - 强约束与禁忌项

- `references/README.md`
  - 母版定位
  - 适用范围
  - 核心设计理念

- `references/output_convention.md`
  - 工作区 `.txt` 提示词输出规则
  - 命名和目录约定

### 角色

- `references/art_prompt/art_character.md` — 角色基础设定
- `references/art_prompt/art_character_derivative.md` — 表情、服装、发型、配饰、状态衍生

### 场景

- `references/art_prompt/art_scene.md` — 场景基础设定
- `references/art_prompt/art_scene_derivative.md` — 景别、时段、天气、氛围衍生

### 道具

- `references/art_prompt/art_prop.md` — 独立道具设定
- `references/art_prompt/art_prop_derivative.md` — 状态、旧化、损伤等变体

### 分镜与视频

- `references/art_prompt/art_storyboard_video.md` — 动态镜头、首尾帧与视频提示词
- `references/director_skills/director_storyboard.md` — 导演向分镜语言
- `references/director_skills/director_storyboard_table_style.md` — 分镜表约束
- `references/director_skills/director_planning_style.md` — 更上层的导演规划约束

## 设计原则

- 保持日式 2D 动漫番剧语法不漂移
- 保持清晰线稿、赛璐璐阴影、柔和渐变、虹膜高光和背景分层
- 按任务路由资料，而不是一次性加载全部参考文件
- 做衍生时优先保留原始识别锚点
- 明确拒绝漂向真人摄影、3D CG、游戏立绘或无关风格混搭

## 仓库结构

```text
helloanime/
├── SKILL.md
├── agents/
│   └── openai.yaml
├── assets/
│   └── images/
├── references/
│   ├── README.md
│   ├── prefix.md
│   ├── art_prompt/
│   │   ├── art_character.md
│   │   ├── art_character_derivative.md
│   │   ├── art_prop.md
│   │   ├── art_prop_derivative.md
│   │   ├── art_scene.md
│   │   ├── art_scene_derivative.md
│   │   └── art_storyboard_video.md
│   └── director_skills/
│       ├── director_planning_style.md
│       ├── director_storyboard.md
│       └── director_storyboard_table_style.md
├── README.md
├── README_CN.md
├── CONTRIBUTING.md
├── COMMIT_MESSAGE.md
└── LICENSE
```

## 典型触发语

- 帮我反推这张日式恋爱动漫图的画风
- 把这个角色设定整理成可复用提示词
- 写一个日式 TV anime 的校园夕阳场景提示词
- 基于这个底模生成多套服装和表情衍生
- 按番剧分镜方式写短视频提示词

## 使用建议

- 先读 `references/prefix.md` 确认全局母版规则
- 再按当前任务只读取需要的模块文件
- 连续性要求高时优先使用衍生类参考文件
- 任务如果偏镜头语言、节奏或导演规划，优先使用 `director_skills/`
- 当任务是在项目里实际生成提示词时，同时写入 `prompts/helloanime/` 下的 `.txt` 文件

## 许可证

本仓库采用 Apache License 2.0。完整文本见 `LICENSE`。
