# Saysheji OS 主程序 · Saysheji OS Core
**你不在电脑前，公司照样有人回答员工、记录资料、每天自我检查。**
**Your company keeps answering staff, recording work and checking itself, even when nobody is at a keyboard.**

> Saysheji Saysheji OS · saysheji-os

## 中文
### 它帮你做什么
- 员工在 Lark 群里问 Gate bot，答案来自公司 wiki；要加、查、改记录，也是在群里按一张卡就完成。
- WhatsApp 群、bot 私聊或 Lark 表单里的事情，Watcher 先起草成记录，负责的人按了卡才写进 Data Hub。
- 会计、CRM 等其他软件的资料，由 Pipe 单向复制进 Data Hub 的 Mirror 表，不用人手搬。
- 每天有 Auditor 检查 wiki 和 Data Hub，有 Support bot 收员工的问题报告，有 heartbeat 和备份看住每台机器。
- 你出门在外，用 Lark 私聊就能叫到自己的 Claude Code（Remote Port）；有人离职时，一步一步帮你收回权限。

### 适合谁 / 不适合谁
- 适合：已经用 Boss PA 主程序把 registry 和 Data Hub 建好、公司日常在 Lark 上跑的小公司老板（Chief）。
- 不适合：还没装 Boss PA 主程序的人；公司不用 Lark 的人；只有一台笔电、没有常开桌机的人。

### 装之前要有
- Boss PA 主程序（`boss-pa-second-brain`，里面的 `my-second-brain` 要 v5.0.0 或以上），而且已经做完后半段：registry 和 Data Hub 都在那里。
- 公司自己的 Lark。Starter 方案下，Gate bot 的记录功能要等升 Pro 才能用。
- 一台永不睡眠的桌上型 Mac 当公司电脑（Mac mini 就够）。笔电会被拒绝。
- 那台 Mac 上要有 Claude Code、Node、`lark-cli`，以及给 Super Admin 远程维护用的 Tailscale。

### 怎么装
最简单：打开 Boss PA 训练网站 bosspa.saysheji.my 的「安装」页，复制那段 prompt 贴进 Claude Code。

想自己打指令的话：

```bash
npx skills add -g Say-Sheji-Group-Sdn-Bhd/saysheji-os
```

它会列出两个 skill，`saysheji-os` 和 `saysheji-os-someone-leaves`，两个都要选。公司电脑本身照 `saysheji-os/references/set-up-the-company-computer.md` 一步步设置。

### 装好之后怎么开始
开一个新的 Claude Code session，直接说你要加哪一台机器，中英文都可以：
- 「加一个 Gate bot」、「add a Watcher」、「加一条 Pipe」、「add my Remote Port」、「加稽核员」
- 有人要走：「X 离职了」

Boss PA 主程序先做老板那一半（registry、分享、app），再交给这个 skill 做机器那一半。

### 它不会做的事
- 不会在没人按卡的情况下写记录。Gate bot 和 Watcher 只在当事人按下 Lark 卡片时，用那个人自己的登录写入。
- 涉及钱的记录要等审批人；没人理会提醒、转给后备审批人，7 天后作废，不会写入。
- Pipe 不删任何一行；有人离职，他做过的东西也一样不删。
- 每台机器有自己的 Lark app，只拿 registry 给它的权限。Gate bot、Watcher、Auditor 里的 AI 模型不带任何工具。
- Watcher 不读一对一的 WhatsApp 聊天，也不发 WhatsApp 讯息。
- Remote Port 的七类敏感指令（发讯息、删除、改权限、发布、钱的指令等），只有你本人在那张卡上按了才执行，打字说 yes 不算。
- App Secret、API key 不会出现在指令、聊天或档案里，由你自己在 Terminal 输入。API key 开关默认关闭，你开口才开。

### 更新
跟其他 Boss PA skill 一起，用 boss-pa-update 更新，先更新 Boss PA 主程序，再更新这个。更新只换 skill，不换机器正在跑的程序：更新后开新 session 说「把新版套到我的机器上」，它会列出哪些机器是旧版，你说 yes 才逐台换、重启、检查。公司电脑另外在维护资料夹里用 `./maint apply-update` 更新。

技术细节看 `saysheji-os/references/` · Technical detail: `saysheji-os/references/`

## English
### What it does for you
- Staff ask a Gate bot in a Lark group and get answers from the company wiki; adding, finding or changing a record is one card press in the same chat.
- Messages from a WhatsApp group, the bot's private chat or a Lark Form become draft records from the Watcher, written into the Data Hub only after the responsible person presses the card.
- Data from your other software (accounting, CRM and so on) flows one way into a Mirror table of the Data Hub through a Pipe, with no manual copying.
- Every day the Auditor checks the wiki and the Data Hub, the Support bot takes staff problem reports, and a heartbeat plus a backup watch every machine.
- Away from your desk, you reach your own Claude Code from a Lark private chat (the Remote Port); when someone leaves, it walks you through taking their access back, step by step.

### Who it is for
- For: small company owners (the Chief) who already built their registry and Data Hub with the Boss PA core and run the company on Lark.
- Not for: anyone without the Boss PA core installed, companies not on Lark, or anyone with only a laptop and no always-on desktop.

### Before you install
- The Boss PA core (`boss-pa-second-brain`, with its `my-second-brain` at v5.0.0 or later), set up through its second half: the registry and the Data Hub live there.
- Your company's own Lark. On the Starter plan, a Gate bot's record features wait for Pro.
- A desktop Mac that never sleeps as the company computer (a Mac mini is enough). A laptop is refused.
- On that Mac: Claude Code, Node, `lark-cli`, and Tailscale for the Super Admin's remote maintenance.

### Install
Simplest: open the Install page on the Boss PA training site bosspa.saysheji.my, copy the prompt, and paste it into Claude Code.

If you prefer the command:

```bash
npx skills add -g Say-Sheji-Group-Sdn-Bhd/saysheji-os
```

It offers two skills, `saysheji-os` and `saysheji-os-someone-leaves`: take both. The company computer itself is set up by following `saysheji-os/references/set-up-the-company-computer.md`.

### Start using it
Open a new Claude Code session and say which machine you want, in English or Chinese:
- "add a Watcher", "加一个 Gate bot", "加一条 Pipe", "add my Remote Port", "加稽核员"
- When someone leaves: "X 离职了" or "X is leaving"

The Boss PA core does the Chief's half (registry rows, sharing, the app), then hands over to this skill for the machine's half.

### What it never does
- It never writes a record without a press. The Gate bot and the Watcher write only when that person presses a Lark card, under their own login.
- Money records wait for their approver; an unanswered card is reminded, passed to the backup approver, and expires unwritten after 7 days.
- A Pipe never deletes a row, and nothing a leaver made is deleted.
- Each machine has its own Lark app and only the access the registry gives it. The AI model inside the Gate bot, Watcher and Auditor runs with no tools.
- The Watcher never reads a one to one WhatsApp chat and never sends a WhatsApp message.
- The Remote Port runs its seven guarded kinds of command (messages, deleting, sharing changes, publishing, money commands and more) only when you press that card yourself; a typed "yes" does not count.
- App Secrets and API keys never go on a command line, into chat or into a file; you type them into Terminal yourself. The API key switch is off by default and only turns on when you ask.

### Updates
Update with boss-pa-update together with your other Boss PA skills: the Boss PA core first, then this one. An update changes the skill, not the code your machines run: afterwards, open a new session and say "apply the new version to my machines". It lists which machines are older and swaps, restarts and checks each one only on your yes. The company computer is updated separately with `./maint apply-update` in its maintenance folder.

---
MIT License. Derived from an MIT-licensed original; see LICENSE. © 2026 Say Sheji Group Sdn Bhd for the changes.
Saysheji · 说清楚，做到底。
