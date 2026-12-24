---
title: 更新日志
description: enodia 各版本的重要变更。
---

权威来源是 enodia 自己的[`CHANGELOG.md`](https://github.com/EpicMorg/enodia/blob/master/CHANGELOG.md)
——本页是它的镜像，每次发布时与本站其余内容一同保持同步，并在某项变更会影响您实际配置方式的地方，附上指向本文档其他部分的链接。标签遵循 `MAJOR.MINOR.PATCH+BUILD` 格式，不带 `v` 前缀；
`+BUILD` 是 semver 的构建元数据，仅用于没有功能变化的重新构建，而不是用来规避真正的版本号提升。

## 2.4.0+0 — 2026-12-24

您的监控系统现在不仅能看到 CVE，还能看到[版本](/zh-cn/monitoring/#指标)，而且 Zabbix 主机可以只显示属于它的目标。

### 新增

- `/metrics` 和 `export --format prometheus` 中新增 `enodia_version_info`：每个目标的版本、其所在分支的最新版本以及分支本身。使用 `--state` 时，无响应的目标会保留最后一次已知的版本。
- 针对落后于所在分支的目标，Zabbix 和 Prometheus 中新增了[告警](/zh-cn/monitoring/#告警)。Zabbix 模板还会显示每个目标的版本、最新版本和补丁状态。

### 变更

- **Zabbix 模板：主机只显示新宏 `{$ENODIA.TARGET.MATCHES}` 所指定的目标。**更新模板后，请在原先显示所有目标的主机上将其设置为 `.*`。参见 [Zabbix](/zh-cn/monitoring/#zabbix)。
- 已停止支持的版本现在在 Zabbix 中为 High（原为 Average），在 Prometheus 中为 critical（原为 warning）。在 Zabbix 中，目标停止响应时该告警不再关闭。

## 2.3.2+0 — 2026-12-24

在 Ubuntu、Linux Mint 和 RHEL 系列上，[指标](/zh-cn/monitoring/)中的 CVE 严重级别现已正确。

### 修复

- `/metrics` 和 `export --format prometheus` 曾将 Ubuntu 或 RHEL 系列安全公告的整体严重级别赋予其中的每个 CVE，因此一份 critical 级的内核公告会让数百个 low 和 medium 级的 CVE 变成 critical。现在每个 CVE 都有自己的评级。升级后 critical 级的 CVE 会减少；CVE 总数和 Debian 主机不受影响。

## 2.3.1+0 — 2026-12-24

Keycloak 目标可以持续工作，无需任何人手动更新令牌。

### 新增

- [`keycloak`](/zh-cn/configuration/products/keycloak/#客户端凭据)：`kind: client-credentials` 接受客户端 ID 和密钥，并在每次运行时获取新的访问令牌，因此版本不再因为配置中保存的令牌过期而消失。已在 Keycloak 20 至 26.8 上验证。

## 2.3.0+0 — 2026-12-24

CVE 进入您的监控系统：[`/metrics`](/zh-cn/monitoring/) 按严重级别和负责团队统计 CVE，并说明它们从何时起存在，还附带适用于 Zabbix 和 Alertmanager 的现成告警。来自第三方仓库的软件包会被报告为未覆盖，而不再与发行版的数据进行匹配；需要 Ubuntu Pro 的修复会被标注出来。现有配置可以继续使用；没有新探针。

### 新增

- [CVE 的 Prometheus 指标](/zh-cn/monitoring/#指标)：`enodia_cves` 按范围、严重级别以及是否有可用修复，统计每个目标上未修复的 CVE；`enodia_cve_oldest_seen_timestamp_seconds` 说明它们从何时起存在。同时新增：`enodia_probe_success` 和 `enodia_last_success_timestamp_seconds`。
- [`--state`](/zh-cn/monitoring/#状态文件)，用于 `serve` 和 `export --format prometheus`：一个在多次运行之间保存这些日期的文件，同时保存无响应目标最后已知的 CVE。
- 目标上或 `defaults` 中的 [`owner`](/zh-cn/configuration/#targets)：负责的团队，在指标中是一个标签，在 JSON 中是一个字段。
- 基于这些指标的[现成告警](/zh-cn/monitoring/#告警)：一个 Zabbix 模板（6.0，以及 7.0 至 8.0）和用于 Alertmanager 的 Prometheus 规则。
- 主机上的[第三方软件包](/zh-cn/cve/#第三方软件包)（EPEL、Remi、nginx.org 或任何其他仓库）会在该主机的 CVE 数量旁边报告为“not covered”（未覆盖），在 HTML 报告中连同来源一起列出，在 JSON 中则为 `uncoveredPackages`。适用于 Debian、Ubuntu、Linux Mint 和 RHEL 系。
- Ubuntu 的发现会说明修复是否[仅面向 Ubuntu Pro 发布](/zh-cn/cve/#需要-ubuntu-pro-的修复)，以及不使用 Ubuntu Pro 时可用的版本（如果有）：在 HTML 报告中显示，在 JSON 中则为 `Subscription` 和 `FreeFixedVersion`。
- [`enodia history`](/zh-cn/reporting/#跨多份清单的历史) 新增 `CHANGE` 列：`upgrade`、`rollback from <version>`，或在无法判断先后顺序时显示 `changed from <version>`。它还会指出主机上退回到旧版本的软件包。在 JSON 中：`change`、`previousVersion`、`packageRollbacks`。

### 变更

- 第三方软件包不再与发行版的安全数据进行比较，因为这些数据并不描述它们。主机无法判断来源的软件包仍像以前一样匹配。
- `enodia_target_info` 新增 `owner` 标签。
- 升级后，解析后的 BDU 和 NVD 缓存会重建一次，因此首次运行会较慢。
- `golang.org/x/crypto` 更新到 0.60.0。

### 修复

- `enodia history` 现在按 [SonarQube Community Build](/zh-cn/configuration/products/sonarqube/) 自己的支持日历对其进行判断（`check` 早已如此），而不是按 SonarQube Server 的日历。

## 2.2.1+0 — 2026-10-27

一个维护版本：探针不再被自己的版本检查绊倒（MySQL/MariaDB 主机封锁、仅有登录权限的 PostgreSQL 角色），`${VAR}` 的值按原样取用，并修复了 `cve update` 的两个边界情况。没有新探针，清单保持不变。有一处行为变更：`postgresql` 探针现在连接 `postgres` 数据库，而不是以登录用户命名的数据库——对于没有 `postgres` 数据库的服务器，请设置 [`options.database`](/zh-cn/configuration/products/postgresql/#数据库)。

### 新增

- [`postgresql`](/zh-cn/configuration/products/postgresql/#数据库) 目标支持 `options.database`。探针现在默认请求 `postgres` 数据库，而不是以登录用户命名的数据库，因此只有 `LOGIN` 权限的角色无需拥有自己的数据库即可获取版本。

### 修复

- [`mysql`](/zh-cn/configuration/products/mysql/#主机封锁err-1129) 和 [`mariadb`](/zh-cn/configuration/products/mariadb/) 不再有让 enodia 自身所在主机被封锁（`ERR 1129`）的风险。它们以前从问候包中读取版本后就挂断连接，服务器会将其计为身份验证前中止的连接；这类连接足够多时就会触发 `max_connect_errors`。现在探针会用一次性登录回应问候包，因此该连接会被计为一次身份验证失败，而这不会导致主机被封锁。版本仍然来自问候包；不使用任何凭据。
- 配置或 `credentials_file` 中的 [`${VAR}`](/zh-cn/configuration/#环境变量插值) 现在在解析 YAML 之后才展开，因此变量的值按原样取用：包含反斜杠、`#`、`: ` 或以 `*`/`&`/`[` 开头的密码不再会破坏文件或 `config validate`。
- [`enodia cve update`](/zh-cn/cve/#enodia-cve-update) 在设置了 `cve.oval.path` 或 `cve.alpine.path`、但没有任何要获取的版本或分支（磁盘上、`--from` 中和参数中都没有）时，会悄无声息地成功，留下一个随后被 `check` 拒绝的目录；现在它会明确报告这一点并以 `1` 退出。
- [`kafka`](/zh-cn/configuration/products/kafka/) 在 `kafka-topics --version` 位于 `PATH` 中时，即使已经找到 broker 的 jar，也会在每次运行时启动它（一次 JVM 启动，需要几秒）；现在只有在找不到 jar 时才会运行它。

## 2.2.0+0 — 2026-10-09

`enodia cve update` 会自行下载 CVE 数据库，厂商自己的安全数据（MariaDB、Atlassian、PostgreSQL、nginx）加入 BDU 和 NVD 的行列，CVE 匹配扩展到 iLO 4、iDRAC 和 Synology DSM，并新增 27 个探针——共计 123 个。每个新的 `cve:` 键都是可选的，2.1 的配置和清单无需修改即可继续使用——唯一的例外是其产品从不读取的类型的凭据，它现在会被视为错误（参见“修复”）。

### 新增

- **[`enodia cve update`](/zh-cn/cve/#enodia-cve-update)** 会下载每个已配置的 `cve.*.path` 所指明的 CVE 数据库——BDU、NVD（今年、去年和缺失的年份；`--all-years` 表示所有年份）、Debian、OVAL 和 Alpine（磁盘上已有的版本、`--from` 清单所需的版本、`--oval`/`--alpine`）、MariaDB、Atlassian、PostgreSQL（`--postgresql` 用于按大版本划分的页面）以及 nginx。使用 If-Modified-Since；下载的文件只有在成功加载后才会替换原文件。TLS 会对照系统根证书以及 `cve.update.ca_file` 和 `cve.update.ca_dir` 进行验证，或者通过 `cve.update.tls_skip_verify` 完全不验证。其他所有命令仍然从不下载任何内容。
- **27 个新探针：**
  - [`splunk`](/zh-cn/configuration/products/splunk/)——splunkd 在 8089 端口上的管理 API，使用 Basic 或 Splunk 令牌。
  - [`code-server`](/zh-cn/configuration/products/code-server/)——从登录页面读取 `codeServerVersion`。
  - [`phpipam`](/zh-cn/configuration/products/phpipam/)——登录页面的页脚和资源版本。
  - [`domainmod`](/zh-cn/configuration/products/domainmod/)——其 Web 根目录中的 CHANGELOG。
  - [`netdata`](/zh-cn/configuration/products/netdata/)——代理的匿名 `/api/v1/info`。
  - [`libretranslate`](/zh-cn/configuration/products/libretranslate/)——公开的 OpenAPI 文档 `/spec`。
  - [`torrserver`](/zh-cn/configuration/products/torrserver/)——`/echo`。
  - [`kafka`](/zh-cn/configuration/products/kafka/)——通过 SSH 从代理（broker）自己的 jar 读取其版本，可选在容器中；Confluent Platform 构建会被报告为 `confluent`，并附带其所包含的 Apache Kafka 版本线。
  - [`home-assistant`](/zh-cn/configuration/products/home-assistant/)——使用长期访问令牌读取 `/api/config`，`kind: bearer`。
  - [`openhab`](/zh-cn/configuration/products/openhab/)——匿名的 REST 根路径 `/rest/`。
  - [`doxygen`](/zh-cn/configuration/products/doxygen/)——根据生成器标记，判断文档站点是由哪个 Doxygen 生成的。
  - [`qbittorrent`](/zh-cn/configuration/products/qbittorrent/)——表单登录后的 Web UI API，`kind: password`。
  - [`netbox`](/zh-cn/configuration/products/netbox/)——匿名登录页面的 `data-netbox-version`。
  - [`greenbone`](/zh-cn/configuration/products/greenbone/)——（别名 `openvas`、`gsad`）从 gsad 的 `/gmp` 响应中读取其版本，无需认证。
  - [`posthog`](/zh-cn/configuration/products/posthog/)——从自托管 PostHog 的匿名登录页面读取其 git 提交。
  - [`uptime-kuma`](/zh-cn/configuration/products/uptime-kuma/)——通过 Uptime Kuma 的 socket.io API 登录（`kind: password`），并读取它在登录后发送的版本。
  - [`wapt`](/zh-cn/configuration/products/wapt/)——WAPT 服务器的匿名 `/ping`。
  - [`minio`](/zh-cn/configuration/products/minio/)——通过 SSH 执行 `minio --version`，可选在容器中；MinIO 的 `RELEASE.<timestamp>` 名称现在可以作为版本比较。
  - [`sentry`](/zh-cn/configuration/products/sentry/)——从自托管 Sentry 的匿名登录页面读取其版本。
  - [`zookeeper`](/zh-cn/configuration/products/zookeeper/)——`srvr` 四字命令。
  - [`ghost`](/zh-cn/configuration/products/ghost/)——匿名的 `/ghost/api/admin/site/`，给出 major.minor。
  - [`onlyoffice`](/zh-cn/configuration/products/onlyoffice/)——以及 [`euro-office`](/zh-cn/configuration/products/euro-office/)：ONLYOFFICE Docs 及其 Euro-Office 分支，从文档服务器的 `/index.html` 匿名读取；另一品牌的服务器会被拒绝，并提示应使用的产品。
  - [`weblate`](/zh-cn/configuration/products/weblate/)——匿名的“Powered by Weblate”页脚。
  - [`memcached`](/zh-cn/configuration/products/memcached/)——文本协议的 `version` 命令，无需凭据。
  - [`rabbitmq`](/zh-cn/configuration/products/rabbitmq/)——管理插件的 `/api/overview`，`kind: basic`。
  - [`cassandra`](/zh-cn/configuration/products/cassandra/)——通过 CQL 原生协议 v4 读取 `release_version`；集群启用 PasswordAuthenticator 时使用 `kind: password`。
- **[`mariadb`](/zh-cn/configuration/products/mariadb/) 目标的 CVE。** BDU 和 NVD 现在覆盖 MariaDB，新的 `cve.mariadb.path` 会读取 MariaDB 自己的已修复 CVE 表（`community-server.md`），该表按系列给出包含修复的版本。凡是 MariaDB 的表中列出的 CVE，都以它的结论取代 BDU 和 NVD 的开放式范围，因此仍在维护的系列的最新版本不再因只在更新系列中修复的 CVE 而被标记——参见[厂商自己的数据](/zh-cn/cve/#厂商自己的数据)。
- **`cve.atlassian.path`**：Atlassian 自己按版本划分的 CVE 数据，用于 `jira`、`confluence`、`bitbucket` 和 `bamboo`，包括第三方依赖的 CVE。在各自分支内进行判断；对于 Atlassian 列出的版本，以它的结论为准——参见 [Atlassian](/zh-cn/cve/#atlassian)。
- **`cve.postgresql.path` 和 `cve.nginx.path`**：两个项目自己的安全页面，附带每个分支的修复版本。当前的 PostgreSQL 17/16/15/14 版本和 nginx 1.30.5 不再显示 BDU 不区分分支的范围——参见 [PostgreSQL](/zh-cn/cve/#postgresql) 和 [nginx](/zh-cn/cve/#nginx)。
- **另外 24 个产品的 CVE**：cassandra、code-server、domainmod、doxygen、ghost、greenbone、home-assistant、kafka、memcached、minio、netbox、netdata、onlyoffice、openhab、pfsense、phpipam、qbittorrent、rabbitmq、sentry、splunk、uptime-kuma、wapt、weblate、zookeeper。MinIO 的时间戳版本可以比较；pfSense CE 和 Splunk Enterprise 会跳过其他版本类型的范围；Confluent Kafka 构建不进行查询。
- **[`hp-ilo4`](/zh-cn/configuration/products/hp-ilo4/)、[`dell-idrac`](/zh-cn/configuration/products/dell-idrac/) 和 [`synology-dsm`](/zh-cn/configuration/products/synology-dsm/) 的 CVE。** iDRAC 按代匹配，代数从 Redfish 型号中读取；DSM 比较版本号、构建号和 Update（`7.2.1-69057-6`），探针现在会把 Update 记录在 `extra.update` 中——参见 [Dell iDRAC 和 Synology DSM](/zh-cn/cve/#dell-idrac-和-synology-dsm)。总计 123 个产品中现有 91 个会被匹配——参见[哪些产品会被匹配](/zh-cn/cve/#哪些产品会被匹配)。
- 新增[隐私](/zh-cn/privacy/)页面：enodia 会连接什么（您的目标、endoflife.date、GitHub API——只发送产品和仓库名称——以及仅在运行 `enodia cve update` 时连接的 CVE 数据库发布方），以及它会存储什么（只有您自己的文件和本地缓存）。没有遥测。

### 变更

- `github` 解析器会跳过标签名表明是预发布版本的发布（`5.3.0.M2`、`2026.10.0b7`、`-rc1`、`-beta.1`），即使 GitHub 没有这样标记它们；把使用下划线拼写的标签（`Release_1_18_0`）和带 `release-` 前缀的标签（`release-5.2.4`）读作版本；并去掉标签开头的 `<repo>-`/`<repo>_`，因此 `weblate-2026.10` 会读作 `2026.10`——参见[支持的产品](/zh-cn/products/)。
- [`teamcity`](/zh-cn/configuration/products/teamcity/) 无需凭据即可工作：未配置凭据时，它会读取匿名的 `/app/rest/server/version`，该端点在已检查的每个 TeamCity（从 2017.2 到 2026.1）上都是开放的，即使访客登录已关闭也是如此。配置令牌时仍像以前一样使用 `/app/rest/server`。

### 修复

- [`jenkins`](/zh-cn/configuration/products/jenkins/) 的 CVE：已修复的 LTS 版本不再被同一修复的每周版范围标记（LTS 2.568.3 被“before 2.580”标记）。每周版和 LTS 的范围现在只适用于各自的发布线。
- `github` 解析器在发布列表超过 1 MiB 的仓库上不再失败（minio/minio 的有 3.4 MB）：现在最多读取 8 MiB。
- **其产品从不发送的类型的凭据现在会被视为配置错误**，而不是被静默丢弃。以前，HTTP 产品（RouterOS、Harbor 等）上的 `kind: password` 会导致请求完全不带 `Authorization` 请求头发送；现在 `config validate` 会列出该产品接受的类型——对于 Web 登录，就是 `kind: basic`。**升级前请检查您的配置**：带有此类凭据的运行现在会拒绝启动。参见[配置 → 凭据](/zh-cn/configuration/#凭据)。

## 2.1.1+0 — 2026-10-08

### 修复

- MariaDB 11.0+ 不再用 `5.5.5-` 掩盖其版本（`11.4.9-MariaDB-…`），因此 [`mysql`](/zh-cn/configuration/products/mysql/) 会把这类服务器记录为 MySQL，而 [`mariadb`](/zh-cn/configuration/products/mariadb/) 会拒绝它们。现在两个探针都能识别 MariaDB 的这两种形式。指向 MariaDB 11.0+ 的 `product: mysql` 目标现在会失败——请将其改为 `product: mariadb`。

## 2.1.0+0 — 2026-10-01

CVE 关联深入到十个 Linux 发行版上已安装的软件包，并新增六个探针。没有任何破坏性变更：新的 `cve:` 键是可选的，清单只会新增可选字段，因此 2.0 的配置和清单无需修改即可继续使用。

### 新增

- **[Linux 发行版的软件包级 CVE](/zh-cn/cve/#linux-发行版的软件包级-cve)**。操作系统探针现在还会在同一次 SSH 往返中读取已安装的软件包和正在运行的内核，并按软件包与各发行版自己的安全数据进行匹配。每个来源都是一个由您下载的文件，与 BDU 和 NVD 相同：
  - `cve.debian.path` — Debian Security Tracker 的 JSON，用于 [`debian`](/zh-cn/configuration/products/debian/)。
  - `cve.oval.path` — 厂商的 OVAL 文件，每个版本一个，用于 [`ubuntu`](/zh-cn/configuration/products/ubuntu/)、[`linuxmint`](/zh-cn/configuration/products/linuxmint/)（通过其 Ubuntu 基础）、[`rhel`](/zh-cn/configuration/products/rhel/)、[`rocky-linux`](/zh-cn/configuration/products/rocky-linux/)（使用 Red Hat 的文件——Rocky 自己的文件因不可用而被拒绝）、[`almalinux`](/zh-cn/configuration/products/almalinux/)、[`oracle-linux`](/zh-cn/configuration/products/oracle-linux/)、[`astra-linux`](/zh-cn/configuration/products/astra-linux/)（SE 1.7/1.8）和 [`redos`](/zh-cn/configuration/products/redos/)（7.3/8.0）。解析后的 OVAL 与 BDU 和 NVD 一样会被缓存。
  - `cve.alpine.path` — Alpine 的 secdb，用于 [`alpine-linux`](/zh-cn/configuration/products/alpine-linux/)。
- 只报告已有比已安装版本更新的修复的 CVE——也就是一次升级（对于内核，还需一次重启）就能消除的那些。每个软件包一项发现，链接到包含该修复的公告（USN、RHSA、ALSA、ELSA、Astra 公告、ROS、Debian/Alpine 跟踪页面），在 HTML 报告中其所有 CVE 都折叠在该项之下。
- 匹配遵循各包管理器自己的规则：dpkg、rpm 和 apk 的版本排序，AppStream 模块流，Oracle 的架构、FIPS 和 Ksplice 变体，以及正在运行的内核，而不是碰巧安装的任何内核软件包。每个来源都在真实容器上与参考工具（`oscap oval eval`、`dnf updateinfo`、python3-apt、`apk version -t`）进行了交叉核对，结果完全一致。
- 新探针：[`mariadb`](/zh-cn/configuration/products/mariadb/)、[`pfsense`](/zh-cn/configuration/products/pfsense/)（Community Edition，通过 SSH）、[`supermicro-bmc`](/zh-cn/configuration/products/supermicro-bmc/)、[`dell-idrac`](/zh-cn/configuration/products/dell-idrac/) 和 [`hp-ilo4`](/zh-cn/configuration/products/hp-ilo4/)（通过 Redfish），以及 [`freeradius`](/zh-cn/configuration/products/freeradius/)（通过 SSH，可用 `options.container` 指定运行在 Docker 或 Podman 中的 FreeRADIUS）。共计 96 个探针。
- `github-tag-branches` 解析器：根据 GitHub 标签，为每个 major.minor 生成一个生命周期周期，用于同时维护多个分支的项目（FreeRADIUS 3.0.x 和 3.2.x）。
- FreeRADIUS 同时在 NVD 和 BDU 中进行匹配。

### 修复

- 生命周期日历中 VMware 的“8.0 U3k”简写现在与“8.0.3”比较为相等：已打补丁的 [vCenter](/zh-cn/configuration/products/vcenter/) 或 [ESXi](/zh-cn/configuration/products/esxi/) 8.0 主机不再显示为 `ahead`。
- 对于通过 GitHub 解析的产品，LATEST/CYCLE 列显示清理后的版本，而不是原始标签（`2026.9.1`，而不是 `v2026.9.1`）。
- `config validate` 会报告缺失的 `cve.*.path` 文件，而不是先通过校验、之后才在 `check` 中失败。

### 说明

- [Proxmox VE](/zh-cn/configuration/products/proxmox/) 主机的软件包级发现，通过在其 API `proxmox` 目标旁边再加一个 SSH `debian` 目标来获得；Debian 的 `linux` 只与正在运行的 Debian 内核匹配，因此 Proxmox 自己的内核不会被误认为 Debian 内核。
- 同时配置所有来源（BDU、NVD、Debian、八个 OVAL 文件、Alpine）时，`check` 冷启动约需 22 秒，热启动约需 3.4 秒，内存峰值约 0.5–0.6 GB——如果 `cve.oval.path` 中只放您实际运行的版本，则会更少。
- 代码仓库的历史已被重写并重新签名，以去除内部主机名；所有标签都在重写后的历史上重新创建。2.0.0+0 及更早版本的发布二进制文件报告的是重写之前的提交哈希。
- MariaDB、pfSense 和各 BMC 探针目前还没有 CVE 映射。

## 2.0.0+0 — 2026-09-23

这是为一项重大功能而发布的主版本，而不是因为有破坏性变更：CVE 关联是第一个与生命周期无关的评估维度。现有的 `enodia.yaml`、`settings.yaml` 和清单文件无需修改即可继续使用——新的 `cve:` 块是可选的，没有它的配置，其行为与 1.2 完全相同。

### 新增

- 针对两个本地数据库（BDU FSTEC 和 NIST NVD）的 **[CVE 关联](/zh-cn/cve/)**。enodia 从不下载它们：由您获取 BDU 的 `vulxml.zip` 和 NVD 按年份划分的 `nvdcve-2.0-<year>.json.gz` 文件，并在
  `enodia.yaml` 中将 `cve.bdu.path` / `cve.nvd.path` 指向它们（一个文件，对于 NVD 也可以是包含这些文件的目录）。两个来源都可以单独使用。两者都以流式方式解析并缓存：数据库变化后的首次运行，全部 NVD 加上 BDU
  大约需要一分钟，之后每次运行都不到一秒。请参阅[如何下载它们](/zh-cn/cve/#下载数据库)，包括 bdu.fstec.ru 所需的额外 CA 证书。
- **已匹配 52 个探针**（上游共 53 个产品名称——`ssh` 同时算作 OpenSSH 和 Dropbear），即在任一来源中有可用数据的所有探针。有意未匹配的产品，各有明确原因：通用 Linux 发行版（它们的 CVE 是软件包级别的）、各 BSD 系统和 Solaris、
  ESXi/vCenter 以及 Synology DSM（匹配器目前尚不读取的补丁级别和构建后缀）——请参阅[哪些产品会被匹配](/zh-cn/cve/#哪些产品会被匹配)以及各产品自己的页面。
- 针对 [GitLab](/zh-cn/configuration/products/gitlab/)、[Vault](/zh-cn/configuration/products/vault/)、[Nextcloud](/zh-cn/configuration/products/nextcloud/) 和[MongoDB](/zh-cn/configuration/products/mongodb/) 的**区分版本类型的匹配**：社区版实例不会再看到仅限企业版的发现（在真实数据上，GitLab 19.2.2 CE 只看到 NVD 9 项中的 4 项，Nextcloud 27.1.3 CE 看到 23 项中的 11 项）。这四个探针现在会将其服务器的版本类型记录在 `extra.enterprise` 中；版本类型未知时保留所有发现。
- [`ssh`](/zh-cn/configuration/products/ssh/) 目标会根据其横幅被匹配为 OpenSSH 或 Dropbear；其他任何 SSH 实现都不进行 CVE 查询，而不是使用 OpenSSH 的 CVE。
- `check` 的 [compact 和 drift 视图](/zh-cn/views/)中新增 **`CVES` 列**，统计不同 CVE 的数量。
- [`export --format html`](/zh-cn/reporting/#cve-列表) 中新增**按 CVE 列出的列表**，纯 CSS 实现，不含 JavaScript，因此内联报告仍然是零 `<script>` 的离线文件：每个 CVE 一行，带有指向 NVD、cve.org 和 bdu.fstec.ru 的链接，BDU 收录了该 CVE 时显示 BDU 的俄文文本，评分以彩色的 `CRITICAL · CVSS 3.1 9.8` 显示，最严重的排在最前。
- [`export --format json`](/zh-cn/reporting/#--format-json) 在每条评估结果的 `cves` 下包含每个来源的每项发现，其中包括从两个来源解析出的结构化 CVSS 评分。
- 用于 Fortinet FortiGate 的 [`fortios`](/zh-cn/configuration/products/fortios/) 探针，通过其 REST API 并使用 REST API Admin 令牌。
- CDN 模式的 HTML 报告会按查看者记住已关闭的“需要互联网访问”警告。

### 说明

- `cve:` 块从本次运行实际使用的配置中读取——`--config`、`$ENODIA_CONFIG` 或默认搜索路径。
- Windows 路径可以不加引号书写，或使用单引号、正斜杠，或写成 UNC 路径。在 YAML 双引号中，
  `\t` 和 `\n` 会变成制表符和换行符，因此这样的路径会在加载时被拒绝，并给出提示。
- `cisco-ios-xe` 已永久移出路线图。

## 1.2.1+0 — 2026-09-10

### 修复

- [`p4d`/`p4p`](/zh-cn/configuration/products/p4d/#超时) 没有将 `timeout` 应用到它们所调用的
  `p4` CLI 子进程上——本代码库中的其他每个探针在访问网络之前都会将自身的传输限制在 `timeout` 之内，唯独这个没有。一个卡在拨号连接不可达的直连服务器（没有响应、没有重置——而这恰恰正是这两个探针当初之所以要调用 `p4` 的那种网络行为）的 `p4` 进程会无限期挂起，导致整个收集运行停滞。这是直接根据生产环境中一次真实的挂起问题报告的。

## 1.2.0+0 — 2026-09-10

### 新增

- [`p4d`](/zh-cn/configuration/products/p4d/) 和[`p4p`](/zh-cn/configuration/products/p4p/) 探针，用于 Perforce Helix Core Server 和 Perforce Proxy。
  Perforce 自己的 RPC 线路协议已被完整逆向，一个手工构建的客户端也针对真实的代理正确重现了其握手过程，但这个经过逐字节验证无误的握手，会被真实的直连 `p4d` 服务器因某些从客户端一侧无法看到的原因而静默丢弃。因此这两个探针改为调用运维人员自己的 `p4` CLI——这是 enodia 中第一批运行外部进程、而不是直接使用线路协议通信的探针。二进制文件路径可以通过 [`options.binary`](/zh-cn/configuration/#targets) 按目标配置（回退到 `$PATH` 上的 `p4`）；在 Windows 上指向 `p4.exe` 时的工作方式完全相同。代理的回复与直连服务器的回复通过是否存在其自身的
  `proxyVersion` 字段来区分——每个探针都会拒绝另一方的响应结构。

### 修复

- `p4 -Ztag` 输出解析器没有去除 Windows 换行符：真实的 `p4.exe` 会写出 `\r\n`，从而在 `ServerID`
  等字段值中留下末尾的 `\r`。
- `probe.Observation.Resolver`（在 1.1.0+0 中为 [SonarQube](/zh-cn/configuration/products/sonarqube/) 添加）是一个普通结构体，而不是指针——`encoding/json` 的 `omitempty` 对结构体值没有“空”的概念，因此在 JSON 导出中，每一条观测结果都会序列化出一个多余的 `"resolver":{}`，而不仅仅是 SonarQube 的观测结果。已修复为指针，这与 `tlsVerified` 之所以已经是可为空值而不是单纯的 `false` 的原因相同。

## 1.1.1+0 — 2026-09-10

### 修复

- [`debian`](/zh-cn/configuration/products/debian/) 报告的是单纯的主版本号（`13`），而不是实际的小版本（`13.6`）——
  Debian 的 `/etc/os-release` 中的 `VERSION_ID` 从不包含小版本号，即使是完全打好补丁的安装也是如此；小版本号只存在于 `/etc/debian_version` 中。`debian` 已从共享的 `osReleaseFamilyProbe` 机制中移出，改用自己的专用探针，该探针会读取这两个文件，并且只有在确认 `ID=debian` 且其内容是普通的点分数字之后，才会信任 `debian_version`——已确认真实的 Ubuntu 镜像也带有完全相同的文件，但其中是继承而来的无意义内容。
- [`ubuntu`](/zh-cn/configuration/products/ubuntu/) 存在同样的缺口：`VERSION_ID` 在版本发布后永远不会改变，因此一台完全打好补丁的 `22.04` 主机报告的是单纯的 `22.04`，而不是 `22.04.5`。`ubuntu` 也已从共享机制中移出，改用自己的探针，当 `os-release` 自身的 `VERSION` 字段严格比 `VERSION_ID` 更精确时，优先使用其中的小版本号。共享的[基于 SSH 的操作系统识别](/zh-cn/configuration/products/ssh-os-probes/)系列中的其他所有产品都以同样方式进行了审查；其余产品都没有这个缺口。

两者都不需要修改配置——相同的 `product:` 值、相同的凭据、相同的端点。只是报告的 `version` 变得更精确了。

## 1.1.0+0 — 2026-09-10

### 新增

- 一个 `github-tags` 生命周期解析器，用于完全不发布 GitHub Releases、只有非点分格式标签的产品——
  这让 [pgAdmin](/zh-cn/configuration/products/pgadmin/) 第一次有了可用的解析器（`pgadmin-org/pgadmin4` 的标签形如 `REL-9_17`，会被转换为 `9.17`，并选取解析结果最高的标签，而不是第一个标签）。
- **`GITHUB_TOKEN`** 环境变量——为每一次基于 GitHub 的生命周期查询进行身份验证，将未验证时每小时 60 个请求的上限提高到每小时 5000 个。请参阅[支持的产品](/zh-cn/products/#应用程序与基础设施服务)。
- 探针现在可以按观测结果覆盖其产品的生命周期解析器，用于那些只有在看到厂商自己的版本响应后才能确定正确日历的少数情况。首次用于将 [SonarQube](/zh-cn/configuration/products/sonarqube/) 区分为 SonarQube Server 和
  SonarQube Community Build——自 SonarSource 在 2024 年底拆分以来，它们是两个独立的产品，在 endoflife.date 上作为两个不同的页面跟踪，周期数据也不同。

### 修复

- 解析器失败时，过去报告中只显示 `resolver_error`，无法区分是 GitHub 速率限制、DNS 故障，还是 API 结构发生了变化。现在发生这种情况时，`enodia check`/`export` 会将真实的底层错误打印到 stderr。
- SonarQube 过去总是与 Community Build 的生命周期日历进行比较，即使是 SonarQube Server 实例也是如此——
  收集其版本没有问题，但报告中无论如何都显示周期不匹配。现在会根据版本字符串本身按实例进行解析。

### 变更

- 容器镜像的发布（`ghcr.io/epicmorg/enodia`，同时镜像到 Docker Hub 和 Quay）已完全移出本仓库自身的发布流水线，转到 `EpicMorg/docker` 单体仓库中，按该仓库自己的构建计划进行。发布的镜像地址和标签（`latest`、`1`、确切版本）保持不变，但镜像本身现在仅支持 `linux/amd64`，并以 root 身份运行——请参阅[快速开始](/zh-cn/getting-started/#安装)。

## 1.0.0+0 — 2026-09-09

首次发布。`collect → inventory.jsonl → evaluate → assessment →
render` 端到端完整实现，并已在真实的生产基础设施上验证：

- **87 个探针**，每个一个文件，编译进来并显式注册——大多数使用 HTTP 通信，一些（[Redis](/zh-cn/configuration/products/redis/)、[PostgreSQL](/zh-cn/configuration/products/postgresql/)、[MySQL](/zh-cn/configuration/products/mysql/)、[MongoDB](/zh-cn/configuration/products/mongodb/)）直接使用其自身的线路协议，还有一组不断增长的产品（所有主流 Linux 发行版、各 BSD 系统、macOS、OPNsense、Proxmox VE、TrueNAS、
  Synology DSM、网络设备）通过 [SSH](/zh-cn/configuration/products/ssh-os-probes/) 或厂商的 HTTP API 访问，而不是假定一定存在版本端点。
- [`product: generic`](/zh-cn/configuration/products/generic/)——一个仅靠配置的探针，适用于任何内部系统，其表达能力被有意冻结（没有条件判断、循环或模板）。
- 基于 endoflife.date 和 GitHub Releases 的生命周期解析，缓存在磁盘上，并在三个相互独立的维度上进行评估（补丁偏离、生命周期阶段、更新的分支），而不是压缩成一个判定——请参阅[核心概念](/zh-cn/concepts/)。
- 跨表格、HTML、JSON 和 Prometheus 输出的四种[报告视图](/zh-cn/views/)。
- [`enodia serve`](/zh-cn/cli-reference/#enodia-serve)——一个仅提供快照的 HTTP 服务器；后台定时器负责收集，请求处理程序只读取最新的快照。
- [配置 schema](/zh-cn/configuration/)，支持 `${VAR}`/`${VAR:-default}` 插值、专用的凭据存储，以及按目标的 TLS 固定/选择性启用 insecure。
- 打包：`.deb`、`.rpm`、`.apk` 和 Arch 的 `.pkg.tar.zst`，一个专用的非特权 `enodia` 系统用户，每条命令的 man 手册页，适用于 Linux/Windows/macOS/Android (Termux) 的原始归档文件，以及一个容器镜像——
  请参阅[快速开始](/zh-cn/getting-started/)。校验和使用 cosign keyless 签名（OIDC，没有需要管理或可能泄露的密钥）。
