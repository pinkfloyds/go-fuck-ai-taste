# writing-guidelines

一套让 Agent 写出人话的中文写作与审稿 Skill。三道关口卡住 AI 腔：写前定结构，写时硬拦禁词，写后走五步审稿。

仓库叫 go-fuck-ai-taste，Skill 本身叫 writing-guidelines。克隆时记得落到 `writing-guidelines` 目录，`SKILL.md` 里的 `name` 字段跟目录名要对上。

## 这个仓库解决什么

很多人觉得 AI 写的东西「一眼假」，问题出在没有把写作规则固化成上下文文件和硬拦截机制。光在提示词里写「不要有 AI 味」，模型下一段照样给你来一句「值得注意的是」。

这套东西把约束拆成三层可执行的文件：

| 关口 | 靠什么 | 什么时候用 |
|---|---|---|
| 写前约束 | `references/写作规则速查.md` + `references/写作风格.md` | 动笔前定结构、选叙事弧线 |
| 写时硬拦 | `hooks/ai-tone-guard.sh` + `references/AI腔黑名单.txt` | 草稿落盘后立刻跑，命中就改 |
| 写后审稿 | `references/审稿标准.md` | 初稿完成后，新开上下文执行 |

黑名单里有 10 类跨题材正反例、85 条字面禁词、14 条正则句式、10 个伪口语复读槽位。守门脚本能查字面词、正则、复读次数，还有填表式序号循环和无差别中文小数点两类结构检测。

## 装

标准 `SKILL.md` 格式，四条路，按你的 Agent 选一条。

### 1. 一条命令装（Claude Code / Codex / Cursor / OpenCode 等）

```bash
npx skills add pinkfloyds/go-fuck-ai-taste -g
```

`-g` 装到用户级，去掉装到当前项目。装之前想看看这个仓库里有什么，加 `--list`。

指定 Agent 用 `-a`，比如 `-a claude-code`、`-a codex`、`-a cursor`。完整名单跑 `npx skills add --help` 看。

WorkBuddy 用户注意：CLI 里对应的 agent 名是 `codebuddy`，装到 `~/.codebuddy/skills/`。WorkBuddy 自己扫的是 `~/.workbuddy/skills/`，想稳妥就走下面第 3 条手动克隆。

### 2. Claude Code 插件市场

在 Claude Code 里执行：

```
/plugin marketplace add pinkfloyds/go-fuck-ai-taste
/plugin install writing-guidelines@go-fuck-ai-taste
```

装完可以直接 `/writing-guidelines` 调起来，不用等它自己判断该不该触发。

### 3. 手动克隆（WorkBuddy 走这条）

```bash
# WorkBuddy
git clone https://github.com/pinkfloyds/go-fuck-ai-taste.git ~/.workbuddy/skills/writing-guidelines

# Claude Code
git clone https://github.com/pinkfloyds/go-fuck-ai-taste.git ~/.claude/skills/writing-guidelines

# Codex
git clone https://github.com/pinkfloyds/go-fuck-ai-taste.git ~/.codex/skills/writing-guidelines
```

目录名必须是 `writing-guidelines`，跟 `SKILL.md` 的 `name` 字段对上。

### 4. 不装 Skill

把 `references/` 里的四个文件拷进你自己的 harness 目录，在 `AGENTS.md` 里加一行路由，效果差不多。适合只想拿规则、不想引入整个 Skill 机制的人。

前三条装完都要新开一个会话，Skill 才会被扫到。

## 用

### 写稿

说「写篇关于 XX 的文章」「写个教程」「帮我写公众号稿」，Skill 会先读速查、判断体裁、选定叙事弧线（工具安利 / 从零实操 / 避坑盘点三种），列大纲给你确认再动笔。

### 审稿

说「审一下这篇」「这篇太 AI 了」「帮我改稿」，会走五步：反向大纲诊断 → 核心 6 项与去 AI 腔扫描 → 红队与钢铁人测试 → 终极三问 → 按「结构调整 > 论点补强 > 表达去味」输出改写方案。

### 守门脚本

单篇手动检查，不依赖任何 Agent 的 hooks 配置：

```bash
./hooks/ai-tone-guard.sh --file path/to/draft.md
```

通过时退出码 0。命中时退出码 2，stderr 逐项列出命中内容。

挂成自动拦截钩子（Claude Code 式 `PostToolUse`）：

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit|MultiEdit",
        "hooks": [
          {
            "type": "command",
            "command": "AI_TONE_GUARD_DIR='/content/' /你的路径/hooks/ai-tone-guard.sh"
          }
        ]
      }
    ]
  }
}
```

两个可选环境变量：`AI_TONE_GUARD_DIR` 只拦路径包含该子串的 `.md`，`AI_TONE_BLACKLIST` 指定自定义黑名单。脚本会跳过代码块、`❌` 标注行和规范文件本身。依赖 `jq` 或 `python3` 之一。

### 首次使用要填占位符

`写作风格.md` 和 `审稿标准.md` 里有三处：`[你的名字]`、`[你的领域]`、`[你的核心定位与主题方向]`。换成你自己的信息，再补 1 到 2 篇你最满意的历史定稿当范文，Agent 对齐语气的效果会明显好很多。

## 实测

| 用例 | 结果 |
|---|---|
| 含「众所周知」「综上所述」等 6 处 AI 腔的草稿 | 拦截，退出码 2，逐项列出 |
| 干净短句稿 | 通过，退出码 0 |
| stdin Hook 模式（Write 工具） | 拦截正常 |
| stdin 非 Write 工具（Read） | 放行 |
| `AI_TONE_GUARD_DIR` 路径不匹配 | 放行 |
| 空 stdin | 退出码 0，不卡死 |
| 本仓库 `SKILL.md` 自检 | 通过 |
| `npx skills add --list` 发现仓库 | 认出 1 个 skill |
| `npx skills add --copy -a codebuddy` | 装到 `.codebuddy/skills/writing-guidelines`，装好的副本跑守门脚本正常 |

倒数第二项是刻意保持的：规范文件自己也得过得了自己的检查。

## 和原版的差异

内容主体来自 [SpaceZephyr/build-your-harness](https://github.com/SpaceZephyr/build-your-harness) 的 `writing-guidelines/` 目录，那个仓库里它是文档集，没有 `SKILL.md`，装不进任何 Agent 的 skills 目录。这个仓库补了入口，并修了搬移后会失效的地方：

1. **新增 `SKILL.md`**：frontmatter 带触发词，正文按渐进披露写，入口只放路由和铁律，细则指到 `references/`
2. **修黑名单路径**：原脚本默认读脚本上级目录，文件搬进 `references/` 后找不到。改成优先读 `../references/`，旧路径保留回退
3. **去掉 jq 硬依赖**：原脚本没有 jq 就静默退出。加了 python3 兜底解析 stdin JSON
4. **自检跳过名单**：补了 `SKILL.md` 和 `个人配置.md`，避免检查规范文件时误伤
5. **补了安装说明和实测记录**

写作规则、黑名单、审稿标准三份核心内容未改动。

## 许可与致谢

MIT，见 [LICENSE](LICENSE)。

原项目 [SpaceZephyr/build-your-harness](https://github.com/SpaceZephyr/build-your-harness) 作者是 SpaceZephyr（公众号「空格的键盘」），原仓库同样是 MIT。写作规则、AI 腔黑名单、审稿标准、守门脚本的设计都出自他手，本仓库只做了 Skill 化封装和上述几处修改。
