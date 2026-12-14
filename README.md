# Stock Investment Research Agent · 股票投研助手

面向 A 股的 AI 投研助手。输入一个研究问题，系统会收集财报、行情和公告，把结论与证据一起存入版本化档案。新财报发布后，可以回到同一份档案，逐条检查哪些判断需要更新。

**Python 3.12+ · LangGraph · FastAPI · MongoDB · React · TypeScript**

[快速启动](#快速启动) · [发起研究](#发起研究) · [系统架构](#系统架构) · [本地开发](#本地开发) · [已知限制](#已知限制)

> 仅供研究与模拟，不构成投资建议。系统不执行真实交易。

## 从一个问题开始

研究台会根据问题选择流程。以贵州茅台为例，三种问法对应不同的研究深度。

| 研究方式 | 可以这样问 | 重点看什么 |
| --- | --- | --- |
| 快查 | 600519 最近一期财报的营业收入是多少？ | 数值、报告期与数据来源 |
| 标准研究 | 贵州茅台最近一期半年报中，经营现金流是否支持利润增长？ | 同口径指标、证据和待核实项 |
| 争议深研 | 600519 的利润增长能否持续？哪些证据会推翻乐观判断？ | 专家分歧、交叉质询和最终裁决 |

## 快速启动

安装 Docker Desktop 或 Docker Engine 与 Compose v2。在项目根目录运行以下命令，**浏览演示档案无需 API Key**。

```bash
docker compose up -d --build
```

打开 [本地首页](http://localhost:8000)，进入「研究台」。

1. 选择一个已有档案，找到一条你想核实的结论。
2. 点击证据，打开右侧「溯源」抽屉，核对来源和报告期。
3. 选择有多个版本的档案，比较前后两次研究的结论和依据。

MongoDB 首次使用空数据卷时会自动导入演示数据。已有数据卷会保留原有内容。使用 `docker compose down` 停止服务。

> Compose 默认发布 8000 端口。仅供本机使用时，可将端口映射改为 `127.0.0.1:8000:8000`。开放给其他人之前，请设置 `AUTH_USER` 和 `AUTH_PASSWORD`。

## 发起研究

首次配置时，将 [.env.example](.env.example) 复制为 `.env`。PowerShell 使用 `Copy-Item .env.example .env`，macOS 或 Linux 使用 `cp .env.example .env`。已有配置可直接编辑。

填入 `DEEPSEEK_API_KEY`，再运行以下命令。新研究会访问外部数据源并可能产生模型调用费用。

```bash
docker compose up -d app
docker compose exec app advisor research "复核贵州茅台 600519 最新一期半年报业绩，利润质量如何"
```

也可以在研究台的「问顾问」中提问。命令行追加 `--route deep` 可指定争议深研。研究底稿保存在宿主机的 `reports/`，档案版本保存在 MongoDB。

## 系统架构

![系统架构图](docs/images/fig1_architecture.png)

- **研究流程**由 LangGraph 编排。标准研究会核验证据，质量检查未通过时最多补证一次。深研让专家先独立分析，再交换意见、质询和回应。
- **档案与订阅**记录结论依赖的证据。扫描发现变化后，用户可以发起复核并生成新版本，旧档案仍可查阅。
- **策略模拟**使用可追溯的档案指标运行观察组合，记录每笔模拟成交的依据。

<details>
<summary>查看研究流程图</summary>

![研究流程](docs/images/fig2_flow.png)

</details>

## 本地开发

准备 Python 3.12+、uv、Node.js 18+ 和 Docker。按上文配置 `.env`。如果 Compose 中的 app 正在运行，先执行 `docker compose stop app` 释放 8000 端口。

```bash
docker compose up -d mongo
uv sync
npm --prefix web ci
npm --prefix web run build
uv run advisor serve
```

前端热更新可另开终端运行 `npm --prefix web run dev`，访问 [localhost:5173](http://localhost:5173)。Vite 会代理 `/api` 请求。

可选的 Kev 决策模型需要 Apple Silicon 和 MLX。未设置 `DECISION_BASE_URL` 时，意图识别与路由判别使用大模型。

### 测试与评测

自动化测试使用虚构数据和模拟模型，无需 API Key。选择一种方式运行即可。

```bash
docker compose --profile test run --rm test
# 或在本地虚拟环境中运行
uv run python -m pytest -q
```

| 命令 | 评测目标 |
| --- | --- |
| `uv run advisor eval routing` | 研究流程选择是否合理 |
| `uv run advisor eval compare` | 对比单 Agent 和多专家研究结果 |
| `uv run advisor eval update` | 检查复核是否修正受影响的结论并保留其他判断 |

## RSI：受控自进化

只改模型外面那一层：S1 经验卡、S2 路由参数、S3 检索模板（专家搜索侧重、相关度阈值、抓取站点名单）。改抓取站点名单属高风险：一次只加一个、只加不删，批准时必须写明理由。资产只追加（parent + change_reason + sha256），在用版本由账本事件推出。

```bash
uv run advisor rsi collect            # ① 从质询裁决/核验/路由评测/搜索记录收集坏案例（四要素）
```

```bash
uv run advisor rsi propose S1         # ② 优化器针对一个坏案例生成一个候选
```

```bash
uv run advisor rsi evaluate <run_id>  # ③④ 同台对比（基线/候选/关经验库 × 3 次）+ 六道门控
```

```bash
uv run advisor rsi approve <run_id>   # ⑤ 人工批准（单人阶段标出「自批」），再 release；变差则 rollback lessons --reason ...
```

Web「自进化」页：闭环节点亮灯、三个场景的坏案例、候选与门控指示灯、开/关经验库对照、版本血缘与一键回滚、继承证明（每份档案记录所用版本）。
研究时按标签召回 ≤3 张经验卡作为「方法提示」（不是证据、不是指令）；档案与底稿记录 `经验库 vN · 路由参数 vN · 检索模板 vN`。

## 用户确认档案、个人情境官、订阅与增量复核

- **我的约束**（Web「我的约束」页）：可承受回撤、资金期限、关注/持有股票的购买理由。只有用户勾选确认才写入，每次保存是新版本；研究流程没有写入入口。保存后标出个人情境结论因此改变的档案（版本记录和档案页都会显示）。
- **个人情境官**（档案页「个人情境」卡）：把档案结论对照你确认过的约束——购买理由是否仍有已核验主张支持、近 250 日回撤是否超出承受度、资金期限与波动是否相容、结论是否完整、是否有待复核变化。纯本地规则，不调用模型，个人信息不出域；没确认的一律标「未知」。
- **订阅与增量复核**（Web「订阅与复核」页）：扫描新报告期财报、档案时点后的公告、超过阈值的价格变化，以及档案自己写的复核条件；按「主张 → 证据 → 报告期/行情时点」找出受影响的旧结论。没有变化不产生提醒，同一批变化只提醒一次；档案本身不改。「用新数据重新研究」带着受影响结论做一次标准研究，生成新版本并逐条对照旧结论。服务运行时每 `watch.scan_interval_hours` 小时自动扫描。

```bash
uv run advisor watch add 600519      # 订阅（需要已有档案）
```

```bash
uv run advisor watch scan            # 扫描全部订阅，可放进 cron
```

## 策略卡与前向模拟盘（只模拟，不交易）

策略卡把「什么情况下纳入 / 移出观察组合」写成显式规则（字段来自档案 A 级指标与档案状态，如 PE 分位、波动、已核验主张数、待复核提醒数）。

- **前向模拟盘**：从开始日起逐日向前推进，不回填历史；只用当天以前可得的档案版本与行情；等权、整手、虚拟资金；每笔成交记录依据的档案版本与证据；当天移出的不当天回补。
- **晋级门控**（纯代码）：前向时长 ≥ `min_paper_days`、无未来数据、回撤不超上限、每笔可追溯、与在用版本同期收益不退化。
- **状态机**：草稿 → 模拟中 → 待晋级 → 已晋级 → 退役 / 回滚；改规则 = 追加新版本；晋级只能由人批准（单人阶段标「自批」）；一键回滚到上一个晋级过的版本。

```bash
uv run advisor strategy step         # 把模拟中的策略推进到今天
```

```bash
uv run advisor strategy submit SC-001 1
```

## 一次研究做了什么

争议深研：`route → collect → team_plan ⇉ 专家×N（并行、首轮隔离）→ blackboard → cross_exam → rebuttal → chair → deep_gate → commit`。

标准研究 / 快查：

```
intake → authorize → route → plan → collect → search → draft → verify → quality_gate → commit
                                       ↑                                      │
                                       └────────── 补证（最多 1 轮）────────────┘
```

| 节点           | 做什么                                                | 谁来做        |
| ------------ | -------------------------------------------------- | ---------- |
| intake       | 识别代码、意图、是否含个人敏感信息                                  | 快模型 + 规则   |
| authorize    | 含个人信息 → **暂停等用户确认**；交易意图 → 加边界说明                   | 规则 + 人     |
| route        | 快查 / 标准研究，绑定模型角色与预算                                | 规则         |
| plan         | 生成搜索词（必含一条风险/反证查询）                                 | 快模型        |
| collect      | 财报（只取 as_of 前已披露）、行情、公告；Decimal 计算同口径指标            | Skill      |
| search       | DeepSeek 搜索 → 过滤 → 聚类去转载 → 抓取白名单 → 清洗注入 → A/B/C 分级 | Skill + 规则 |
| draft        | 按证据起草事实/推断/假设/情景                                   | 强模型        |
| verify       | 证据存在、时点合法、等级足够、**数字可在引用证据中复算**                     | 规则         |
| quality_gate | 通过 / 补证 / 部分结论                                     | 规则         |
| commit       | 写入新版本档案（不覆盖旧版本）                                    | 规则         |

## 证据等级

| 等级  | 来源                      | 能支撑     |
| --- | ----------------------- | ------- |
| A   | 结构化财报、行情、巨潮公告、系统计算      | 结论与数字   |
| B   | 权威网页（authority≥3）且已抓取快照 | "发生了什么" |
| C   | 其他搜索结果                  | 只能触发补证  |

## 目录

```
config/            models.yaml（模型角色）、policies.yaml（权限/预算/出域）、sites.yaml（抓取白名单/黑名单）
src/advisor/
  contracts/       Pydantic 契约：EvidenceCard、Claim、Dossier、SkillSpec
  harness/         权限白名单、审批门控、出域检查与脱敏、预算/时限、限流、幂等、重试、审计
  skills/          data（AKShare、DeepSeek Search/Fetch）、compute（Decimal）、research（业绩复核 SOP）
  evidence/        证据工厂（快照+哈希）、清洗、去重聚类、分级、核验器
  graph/           LangGraph 主图、节点、运行器（人在环中断/恢复）、底稿渲染
  storage/         MongoDB：档案版本链、证据（只插入）、快照、任务、审计、缓存
  routing/         双轴路由（判别器 + 校准 + 拒判升级）
  experts/         专家规格、编排、首轮、质询、回应、主席
  memory/          版本差异与依赖传播
  evals/           质量指标、单 Agent vs 多专家对照、路由校准
  rsi/             RSI：ledger 账本、issues 坏案例、proposer 优化器、evaluator 评测器、gates 六道门控、runner 状态机、loader 运行时加载
  personal/        用户确认档案（store）、个人情境官（officer，纯规则）
  watch/           订阅与提醒存储（store）、扫描与增量复核（scanner）
  strategy/        策略卡（models/store）、前向模拟盘（paper）、晋级门控（gates）、状态机（book）
  api/             FastAPI：app 组装 + 按业务拆分的路由（research、dossiers、evals、rsi、personal、watch、strategy）
  services.py      服务容器：API 与命令行共用的组装方式
  scheduler.py     后台定时：扫描订阅、推进模拟盘
  tracing.py       OpenTelemetry
  cli.py mcp_server.py
web/src/
  pages/           落地页、研究台、档案、任务、评测、自进化、订阅与复核、我的约束、策略与模拟盘
  components/      外壳（侧栏/问顾问/溯源抽屉）、RSI、个人情境、策略（规则编辑、净值图）等
evals/             golden/（计算、路由金标）、cases/（对照用例）
tests/             自动化测试（虚构数据 + 假模型，不联网；含 RSI 闭环、三期订阅/复核、四期模拟盘/晋级/回滚、API 冒烟）
```

## 已知限制

- 财报数值来自东方财富结构化数据，可能含追溯调整（已标注 `PIT 弱`）；公告只取标题，未解析 PDF 正文。
- 东财行情接口不稳定时自动回退新浪行情。
- 历史 as_of 只约束工具侧数据，无法消除模型预训练中的后验知识。
- 订阅扫描对「复核条件」只做关键词粗匹配，标为「可能触发」，需在复核时确认。
- 模拟盘按收盘价、整手、无手续费计算；只用于检验规则，不代表可实现收益。
