# DEVLOG

## 2026-12-03 16:45 +08
- 改了什么：update-loop 去重：记录布局、蒸馏、steps-before-content、三行简报、重复失败才加案例这些通用机制原本逐步复述检查技能 skill-authoring 的内容，现改为指向 skill-authoring § Experience records + § Skill kind（唯一家），只留本域观察点（footing）、记录文件（pitfalls/tendencies）、晋升目标（flow/footings）与案例入口。
- 为何：用户 2026-12-03 下令跨家去重，同类内容只住一个家。
- 涉及：`references/update-loop.md`、`DEVLOG.md`；README 未涉及此细节，未改；无小节增删，关联记录未改。

## 2026-12-01 12:20 +08
- 改了什么：①示例文件里原来那组「缓存」的四档成品讲法删掉，改成一份空索引，说明案例只从使用中的失败记录里来。②更新循环加第 5 步：同一种听错档位的失败在原则之外仍重复出现，才补一个真实案例，并指回对应记录，不写凭空编的案例。③`flow.md` 里「不要替换用户已有的词」改成肯定句「沿用用户已经在用的词」。④入口文件路由表里示例那一行的说明、关联记录同步。
- 为何：用户要求先写原则，原则多次失败再补具体例子；凭空编的例子容易被当模板照抄，违背规范里「需要判断的地方不预置现成答案」。禁止项没有配对的肯定句，按规范改成肯定写法。这两处本应在写的时候就对照规范发现，而不是等检查。
- 涉及：`examples/case-index.md`、`references/update-loop.md`、`references/flow.md`、`references/cross-reference.md`、`SKILL.md`、`DEVLOG.md`；两份 README 未提到示例内容，无需改。

## 2026-12-01 11:49 +08
- 改了什么：新建技能。①核心是「先判断听的人在这个话题上站在哪里，再按那个位置讲」，分四档：已知里的自己的领域和试过，陌生里的已知领域旁边的盲区和完全未知；每档写了听的人有什么、要达到的结果、边界、怎么判断讲到了。②边界划清：决策（什么该问用户）归工作流程技能和用户的决策画像，语言习惯（默认用比喻还是讲故事）归用户的画像，这个技能只管「怎么让人听懂」。③加载方式定为常驻自动，叫法为「说人话」「讲明白」，类型为演进型，附带更新循环和两份经验记录文件（踩坑、倾向）。④两份 README、一个四档对比的示例、关联记录一并写好。
- 为何：用户要一个让 AI 在干活、交流、设计等方面都有人味的技能，经讨论确定单开一个技能作为唯一来源，其他技能只放指针；并明确「有人味」是让人怎么听懂，不是外行人才需要，也不等于决策和语言习惯。
- 涉及：`SKILL.md`、`references/`（`flow.md`、`footings.md`、`update-loop.md`、`cross-reference.md`）、`examples/case-index.md`、`memory/`（`pitfalls.md`、`tendencies.md`）、`README.md`、`README-EN.md`、`kind.txt`、`AGENTS.md`、`.gitignore`、`DEVLOG.md`。「试过」与「自己的领域」的实际区别和是否需要第五档，留待用下来再定（写在 `footings.md` 末尾）。
