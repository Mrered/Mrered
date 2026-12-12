<div align="center">

# Mrered Cio

AI 智能体技能开发 / 文档工具与开源平台构建

[![GitHub followers](https://img.shields.io/github/followers/Mrered?style=social)](https://github.com/Mrered)
[![Resume](https://img.shields.io/badge/Resume-Mrered%2Fresume-0f766e?style=flat-square)](https://github.com/Mrered/resume)
[![Presto Agent Skills](https://img.shields.io/badge/Project-Presto%20Agent%20Skills-b5432e?style=flat-square)](https://github.com/Presto-io/Presto-Agent-Skills)

</div>

## 正在重点开发 [Presto Agent Skills](https://github.com/Presto-io/Presto-Agent-Skills)

我在 [Presto-io](https://github.com/Presto-io) 把教学、文档、研究和工程中的真实任务做成可复用的 AI 智能体技能。我负责梳理任务规则、编写技能说明、开发配套模板与校验脚本，并验证技能在目标环境里的行为。

### 整套技能如何设计

- **统一定义，按需展开。** 以统一的 `SKILL.md` 定义任务何时触发、需要哪些输入、交付什么以及怎么验收。细则按需读，模板和脚本随技能目录分发，多步任务直接复用已有技能。
- **可审阅、可验证地交付。** 让智能体处理判断和编排，把能重复执行的转换、排版与校验交给脚本。文档类任务先形成可审阅的 Markdown，产物通过检查后再交付。已实现版本管理的工作流会保留上一版，失败时保护已有成品。
- **共用任务规则，按环境适配。** 让同一套任务规则服务不同智能体，安装路径、权限和工具依赖写入各端适配说明。用自动检查验证产物，用实机测试确认运行环境，涉及人工判断的环节保留审阅。

### 技能一览

- **教学与教务**　[授课讲义](https://github.com/Presto-io/Presto-Agent-Skills/blob/main/skills/course-handout/SKILL.md)、[教学设计整包](https://github.com/Presto-io/Presto-Agent-Skills/blob/main/skills/teaching-design-package/SKILL.md)、[期末教学材料](https://github.com/Presto-io/Presto-Agent-Skills/blob/main/skills/end-of-term-teaching-materials/SKILL.md)、[调课单](https://github.com/Presto-io/Presto-Agent-Skills/blob/main/skills/tiaokedan/SKILL.md)、[学校课件](https://github.com/Presto-io/Presto-Agent-Skills/blob/main/skills/school-pptx/SKILL.md)、[学生证明](https://github.com/Presto-io/Presto-Agent-Skills/blob/main/skills/student-certificate/SKILL.md)
- **职业发展与认证**　[毕业生简历](https://github.com/Presto-io/Presto-Agent-Skills/blob/main/skills/graduate-resume/SKILL.md)、[职业技能理论卷](https://github.com/Presto-io/Presto-Agent-Skills/blob/main/skills/vocational-theory-exam/SKILL.md)、[职业技能实操卷](https://github.com/Presto-io/Presto-Agent-Skills/blob/main/skills/vocational-practical-exam/SKILL.md)、[职业技能试卷包](https://github.com/Presto-io/Presto-Agent-Skills/blob/main/skills/vocational-exam-package/SKILL.md)
- **研究与写作**　[深度研究](https://github.com/Presto-io/Presto-Agent-Skills/blob/main/skills/deep-research/SKILL.md)、[专业设置调研报告](https://github.com/Presto-io/Presto-Agent-Skills/blob/main/skills/professional-research-report/SKILL.md)、[循证工作总结](https://github.com/Presto-io/Presto-Agent-Skills/blob/main/skills/evidence-backed-work-summary/SKILL.md)、[公文](https://github.com/Presto-io/Presto-Agent-Skills/blob/main/skills/gongwen/SKILL.md)、[党员学习笔记](https://github.com/Presto-io/Presto-Agent-Skills/blob/main/skills/party-member-study-notes-cn/SKILL.md)
- **工程维护**　[Presto 工具链与升级](https://github.com/Presto-io/Presto-Agent-Skills/blob/main/skills/presto-toolchain-and-upgrade/SKILL.md)

## 技术栈

![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Svelte](https://img.shields.io/badge/Svelte-FF3E00?style=flat-square&logo=svelte&logoColor=white)
![Astro](https://img.shields.io/badge/Astro-BC52EE?style=flat-square&logo=astro&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=github-actions&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Typst](https://img.shields.io/badge/Typst-239DAD?style=flat-square)
![Markdown](https://img.shields.io/badge/Markdown-000000?style=flat-square&logo=markdown&logoColor=white)

## 代表项目

| 项目 | 说明 |
| --- | --- |
| [Presto DSH Plugin](https://github.com/Presto-io/Presto-DSH-Plugin) | 面向 DeepSeek Harness 的 Presto 插件项目 |
| [Presto](https://github.com/Presto-io/Presto) | Markdown -> Typst -> PDF 的桌面/Web 文档转换平台 |
| [Presto Homepage](https://github.com/Presto-io/Presto-Homepage) | Astro 官网，嵌入真实 UI Showcase 与下载/文档入口 |
| [template-registry](https://github.com/Presto-io/template-registry) | 模板发现、提取、编译预览、索引生成和 CDN 部署 |
| [presto-official-templates](https://github.com/Presto-io/presto-official-templates) | 公文、实操教案、授课进度计划等官方模板 |
| [create-presto-template](https://github.com/Presto-io/create-presto-template) | 面向模板开发者的交互式 CLI 脚手架 |
| [resume](https://github.com/Mrered/resume) | 个人简历站，已迁移为 Astro 项目 |

## 也做这些

- 电力专业教学：电子技术、电力电子、电气设备控制、高压电器装配、电气装置安装。
- 班级治理：规则、组织、公开流程、复盘机制和低成本协作。
- 硬件与嵌入式：示波器、万用表、信号发生器、立创 EDA、4 层 PCB、ARM/JTAG、Simulink。
- 个人基础设施：Homebrew Tap、Docker Compose、监控、云平台部署和 GitHub Actions 自动化。

## 联系

- GitHub：[github.com/Mrered](https://github.com/Mrered)
- Blog：[cio.mre.red](https://cio.mre.red/)
- Email：`mrered@proton.me`

---

<div align="center">

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=Mrered&show_icons=true&hide_title=true)

</div>
