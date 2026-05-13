# HelloAnime 提示词 txt 输出约定

当任务需要在当前打开的项目目录中落地提示词文件时，按以下规则执行。

## 输出目录

- 默认目录：`prompts/helloanime/`
- 目录不存在时自动创建
- 不把生成结果直接散落到项目根目录

## 文件命名

使用小写 kebab-case 文件名：

- `character-{subject}.txt`
- `scene-{subject}.txt`
- `prop-{subject}.txt`
- `storyboard-{subject}.txt`
- `video-{subject}.txt`
- `director-{subject}.txt`
- `style-{subject}.txt`

示例：

- `character-school-heroine.txt`
- `scene-sunset-classroom.txt`
- `prop-love-letter.txt`
- `storyboard-confession-sequence.txt`

## 文件内容

- 只写最终可直接使用的提示词正文
- 不写标题、说明、分析、注释、markdown 代码块
- 不把多套完全不同用途的提示词混在同一个文件中
- 如同一任务需要多条提示词，拆成多个 txt 文件

## 编码

- 必须使用 UTF-8
- 默认不写 BOM

## 适用范围

适用于：

- 角色提示词
- 场景提示词
- 道具提示词
- 分镜提示词
- 视频提示词
- 风格母版提示词

不适用于：

- 纯分析
- 纯风格讲解
- 纯审校
- 用户明确要求只在对话中返回结果、不写文件的场景
