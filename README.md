# 英文意群与语流标注 Skill

这是一个用于英文朗读、跟读和发音训练的 Codex Skill。

它可以在不改写原文的前提下，为英文文档添加：

- 意群划分：` / `
- 重读音节：`**...**`
- 跨词连读：`⏜`
- 自然语流音变：`⏝`

该 Skill 主要面向约 2000 词左右的英文文档，也可以用于较短段落。

## 功能说明

输入一段英文文本后，该 Skill 会：

1. 保留原文段落结构。
2. 根据语义、语法结构和自然朗读节奏划分意群。
3. 标注上下文中自然重读的音节。
4. 标注真正的跨词连读，例如辅音接元音、元音接元音。
5. 标注其他自然语流音变，例如失去爆破、省音、辅音叠合、同化、融合和弱读 `/h/` 脱落。
6. 只输出标注后的原文，不输出音标、翻译或解释。

## 标记说明

### 意群分隔：` / `

不同意群之间使用带空格的斜杠分隔：

```text
This is the first group / and this is the second group.
```

### 重读音节：`**...**`

多音节词只标注实际重读音节：

```text
im**por**tant
de**vel**opment
under**stand**
```

单音节词需要重读时，标注整个单词：

```text
**work**
**not**
```

### 跨词连读：`⏜`

`⏜` 用于标注真正的跨词连读。

例如：

```text
one⏜of
pick⏜it
I⏜am
going⏜out
```

### 自然语流音变：`⏝`

`⏝` 用于标注连贯语流中的音变现象。

例如：

```text
great⏝muscles
black⏝cat
cut⏝your
could⏝have
```

## 示例

输入：

```text
I am going out to pick up the black cat.
```

输出：

```text
I⏜am **go**ing⏜**out** / to pick⏜**up** the **black**⏝**cat**.
```

## 输出要求

最终输出必须保留：

- 原文单词
- 原文标点
- 原文大小写
- 原文段落顺序
- 原文段落换行

最终输出不得包含：

- 音标
- 解释说明
- 翻译
- 编号
- 额外标题
- 项目符号

## 文件结构

```text
annotate-english-speech-groups/
├── SKILL.md
├── agents/
│   └── openai.yaml
├── references/
│   └── annotation-rules.md
├── .gitignore
└── README.md
```

## 安装方式

将本仓库下载或克隆到 Codex 的 skills 目录中：

```text
~/.codex/skills/annotate-english-speech-groups
```

安装后，重启 Codex 或重新加载 skills。

## 使用方式

可以这样显式调用：

```text
Use $annotate-english-speech-groups to annotate this English passage:

<在这里粘贴英文文本>
```

如果用户没有指定口音，该 Skill 默认按照通用美式英语进行判断。

## 规则文件

详细标注规则位于：

```text
references/annotation-rules.md
```

该文件包含：

- 意群划分原则
- 重读音节识别原则
- `⏜` 连读标注原则
- `⏝` 音变标注原则
- 最终输出检查要求
