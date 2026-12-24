---
title: 指标与告警
description: enodia 的 Prometheus 指标、为每个 CVE 记录日期的状态文件，以及适用于 Zabbix 和 Alertmanager 的现成告警。
---

enodia 负责发布数据，由您的监控系统决定何时叫醒值班人员。通知投递、升级、确认和维护窗口在 Zabbix 和 Alertmanager 中都已具备，因此 enodia 没有自己的通知功能。

## 发布指标

[`enodia serve`](/zh-cn/cli-reference/#enodia-serve) 在 `/metrics` 上提供指标，每隔 `--interval` 刷新一次：

```bash
enodia serve --interval 6h --state /var/lib/enodia/state.json
```

`enodia export --format prometheus` 会把同样的内容写入文件，任何 Web 服务器都可以提供该文件。如果已有生成 HTML 报告的 cron 任务，就不需要第二个进程，也不需要再收集一次：

```bash
enodia collect -o inventory.jsonl
enodia export --from inventory.jsonl --format html -o index.html
enodia export --from inventory.jsonl --format prometheus \
  --state /var/lib/enodia/state.json -o metrics.tmp && mv metrics.tmp metrics
```

[`node_exporter` 的 textfile 收集器](https://github.com/prometheus/node_exporter)也可以读取该文件，前提是文件名以 `.prom` 结尾。

:::caution[请勿公开这些指标]
这些指标会说明哪些主机存在漏洞。请只向您的监控系统开放：`serve` 自身没有身份验证。
:::

## 指标

每个指标都有一个 `id` 标签，即 `enodia.yaml` 中目标的 `id`。

| 指标 | 除 `id` 外的标签 | 值 |
|---|---|---|
| `enodia_target_info` | `product`、`owner` | 始终为 1 |
| `enodia_version_info` | `product`、`owner`、`version`、`latest`、`cycle` | 始终为 1；`latest` 是目标所在分支（`cycle`）的最新版本，未知时两者均为空 |
| `enodia_patch_status`、`enodia_lifecycle_status`、`enodia_branch_status` | `status` | 当前状态为 1 |
| `enodia_severity` | — | 0 none、1 info、2 warn、3 fail；不受 CVE 影响 |
| `enodia_eol_timestamp_seconds`、`enodia_support_end_timestamp_seconds` | — | 支持何时终止 |
| `enodia_probe_success` | — | 目标有响应为 1，否则为 0 |
| `enodia_last_success_timestamp_seconds` | — | 目标最后一次响应的时间 |
| `enodia_cves` | `owner`、`scope`、`severity`、`fix` | 未修复的不同 CVE 的数量 |
| `enodia_cve_oldest_seen_timestamp_seconds` | 与 `enodia_cves` 相同 | 其中存在时间最长的 CVE 首次出现的时间；需要 [`--state`](#状态文件) |

最后四个指标以及 `owner` 标签是 2.3 中新增的。CVE 指标需要配置 [`cve:` 块](/zh-cn/cve/#配置)。`enodia_version_info` 是 2.4 中新增的。

- **`owner`**——负责该目标的团队，取自 `enodia.yaml` 中的 [`owner`](/zh-cn/configuration/#targets)。可据此路由告警。
- **`scope`**——`package` 表示主机上已安装的软件包，`service` 表示服务自身的版本。请优先针对 `package` 设置告警：`service` 还会计入发行版已通过向后移植修复的 CVE（参见[服务目标与主机目标](/zh-cn/cve/#服务目标与主机目标)）。
- **`severity`**——`critical`、`high`、`medium`、`low` 或 `unknown`。对于软件包，这是发行版自己的评级，没有评级时采用 NVD 的评级。在 Debian 上则优先采用 NVD 的评级，因为 Debian 跟踪器没有为大多数 CVE 评级。nginx.org 的公告目前也不带评级。
- **`fix`**——`available`、`subscription`（仅面向 [Ubuntu Pro](/zh-cn/cve/#需要-ubuntu-pro-的修复) 发布）或 `unknown`（所有 `service` CVE）。

:::caution[告警请使用 2.3.2 或更高版本]
2.3.0 和 2.3.1 在 Ubuntu、Linux Mint 和 RHEL 系列上报告的 critical 级 CVE 过多：每个 CVE 都被赋予了其安全公告中最严重的 CVE 的级别。
:::

:::tip[请同时配置 `cve.nvd`]
没有 NVD 的评级时，Debian 主机的 CVE 几乎全都是 `severity="unknown"`，针对 critical 级 CVE 的告警也就永远不会触发。
:::

**零与缺失是两回事。** 已检查且没有未修复 CVE 的目标，其值为零。enodia 没有相应 CVE 数据的目标则完全没有 `enodia_cves`，因此请不要把缺失的时间序列理解为“没有问题”。

## 状态文件

单独一份清单无法说明某个 CVE 已存在多久，也无法说明一个已停止响应的目标上原先有哪些未修复的 CVE。用于 `serve` 和 `export --format prometheus` 的 `--state <file>` 会在多次运行之间记住这两类信息：

- 每个 CVE 在每个目标上首次出现的时间，也就是 `enodia_cve_oldest_seen_timestamp_seconds` 所报告的内容；
- 目标最后一次响应时有哪些未修复的 CVE。在它无响应期间，其 `enodia_cves` 会保持这些值，而 `enodia_probe_success` 为 0。没有该文件时，这些值会消失，看起来就像已经修复一样。自 2.4 起，该文件还会保存目标最后一次已知的版本。

日期从首次使用该文件运行时开始记录。消失后又重新出现的 CVE 会获得新的日期。

该文件无法从其他任何数据重建，因此如果这些日期对您很重要，请备份它。文件损坏或不可写时，启动时会报错，绝不会悄无声息地重置；`export` 还会拒绝比它上次记录的清单更旧的清单。在容器中，请挂载该文件所在的目录，而不是文件本身：每次运行都会替换该文件。

## 告警

enodia 的仓库在 [`contrib/`](https://github.com/EpicMorg/enodia/tree/master/contrib) 中为两个系统提供了同一组告警。每条告警都带有目标的 `owner`。

| 条件 | Zabbix | Prometheus |
|---|---|---|
| 有可用修复的 critical 级软件包 CVE | High | critical |
| ……存在超过 7 天 | Disaster | critical |
| 有可用修复的 high 级软件包 CVE | Warning | warning |
| ……存在超过 30 天 | High | critical |
| 版本已停止支持 | High | critical |
| 所在分支有更新的版本 | Warning | warning |
| 版本已是所在分支的最新版本 | Information | — |
| 目标已有 2 天没有响应，或从未响应过 | Warning | warning |
| 36 小时内没有任何目标响应，或已有一小时没有指标 | Warning | warning |

两条“存在超过”告警需要 `--state`。逾期的 CVE 会取代普通告警，而不是再增加一条；收集停止时只会产生一条告警，而不是每个目标一条。`service` CVE 不会触发告警。

同一时间，每个目标只会有这三种版本告警中的一种。Information 并不表示有问题，只是为每个已知版本显示一行；如需隐藏，请禁用相应的触发器原型。在 Zabbix 中，目标无响应期间，版本告警也会保持打开状态。

如果您的收集频率低于每天一次，请调高 36 小时和 2 天这两个阈值，并让后者始终大于前者。

### Zabbix

1. 导入模板：7.0 及更高版本（包括 8.0）使用 [`enodia_zabbix_7.0.yaml`](https://github.com/EpicMorg/enodia/blob/master/contrib/zabbix/enodia_zabbix_7.0.yaml)，6.0 使用 [`enodia_zabbix_6.0.yaml`](https://github.com/EpicMorg/enodia/blob/master/contrib/zabbix/enodia_zabbix_6.0.yaml)。
2. 将其链接到一台主机，并在该主机上将 `{$ENODIA.URL}` 设置为指标的地址（默认为 `http://localhost:8080/metrics`）。
3. 在同一台主机上设置 `{$ENODIA.TARGET.MATCHES}`：这是一个针对 `enodia.yaml` 中 id 的正则表达式，决定该主机显示哪些目标。对于一台服务器及其上运行的所有服务：`^(web01|web01-nginx|jira-main)$`。如果用一台主机显示全部目标：`.*`。设置之前不会显示任何内容。

每台链接了模板的主机都会读取整个指标页面，因此如果目标很多，请使用一台设置为 `.*` 的主机。

:::caution[从 2.3 更新模板]
在原先显示所有目标的主机上，请将 `{$ENODIA.TARGET.MATCHES}` 设置为 `.*`。否则该主机将不再显示这些目标及其告警。
:::

各项阈值同样是宏：

| 宏 | 默认值 | 含义 |
|---|---|---|
| `{$ENODIA.CVE.CRITICAL.MIN}` | `1` | critical 级 CVE 达到此数量时开始报告 |
| `{$ENODIA.CVE.CRITICAL.OVERDUE}` | `7d` | critical 级 CVE 存在时间超过此值即为逾期 |
| `{$ENODIA.CVE.HIGH.MIN}` | `1` | high 级 CVE 达到此数量时开始报告 |
| `{$ENODIA.CVE.HIGH.OVERDUE}` | `30d` | high 级 CVE 存在时间超过此值即为逾期 |
| `{$ENODIA.SILENT}` | `2d` | 目标无响应达到此时长时报告 |
| `{$ENODIA.STALE}` | `36h` | 所有目标均无响应达到此时长时报告 |
| `{$ENODIA.NODATA}` | `1h` | 指标缺失达到此时长时报告 |
| `{$ENODIA.INTERVAL}` | `10m` | 读取指标的间隔 |

### Prometheus 和 Alertmanager

让 Prometheus 抓取 enodia，并加载 [`enodia.rules.yml`](https://github.com/EpicMorg/enodia/blob/master/contrib/prometheus/enodia.rules.yml)：

```yaml title="prometheus.yml"
rule_files:
  - enodia.rules.yml
scrape_configs:
  - job_name: enodia
    static_configs:
      - targets: ["enodia.example.com:8080"]
```

然后在 Alertmanager 中像使用其他任何标签一样按 `owner` 进行路由。
