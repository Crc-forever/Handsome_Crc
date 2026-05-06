# Handsome Crc Codex 桌宠

**Handsome Crc** 是一个自定义 Codex 桌宠形象：蓬松黑发、黑框眼镜、安静专注的表情，穿黑色上衣和白色分叉领口。它已经整理成 Codex 可识别的桌宠包，下载后放进本地 pets 目录即可使用。

![Handsome Crc 动作预览](preview/contact-sheet.png)

## 文件说明

真正使用时只需要仓库根目录下这两个文件：

- `pet.json`：桌宠元数据，包含名称、描述和图集路径。
- `spritesheet.webp`：Codex 桌宠动画图集。

其余文件用于预览、二次编辑和校验：

- `preview/contact-sheet.png`：所有动作帧的预览图。
- `extras/spritesheet.png`：PNG 版本的完整图集，方便查看或二次编辑。
- `meta/validation.json`：图集尺寸、透明通道、空白格等校验结果。
- `meta/review.json`：每一行动画帧的提取和检查结果。
- `skills/codex-pet-skills/`：随仓库附带的 Codex skill，用来复用这次制作桌宠的流程。

## 安装方法

### Windows

在 PowerShell 中进入本仓库目录，然后运行：

```powershell
mkdir $env:USERPROFILE\.codex\pets\handsome-crc
copy .\pet.json $env:USERPROFILE\.codex\pets\handsome-crc\pet.json
copy .\spritesheet.webp $env:USERPROFILE\.codex\pets\handsome-crc\spritesheet.webp
```

### macOS / Linux

在终端中进入本仓库目录，然后运行：

```bash
mkdir -p ~/.codex/pets/handsome-crc
cp pet.json ~/.codex/pets/handsome-crc/pet.json
cp spritesheet.webp ~/.codex/pets/handsome-crc/spritesheet.webp
```

## 使用方法

安装完成后，重启或刷新 Codex。

然后在 Codex 的自定义桌宠列表里选择 **Handsome Crc**。如果列表里暂时没有出现，可以确认目录结构是否是这样：

```text
.codex/
`-- pets/
    `-- handsome-crc/
        |-- pet.json
        `-- spritesheet.webp
```

`pet.json` 里的 `spritesheetPath` 必须指向同一目录下的 `spritesheet.webp`。

## 图集格式

这个桌宠使用 Codex 标准桌宠图集格式：

- 图集尺寸：`1536x1872`
- 单格尺寸：`192x208`
- 网格：8 列 x 9 行
- 格式：`WEBP`
- 透明通道：`RGBA`

动作行如下：

| 行 | 动作 | 帧数 |
| --- | --- | --- |
| 0 | idle | 6 |
| 1 | running-right | 8 |
| 2 | running-left | 8 |
| 3 | waving | 4 |
| 4 | jumping | 5 |
| 5 | failed | 8 |
| 6 | waiting | 6 |
| 7 | running | 6 |
| 8 | review | 6 |

## 附带 Skill：codex-pet-skills

这个仓库还附带了一个可复用的 Codex skill：

```text
skills/codex-pet-skills/
|-- SKILL.md
`-- agents/
    `-- openai.yaml
```

它把制作 **Handsome Crc** 时用到的经验整理成了流程说明，包括：

- 如何从参考图提炼桌宠身份特征。
- 如何保持发型、眼镜、服装、轮廓等关键特征一致。
- 如何配合 `hatch-pet` 和 `imagegen` 生成 Codex 标准桌宠。
- 如何检查 `1536x1872`、`192x208`、8x9 图集格式。
- 如何整理成适合 GitHub 发布的仓库结构。
- 如何写安装说明、校验说明和发布说明。

### 安装这个 Skill

把 `skills/codex-pet-skills` 整个文件夹复制到本地 Codex skills 目录。

Windows PowerShell：

```powershell
mkdir $env:USERPROFILE\.codex\skills\codex-pet-skills
copy .\skills\codex-pet-skills\SKILL.md $env:USERPROFILE\.codex\skills\codex-pet-skills\SKILL.md
mkdir $env:USERPROFILE\.codex\skills\codex-pet-skills\agents
copy .\skills\codex-pet-skills\agents\openai.yaml $env:USERPROFILE\.codex\skills\codex-pet-skills\agents\openai.yaml
```

macOS / Linux：

```bash
mkdir -p ~/.codex/skills
cp -R skills/codex-pet-skills ~/.codex/skills/codex-pet-skills
```

重启或刷新 Codex 后，就可以在对话里显式调用它。

### 使用这个 Skill

示例提示词：

```text
[$codex-pet-skills] 根据这张角色图，帮我生成一个 Codex 桌宠，并整理成可以上传 GitHub 的仓库。
```

或者：

```text
使用 $codex-pet-skills，把我的自拍做成 Codex pet。名字叫 Cool Dev，并生成 README、pet.json 和 spritesheet.webp。
```

注意：Codex skill 命名规范使用小写和连字符，所以仓库里使用的目录名是 `codex-pet-skills`。如果你口头说 `codex_pet_skills`，实际安装和调用时请使用 `$codex-pet-skills`。

## 本仓库结构

```text
.
|-- pet.json
|-- spritesheet.webp
|-- README.md
|-- LICENSE
|-- FILES.md
|-- preview/
|   `-- contact-sheet.png
|-- extras/
|   `-- spritesheet.png
|-- meta/
|   |-- review.json
|   `-- validation.json
`-- skills/
    `-- codex-pet-skills/
        |-- SKILL.md
        `-- agents/
            `-- openai.yaml
```

## 校验结果

本桌宠包已通过本地 Codex pet 校验：

- `meta/validation.json`：无错误、无警告。
- `meta/review.json`：无错误、无警告。
- 已使用的动画格非空。
- 未使用的格子保持透明。

## 说明

这是一个社区自定义 Codex 桌宠资源，不隶属于 OpenAI 官方。
