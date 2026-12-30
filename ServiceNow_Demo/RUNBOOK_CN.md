# ServiceNow Modernization — 12/31 Demo Sprint Runbook V2.0

制定：2026-12-29（纽约时间）。目标是在 **12/30 结束前** 做出并冻结可运行的演示程序；12/31 不作为正常开发时间。公司 VDI 中 Claude Desktop 无 Code/Cowork/Filesystem；GitHub Copilot 剩约 1800 AI Credits；原 Repo 不可访问。假设你可以创建新本地工作目录并使用 Node/npm、.NET SDK；MSSQL 需实际确认。不要尝试绕过企业访问或数据传输限制。若 XML 本身不获准用于 AI，改用获准的脱敏材料和自建 mock。

## 1. Demo 范围与顺序

| 优先级 | 必做程度 | 内容 |
|---|---|---|
| P0 | 保证可演示 | 独立 Angular App；可展开 Navigation；已确认的菜单可路由；主页；1 个核心模块 List/Detail；Search、Filter、New/Edit/Save 至少一个完整流程；Mock/Synthetic Data；可重复启动 |
| P1 | 时间允许 | 通过共享 List/Form 组件覆盖其他已确认菜单；真实 C# Web API、EF Core + MSSQL；持久化；基本状态流转 |
| P2 | 跳过，不影响 Demo | 精准 Business Rules、复杂 ACL、审批集成、全量历史数据、外部系统连接、精细外观、全面自动化测试、上线安全与部署合规 |

**目标架构**：Angular + ASP.NET Core Web API (C#) + MSSQL。首选 EF Core + SQL Server；但 P0 允许先用 Angular mock service；第二步接 C# 内存存储；最后接 MSSQL。有 DB 但无建表权限也不等待。真实持久化仅在实际写入并重启后验证才声称完成。无权限或无 SDK 时退回可运行前端，并明确这不是完整 full-stack。

功能等效、原创企业 UI；如公司明确允许复用自研 App 设计，可保留获准设计。无需复刻 ServiceNow 平台品牌或专有界面。只使用授权内容。不要使用真实客户数据、凭证或通过 SharePoint 绕过被撤销的 Repo 权限。

## 2. 工作原则：Build first, clarify later

- 信息 UNKNOWN：记录 GAP ID，不停下来等你回复。默认使用复用组件、空状态、明确标记的 mock / placeholder。不可把示例名称当真实需求。
- Navigation 知道模块但不知道业务：建立路由及有意义的模块空状态，并标注 Planned / Not implemented；不要把未实现按钮当功能完成。
- 信息缺失影响当前主流程：优先换一个已知较多的模块；仅当环境/安全/权限阻止所有 P0 才停下来请人处理。
- 业务规则不确定：仅演示明确、简单、可逆的状态或 CRUD；不声称与原系统一致。
- 时间盒：单个问题最多 20–30 分钟；两次修复仍失败先回到最近可构建版本并记录。P2 一律不做。
- 新增功能不应破坏已成功演示的流程。每个里程碑创建本地 commit（若许可）或保存 ZIP checkpoint。
- Claude 项目不是文件系统；每次需要跨 Chat 的结果必须人工保存、上传或作为 handoff 文件传递。
- Copilot 不负责分析原始 XML 或整库文档。每次仅给当前 task 和相关规格。能手动执行的 terminal 命令自己跑。

## 3. 日程（建议时段，按剩余工作时间挪动）

| 日期 | 时间盒 | 目标 / 结束条件 |
|---|---:|---|
| 12/29 | 30 min | 建目录、Claude Project、环境检查、核对资料使用权限 |
| 12/29 | 45–60 min | XML discovery + 少量 navigation 截图；不等完整资料 |
| 12/29 | 45–60 min | Claude 定义 MVP、菜单与核心模块、生成完整 handoff |
| 12/29 | 2–3 h | Copilot bootstrap、导航、单一 List/Detail/Save：至少有能启动的前端 |
| 12/30 | 1.5–2 h | 复用页面组件扩展已知菜单，接 mock 或 API |
| 12/30 | 2 h | C# API + SQL（无权限/环境阻碍改用内存，保留 SQL 设计） |
| 12/30 | 1 h | 集成、测试、修复 P0：不加新功能 |
| 12/30 | 最后 2 h | 冻结、排练、证据截图、启动命令、备份 ZIP/commit |

如果时间不够：先放弃 P2，再放弃 P1 的页面覆盖及 SQL 集成，不要放弃 P0 核心流程。12/30 最迟结束前完成可靠版本，不把当天剩余时间花在精确还原上。

## 4. Step-by-step：谁做什么、何时继续

| Step | Owner | 操作 / 文件 | 产出与通过条件 |
|---|---|---|---|
| 0 | You | 新建文件夹、核对文件使用许可、环境命令见下面 | 确认可运行 Node/.NET 或记 blocker，Claude Project 已建立 |
| 1 | Claude | 复制 01_Claude/00_PROJECT_INSTRUCTIONS.md；新 Chat 发送 01_DISCOVER.md | 明确 App 名称、材料与本地 XML 扫描办法。无需审批每一步 |
| 2 | You | 用 04_Tools/scan_xml.py 或 Claude 生成的 parser 扫描获准 XML；检查输出；仅上传批准的摘要。进入 ServiceNow 看完整 Navigation，选最清楚模块 | inventory.json + 已知模块、最多 2–3 张脱敏截图。若 XML 无法读，跳过 |
| 3 | Claude | 执行 02_MVP_ANALYSIS.md | 导航清单、确认/推断/未知、一个 vertical slice。资料不够就先做带明确假设的 mock |
| 4 | Claude | 执行 03_HANDOFF.md | 生成 docs、配置、API 合同、SQL 初稿、验收测试、task files。不可因无全部字段停下 |
| 5 | You | 下载 handoff 到新本地项目；复制 02_Copilot/copilot-instructions.md；记录当前 credits | 规格能在 VS Code 找到；不必有远程 Repo |
| 6 | Copilot | 01_BOOTSTRAP.md | Angular 可启动，原创 App Shell，C# 骨架仅当 SDK 可用。记录实际运行命令；一旦成功就 checkpoint |
| 7 | Copilot | 02_NAV_AND_SLICE.md | 已确认导航路由全部可点；至少一个列表到详情、搜索、编辑/保存的 mock 流程。此时即有 demo |
| 8 | You | 手工启动与点击核心流程，截图，记录 credits 与问题 | P0 实际通过或创建 defect；不可只看代码声称通过 |
| 9 | Copilot | 03_EXPAND.md（仅有时间执行） | 共享组件覆盖更多已知模块；未知仅标记 placeholder |
| 10 | Copilot | 04_BACKEND_DB.md（仅有环境和时间执行） | API 首先用内存 adapter；若本地 MSSQL 可访问则使用 EF Core + SQL；否则留下可执行 migration/schema 与 blocker |
| 11 | Copilot | 05_INTEGRATE.md | UI 调 API 或可配置 mock fallback；验证 create/update/read；不做真实外部调用 |
| 12 | You + Claude | 导出实际 test/build logs、截图、三种存储模式与限制；发送 04_QA.md | 只列会影响 Demo 的 P0/P1 缺陷；Claude 无法直接验证 UI 就标为未验证 |
| 13 | Copilot | 06_FIX_AND_FREEZE.md | 先修 P0，最多两轮；保存最终可复现启动文档、测试结果、known limitations |
| 14 | You | 使用 03_Templates/DEMO_CHECKLIST.md 排练；保存最终 checkpoint | 可从干净启动进入演示；演示时明确 Mock/DB 模式和未实现功能 |

## 5. Windows 操作

新目录例子（PowerShell）：
```powershell
mkdir C:\Work\ServiceNowDemo
cd C:\Work\ServiceNowDemo
mkdir source_xml
mkdir evidence
mkdir handoff
mkdir app
node --version
npm --version
dotnet --list-sdks
python --version
git --version
```
路径自行替换，公司不允许某目录时用批准的位置。Python 可用时：
```powershell
python -B .\scan_xml.py --input .\source_xml --output .\evidence\xml_inventory.json
```
若 Python 不可用，不花 Copilot 额度排查安装；直接使用已知截图、XML 根节点/少量授权片段或人工菜单树。若公司上传失败原因不明，先核实是否是安全策略而非大小问题。

Bootstrap 后 Copilot 必须把实际命令写入 README，而不是固定假设版本。典型命令：
```powershell
cd .\frontend
npm ci
npm run build
npm start
# 另一个 terminal
cd .\backend
dotnet build
dotnet run --project <actual-api-project>
```
首次安装没有 lockfile 时用 npm install 并保存生成的 lockfile；SDK、Angular 版本选择当前实际可用且兼容的版本。不要使用未经批准的依赖源、升级系统、配置生产连接或擅自安装权限受限软件。SQL Server endpoint 使用经批准的 sandbox/dev/local instance；连接串以环境变量或本地安全配置提供，不写入 repo。若 DB 缺失不要安装整套 SQL Server 阻塞 Demo。

## 6. 1800 Credits 控制原则

Budget 只是人为阶段上限，不是平台可预测的硬限制。每次 agent 执行前后自己查看实际余额。建议预留 300 用于修复/紧急工作。P0 完成之前不要做全量页面/高级测试。
| 用途 | 人为预算上限 |
|---|---:|
| Bootstrap | 150 |
| Navigation + core vertical slice | 450 |
| Reusable page expansion | 250 |
| C# API & SQL | 350 |
| Integration | 200 |
| Fix & Freeze | 100 |
| Reserve | 300 |
| Total | 1800 |

先用低成本/企业允许的模型。每次只给一个阶段，避免整个源码库或原始 XML 进入上下文；不要反复 Plan。每个阶段记录真实消耗。超过该阶段预算、剩余不到 300 或距冻结不到两小时：立即降级到已能演示版本，只修 P0。若独立阶段需要长 Agent 循环，及时停下，不要期待 Prompt 能强制平台费用上限。Claude 生成简短修复指令，你手动执行常规 npm/dotnet 命令，Copilot 只做多文件编辑。

## 7. Demo 故事线（3–5 分钟）

1. 打开新的独立门户，展示已识别的业务菜单和首页。
2. 点击一个已验证模块的 List，搜索/筛选一条合成记录。
3. 进入 Detail，编辑字段或者创建一条新纪录并保存，返回列表验证结果。
4. 如果接入 SQL：展示重启后记录仍在；仅在验证通过时说真实持久化。否则明确是 Mock 或内存 API（会重置）。
5. 展示第二个已实现页面或其他导航占位，明确哪些暂未实现。
6. 总结：当前实现是独立 MVP，后续补充真实业务规则、权限和集成。不要把 Demo 当 production-ready。

验收以实际功能/测试/截图为准。最终 README 写清楚真实覆盖数量、当前模式、启动命令与已知限制。
