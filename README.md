<p align="center">
  <img src="assets/banner.svg" alt="drama-dialogue-doctor banner" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/License-MIT-EBBE5A?style=for-the-badge" alt="MIT License" />
  <img src="https://img.shields.io/badge/Agent_Skill-Codex_%7C_Claude_Code_%7C_Antigravity-1F2937?style=for-the-badge" alt="Agent Skill" />
  <img src="https://img.shields.io/badge/Zero_Dependency-纯提示词即装即用-2E7D32?style=for-the-badge" alt="Zero Dependency" />
  <img src="https://img.shields.io/badge/Author-dydy迪迪咕_(@didigu--ai)-0D1117?style=for-the-badge" alt="Author" />
</p>

<p align="center">
  <b>专治 AI 短剧台词八大顽疾</b>：满屏平淡句号 · 播音腔 · 网文套话括号 · 反向灌输背景 · 谜语人留白 · 行业黑话无痛感 · 匀速念经感<br/>
  丢进一段 AI 尬台词，30 秒改成<b>符合演员气口、情绪张力拉满、可直接进组拍摄</b>的真人对白。
</p>

---

## 🎯 实测前后对比（一眼看懂差距）

<p align="center">
  <img src="assets/dialogue-diff-demo.png" alt="AI 尬台词 vs Skill 精修后对照" width="88%" />
</p>

<details>
<summary><b>📄 点击展开完整纯文本对照（商战摊牌原稿 vs 手术精修稿）</b></summary>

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

</details>

> 更多赛道完整前后实测案例（**商战摊牌 / 都市情感 / 医疗急诊**）见 [`examples/`](examples/) 目录。

---

## ⚡ 为什么做这个 Skill？

现在 GitHub 上很多“AI 写短剧”提示词动辄几十步、塞满玄学概念，跑出来的台词却依然一股浓浓的 AI 味：
- **满屏平淡句号**：演员拿到本子根本不知道哪句该压、哪句该炸；
- **替观众背说明书**：角色动不动对着早就知情的仇人背诵三年前的背景设定；
- **网文套话不可实拍**：满屏 `（眼神微冷）`、`（淡淡开口）`、`（嘴角勾起一抹冷笑）`，导演根本没法指挥演员。

**`drama-dialogue-doctor` 不搞大而全的噱头，只把「单场台词精修」这一把外科手术刀磨到极致。**

---

## 🔪 核心手术能力（八维诊断法则）

| 维度 | 专治什么 AI 病灶 | 手术刀改法 |
|---|---|---|
| **1. 演员气口标点张力** | 全篇平淡句号、念经无起伏 | 爆发用 `！/？！`，试探用 `……`，冷静上位用 `——` + 干脆短句号 `。` 拉反差（详见 [`punctuation-rhythm.md`](references/punctuation-rhythm.md)） |
| **2. 表演括号去套话** | `眼神微冷`、`淡淡开口` 不可实拍 | 强制改为 **`（具体手部/身体小动作｜发声方式）`**（详见 [`stage-direction-map.md`](references/stage-direction-map.md)） |
| **3. 角色语言指纹** | 全员播音腔、遮住人名分不清谁说话 | 区分恶霸短促施压、上位者字字带代价、围观者替观众喊痛点 |
| **4. 反向灌输死刑** | 角色对着对手背三年前背景说明书 | 压缩为 **1 个具体物证动作 + 1 句带刺当下逼问** |
| **5. 攻防回合推进** | 两人站桩各说各的独白 | 强制形成「施压 → 反刺探 → 恼羞加码 → 收刀算账」 |
| **6. 快慢变速气口** | 全篇 15 字等长主谓宾匀速念经 | `3～6 字`短促快刀句劈开局面 + `8～18 字`算账句亮筹码 |
| **7. 物证 + 大白话直给** | 文艺谜语人，竖屏观众 3 秒听不懂 | 事实与利害结论必须在同一轮（1～2 句内）用大白话挑明 |
| **8. 行业黑话当句翻译** | 金融/医疗/律政术语无痛感 | 专业词紧跟大白话后果（多少钱 / 判几年 / 谁死谁活） |

---

## 🚀 30 秒快速安装

### 方式一：Codex / Claude Code / Antigravity 等 Agent 工具（推荐）

一行命令克隆到本地 Skills 目录即可自动识别：

```bash
# Claude Code / Antigravity / 通用 Agent Skills 目录
git clone https://github.com/didigu-ai/drama-dialogue-doctor.git ~/.agents/skills/drama-dialogue-doctor

# Codex 用户
git clone https://github.com/didigu-ai/drama-dialogue-doctor.git ~/.codex/skills/drama-dialogue-doctor
```

安装完成后，在对话中直接输入：
> 「用 `drama-dialogue-doctor` 帮我精修下面这场短剧台词：……」

### 方式二：网页版豆包 / DeepSeek / ChatGPT / Claude（零命令行）

1. 点开本仓库里的 [`SKILL.md`](SKILL.md)，点击右上角 **Copy raw file** 复制全文；
2. 粘贴到对话框，换行附上你的短剧台词；
3. 直接发送，30 秒拿到「病灶诊断 + 精修可拍台词 + 改动对照表」。

---

## 📁 仓库结构

```text
drama-dialogue-doctor/
├── assets/
│   ├── banner.svg                   # 仓库黑金矢量横幅
│   └── dialogue-diff-demo.png       # 实测红金台词手术对比图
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

## 👤 关于作者与后续开源计划

- **作者**：**dydy迪迪咕** — 影视公司 AI 架构师｜专注 AI 短剧工业化工作流与实用 Agent Skills  
  GitHub: [@didigu-ai](https://github.com/didigu-ai) ｜ 抖音 / 视频号 / 小红书 / B站同名：**`dydy迪迪咕`**
- **后续开源预告**：
  - `drama-hook-audit`：短剧前 3 集黄金钩子 & 断章体检师
  - `drama-compliance-guard`：短剧过审排雷 & 合规平替扫描仪
  - `drama-hit-dissector`：爆款短剧结构逆向拆解器

如果这把手术刀帮你省了改稿时间，欢迎点个 **Star ⭐** 支持一下！

## License

[MIT](LICENSE) © 2026 didigu-ai (dydy迪迪咕)
