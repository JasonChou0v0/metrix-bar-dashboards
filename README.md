# Metrix.Bar 实用看板

三个可通过 Metrix.Bar 看板源安装的菜单栏看板。

| 看板 | 功能 |
| --- | --- |
| 日历 | 中文月历，支持翻月、选择日期和回到今天。 |
| 本机端口 | 在 macOS 上按进程查看 TCP 监听和 UDP 绑定，支持搜索及按监听范围筛选。 |
| 行情看板 | 查看美股、港股和 A 股的自选报价、分时和日 K。行情来自东方财富。 |

## 看板截图

截图使用示例数据。

### 日历

<img src="screenshots/calendar-preview.png" alt="日历看板的中文月历" width="324">

### 本机端口

<img src="screenshots/local-ports-preview.png" alt="本机端口看板按进程展开监听详情" width="515">

### 行情看板

<img src="screenshots/stock-board-preview.png" alt="行情看板的分时走势和日 K 详情" width="365">

## 安装

在 Metrix.Bar 的「看板源」添加以下地址，刷新目录后安装所需看板。

```text
https://raw.githubusercontent.com/JasonChou0v0/metrix-bar-dashboards/main/index.json
```

## 桌面小组件

使用 Metrix.Bar 0.2.0 或更新版本。在 macOS 14 或更新版本中，右键点击桌面，选择「编辑小组件」，找到 Metrix.Bar 并选择要显示的看板。三个看板均提供小、中两种尺寸。

- **日历**显示今天的日期，或高亮今天的当前月月历。月历中的「休」表示放假，「班」表示调休上班。离线数据来自国务院办公厅的 [2026 年](https://www.beijing.gov.cn/cs/gncs/zcwj/202603/t20260327_4568275.html) 和 [2027 年](https://chinajob.mohrss.gov.cn/h5/c/2026-11-09/635850.shtml) 放假安排，其他年份只显示日期。
- **本机端口**显示 TCP 监听数量和最近采集时间，需要运行下方的采集脚本。
- **行情看板**显示首选标的，或最多三只自选标的的报价及最近收取时间。

点击小组件会打开完整看板。只使用桌面小组件时，应用自动轮询最短间隔为一分钟，卡片重绘由系统调度。

## 启动本机端口采集

在 macOS 上下载或克隆本仓库，从仓库目录运行采集脚本，并保持终端窗口打开。

```sh
sh support/local-ports/collect-local-ports.sh --watch
```

脚本每 15 秒读取一次系统套接字清单，将快照写入 `~/.local/state/metrix-bar/local-ports/snapshot.tsv`。快照仅供当前用户的看板读取。按 `Ctrl+C` 可停止采集。监听范围由绑定地址判断，局域网可达性以另一台设备的实测结果为准。

## 配置行情看板

在看板输入参数中编辑「标的列表」，用逗号分隔。示例为 `US.AAPL,HK.00005,SH.601398`。点击列表中的标的即可查看图表。

`index.json` 位于仓库根目录，`.bar` 文件放在 `dashboards/`，截图放在 `screenshots/`。按看板 ID 将辅助脚本和配置模板放入 `support/<看板 ID>/`。修改 `.bar` 后需更新其版本及索引中的 SHA-256 摘要。[Metrix.Bar 看板源文档](https://metrix.bar/zh/docs/registries)
