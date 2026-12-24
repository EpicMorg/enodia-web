---
title: Метрики та сповіщення
description: Метрики Prometheus від enodia, файл стану, який датує кожну CVE, і готові сповіщення для Zabbix та Alertmanager.
---

enodia публікує числа, а коли когось будити, вирішує Ваш моніторинг.
Доставка, ескалація, підтвердження та вікна обслуговування вже є в Zabbix і
Alertmanager, тож власних сповіщень enodia не має.

## Публікація метрик

[`enodia serve`](/uk/cli-reference/#enodia-serve) віддає їх на `/metrics` і
оновлює кожні `--interval`:

```bash
enodia serve --interval 6h --state /var/lib/enodia/state.json
```

`enodia export --format prometheus` записує те саме у файл, який може
віддавати будь-який вебсервер. Завданню cron, яке вже будує HTML-звіт, не
потрібні ні другий процес, ні друге збирання:

```bash
enodia collect -o inventory.jsonl
enodia export --from inventory.jsonl --format html -o index.html
enodia export --from inventory.jsonl --format prometheus \
  --state /var/lib/enodia/state.json -o metrics.tmp && mv metrics.tmp metrics
```

[Textfile collector `node_exporter`](https://github.com/prometheus/node_exporter)
теж може читати цей файл, якщо його назва закінчується на `.prom`.

:::caution[Не відкривайте їх для всіх]
Метрики показують, які хости вразливі. Відкрийте доступ до них лише своєму
моніторингу: власної автентифікації `serve` не має.
:::

## Метрики

Кожна метрика має мітку `id` — це `id` цілі з `enodia.yaml`.

| Метрика | Мітки, крім `id` | Значення |
|---|---|---|
| `enodia_target_info` | `product`, `owner` | завжди 1 |
| `enodia_patch_status`, `enodia_lifecycle_status`, `enodia_branch_status` | `status` | 1 для поточного стану |
| `enodia_severity` | — | 0 none, 1 info, 2 warn, 3 fail; CVE на неї не впливають |
| `enodia_eol_timestamp_seconds`, `enodia_support_end_timestamp_seconds` | — | коли завершується підтримка |
| `enodia_probe_success` | — | 1, якщо ціль відповіла, 0, якщо ні |
| `enodia_last_success_timestamp_seconds` | — | коли вона відповіла востаннє |
| `enodia_cves` | `owner`, `scope`, `severity`, `fix` | кількість різних відкритих CVE |
| `enodia_cve_oldest_seen_timestamp_seconds` | ті самі, що в `enodia_cves` | коли вперше помічено ту з них, що відкрита найдовше; потребує [`--state`](#файл-стану) |

Останні чотири зʼявилися у 2.3, як і мітка `owner`. Для метрик CVE потрібен
[блок `cve:`](/uk/cve/#конфігурація).

- **`owner`** — команда, відповідальна за ціль, з поля
  [`owner`](/uk/configuration/#targets) в `enodia.yaml`. Маршрутизуйте
  сповіщення за нею.
- **`scope`** — `package` для встановлених пакетів хоста, `service` для
  власної версії сервісу. Насамперед налаштуйте сповіщення для `package`:
  `service` рахує й ті CVE, які дистрибутив уже виправив бекпортом (див.
  [Цілі-сервіси та цілі-хости](/uk/cve/#цілі-сервіси-та-цілі-хости)).
- **`severity`** — `critical`, `high`, `medium`, `low` або `unknown`. Для
  пакетів це власна оцінка дистрибутива, а де її немає — оцінка NVD. Для
  Debian першою береться оцінка NVD, бо трекер Debian залишає більшість CVE
  без оцінки. Бюлетені nginx.org наразі теж не містять оцінок.
- **`fix`** — `available`, `subscription` (опубліковано лише для
  [Ubuntu Pro](/uk/cve/#виправлення-для-яких-потрібен-ubuntu-pro)) або `unknown` (кожна CVE
  зі `scope` `service`).

:::caution[Для сповіщень потрібна версія 2.3.2 або новіша]
Версії 2.3.0 і 2.3.1 показують забагато критичних CVE на Ubuntu, Linux Mint і
родині RHEL: кожна отримувала рівень найнебезпечнішої CVE зі свого бюлетеня
безпеки.
:::

:::tip[Налаштуйте й `cve.nvd`]
Без оцінок NVD майже всі CVE хоста Debian мають `severity="unknown"`, і
сповіщення про критичні ніколи не спрацює.
:::

**Нуль і відсутність — різні речі.** Ціль, яку перевірено і яка не має
відкритих CVE, отримує нулі. Ціль, для якої enodia не має даних про CVE, не
отримує `enodia_cves` зовсім, тож не сприймайте відсутній ряд як «чисто».

## Файл стану

З одного інвентарю не видно, як довго CVE відкрита або що було відкрито на
цілі, яка перестала відповідати. `--state <file>` для `serve` і
`export --format prometheus` запамʼятовує між запусками і те, і те:

- коли кожну CVE вперше помічено на кожній цілі, — саме це повідомляє
  `enodia_cve_oldest_seen_timestamp_seconds`;
- що було відкрито на цілі, коли вона відповіла востаннє. Поки вона мовчить,
  її `enodia_cves` зберігають ці значення, а `enodia_probe_success` дорівнює
  0. Без файлу вони зникають, і це виглядає як виправлення.

Відлік дат починається з першого запуску з цим файлом. CVE, яка зникла й
зʼявилася знову, отримує нову дату.

Відновити цей файл з інших даних неможливо, тож робіть його резервні копії,
якщо дати для Вас важливі. Пошкоджений або недоступний для запису файл — це
помилка під час запуску, а не мовчазне скидання, а `export` відхиляє
інвентар, старіший за останній записаний. У контейнері монтуйте каталог
файлу, а не сам файл: його замінюють під час кожного запуску.

## Сповіщення

Репозиторій enodia містить однаковий набір сповіщень для обох систем, у
[`contrib/`](https://github.com/EpicMorg/enodia/tree/master/contrib). Кожне
містить `owner` цілі.

| Умова | Zabbix | Prometheus |
|---|---|---|
| критичні CVE пакетів, для яких є виправлення | High | critical |
| …відкриті понад 7 днів | Disaster | critical |
| CVE пакетів рівня high, для яких є виправлення | Warning | warning |
| …відкриті понад 30 днів | High | critical |
| версія більше не підтримується | Average | warning |
| ціль не відповідає 2 дні або не відповідала ніколи | Warning | warning |
| жодна ціль не відповідала 36 годин, або метрик немає вже годину | Warning | warning |

Двом сповіщенням «відкриті понад» потрібен `--state`. Прострочена CVE
замінює звичайне сповіщення, а не додає друге, а зупинене збирання — це одне
сповіщення, а не по одному на кожну ціль. CVE зі `scope` `service` сповіщень
не створюють.

Якщо Ви збираєте дані рідше ніж раз на добу, збільште пороги у 36 годин і 2
дні, причому другий має залишатися більшим.

### Zabbix

1. Імпортуйте шаблон:
   [`enodia_zabbix_7.0.yaml`](https://github.com/EpicMorg/enodia/blob/master/contrib/zabbix/enodia_zabbix_7.0.yaml)
   для 7.0 і новіших, включно з 8.0, або
   [`enodia_zabbix_6.0.yaml`](https://github.com/EpicMorg/enodia/blob/master/contrib/zabbix/enodia_zabbix_6.0.yaml)
   для 6.0.
2. Привʼяжіть його до **одного** хоста. Усі цілі виявляються на ньому, тож не
   привʼязуйте шаблон до кожного сервера.
3. Задайте на цьому хості `{$ENODIA.URL}` — адресу метрик (за замовчуванням
   `http://localhost:8080/metrics`).

Пороги теж задаються макросами:

| Макрос | За замовчуванням | Значення |
|---|---|---|
| `{$ENODIA.CVE.CRITICAL.MIN}` | `1` | від якої кількості повідомляти про критичні CVE |
| `{$ENODIA.CVE.CRITICAL.OVERDUE}` | `7d` | критичні CVE, відкриті довше, вважаються простроченими |
| `{$ENODIA.CVE.HIGH.MIN}` | `1` | від якої кількості повідомляти про CVE рівня high |
| `{$ENODIA.CVE.HIGH.OVERDUE}` | `30d` | CVE рівня high, відкриті довше, вважаються простроченими |
| `{$ENODIA.SILENT}` | `2d` | повідомляти про ціль, яка не відповідає стільки часу |
| `{$ENODIA.STALE}` | `36h` | повідомляти, що стільки часу не відповідала жодна ціль |
| `{$ENODIA.NODATA}` | `1h` | повідомляти про відсутність метрик через стільки часу |
| `{$ENODIA.INTERVAL}` | `10m` | як часто читати метрики |

### Prometheus і Alertmanager

Налаштуйте збирання метрик enodia і завантажте
[`enodia.rules.yml`](https://github.com/EpicMorg/enodia/blob/master/contrib/prometheus/enodia.rules.yml):

```yaml title="prometheus.yml"
rule_files:
  - enodia.rules.yml
scrape_configs:
  - job_name: enodia
    static_configs:
      - targets: ["enodia.example.com:8080"]
```

Після цього маршрутизуйте сповіщення в Alertmanager за `owner`, як за
будь-якою іншою міткою.
