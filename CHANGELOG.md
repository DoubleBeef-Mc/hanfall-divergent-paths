# Changelog

## v40 (English summary)

v40 is a fix-and-content release on top of v39, driven by two playtests (74 Chinese findings, 181 English findings).

- **Chinese findings (74):** 69 fixed and verified on screen, 1 fixed but not seen on screen (#50), 4 partly fixed (#6, #27, #30, #71), 0 left unfixed.
- **English findings (181):** 164 fixed and verified, 4 fixed but not seen on screen (#84, #127, #130, #166), 2 partly fixed (#72, #140, both pacing/balance), 1 kept on purpose (#40, Zhao Ci's side: a disagreement about the history), 1 already fine, 9 positive notes.
- **Flow:** dialogs queue instead of stacking; End Month always advances on the confirm click; a report every month; personalised guide; early months bring a decision when nothing else happens; quick-jump rail on Dossier / Chronicle / River; disabled orders say why.
- **History and forks:** eight former news-only anchors (184/4 to 188/2) are now real 2–3 option choices with a divergence preview; anchor choices you cannot afford are disabled with the reason; changed history is struck through on the full river; divergence shown = divergence added.
- **Numbers:** one source for garrison, yield, success and win chances; integer, self-consistent month reports; join and event troop amounts scaled; Han AI keeps to the historical fronts before 184/10.
- **People and art:** 12 new people (74 playable, plus Emperor Ling as a non-playable dossier figure; Ma Yuanyi playable with his own Tang Zhou fork); 54 of 63 v39 portraits redrawn, new portraits for the 12 new people, age stages matched.
- **Saves:** the top Save button opens a save panel (3 slots, export/import, undo last month, backup); undo returns to the start of last month.
- **English and accessibility:** full English UI with British spelling and one set of terms; buttons named by their visible text.
- **Still open:** pacing/balance not retuned as a whole; a Lu Zhi start changes the 184/10 picture; Liu Yu and Zheng Xuan still look alike and four v38 age-stage sets keep the older style.
- Final regression: see the PR description.

Per-item reports are kept with the build sources (`v40/fixzh_REPORT.md`, `v40/fixen_REPORT.md`, `v40/portraits_REPORT.md`), not in this repository.

---

## v40（中文说明）

成品：`hanfall-v40.html`，单文件，可离线玩。在 v39 上按层叠加：content → numbers → battle → flow → text → misc → art → fixzh → fixzh2 → fixen → final → final2 → final3。

### 统计
- **中文试玩问题（74 条）**：已修并在画面上确认 **69**，修了但没在画面上确认 **1**（第 50 条），部分修复 **4**（第 6、27、30、71 条），未修 **0**。逐条见 `v40/fixzh_REPORT.md`。
- **英文试玩问题（181 条）**：已修并确认 **164**，修了未确认 **4**（84、127、130、166），部分修复 **2**（72、140），有意不改 **1**（40，史实看法不同），本来就没问题 **1**，正面评价 **9**。逐条见 `v40/fixen_REPORT.md`。
- 立绘逐项状态见 `v40/portraits_REPORT.md`。
- 收尾测试（final2/final3 版）：中文刘备、中文曹操、英文曹操各打到 185 年 2 月，英文孙坚打到 184 年 8 月，马元义三条路线都走了一遍；每局都没有页面错误或控制台错误。
- 最终回归（最终构建，真实点击，0 页面错误、0 控制台错误）：中文刘备 12 个月、中文曹操 12 个月、英文曹操 12 个月、英文孙坚 6 个月、马元义处决线与出逃线、存档面板（存/读/导出/导入/撤销）、184/4 新闻大事抉择。

### 流程
- 弹窗排队：结算报告、历史大事、人物事件、回执、里程碑一个接一个弹，不再叠在一起盖住按钮。
- 「结束本月」：还剩行动点时，第一下会提示「再点一次确认」，第二下一定推进。每个月都有结算报告，标题写成「184年9月 · 结算报告（现为 184年10月）」。
- 开局不再自己弹出洛阳城池卡；引导按你选的人物来写（「你是刘备…」），也只出一条。
- 184/2–184/7 这几个月，如果当月什么事都没发生，军师会带来一个抉择（流民、诏令等），前期不再空转。
- 编年里没有大事的月份记一行「本月天下无大事，史书无载。」
- 档案、编年、长河页顶部有快速跳转栏（地图 / 行动 / 长河 / 编年 / 档案）。
- 行动用完后，每张行动卡都写明原因（「本月行动已用完 · 下月恢复」）；卡片顺序固定；目标下拉框分组、加了标注。
- Esc 会先问「回到标题？」，并且自动存档；标题页「继续上局」可以用。
- 金钱不够时「筹粮」变成「就地征粮」：不花金，名望 -2，不会因为没钱没粮卡死。

### 数值与平衡
- 城池卡、战斗、HUD 用同一套守军和产出数字；成功率、入伙带兵也只有一个来源。驻军列表加了一句说明：城的「守军」和各人自带的「兵力」分开算。
- 结算报告以月初为基准，只用整数，报头、汇总、军师点评三处一致；俸禄不再重复一行；「时间线」栏和报头的偏差能对上；历史大事选项本身花了多少也单列出来。
- 偏差：按钮上写多少，实际就加多少。
- 招揽入伙带兵 = 对方兵力 30% + 150（上限 1,800）；事件入伙带对方兵力的 5%（60–600），不会再一次送上万兵。
- 新加的抉择里，兵力奖励和代价按你现有兵力的 8–25% 计算（60–800），大小随你的规模变化。
- 184 年 10 月之前，汉军 AI 只在史实战线（颍川 184/4、汝南 184/6）收复黄巾城池，黄巾不会一开局就崩。
- 敌对武将开局不和你同城；为汉室效力的人物，开局所在城归汉室。
- 「撤销上月」回到上个月**月初**的状态（以前回到的是行动已经花掉之后）。

### 战斗
- 点一次就开战；胜率低于 15% 才多一道确认，低于 25% 时提示「不建议」并给出建议兵力。
- 每场仗在开局、中段、危急三个时刻停下来等你下令，也可以选「自动结算」。
- 准备页只有一个胜率，换阵型、换计策时胜率跟着变；战斗中顶部保留城名。
- 前三个月有能打赢的「剿匪」小仗，以后每隔几个月再出现，奖励粮、金和降卒。
- 战报不再粘连，句尾没有多余的「退」字；攻城失败会以「宛城之战」这样的战名写进编年。

### 历史大事与分叉
- **原本只当新闻记录的大事，现在也能选**：184/4、184/11、185/2、185/11、186/3、187/6、187/10、188/2，各给 2–3 个选项，并且先标出偏差变化。只有 188/3、189/8 仍然只记录。
- 关键大事的选项都先标出偏差（「偏差 +21」「偏差不变」等），和实际加的完全一致。
- 付不起的改史选项（184/10 送药救张角、188/8、189/9）按钮变灰，写明缺什么，不会再「点了改史，结果照史实走」。
- 救张角的按钮写清净兵力变化；「截囚车救卢植」写明 兵 -300、卢植带来多少兵、净变化多少。
- 张角被救活后，184/12 的选项和说明不再写「按史实：黄巾瓦解」。
- 全屏长河里，本局改掉的史实标签加删除线，标注「本局已改」，鼠标停上去能看到实际发生了什么。
- 长河「史实 / 分支」标签分开（全屏和地图上的小长河都改了）；节点点开能看对照快照；长河顶部的说明每次打开都按当前进度重写。
- 史实主线不再混进演义情节（桃园结义只记在你的分支上）；远方城池不会无故易手；宛城 184 年 12 月前打不下来。
- 改史之后，下个月的结算不会把同一件事再算一遍。

### 人物
- 新增 12 人：张让、赵忠、蹇硕、何后、唐周、贾诩、荀彧、荀攸、李傕、徐荣、马元义（可选），以及刘宏（汉灵帝）。共 74 人可选。
- **刘宏**：洛阳的档案人物，按设计不能选，189 年 4 月去世；不能被招揽、结交或刺杀。
- **马元义**：洛阳开局。184 年 2 月底唐周告密：可以等着伏诛（结局）、出逃，或者杀掉唐周走分叉（偏差 +12 / +18）。
- **卢植开局**：营于广宗城外的甘陵，广宗仍属黄巾，张角守城（后汉书·卢植传「筑围凿堑」）。
- 吕布 184 年为「丁原麾下」；公孙度、丁原的官职改了；孙坚档案改为阳人之战破董卓军（原来写成破吕布）；宛城说明改为张曼成 184 年 6 月被杀、赵弘和韩忠继守。
- 选人页：卡片加宽到 300 px，下方写「另外 71 人」；为汉室效力的人物若开局城在地图上属于别的势力，卡上会说明；确认栏不再盖住刚点的那张卡。

### 立绘
- v39 的 63 张里重画了 54 张，新增 12 张；标题四张、刘备/曹操/袁绍、张角/张宝/张梁、波才/程远志 都已经是不同的脸。
- final2 新画：波才、彭脱、赵慈、刘宏、马元义，以及一张通用女性脸（替换和貂蝉相同的那个通用槽）；高顺、鲍信、夏侯渊重画第二次。
- 修改：刘焉的式盘、简雍的灯、刘备中年的剑格、董卓老年的袍子、何进的颜色（含两个年龄段）；孙坚中年、老年重画。
- 年龄段立绘：刘备、曹操、袁绍、张角、董卓、蔡邕、何进、孙坚都换成新脸，和默认立绘一致。

### 文本与英文
- 界面上不再出现内部字段（cls:、gold:、captive）；标题重复、文字粘连、全半角混用都清理了；「部曲」统一为「兵力」（李傕保留「董卓部将」）。
- 英文版全部英文化：长河、工坊示例 Mod、出处、人物字号/籍贯/生卒（拼音），战场上的「我/敌」字也去掉了。英式拼写，术语统一（Orders / Renown / Dossier / Chronicle）。
- 地图小长河、编年、图例等处的分隔和字距统一。

### 存档
- **顶部「存档」按钮打开存档面板**：3 个槽、导出/导入存档码、撤销上月、找回备份局；从面板导入后直接进入那一局。
- 自动存档；存档码压缩后约 6–7 千字符，可以一键复制。
- 读档、覆盖都要确认；读完直接回到地图；新开一局前自动备份。
- 确认结算报告后马上存档，关掉页面再「继续上局」，不会把上个月重算一遍。

### 无障碍
- 按钮的读屏名称用按钮上的文字：人物卡「档案：张角」、序章按钮、设置按钮，以及回执、里程碑上只有图标的关闭按钮。
- 不再出现「按钮」「（officerGrid）」这类占位名，也不再有中英混写的名称。
- HUD 数字和报告徽标之间有分隔，读屏不会连成一串。

### 仍未解决
- **节奏与平衡**没有整体重调，只做了局部调整（剿匪小仗、前期抉择、入伙带兵、黄巾城池守到史实战线）。前期攻城失败后兵少，仍然没有专门的翻身路线。（中文 30、英文 72/140 部分修复）
- **卢植开局**让 184/10 的局面一开始就不同（张角困守广宗），没有单独平衡。
- **立绘**：刘虞和郑玄仍然相像；吕布、关羽、张飞、貂蝉的年龄段立绘还是 v38 的旧画风；通用槽 D2、D8 仍是貂蝉的年龄段图。
- 军师建议的措辞没有按人物属性区分（中文 27 部分修复）。
- 修了但没在画面上确认：中文 50（唐周时序文案）；英文 84、127、130、166。
- 有意不改：赵慈仍在黄巾一方（186 年南阳起事、杀太守秦颉）；陶谦 184 年前任「幽州刺史」保留（后汉书·陶谦传）。
