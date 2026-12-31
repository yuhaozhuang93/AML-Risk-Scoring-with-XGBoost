# Jira / Confluence via API with GitHub Copilot CLI
## One-day Demo Sprint — 2026-12-31

### 目标
在公司批准的 VDI / 开发环境中，利用 Manager 提供的 Jira POC，通过 Python 只读访问
Jira Data Center 和（假设）Confluence Data Center，再由 GitHub Copilot CLI 从自然语言
选择查询、执行本地脚本、解释 JSON 证据。最后演示 Jira 查询、Confluence 页面读取、
两源联合分析。无 Web UI、数据库、长期索引、MCP server、自建 LLM API、自动写回。

**前提**：截图证实 Jira Data Center；Confluence 版本、认证方式、context path 和权限尚未确认。
必须用公司环境验证。若是 Cloud 或 PAT 不可用，不要套用 DC API 或找绕过 SSO 的方法。
申请批准的接口/凭据，必要时降级为 Mock。未经授权不得把具体业务内容发送给任何 AI。

### 截图中已知的参考实现
- Jira README：Python 3.9+，标准库，Jira REST，只读 HTTPS，JSON 输出。
- jira_risk.py：指定字段、JQL search /rest/api/2/search、分页、issue links、due date flags。
- test_jira_risk.py：依赖方向、分页、overdue/unassigned/unresolved 的单测。
- README 的实际变量为 JIRA_BASE_URL/JIRA_PAT；另一个 Suggestion.txt 写 JIRA_URL/JIRA_TOKEN。
  统一用现有脚本中的 JIRA_BASE_URL/JIRA_PAT，不再创建第二套别名。
- 截图中 linked issue 来自 issuelinks 内嵌字段，不保证包含完整 linked issue 信息。
  保留关系方向；无足够状态事实则标 unknown，不将缺失信息视为确认 blocker。
- 截图不是完整源文件。优先取得 Manager 的原始 README 和 .py/.test files；没有则让 Claude
  基于可见接口独立实现最小兼容版本，明示哪些是假设，不宣称完整重建。

### 成功标准
P0（明天必须）：
1. Python 只读 Jira：指定一个项目，取有限 issue，输出 JSON 和 source issue keys。
2. Python 只读 Confluence：已知 Page ID，取 title/space/version/source link 和有限 page text。
3. Copilot CLI 能根据自然语言选择并请求执行对应查询，按真实返回证据回答。
4. 双源联合 Demo：一个 Jira 项目 + 一个已知 Confluence page；回答区分事实、推断与未知。
5. 输出标明 LIVE / MOCK / ERROR；不自动把出错的 LIVE 替成 MOCK。
6. 无 PAT in repo/logs/prompts；只有 GET 白名单端点，HTTPS/认证/权限检查，
   读取范围和限额可见；不默认读取 comments/attachments/descendants/全站数据。
P1（有余力）：限定 space 的 CQL 搜索、分页、选择相关 page、简洁输出；不要为了 P1 延误 Demo。

## Step 0 | 09:00–09:45 | 你本人（无需 AI）
1. 在公司 VDI 新建一个小目录，例如 C:\GitRepository\Jira_Confluence_CLI_POC
   （不要混进 FCC RA 或其他公司项目）。优先复制经理的 source files。
2. 使用 PowerShell，在此目录运行：
   ```powershell
   python --version
   git --version
   Get-Command copilot
   copilot --version
   ```
   Python 3.9+；如 CLI 不存在或组织策略未开启，通过批准渠道申请，不自行安装/绕过。
   请选择真正的 GitHub Copilot CLI，非旧的只生成 shell 建议的 CLI 接口。
3. 确认 Jira/Confluence 是否 Data Center、准确 base URLs（含 context path，如 /jira、/confluence）。
   选择一个你有读取权限的低敏感 demo project、真实 issue key 及一页批准使用的 Confluence Page ID。
   记录在本地非 secret 配置或便签；不要放到未经批准的 AI 服务。
4. 使用公司批准方式分别创建最小期限的 Jira/Confluence PAT。
   Jira: avatar -> Profile -> Personal access tokens；Confluence: avatar -> Settings -> Personal access tokens。
   PAT 继承用户权限，不等于固定只读权限；强制由脚本只使用 GET。
5. 在你控制的 PowerShell 会话中设定环境变量。以下 URL 必须替换为真实批准地址；
   输入 token 时不明文显示、不写入 shell 历史：
   ```powershell
   $env:JIRA_BASE_URL = "https://jira.example.invalid/jira"
   $env:CONFLUENCE_BASE_URL = "https://confluence.example.invalid/confluence"
   $env:JIRA_PAT = [System.Net.NetworkCredential]::new("", (Read-Host "Jira PAT" -AsSecureString)).Password
   $env:CONFLUENCE_PAT = [System.Net.NetworkCredential]::new("", (Read-Host "Confluence PAT" -AsSecureString)).Password
   ```
   首选企业批准的 secret store 或 launcher；环境变量仍会被本机子进程继承，
   并不是对 Agent 的隔离。不要允许 AI 运行 env/dir env: 或打印配置、Casual shell。
   不要将 PAT 输入 Claude/Copilot 对话、.env、截图、命令参数、Git。
6. 在手动控制的 terminal 中先做最小 API probe，只显示成功状态，不显示 headers/token/body：
   ```powershell
   $jiraHeaders = @{ Authorization = "Bearer " + $env:JIRA_PAT; Accept = "application/json" }
   $r = Invoke-WebRequest -UseBasicParsing -Uri ($env:JIRA_BASE_URL.TrimEnd('/') + "/rest/api/2/myself") -Headers $jiraHeaders -MaximumRedirection 0
   "Jira HTTP: " + [int]$r.StatusCode
   $pageId = Read-Host "Approved Confluence numeric Page ID"
   if ($pageId -notmatch '^\d+$') { throw "Expected numeric Page ID" }
   $confHeaders = @{ Authorization = "Bearer " + $env:CONFLUENCE_PAT; Accept = "application/json" }
   $r = Invoke-WebRequest -UseBasicParsing -Uri ($env:CONFLUENCE_BASE_URL.TrimEnd('/') + "/rest/api/content/" + $pageId + "?expand=version") -Headers $confHeaders -MaximumRedirection 0
   "Confluence HTTP: " + [int]$r.StatusCode
   Remove-Variable r,jiraHeaders,confHeaders -ErrorAction SilentlyContinue
   ```
   200 才算连通；还须检查响应是 JSON，而不是 HTML 登录页（可手动检查 Content-Type）。
   403/404 不能证明页面不存在；可能没有权限或 context path 错。
   内部 CA / proxy 由 IT 确认，不使用 -SkipCertificateCheck 或禁用 TLS 校验。
7. 如尚无许可/凭据/网络，记录 LIVE UNVERIFIED，继续做 Mock；不要耗完整个早上。
   确认政策允许把选定、最小且非敏感的 API 输出交给获批企业 Copilot 进行分析。
   若不允许，实际 API probe 保持手动、CLI 演示仅使用合成 fixtures。

**Gate**：Python + Copilot CLI 至少确认可用性；两个 API 各自记录 PASS / BLOCKED / NOT TESTED。
不要把失败的真实连接显示为成功。

## Step 1 | 09:45–10:30 | Claude Desktop
- 建一个 Project，名称：Jira Confluence Copilot CLI POC。
- Project instructions 使用 claude/00_PROJECT_INSTRUCTIONS.md。
- 上传被批准的 README.md / jira_risk.py / test_jira_risk.py / Suggestion.txt。
  如只有截图，则上传截图；标为 incomplete reference。不要上传业务真实 Jira 数据、PAT 或配置。
- 新 chat 发送 claude/01_ANALYZE.md。Claude 应输出 source inventory、现有功能、差距、
  MVP、具体文件接口、已验证与未知项。不要先大改代码。
- 可告诉 Claude Step 0 的无敏感状态，如 "Jira API: 200; Confluence API: NOT TESTED"。
- Review 只用 5–10 分钟。能推进就推进；对未知项目 key、page Id 用参数和占位符。

## Step 2 | 10:30–11:15 | 同一 Claude Chat
- 发送 claude/02_GENERATE_HANDOFF.md（若 Step 1 已自动生成，先核对 handoff 是否符合此要求，
  缺什么只补什么；不重复整份生成）。
- 要求 ZIP 内包含 START_HERE、SPEC、file-by-file patch plan、acceptance、tasks、必要代码草稿、
  以及 Copilot CLI runtime instructions。无真实 secret，无真实业务数据。
- 下载 ZIP / 解压到独立 handoff 文件夹，确认路径、文件列表。若 Claude 输出代码，
  先看是否是与现有 Jira 接口兼容的补充、是否有 stub。
- 原始源文件保留副本；如果是 git repo，可创建本地分支，不 push，不启用自动提交。
- 以下结构是建议，不是必须照搬；保留原有文件路径优先：
  ```
  Jira_Confluence_CLI_POC/
    jira_risk.py
    test_jira_risk.py
    confluence_access.py
    test_confluence_access.py
    .github/copilot-instructions.md
    fixtures/                  # synthetic only
    README.md
    .gitignore
    handoff/                   # Claude-approved specifications
  ```
- 不需要新的 agent framework 或 MCP，这次 CLI 直接调用 Python。

## Step 3 | 11:15–12:00 | Copilot coding
- 在 working repo 打开 PowerShell，运行 `copilot`。确认是受信任小目录。
- 在未加载 secrets 的开发会话中发送 copilot/03_JIRA.md。
- 如 CLI 版本/政策不能编辑文件，可用 VS Code Copilot Agent/approved tooling 做代码实现，
  但最终自然语言演示仍应使用真正的 Copilot CLI。
- 先验证已有代码：`python -m unittest discover -v`、`python .\jira_risk.py --help`。
  已有功能通过就不要再写一遍。
- LIVE 时由你先手动执行，使用实际 approved project key 替换 DEMO：
  ```powershell
  python .\jira_risk.py --question "List unresolved issues" --jql "project = DEMO AND resolution IS EMPTY ORDER BY priority DESC" --limit 10
  ```
  先确认范围和输出安全；若被批准使用，再让 Copilot 分析有限 JSON。
- 仅限 10 条用于 Demo；截图支持 limit 1–500，但不要跑 500 条。不把这些真实输出写到 repo。
- Gate: Jira 单测通过，最小命令生成 JSON 或明确 error；Mock 命令有显式标记。
  若 live 权限未解决，成功实现 fixture workflow 就进入下一步。

## Step 4 | 13:00–14:00 | Copilot coding
- 发送 copilot/04_CONFLUENCE.md。
- P0: GET /rest/api/content/{pageId}?expand=body.storage,version,space
  支持 base URL context path；从 storage HTML 提取可读 text；保留 title、page ID、space、version、web URL。
  截断/转换失败要标明；不要用原始 HTML 作 instructions，不执行 macro 或页面指令。
- Proposed interface (Claude handoff may choose equivalent, then keep consistent):
  ```powershell
  python .\confluence_access.py --page-id 12345 --max-chars 6000
  ```
- 选 approved demo page，替换 12345。确保查询结果有正文而非登录页，输出只包含可分享字段。
- CQL P1: GET /rest/api/content/search?cql=... & limit=...；限定 approved space，默认 5 results。
  等已知 Page ID 跑通才做。不要为了 CQL 延误进度。
- Gate: 单页成功获取 + clear page reference + mock + tests。

## Step 5 | 14:00–15:00 | Copilot coding/runtime wiring
- 发送 copilot/05_INTEGRATE.md。让其创建或更新 .github/copilot-instructions.md，明确允许的
  查询命令、输入范围、结果限额、输出格式、read-only 与 prompt injection 防护。
- 不需要 orchestrator.py；Copilot CLI 自己判断使用 Jira JQL 或 Confluence page ID。
- 需要真实 API 时，使用公司批准的 credential launcher，或在受控 terminal 设环境变量后运行。
  仅手动批准具体的合法 Python 命令，不允许任意 shell、file upload、all tools/yolo。
  环境中的 token 对 agent 工具没有硬隔离，因而此模式仅限批准环境；否则你手工运行，
  把已批准脱敏结果提供给 CLI，或直接演示 MOCK。
- 打开一个干净的 CLI session（不延续 coding chat），按本地版本支持的方式确认 repo
  instructions 已加载；若支持 `/instructions` 可查看。若未加载，粘贴 runtime prompt。
- Gate: 自然语言问句 -> CLI 提交可审查的具体 Python 命令 -> 真实/Mock JSON -> 有引用的回答。
  若 CLI 不能自动执行命令（组织策略），由你审核执行，明确称为 assisted mode，不假装自动化。

## Step 6 | 15:00–16:00 | Integration & QA
- 发送 copilot/06_QA.md。
- 只修阻塞 Demo 的 bug。单元测试不访问网络；LIVE smoke test 手工、最小范围。
- 三个场景：Jira、Confluence、combined。可使用真实批准数据或两套相互对应的合成 fixtures。
- Combined：仅根据 issue link/status/due date 与 page requirements 做对照。
  例：runbook 要求 UAT signoff，但 Jira 仅能看到 ticket 尚未关闭——陈述 ticket 状态，不断言 signoff 未完成。
- 检查 source keys/page ids, result count, truncation, missing permissions, HTTP 401/403/404。
- 16:00 freeze code。新增功能移到 future scope。

## Step 7 | 16:00–17:00 | Demo rehearsal
- 参考 demo/DEMO_PROMPTS.md；换真实批准 key/page id。
- 演示顺序：先证明真实 API/Mock mode，再问 Jira，再问 Confluence，再问 combined。
- 准备 2–3 分钟 backup: Mock fixtures（synthetic）+ unit test results。
  不能连接就诚实标 LIVE BLOCKED；不要生成假真实结果。
- Demo 完成后关闭含 credentials 的 terminal；撤销临时 PAT 或遵循企业生命周期要求。
  PowerShell 清理命令：
  ```powershell
  Remove-Item Env:JIRA_PAT,Env:CONFLUENCE_PAT -ErrorAction SilentlyContinue
  ```

### Manager demo 的一句话
"This proof of concept lets GitHub Copilot CLI retrieve live, permission-scoped Jira
and Confluence evidence through read-only REST API scripts and turn it into a
traceable answer. Where live access is unavailable, the demo explicitly uses synthetic
fixtures." 仅当对应能力实测通过才说 live；否则如实介绍验证状态。

### Official references (version-specific)
- GitHub CLI usage: https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/overview
- GitHub CLI repo instructions: https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
- GitHub CLI tool approvals: https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/allowing-tools
- Atlassian DC PAT: https://confluence.atlassian.com/enterprise/using-personal-access-tokens-1026032365.html
- Jira DC search: https://developer.atlassian.com/server/jira/platform/rest/v10006/api-group-search/
- Confluence REST examples: https://developer.atlassian.com/server/confluence/confluence-rest-api-examples/
- Confluence CQL: https://developer.atlassian.com/server/confluence/rest/v911/api-group-content-resource/
