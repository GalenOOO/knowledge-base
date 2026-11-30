# academic-research-skills

本文档介绍社区 Skill 集合 `academic-research-skills`：能力、来源与安装方式。

| 项目 | 内容 |
|------|------|
| **作者** | Imbad0202 |
| **GitHub** | https://github.com/Imbad0202/academic-research-skills |
| **skills.sh** | https://skills.sh/imbad0202/academic-research-skills |
| **Stars** | 58,983 |
| **安装量** | 40.7K |

5 个技能覆盖从调研到成稿：调研、写作、审稿、系统综述筛选，由 `academic-pipeline` 按阶段调度。默认参照高等教育，学科不限。引用格式默认 APA 7.0，另支持 Chicago、MLA、IEEE、Vancouver。论文结构包括 IMRaD、主题文献综述、理论分析、案例研究、政策简报、会议论文。

每个阶段经用户确认后继续。完整性检查在 Stage 2.5 与 Stage 4.5，核对引用是否存在、主张与来源是否对应、报告的方法，以及图表是否与正文一致。实验执行、原始数据与结果复现留在研究者侧；本集合不运行实验。

```bash
npx skills add https://github.com/imbad0202/academic-research-skills
```

| 技能 | 安装量 | 功能 |
|------|--------|------|
| `deep-research` | 8.5K | 13 个 agent 的调研：全文调研、文献综述、系统综述、事实核对、苏格拉底式引导 |
| `academic-paper` | 12.1K | 12 个 agent 的写作：成稿、大纲、修订、摘要、引用检查、格式转换 |
| `academic-paper-reviewer` | 11.0K | 7 个 agent 的多视角审稿：期刊适配、三位审稿人、魔鬼代言人 |
| `academic-pipeline` | 8.0K | 10 阶段调度：检测进度、分派上述技能、记录状态 |
| `sr-screener` | 1.1K | 系统综述、范围综述与快速综述的文献筛选。两名独立审阅加第三方裁定，产出 PRISMA 2020 计数，并把文献集交给 `academic-paper` |

筛选在方案确认后逐条做出，审稿团队核对后写入报告。

**安装单个技能**：

```bash
npx skills add https://github.com/imbad0202/academic-research-skills --skill academic-paper
npx skills add https://github.com/imbad0202/academic-research-skills --skill academic-paper-reviewer
npx skills add https://github.com/imbad0202/academic-research-skills --skill deep-research
```
