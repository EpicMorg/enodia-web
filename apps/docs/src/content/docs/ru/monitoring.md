---
title: Метрики и алерты
description: Метрики Prometheus в enodia, файл состояния, который хранит дату появления каждого CVE, и готовые алерты для Zabbix и Alertmanager.
---

enodia публикует цифры, а когда кого-то будить, решает ваш мониторинг.
Доставка, эскалация, подтверждение и окна обслуживания уже есть в Zabbix и
Alertmanager, поэтому собственных уведомлений у enodia нет.

## Публикация метрик

[`enodia serve`](/ru/cli-reference/#enodia-serve) отдаёт их на `/metrics` и
обновляет каждый `--interval`:

```bash
enodia serve --interval 6h --state /var/lib/enodia/state.json
```

`enodia export --format prometheus` пишет то же самое в файл, который может
раздавать любой веб-сервер. Если HTML-отчёт у вас уже собирается по cron, ни
второй процесс, ни второй сбор не нужны:

```bash
enodia collect -o inventory.jsonl
enodia export --from inventory.jsonl --format html -o index.html
enodia export --from inventory.jsonl --format prometheus \
  --state /var/lib/enodia/state.json -o metrics.tmp && mv metrics.tmp metrics
```

[Textfile-коллектор `node_exporter`](https://github.com/prometheus/node_exporter)
тоже может читать этот файл, если его имя заканчивается на `.prom`.

:::caution[Не открывайте их наружу]
По метрикам видно, какие хосты уязвимы. Откройте доступ к ним только своему
мониторингу: собственной аутентификации у `serve` нет.
:::

## Метрики

У каждой метрики есть метка `id` — `id` таргета из `enodia.yaml`.

| Метрика | Метки помимо `id` | Значение |
|---|---|---|
| `enodia_target_info` | `product`, `owner` | всегда 1 |
| `enodia_patch_status`, `enodia_lifecycle_status`, `enodia_branch_status` | `status` | 1 для текущего состояния |
| `enodia_severity` | — | 0 none, 1 info, 2 warn, 3 fail; CVE на неё не влияют |
| `enodia_eol_timestamp_seconds`, `enodia_support_end_timestamp_seconds` | — | когда заканчивается поддержка |
| `enodia_probe_success` | — | 1, если таргет ответил, 0, если нет |
| `enodia_last_success_timestamp_seconds` | — | когда он ответил в последний раз |
| `enodia_cves` | `owner`, `scope`, `severity`, `fix` | число различных открытых CVE |
| `enodia_cve_oldest_seen_timestamp_seconds` | те же, что у `enodia_cves` | когда был впервые замечен тот из них, что открыт дольше всех; нужен [`--state`](#файл-состояния) |

Последние четыре появились в 2.3, как и метка `owner`. Для метрик по CVE нужен
[блок `cve:`](/ru/cve/#конфигурация).

- **`owner`** — команда, ответственная за таргет, из
  [`owner`](/ru/configuration/#targets) в `enodia.yaml`. По ней удобно
  маршрутизировать алерты.
- **`scope`** — `package` для установленных пакетов хоста, `service` для
  версии самого сервиса. Начните с алертов по `package`: `service` считает и
  те CVE, которые дистрибутив уже исправил бэкпортом (см.
  [Таргеты-сервисы и таргеты-хосты](/ru/cve/#таргеты-сервисы-и-таргеты-хосты)).
- **`severity`** — `critical`, `high`, `medium`, `low` или `unknown`. Для
  пакетов это оценка самого дистрибутива, а где её нет — оценка NVD. На
  Debian оценка NVD идёт первой, потому что трекер Debian оставляет
  большинство CVE без оценки. В бюллетенях nginx.org оценок сейчас тоже нет.
- **`fix`** — `available`, `subscription` (опубликовано только для
  [Ubuntu Pro](/ru/cve/#исправления-для-которых-нужен-ubuntu-pro)) или `unknown` (все CVE
  из `service`).

:::caution[Для алертов нужна версия 2.3.2 или новее]
Версии 2.3.0 и 2.3.1 показывают слишком много критических CVE на Ubuntu, Linux
Mint и семействе RHEL: каждый CVE получал уровень самого опасного CVE из своего
бюллетеня.
:::

:::tip[Настройте и `cve.nvd`]
Без оценок NVD почти все CVE хоста с Debian получают `severity="unknown"`, и
алерт на критические никогда не сработает.
:::

**Ноль и отсутствие — разные вещи.** Таргет, который проверен и не имеет
открытых CVE, получает нули. Таргет, для которого у enodia нет данных о CVE,
не получает `enodia_cves` вовсе, поэтому не считайте отсутствующий ряд
признаком того, что всё чисто.

## Файл состояния

По одному инвентарю нельзя узнать, как давно открыт CVE и что было открыто на
таргете, который перестал отвечать. `--state <file>` у `serve` и
`export --format prometheus` запоминает между запусками и то и другое:

- когда каждый CVE был впервые замечен на каждом таргете — именно это
  сообщает `enodia_cve_oldest_seen_timestamp_seconds`;
- что было открыто на таргете, когда он отвечал в последний раз. Пока он
  молчит, его `enodia_cves` сохраняют эти значения, а `enodia_probe_success`
  равен 0. Без файла они исчезают, и это выглядит как исправление.

Отсчёт дат начинается с первого запуска с этим файлом. CVE, который исчез и
появился снова, получает новую дату.

Восстановить файл больше не из чего, поэтому, если даты важны, делайте его
резервную копию. Повреждённый или недоступный для записи файл — это ошибка при
запуске, а не тихий сброс, а `export` не принимает инвентарь старше
последнего записанного. В контейнере монтируйте директорию файла, а не сам
файл: он заменяется при каждом запуске.

## Алерты

В репозитории enodia лежит одинаковый набор алертов для обеих систем, в
[`contrib/`](https://github.com/EpicMorg/enodia/tree/master/contrib). Каждый
алерт несёт `owner` таргета.

| Условие | Zabbix | Prometheus |
|---|---|---|
| критические CVE в пакетах, для которых есть исправление | High | critical |
| …открыты дольше 7 дней | Disaster | critical |
| CVE уровня high в пакетах, для которых есть исправление | Warning | warning |
| …открыты дольше 30 дней | High | critical |
| версия больше не поддерживается | Average | warning |
| таргет не отвечает 2 дня или не отвечал ни разу | Warning | warning |
| ни один таргет не отвечал 36 часов, или метрик нет уже час | Warning | warning |

Двум алертам «открыты дольше» нужен `--state`. Просроченный CVE заменяет
обычный алерт, а не добавляет второй, а остановившийся сбор — это один
алерт, а не по одному на каждый таргет. CVE из `service` алертов не вызывают.

Если вы собираете данные реже раза в сутки, увеличьте и 36 часов, и 2 дня,
причём второе значение должно оставаться больше первого.

### Zabbix

1. Импортируйте шаблон:
   [`enodia_zabbix_7.0.yaml`](https://github.com/EpicMorg/enodia/blob/master/contrib/zabbix/enodia_zabbix_7.0.yaml)
   для 7.0 и новее, включая 8.0, или
   [`enodia_zabbix_6.0.yaml`](https://github.com/EpicMorg/enodia/blob/master/contrib/zabbix/enodia_zabbix_6.0.yaml)
   для 6.0.
2. Привяжите его к **одному** хосту. Все таргеты обнаруживаются на нём,
   поэтому привязывать шаблон к каждому серверу не нужно.
3. Задайте на этом хосте `{$ENODIA.URL}` — адрес метрик (по умолчанию
   `http://localhost:8080/metrics`).

Пороги тоже заданы макросами:

| Макрос | По умолчанию | Значение |
|---|---|---|
| `{$ENODIA.CVE.CRITICAL.MIN}` | `1` | с какого числа критических CVE сообщать о них |
| `{$ENODIA.CVE.CRITICAL.OVERDUE}` | `7d` | критические CVE, открытые дольше этого срока, считаются просроченными |
| `{$ENODIA.CVE.HIGH.MIN}` | `1` | с какого числа CVE уровня high сообщать о них |
| `{$ENODIA.CVE.HIGH.OVERDUE}` | `30d` | CVE уровня high, открытые дольше этого срока, считаются просроченными |
| `{$ENODIA.SILENT}` | `2d` | сообщать о таргете, который не отвечает столько времени |
| `{$ENODIA.STALE}` | `36h` | сообщать, что столько времени не отвечал ни один таргет |
| `{$ENODIA.NODATA}` | `1h` | сообщать об отсутствии метрик через столько времени |
| `{$ENODIA.INTERVAL}` | `10m` | как часто читать метрики |

### Prometheus и Alertmanager

Настройте сбор метрик enodia и подключите
[`enodia.rules.yml`](https://github.com/EpicMorg/enodia/blob/master/contrib/prometheus/enodia.rules.yml):

```yaml title="prometheus.yml"
rule_files:
  - enodia.rules.yml
scrape_configs:
  - job_name: enodia
    static_configs:
      - targets: ["enodia.example.com:8080"]
```

После этого маршрутизируйте алерты в Alertmanager по `owner`, как по любой другой метке.
