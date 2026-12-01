# 六大标的偏离率监控

固定页面：`https://wuzhuowei1995-maker.github.io/swipewords/ma-monitor/`

本工具独立于根目录 SwipeWords 单词复习器，不修改原单词网页。

## 更新机制

GitHub Actions 工作流位于 `.github/workflows/ma-monitor.yml`。

| 北京时间 | UTC cron |
| --- | --- |
| 每天 05:05 | `5 21 * * *`（北京时间为次日） |
| 每天 16:00 | `0 8 * * *` |

GitHub schedule 不是严格实时调度，可能延迟或个别任务未运行。

手动刷新分两种：

1. **刷新页面数据**：网页重新读取 `ma-monitor/data.json`，不会重新抓取行情。
2. **手动重算行情**：进入 [GitHub Actions](https://github.com/wuzhuowei1995-maker/swipewords/actions/workflows/ma-monitor.yml)，点击 `Run workflow` 并选择 `main`，执行完成后回到网页点击“刷新页面数据”。

GitHub Pages 静态页不能安全地在公共网页里直接使用个人 GitHub token 触发工作流。不要把 PAT 放在 HTML、JavaScript 或公开 JSON 中。

## 数据

- 沪深300、中证500、创业板指：BaoStock 日收盘价，从 2009 年开始请求；创业板实际历史短于此。
- 标普500：Yahoo Finance `^GSPC`，从 1997 年开始请求。
- QQQ：Yahoo Finance `QQQ`，实际上市为 1999 年。
- 中概互联 ETF：AKShare `513050`，交易价格前复权，实际上市为 2017 年。

同口径历史收益：根据当前 MA250 百分位阈值区间及 MA60 百分位温度区间，筛选**相同历史条件的每日观测值**，计算未来 5、10、20、40、60、120 个交易日收益中位数。注意连续样本存在重叠，全样本百分位也包含历史前视偏差，因此是描述性统计，不是严格策略回测。

若某标的数据接口失败，优先保留该标的上次成功结果，并在网页显示错误提醒。首次运行之前 `data.json` 是空状态。

## Pages 初次配置

若尚未部署，进入仓库 `Settings → Pages`，设置 `Build and deployment → Deploy from a branch`，选择 `main / (root)`，保存。若已采用其他 Pages 发布机制，应确认它也包含 `ma-monitor/` 目录。

工作流需要仓库允许 GitHub Actions 写入内容；查看 `Settings → Actions → General → Workflow permissions`，将其设为 `Read and write permissions`（如允许）。不满足时工作流会在提交更新 JSON 的步骤失败。

## 文件

- `ma-monitor/index.html`：单页静态前端。
- `ma-monitor/refresh.py`：采集和计算。
- `ma-monitor/data.json`：供网页读取的数据。
- `.github/workflows/ma-monitor.yml`：两次定时 + 手动执行。
