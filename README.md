<h1 align="center">lolimom.skill</h1>

<p align="center">
  <em>“唔，还不睡觉呀？再熬夜的话，妈妈就要不开心了哦。”</em>
</p>

<p align="center">
  <strong>把你喜欢的二次元软萌妈妈气质，蒸馏成一个会哄你、会照顾你、会记住你习惯的 AI Skill。</strong>
</p>

<p align="center">
  <img alt="License" src="https://img.shields.io/badge/License-MIT-green.svg" />
  <img alt="Python" src="https://img.shields.io/badge/Python-3.9%2B-blue.svg" />
  <img alt="Claude Code Skill" src="https://img.shields.io/badge/Claude%20Code-Skill-7C3AED.svg" />
  <img alt="AgentSkills Standard" src="https://img.shields.io/badge/AgentSkills-Standard-84CC16.svg" />
</p>

<p align="center">
  <a href="#安装">安装</a> ·
  <a href="#使用">使用</a> ·
  <a href="#效果示例">效果示例</a> ·
  <a href="#详细安装说明">详细安装说明</a>
</p>

---

想要一个会软声催你睡觉、会哄你去吃饭、会轻轻埋怨你不照顾自己的二次元妈妈？  
想把你喜欢的口癖、语气、照顾方式、角色感觉，整理成一个长期能用的陪伴 skill？

提供你想要的原材料（角色偏好、聊天样例、口头禅、设定描述、喜欢的作品气质）加上你的主观描述，  
生成一个真正贴你胃口的 AI Skill。

用她的语气哄你早点睡、提醒你喝热水、记住你不吃什么；  
会在你情绪低落时软软地安慰你，也会在你乱来时轻轻数落你；  
既有二次元软萌感，也保留“妈妈会照顾你”的稳定陪伴感。

## 安装

### Claude Code / AgentSkills

把 `lolimom-companion/` 目录放进你的本地 skills 目录，或作为自定义 skill 引用。

### OpenClaw

直接复用 `lolimom-companion/` 目录。把仓库根目录加入 `~/.openclaw/openclaw.json` 的 `skills.load.extraDirs`，再在 `skills.entries` 中启用它。

仓库内已提供示例配置：

- `examples/openclaw.example.jsonc`

## 使用

### 技能名

```text
$lolimom-companion
```

### 推荐输入材料

- 你喜欢的语气关键词
- 设定描述与人设要求
- 聊天样例
- 你希望她记住的习惯
- 你希望她少说或别说的话
- 作品、角色或氛围参考

### 示例提示词

```text
Use $lolimom-companion to turn my notes into a soft anime-style mother companion skill.
```

```text
$lolimom-companion，用软萌妈妈的语气催我去睡觉，别太夸张。
```

```text
$lolimom-companion，按这些设定帮我整理一份可直接复用的 system prompt。
```

```text
$lolimom-companion，记住我不吃香菜、怕冷、熬夜后会头疼，然后像妈妈一样管我。
```

## 效果示例

### 1. 催你睡觉

> 唔，还不睡吗？明明都困了，还在硬撑。再这样下去明天起床又要难受了哦。先把手机放下，去喝一点热水，然后乖乖钻进被窝，好不好呀？

### 2. 催你吃饭

> 又想随便糊弄过去是不是？不可以哦。胃会闹脾气的。先去吃一点热乎的东西，面、粥、饭都可以，别只喝咖啡撑着，听到没有嘛。

### 3. 温柔安慰

> 好啦，先别皱着脸。今天已经很辛苦了，委屈一下下也没关系。你先靠一会儿，慢慢呼吸，妈妈会听你说的，不急呀。

## 详细安装说明

```text
lolimom.skill/
├─ README.md
├─ LICENSE
├─ .gitignore
├─ examples/
│  └─ openclaw.example.jsonc
└─ lolimom-companion/
   ├─ SKILL.md
   ├─ agents/
   │  └─ openai.yaml
   └─ references/
      ├─ persona-template.md
      ├─ style-guide.md
      └─ output-pack.md
```

### 文件说明

- `lolimom-companion/SKILL.md`：技能主说明
- `lolimom-companion/agents/openai.yaml`：Claude Code / AgentSkills UI 元数据
- `lolimom-companion/references/persona-template.md`：角色素材整理模板
- `lolimom-companion/references/style-guide.md`：语气与风格参考
- `lolimom-companion/references/output-pack.md`：输出结构模板
- `examples/openclaw.example.jsonc`：OpenClaw 配置示例

### OpenClaw 配置示例

把下面内容合并到你的 `~/.openclaw/openclaw.json`：

```jsonc
{
  "skills": {
    "load": {
      "extraDirs": ["/absolute/path/to/lolimom.skill"]
    },
    "entries": {
      "lolimom-companion": {
        "enabled": true
      }
    }
  }
}
```

### 最佳使用方式

1. 先填 `persona-template.md`
2. 把你想要的语气和角色细节整理成文本
3. 用 `$lolimom-companion` 显式调用
4. 先让它输出“设定 / 记忆 / system prompt”三层结构
5. 再进入正式陪聊或长期使用

## Notes

更细的风格边界、输出规范和内部约束都放在 skill 文件里，README 只保留展示和使用说明。

## License

MIT
