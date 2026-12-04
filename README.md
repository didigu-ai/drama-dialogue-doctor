# drama-dialogue-doctor｜短剧台词「去 AI 味」手术刀

> **专治 AI 短剧台词的八大顽疾**：说明书腔、播音腔、满屏平淡句号、反向灌输背景、谜语人绕弯、行话无痛感、匀速念经感、网文套话括号。  
> 丢进一段 AI 写的尬台词，30 秒吐出**符合演员气口、标点张力拉满、可直接进组拍摄**的真人对白。

由 **dydy迪迪咕（[@didigu-ai](https://github.com/didigu-ai)）** 开源维护——影视公司 AI 架构师，专注 AI 短剧工业化工作流与实用 Agent Skills。

---

## 为什么做这个 Skill？

现在 GitHub 上很多“AI 写短剧”提示词动辄几十步、塞满玄学概念，跑出来的台词却依然一股浓浓的 AI 味：
- 全篇都是平淡的句号，演员拿到手根本不知道哪里该压、哪里该炸；
- 角色动不动对着仇人背诵三年前的背景设定；
- 满屏 `（眼神微冷）`、`（淡淡开口）`、`（嘴角勾起一抹冷笑）`，导演根本没法拍。

**`drama-dialogue-doctor` 不搞大而全的噱头，只把「单场台词精修」这一把手术刀磨到极致。**

---

## 实测前后对比（一眼看懂差距）

### ❌ 原 AI 尬台词（说明书腔 + 满屏句号 + 网文括号）
```text
林辰（眼神微冷）：三年前你害死了我爸，侵占了我们林家三千万财产。今天我一定要让你血债血偿。
赵董（嘴角勾起一抹冷笑）：你不要以为你有几个臭钱了不起。我根本就不会怕你的威胁。
林辰（淡淡开口）：我已经通过资本运作收购了你们的母公司。你现在一无所有了。
```

### ✅ 用 `drama-dialogue-doctor` 精修后（物证动作 + 快慢变速 + 标点张力）
```text
△ 林辰把一块染血的旧怀表重重拍在红木桌上，表盖“啪”地弹开！
林辰（俯身撑桌｜声音极低）：三年前林家老宅那场火——烧得挺旺啊，赵董。
赵董（拍桌起身｜厉喝）：少拿死人压我！就凭你，也配跟我算账？
林辰（甩出烫金收购函｜轻笑）：配不配，我说了不算。
林辰（抬眼钉住对方｜一字一顿）：给你三分钟，打电话问问你爸——现在陈氏集团，归谁管！
```

更多赛道案例（商战摊牌 / 都市情感 / 医疗急诊）见 [`examples/`](examples/) 目录。

---

## 核心手术能力（八维诊断法则）

1. **演员气口标点张力**：严禁满屏平淡句号，用 `！` `？！` `——` `……` 与干脆短句号 `。` 拉出“破防 vs 冷静上位”的情绪反差（详见 [`references/punctuation-rhythm.md`](references/punctuation-rhythm.md)）。
2. **角色语言指纹**：遮住人名也能分出上位主角、市井反派、围观捧哏与专业助理。
3. **反向灌输死刑**：砍掉“三年前你害死我爸”式说明书，改用物证动作 + 带刺逼问。
4. **攻防回合推进**：强制形成「施压 → 反刺探 → 恼羞加码 → 收刀算账」的真实交锋。
5. **快慢变速气口**：`3～6 字`短促快刀句劈开局面 + `8～18 字`算账句亮筹码，打破匀速念经。
6. **物证 + 大白话同轮直给**：拒绝文艺谜语人，让竖屏观众 1 秒听懂利害后果。
7. **行业黑话当句翻译**：医疗、金融、律政术语紧跟“多少钱 / 判几年 / 谁死谁活”。
8. **表演括号去套话**：把 `（眼神微冷）` 等网文词强制换成 `（具体小动作｜发声方式）`（详见 [`references/stage-direction-map.md`](references/stage-direction-map.md)）。

---

## 5 分钟快速安装

### 方式一：Codex / Claude Code / Antigravity 等支持 Agent Skills 的工具（推荐）

直接克隆到本地 Skills 目录即可自动识别：

```bash
# Claude Code / 通用 Agent Skills 目录
git clone https://github.com/didigu-ai/drama-dialogue-doctor.git ~/.agents/skills/drama-dialogue-doctor

# 如果你使用 Codex，也可直接软链或克隆到 ~/.codex/skills/
git clone https://github.com/didigu-ai/drama-dialogue-doctor.git ~/.codex/skills/drama-dialogue-doctor
```

安装完成后，在对话中直接输入：
> 「用 `drama-dialogue-doctor` 帮我精修下面这场短剧台词：……」

### 方式二：网页版 ChatGPT / Claude / DeepSeek / 豆包（零命令行）

1. 点开本仓库里的 [`SKILL.md`](SKILL.md)，点击右上角 **Copy raw file** 复制全文；
2. 粘贴到对话里，换行附上你的短剧台词；
3. 直接发送，即可拿到「病灶诊断 + 精修可拍台词 + 改动对照表」。

---

## 仓库结构

```text
drama-dialogue-doctor/
├── SKILL.md                         # 核心 Skill 指令与八维手术法则
├── references/
│   ├── punctuation-rhythm.md        # 演员气口标点张力分级手册
│   └── stage-direction-map.md       # 表演括号去网文套话对照表
├── examples/
│   ├── 01-boss-confrontation.md     # 案例 1：商战摊牌（去说明书腔 + 标点张力）
│   ├── 02-family-betrayal.md        # 案例 2：都市情感醒悟（反谜语人直给）
│   └── 03-medical-crisis.md         # 案例 3：医疗急诊（行业黑话人话翻译）
└── LICENSE                          # MIT 开源协议
```

---

## 关于作者与后续开源计划

- **作者**：**dydy迪迪咕**（GitHub: [@didigu-ai](https://github.com/didigu-ai)｜抖音 / 视频号 / 小红书 / B站同名：`dydy迪迪咕`）
- **后续开源预告**：
  - `drama-hook-audit`：短剧前 3 集黄金钩子 & 断章体检师
  - `drama-compliance-guard`：短剧过审排雷 & 合规平替扫描仪
  - `drama-hit-dissector`：爆款短剧结构逆向拆解器

如果这把手术刀帮你省了改稿时间，欢迎点个 **Star ⭐** 支持一下！

## License

[MIT](LICENSE) © 2026 didigu-ai (dydy迪迪咕)
