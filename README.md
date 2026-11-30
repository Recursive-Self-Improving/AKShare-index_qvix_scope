# 八指数与 QVIX 历史对照

将八个中国股票指数的日收盘价（左轴）与七条 QVIX 期权隐含波动率序列（右轴，%）放在同一时间轴上。
这是供本地非商业研究使用的历史对照工具，不是新闻情绪指标、已实现波动率或预测证据。

## 查看图表

下载仓库后，**用浏览器打开 [index.html](index.html)** 即可。
数据和 Plotly 均已内嵌，无需 Python、安装依赖或启动服务器。

支持浅／深色模式、缩放、时间滑条、图例切换，以及 1 年／5 年／全部范围选择。
各图下方显示数据状态，页底质量表汇总快照与比较指数信息。

> **数据质量提醒**：2026-11-16 的[获取记录](docs/matched-qvix-implementation-evidence.md)中，
> 八个指数获取成功，七条 QVIX 均为新鲜但有质量缺陷的 `partial` 数据；图表可用不代表历史完整。

## 对照范围

| 指数 | 代码 | 对照 QVIX |
|---|---|---|
| 上证指数 | sh000001 | 上证50股指、50ETF |
| 上证50 | sh000016 | 上证50股指、50ETF |
| 深证100 | sz399330 | 100ETF |
| 沪深300 | sh000300 | 沪深300股指、300ETF |
| 创业板指 | sz399006 | 创业板ETF |
| 创业板50 | sz399673 | 创业板ETF |
| 科创综指 | sh000680 | 科创板ETF |
| 科创50 | sh000688 | 科创板ETF |

数据通过固定版本 AKShare 1.20.53 获取：指数来自新浪，QVIX 来自 [optbbs](https://1.optbbs.com/s/vix.shtml?100ETF)。
新采集仅从指定的 HTTPS 地址读取，不跟随重定向，也不回退到明文 HTTP。
同一 QVIX 在不同图中使用相同数据；名称沿用提供方，对照不表示期权标的与图中指数完全一致。

## 数据放在哪里

工作树只保留一份行情：[data/current/](data/current/)。[manifest.json](data/current/manifest.json) 记录请求窗口、采集时间和各源状态；八个指数各有自己的目录，七条 QVIX 共用 `qvix-group/` 下的一份原始响应。

刷新覆盖同一路径，不再创建按时间命名的目录。用 `git log -- data/current/manifest.json` 查已提交的版本，例如用 `git show <提交>:data/current/sh000300/observations.csv` 读取当时的沪深300数据。采集时间看清单；Git 提交时间不是行情日期。

## 手动更新

手动更新或重建图表需要 **Python 3.14** 和 **uv**；建议与 CI 一样使用 Python 3.14.10 和 uv 0.13.10，或带后续安全修复的兼容版本。在仓库根目录执行：

```sh
uv sync --frozen
uv run python -m app.fetch --start 2000-01-01
```

可加 `--end YYYY-MM-DD`，默认当天；起止日期均包含。
请求从 2000 年开始不表示源数据覆盖至该年，也不会补造早期历史。

本地覆盖已有快照需要文件系统支持原子目录交换；不支持时会报错，不先删旧数据。请在抓取结束后重建图表。
`fetch` 先在临时目录抓取并校验。八个指数都成功、七条 QVIX 都有本次可用结果时，才整份替换 `data/current/`；任一源失败则保留原快照，不把新旧数据拼在一起。
**新鲜 QVIX `partial` 可以覆盖，但退出码仍为 `1`；抓取失败也是 `1`。** 查看各源输出，再单独重建并校验页面，不要用 `&&` 接在 `fetch` 后：

```sh
uv run python -m app.chart --input data --output index.html
uv run python -m app.verify --input data --report index.html
```

只想用现有数据重建图表，可以跳过 `fetch`。
`verify` 核对原始证据、派生数据与 HTML 的一致性，不认证源值正确性或浏览器交互。
默认仍可离线核对早期明文 HTTP 的 QVIX 快照；加 `--require-https` 会拒绝这些快照。自动更新对新候选强制此检查。

## 自动更新与 Pages

[Hourly verified refresh](.github/workflows/daily-refresh.yml) 每小时第 **15 分钟（UTC）** 调度，
也可在 Actions 页面从默认分支 **Run workflow**。每次获取完整源历史，图表窗口为
**2000-01-01 至实际准备开始时的 UTC 当天（含）**，不是滚动 30 天合并。
各源保留窗口内实际返回的最新交易日，不补周末／节假日；当天是否已齐取决于上游发布，
不能把请求成功当成当天数据已齐。避开整点并不保证准时触发。

启用前：

1. 确认再分发许可，允许 Actions 运行及 `GITHUB_TOKEN` 更新默认分支；分支规则须兼容，不绕过保护。
2. 要部署图表，在仓库 **Settings → Pages → Build and deployment → Source** 选择 **GitHub Actions**，允许默认分支部署到 `github-pages` 环境。不要再从分支构建整站。
3. 已启用 Pages 的仓库默认由本工作流部署。`PUBLISH_PAGES=false` 只关闭本工作流的部署，不会关闭另一个 Pages 发布源。

自动发布比手动 `fetch` 更严格：

- **每小时检查，有变化才发布。** 定时抓取并校验全部源；原始内容、选中数据、质量和报告均未变时，只记 Actions 摘要，不传制品、不提交、不部署。历史修订不必等到最新日期变化。
- 页面“获取时间”属于已发布快照，不是最近一次检查时间。手动 **Run workflow** 仍请求一次新的完整发布，即使数据相同也不跳过校验。
- 需要发布时，新鲜 QVIX `partial` 通过校验后照常发布；工作流发出警告，页面保留缺失值。`deploy-pages` 成功才表示本次更新了网站。
- 任一获取失败、陈旧快照、旧日期丢失或校验失败，会阻止整次自动更新，保留此前公开版本。
- 数据提交与 Pages 部署不是原子操作；部署失败不回滚数据，也不能靠重跑旧任务恢复部署。

调度可能延迟或漏跑；本地验证不代表托管运行已验证。
完整配置、诊断与恢复步骤见[自动更新运维指南](docs/daily-refresh.md)。

## 使用限制

- **不补齐历史**：缺口不插值，冲突候选不选赢家。比较日历来自新浪而非官方交易日历，无法发现共同遗漏。
- **指标不能混同**：科创综指含股息，科创50是价格指数；ETF 跟踪误差及衍生品流动性也会影响比较。
  QVIX 的准确合约、期限、年化及发布／修订方法未确认。
- **不是无前视偏差的数据集**：历史日期不等于可交易获知时间，部分指数含正式发布前的回溯值，不能据此作因果或预测承诺。
- **传输安全不等于数据正确**：早期 QVIX 快照保留当时的明文 HTTP 地址与哈希，不能追溯认证；新采集使用 HTTPS，也不能证明提供方数值正确。
- **分发前核对许可**：原始数据、派生数据及内嵌数据的 HTML 再分发许可未确认；商业使用需提供方授权。

## 开发检查

安装依赖后，开发检查与数据获取分开运行：

```sh
uv run python -m compileall -q app
uv run ruff check .
uv run pytest -q
```

## 详细文档

- [设计与数据规则](docs/research/matched-qvix-plan.md)：数据映射、质量分类、比较日历和证据约束。
- [获取与迁移记录](docs/matched-qvix-implementation-evidence.md)：实际运行、源质量与不可变证据。
- [代码与数据复核](docs/reviews/matched-qvix-implementation-review-round2.md) · [浏览器复核（重设计前页面）](docs/reviews/matched-qvix-browser-review-round2.md)。
- [指数身份与官方日期](docs/research/index-identities.md) · [深证100补充依据](docs/research/matched-qvix-evidence/cnindex-399330-excerpt.md)。
