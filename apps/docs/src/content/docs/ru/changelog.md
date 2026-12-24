---
title: Чейнджлог
description: Значимые изменения в enodia, релиз за релизом.
---

Канонический источник — собственный
[`CHANGELOG.md`](https://github.com/EpicMorg/enodia/blob/master/CHANGELOG.md)
у enodia — эта страница его зеркалит, синхронизируется вместе с
остальным сайтом при каждом релизе, со ссылками на остальную
документацию там, где изменение действительно влияет на то, как что-то
настраивать. Теги следуют схеме `MAJOR.MINOR.PATCH+BUILD`, без префикса
`v`; `+BUILD` — это build-метаданные semver, используются только для
пересборки без функциональных изменений, а не для того, чтобы обойти
настоящее повышение версии.

## 2.3.2+0 — 2026-12-24

Уровни CVE в [метриках](/ru/monitoring/) теперь верны на Ubuntu, Linux Mint и
семействе RHEL.

### Исправлено

- `/metrics` и `export --format prometheus` присваивали каждому CVE из
  бюллетеня Ubuntu или семейства RHEL уровень всего бюллетеня, поэтому один
  критический бюллетень ядра делал критическими сотни CVE уровней low и medium.
  Теперь у каждого CVE своя оценка. После обновления критических CVE станет
  меньше; общее их число и хосты с Debian не затронуты.

## 2.3.1+0 — 2026-12-24

Таргеты Keycloak продолжают работать без обновления токена вручную.

### Добавлено

- [`keycloak`](/ru/configuration/products/keycloak/#client-credentials):
  `kind: client-credentials` принимает id и секрет клиента и получает свежий
  access-токен при каждом запуске, поэтому версия больше не пропадает, когда
  истекает срок действия токена, записанного в конфиге. Проверено на Keycloak
  от 20 до 26.8.

## 2.3.0+0 — 2026-12-24

CVE доходят до вашего мониторинга: [`/metrics`](/ru/monitoring/) считает их
по severity и владельцу и показывает, с какого времени они открыты, а для
Zabbix и Alertmanager есть готовые алерты. Пакеты из сторонних репозиториев
отмечаются как неохваченные, а не сверяются с данными дистрибутива, и
помечаются исправления, для которых нужен Ubuntu Pro. Существующие конфиги
продолжают работать; новых проб нет.

### Добавлено

- [Метрики Prometheus для CVE](/ru/monitoring/#метрики): `enodia_cves`
  считает открытые CVE каждого таргета по области, severity и наличию
  исправления, а `enodia_cve_oldest_seen_timestamp_seconds` показывает, с
  какого времени они открыты. Также новые: `enodia_probe_success` и
  `enodia_last_success_timestamp_seconds`.
- [`--state`](/ru/monitoring/#файл-состояния) для `serve` и
  `export --format prometheus`: файл, который хранит между запусками эти
  даты и последние известные CVE таргета, который не отвечает.
- [`owner`](/ru/configuration/#targets) у таргета или в `defaults`:
  ответственная команда — метка в метриках и поле в JSON.
- [Готовые алерты](/ru/monitoring/#алерты) по этим метрикам: шаблон Zabbix
  (6.0, а также 7.0–8.0) и правила Prometheus для Alertmanager.
- [Сторонние пакеты](/ru/cve/#сторонние-пакеты) на хосте (EPEL, Remi,
  nginx.org, любой другой репозиторий) отмечаются как «not covered» рядом с
  числом его CVE и перечисляются с указанием происхождения в HTML-отчёте, а
  в JSON — в `uncoveredPackages`. Работает для Debian, Ubuntu, Linux Mint и
  семейства RHEL.
- Находки по Ubuntu сообщают, что исправление
  [опубликовано только для Ubuntu Pro](/ru/cve/#исправления-для-которых-нужен-ubuntu-pro)
  и какая версия доступна без него, если такая есть: в HTML-отчёте, а в
  JSON — в `Subscription` и `FreeFixedVersion`.
- У [`enodia history`](/ru/reporting/#история-по-многим-инвентарям)
  появилась колонка `CHANGE`: `upgrade`, `rollback from <version>` или
  `changed from <version>`, если порядок версий определить нельзя. Она
  также называет пакеты, которые вернулись на хосте к более старой версии.
  В JSON: `change`, `previousVersion`, `packageRollbacks`.

### Изменено

- Сторонние пакеты больше не сравниваются с данными безопасности
  дистрибутива, которые их не описывают. Пакет, о происхождении которого
  хост ничего сказать не может, сверяется как раньше.
- У `enodia_target_info` появилась метка `owner`.
- Кеш разобранных БДУ и NVD после обновления один раз пересобирается,
  поэтому первый запуск будет медленнее.
- `golang.org/x/crypto` обновлён до 0.60.0.

### Исправлено

- `enodia history` оценивает
  [SonarQube Community Build](/ru/configuration/products/sonarqube/) по его
  собственному календарю поддержки, как уже делал `check`, а не по
  календарю SonarQube Server.

## 2.2.1+0 — 2026-10-27

Сопровождающий релиз: пробы больше не спотыкаются о собственные проверки
версии (блокировка хостов MySQL/MariaDB, PostgreSQL-роли только с
`LOGIN`), значения `${VAR}` берутся дословно, и исправлены два крайних
случая `cve update`. Новых проб нет, инвентари не меняются. Одно
изменение поведения: проба `postgresql` теперь подключается к базе
`postgres`, а не к базе с именем пользователя — для сервера, на котором
нет базы `postgres`, задайте
[`options.database`](/ru/configuration/products/postgresql/#база-данных).

### Добавлено

- Цели [`postgresql`](/ru/configuration/products/postgresql/#база-данных)
  принимают `options.database`. Теперь проба по умолчанию запрашивает базу
  `postgres`, а не базу с именем пользователя, так что роль, у которой нет
  ничего, кроме `LOGIN`, раскрывает версию без собственной базы.

### Исправлено

- [`mysql`](/ru/configuration/products/mysql/#блокировка-хоста-err-1129) и
  [`mariadb`](/ru/configuration/products/mariadb/) больше не рискуют
  заблокировать хост самой enodia (`ERR 1129`). Они читали версию из
  приветствия и разрывали соединение, что сервер считает прерванным
  подключением до аутентификации; достаточное их число срабатывает на
  `max_connect_errors`. Теперь пробы отвечают на приветствие одноразовым
  логином, так что подключение считается неудачной аутентификацией,
  которая хост не блокирует. Версия по-прежнему берётся из приветствия;
  credential не используется.
- [`${VAR}`](/ru/configuration/#подстановка-переменных-окружения) в
  конфиге или `credentials_file` подставляется после разбора YAML, так что
  значение переменной берётся дословно: пароль с обратным слешем, `#`,
  `: ` или ведущим `*`/`&`/`[` больше не ломает файл или
  `config validate`.
- [`enodia cve update`](/ru/cve/#enodia-cve-update) при заданном
  `cve.oval.path` или `cve.alpine.path`, но без релиза или ветки для
  скачивания (ни на диске, ни в `--from`, ни во флагах) молча завершалась
  успешно, оставляя директорию, которую `check` затем отвергал; теперь она
  сообщает об этом и завершается с кодом `1`.
- [`kafka`](/ru/configuration/products/kafka/) запускал `kafka-topics --version` (старт JVM, несколько
  секунд) при каждом прогоне, если он был в `PATH`, даже когда jar брокера
  уже найден; теперь он запускается, только если jar не найден.

## 2.2.0+0 — 2026-10-09

`enodia cve update` сама скачивает базы CVE, собственные данные
безопасности вендоров (MariaDB, Atlassian, PostgreSQL, nginx)
добавляются к БДУ и NVD, сопоставление с CVE охватывает iLO 4, iDRAC и
Synology DSM, и появляются 27 новых проб — всего их теперь 123. Все
новые ключи `cve:` опциональны, а конфиги и инвентари 2.1 работают без
изменений — кроме credential того вида, который продукт никогда не
читает: теперь это ошибка (см. «Исправлено»).

### Добавлено

- **[`enodia cve update`](/ru/cve/#enodia-cve-update)** скачивает базы
  CVE, которые называет каждый настроенный `cve.*.path`, — БДУ, NVD
  (текущий год, прошлый и недостающие годы; `--all-years` — все), Debian,
  OVAL и Alpine (релизы, уже лежащие на диске, нужные инвентарям из
  `--from`, `--oval`/`--alpine`), MariaDB, Atlassian, PostgreSQL
  (`--postgresql` — страницы по мажорным версиям) и nginx.
  If-Modified-Since; скачанный файл заменяет старый только после того,
  как успешно загрузился. TLS проверяется по системным корневым
  сертификатам плюс `cve.update.ca_file` и `cve.update.ca_dir` или не
  проверяется вовсе при `cve.update.tls_skip_verify`. Все остальные
  команды по-прежнему ничего не скачивают.
- **27 новых проб:**
  - [`splunk`](/ru/configuration/products/splunk/) — management API splunkd на 8089, Basic или токен Splunk.
  - [`code-server`](/ru/configuration/products/code-server/) — `codeServerVersion` со страницы входа.
  - [`phpipam`](/ru/configuration/products/phpipam/) — подвал страницы входа и версия ассетов.
  - [`domainmod`](/ru/configuration/products/domainmod/) — CHANGELOG в его веб-корне.
  - [`netdata`](/ru/configuration/products/netdata/) — анонимный `/api/v1/info` агента.
  - [`libretranslate`](/ru/configuration/products/libretranslate/) — публичный OpenAPI-документ `/spec`.
  - [`torrserver`](/ru/configuration/products/torrserver/) — `/echo`.
  - [`kafka`](/ru/configuration/products/kafka/) — версия брокера по SSH из его собственного jar, при необходимости в контейнере; сборки Confluent Platform сообщаются как `confluent` с линейкой Apache Kafka, которую они несут.
  - [`home-assistant`](/ru/configuration/products/home-assistant/) — `/api/config` с долгоживущим токеном доступа, `kind: bearer`.
  - [`openhab`](/ru/configuration/products/openhab/) — анонимный корень REST `/rest/`.
  - [`doxygen`](/ru/configuration/products/doxygen/) — какой Doxygen сгенерировал сайт документации, по его отметке генератора.
  - [`qbittorrent`](/ru/configuration/products/qbittorrent/) — API Web UI после входа через форму, `kind: password`.
  - [`netbox`](/ru/configuration/products/netbox/) — `data-netbox-version` анонимной страницы входа.
  - [`greenbone`](/ru/configuration/products/greenbone/) — (алиасы `openvas`, `gsad`) версия gsad из его ответа `/gmp`, без аутентификации.
  - [`posthog`](/ru/configuration/products/posthog/) — git-коммит self-hosted PostHog с его анонимной страницы входа.
  - [`uptime-kuma`](/ru/configuration/products/uptime-kuma/) — входит через socket.io API Uptime Kuma (`kind: password`) и читает версию, которую он присылает после входа.
  - [`wapt`](/ru/configuration/products/wapt/) — анонимный `/ping` сервера WAPT.
  - [`minio`](/ru/configuration/products/minio/) — `minio --version` по SSH, при необходимости в контейнере; имена MinIO вида `RELEASE.<timestamp>` теперь сравниваются как версии.
  - [`sentry`](/ru/configuration/products/sentry/) — версия self-hosted Sentry с его анонимной страницы входа.
  - [`zookeeper`](/ru/configuration/products/zookeeper/) — четырёхбуквенная команда `srvr`.
  - [`ghost`](/ru/configuration/products/ghost/) — анонимный `/ghost/api/admin/site/`, который отдаёт major.minor.
  - [`onlyoffice`](/ru/configuration/products/onlyoffice/) — и [`euro-office`](/ru/configuration/products/euro-office/): ONLYOFFICE Docs и его форк Euro-Office, читаются анонимно из `/index.html` сервера документов; сервер другого бренда отклоняется с указанием продукта, который нужно использовать.
  - [`weblate`](/ru/configuration/products/weblate/) — анонимный подвал «Powered by Weblate».
  - [`memcached`](/ru/configuration/products/memcached/) — команда `version` текстового протокола, без credentials.
  - [`rabbitmq`](/ru/configuration/products/rabbitmq/) — `/api/overview` плагина management, `kind: basic`.
  - [`cassandra`](/ru/configuration/products/cassandra/) — `release_version` по нативному протоколу CQL v4, `kind: password`, если в кластере включён PasswordAuthenticator.
- **CVE для таргетов [`mariadb`](/ru/configuration/products/mariadb/).**
  БДУ и NVD теперь охватывают MariaDB, а новый `cve.mariadb.path` читает
  собственную таблицу исправленных CVE MariaDB (`community-server.md`),
  в которой исправляющий релиз указан для каждой серии. По CVE,
  известному таблице MariaDB, её вердикт заменяет открытые диапазоны БДУ
  и NVD, так что последний релиз поддерживаемой серии больше не
  помечается CVE, исправленными только в более новых сериях, — см.
  [Собственные данные вендоров](/ru/cve/#собственные-данные-вендоров).
- **`cve.atlassian.path`**: собственные данные Atlassian о CVE по каждому
  релизу для `jira`, `confluence`, `bitbucket` и `bamboo`, включая CVE
  сторонних зависимостей. Оценка идёт в пределах каждой ветки; для
  релиза, который Atlassian перечисляет, решает её вердикт — см.
  [Atlassian](/ru/cve/#atlassian).
- **`cve.postgresql.path` и `cve.nginx.path`**: собственные страницы
  безопасности проектов, с релизом исправления для каждой ветки. Текущие
  релизы PostgreSQL 17/16/15/14 и nginx 1.30.5 больше не получают
  диапазоны БДУ без привязки к ветке — см. [PostgreSQL](/ru/cve/#postgresql)
  и [nginx](/ru/cve/#nginx).
- **CVE ещё для 24 продуктов**: cassandra, code-server, domainmod,
  doxygen, ghost, greenbone, home-assistant, kafka, memcached, minio,
  netbox, netdata, onlyoffice, openhab, pfsense, phpipam, qbittorrent,
  rabbitmq, sentry, splunk, uptime-kuma, wapt, weblate, zookeeper. Версии
  MinIO в виде временных меток сравниваются; для pfSense CE и Splunk
  Enterprise диапазоны других редакций пропускаются; сборки Confluent
  Kafka остаются без сверки.
- **CVE для [`hp-ilo4`](/ru/configuration/products/hp-ilo4/),
  [`dell-idrac`](/ru/configuration/products/dell-idrac/) и
  [`synology-dsm`](/ru/configuration/products/synology-dsm/).** iDRAC
  сопоставляется по поколению, которое читается из модели Redfish; для DSM
  сравниваются версия, сборка и Update (`7.2.1-69057-6`), и проба теперь
  записывает Update в `extra.update` — см.
  [Dell iDRAC и Synology DSM](/ru/cve/#dell-idrac-и-synology-dsm).
  Всего теперь сопоставляется 91 из 123 продуктов — см.
  [какие продукты сопоставляются](/ru/cve/#какие-продукты-сопоставляются).
- Страница [Конфиденциальность](/ru/privacy/): куда подключается enodia
  (ваши таргеты, endoflife.date, GitHub API — только имена продуктов и
  репозиториев, — а также, только для `enodia cve update`, издатели баз
  CVE) и что она хранит (только ваши собственные файлы и локальный кеш).
  Без телеметрии.

### Изменено

- Резолвер `github` пропускает релизы, тег которых называет пре-релиз
  (`5.3.0.M2`, `2026.10.0b7`, `-rc1`, `-beta.1`), даже если GitHub их так
  не помечает; читает как версии теги с подчёркиваниями
  (`Release_1_18_0`) и с префиксом `release-` (`release-5.2.4`); и
  отбрасывает в тегах ведущий `<repo>-`/`<repo>_`, так что
  `weblate-2026.10` читается как `2026.10` — см.
  [Поддерживаемые продукты](/ru/products/).
- [`teamcity`](/ru/configuration/products/teamcity/) работает без
  credentials: если они не настроены, проба читает анонимный
  `/app/rest/server/version`, доступный на всех проверенных TeamCity от
  2017.2 до 2026.1 даже при выключенном гостевом входе. С токеном, как и
  раньше, читается `/app/rest/server`.

### Исправлено

- CVE для [`jenkins`](/ru/configuration/products/jenkins/): исправленный
  LTS-релиз больше не помечается weekly-диапазоном того же исправления
  (LTS 2.568.3 — по «до 2.580»). Диапазоны weekly и LTS теперь
  применяются только к своей линейке релизов.
- Резолвер `github` больше не падает на репозиториях, у которых список
  релизов больше 1 МиБ (у minio/minio — 3,4 МБ): теперь он читает до
  8 МиБ.
- **Credential того вида, который продукт никогда не отправляет, —
  теперь ошибка конфигурации**, а не молча отброшенное значение.
  `kind: password` на HTTP-продукте (RouterOS, Harbor, …) раньше
  отправлял запрос вообще без заголовка `Authorization`; теперь
  `config validate` называет виды, которые продукт принимает, — для
  входа в веб-интерфейс это `kind: basic`. **Проверьте конфиг перед
  обновлением**: запуск с таким credential теперь не стартует. См.
  [Конфигурация → Credentials](/ru/configuration/#credentials).

## 2.1.1+0 — 2026-10-08

### Исправлено

- MariaDB 11.0+ больше не маскирует версию префиксом `5.5.5-`
  (`11.4.9-MariaDB-…`), поэтому [`mysql`](/ru/configuration/products/mysql/)
  записывала такие серверы как MySQL, а
  [`mariadb`](/ru/configuration/products/mariadb/) их отклоняла. Теперь
  обе пробы распознают MariaDB в любом из двух видов. Таргет
  `product: mysql`, указывающий на MariaDB 11.0+, теперь откажет —
  переключите его на `product: mariadb`.

## 2.1.0+0 — 2026-10-01

Сопоставление с CVE опускается до установленных пакетов на десяти
дистрибутивах Linux, и появляются шесть новых проб. Ничего не ломается:
новые ключи `cve:` опциональны, а в инвентаре только добавились
опциональные поля, так что конфиги и инвентари 2.0 работают без
изменений.

### Добавлено

- **[CVE на уровне пакетов для дистрибутивов Linux](/ru/cve/#cve-на-уровне-пакетов-для-дистрибутивов-linux).**
  OS-пробы теперь в том же единственном SSH-обращении читают ещё и
  установленные пакеты и работающее ядро, и каждый пакет сверяется с
  собственными данными безопасности дистрибутива. Каждый источник — это
  файл, который вы скачиваете сами, как БДУ и NVD:
  - `cve.debian.path` — JSON Debian Security Tracker, для
    [`debian`](/ru/configuration/products/debian/).
  - `cve.oval.path` — OVAL-файлы вендоров, по одному на релиз, для
    [`ubuntu`](/ru/configuration/products/ubuntu/),
    [`linuxmint`](/ru/configuration/products/linuxmint/) (через его
    базу Ubuntu), [`rhel`](/ru/configuration/products/rhel/),
    [`rocky-linux`](/ru/configuration/products/rocky-linux/) (по файлу Red
    Hat — собственный файл Rocky отклоняется как непригодный),
    [`almalinux`](/ru/configuration/products/almalinux/),
    [`oracle-linux`](/ru/configuration/products/oracle-linux/),
    [`astra-linux`](/ru/configuration/products/astra-linux/) (SE 1.7/1.8)
    и [`redos`](/ru/configuration/products/redos/) (7.3/8.0). Разобранный
    OVAL кешируется так же, как БДУ и NVD.
  - `cve.alpine.path` — secdb Alpine, для
    [`alpine-linux`](/ru/configuration/products/alpine-linux/).
- Сообщаются только CVE, для которых уже есть исправление новее
  установленного, — то, что закроет обновление (а для ядра —
  перезагрузка). Одна находка на пакет со ссылкой на бюллетень с
  исправлением (USN, RHSA, ALSA, ELSA, бюллетень Astra, ROS, страница
  трекера Debian/Alpine); все CVE пакета в HTML-отчёте свёрнуты под ней.
- Сравнение следует правилам каждого пакетного менеджера: порядку версий
  dpkg, rpm и apk, потокам модулей AppStream, вариантам Oracle по
  архитектуре, FIPS и Ksplice, и работающему ядру, а не тем пакетам ядра,
  что установлены. Каждый источник сверен с эталонным инструментом
  (`oscap oval eval`, `dnf updateinfo`, python3-apt, `apk version -t`) на
  реальных контейнерах, с идентичным результатом.
- Новые пробы: [`mariadb`](/ru/configuration/products/mariadb/),
  [`pfsense`](/ru/configuration/products/pfsense/) (Community Edition,
  через SSH), [`supermicro-bmc`](/ru/configuration/products/supermicro-bmc/),
  [`dell-idrac`](/ru/configuration/products/dell-idrac/) и
  [`hp-ilo4`](/ru/configuration/products/hp-ilo4/) (через Redfish), а
  также [`freeradius`](/ru/configuration/products/freeradius/) (через SSH,
  с `options.container` для FreeRADIUS в Docker или Podman). Всего
  96 проб.
- Резолвер `github-tag-branches`: по одному циклу поддержки на
  каждую major.minor по тегам GitHub — для проектов, которые
  поддерживают несколько веток одновременно (FreeRADIUS 3.0.x и 3.2.x).
- FreeRADIUS сопоставляется и в NVD, и в БДУ.

### Исправлено

- Сокращение VMware «8.0 U3k» в календаре жизненного цикла теперь
  считается равным «8.0.3»: пропатченный хост
  [vCenter](/ru/configuration/products/vcenter/) или
  [ESXi](/ru/configuration/products/esxi/) 8.0 больше не показывается как
  `ahead`.
- Колонки LATEST/CYCLE для продуктов с резолвингом через GitHub
  показывают очищенную версию, а не сырой тег (`2026.9.1`, а не
  `v2026.9.1`).
- `config validate` сообщает об отсутствующем файле `cve.*.path`, а не
  проходит успешно, чтобы потом упасть в `check`.

### Примечания

- Хост [Proxmox VE](/ru/configuration/products/proxmox/) получает
  находки по пакетам как второй, SSH-таргет `debian` рядом со своим
  API-таргетом `proxmox`; пакет Debian `linux` сопоставляется только с
  работающим ядром Debian, так что собственное ядро Proxmox за него не
  принимается.
- Со всеми источниками сразу (БДУ, NVD, Debian, восемь OVAL-файлов,
  Alpine) `check` занимал ~22 с без кеша и ~3,4 с с кешем, с пиком
  ~0,5–0,6 ГБ памяти — меньше, если в `cve.oval.path` лежат только те
  релизы, которые у вас реально есть.
- История репозитория переписана и заново подписана, чтобы убрать
  внутренние имена хостов; все теги пересозданы на новой истории.
  Бинарники релизов до 2.0.0+0 включительно сообщают хеши коммитов из
  старой истории.
- У MariaDB, pfSense и BMC-проб пока нет сопоставления с CVE.

## 2.0.0+0 — 2026-09-23

Мажорная версия ради крупной функции, а не ради поломки совместимости:
сопоставление с CVE — первая ось оценки, не связанная с жизненным
циклом. Существующие `enodia.yaml`, `settings.yaml` и файлы инвентаря
работают без изменений — новый блок `cve:` опционален, и конфиг без
него ведёт себя ровно так же, как в 1.2.

### Добавлено

- **[Сопоставление с CVE](/ru/cve/)** по двум локальным базам — БДУ ФСТЭК
  и NIST NVD. enodia их не скачивает: вы сами загружаете `vulxml.zip`
  из БДУ и годовые файлы NVD `nvdcve-2.0-<год>.json.gz` и указываете на
  них `cve.bdu.path` / `cve.nvd.path` в `enodia.yaml` (файл, а для NVD —
  также директория с файлами). Каждый источник работает и по
  отдельности. Оба разбираются потоково и кешируются: первый запуск
  после изменения базы занимает около минуты для всего NVD плюс БДУ,
  все последующие — меньше секунды. См. [как их скачать](/ru/cve/#скачивание-баз),
  включая дополнительный сертификат УЦ, который нужен для bdu.fstec.ru.
- **Сопоставляются 52 пробы** (в апстриме — 53 имени продуктов: `ssh`
  считается и как OpenSSH, и как Dropbear) — все пробы, для которых
  есть пригодные данные хотя бы в одном источнике. Намеренно не
  сопоставляются, каждый по названной причине: дистрибутивы Linux
  общего назначения (их CVE относятся к пакетам), BSD и Solaris,
  ESXi/vCenter и Synology DSM (уровни патчей и суффиксы сборок, которые
  механизм сверки пока не читает) — см.
  [какие продукты сопоставляются](/ru/cve/#какие-продукты-сопоставляются)
  и страницу каждого продукта.
- **Сопоставление с учётом редакции** для [GitLab](/ru/configuration/products/gitlab/),
  [Vault](/ru/configuration/products/vault/),
  [Nextcloud](/ru/configuration/products/nextcloud/) и
  [MongoDB](/ru/configuration/products/mongodb/): community-инстанс
  больше не видит находок только для enterprise (на реальных данных
  GitLab 19.2.2 CE видит 4 из 9 находок NVD, Nextcloud 27.1.3 CE — 11 из
  23). Эти четыре пробы теперь записывают редакцию сервера в
  `extra.enterprise`; если редакция неизвестна, сохраняются все находки.
- Таргеты [`ssh`](/ru/configuration/products/ssh/) сопоставляются как
  OpenSSH или Dropbear по баннеру; любая другая реализация SSH остаётся
  без сверки, а не получает CVE от OpenSSH.
- **Колонка `CVES`** в [представлениях compact и drift](/ru/views/)
  команды `check` — число различных CVE.
- **Список CVE по таргету** в [`export --format html`](/ru/reporting/#список-cve),
  на чистом CSS без JavaScript, так что inline-отчёт остаётся офлайн-файлом
  без единого `<script>`: одна строка на CVE со ссылками на NVD, cve.org
  и bdu.fstec.ru, русский текст из БДУ, если CVE есть в БДУ, цветная
  оценка `CRITICAL · CVSS 3.1 9.8`, самые опасные сверху.
- [`export --format json`](/ru/reporting/#--format-json) несёт каждую
  находку каждого источника в `cves` у каждого assessment, включая
  структурированную оценку CVSS, разобранную из обоих источников.
- Проба [`fortios`](/ru/configuration/products/fortios/) для Fortinet
  FortiGate — через REST API с токеном REST API Admin.
- HTML-отчёты в режиме CDN запоминают для каждого зрителя закрытое
  предупреждение «нужен доступ в интернет».

### Примечания

- Блок `cve:` читается из того конфига, который реально использует
  запуск, — `--config`, `$ENODIA_CONFIG` или стандартные пути поиска.
- Пути Windows работают без кавычек, в одинарных кавычках, с прямыми
  слешами или как UNC-пути. В двойных кавычках YAML `\t` и `\n`
  превращаются в табуляцию и перевод строки, поэтому такой путь
  отклоняется при загрузке с подсказкой.
- `cisco-ios-xe` окончательно убран из планов.

## 1.2.1+0 — 2026-09-10

### Исправлено

- [`p4d`/`p4p`](/ru/configuration/products/p4d/#таймаут) не применяли
  `timeout` к подпроцессу `p4`, к которому они обращаются — любая
  другая проба в этом проекте ограничивает собственный транспорт
  таймаутом до того, как обратиться к сети, а эта пара — нет. Процесс
  `p4`, застрявший при попытке достучаться до недоступного прямого
  сервера (без ответа, без сброса соединения — ровно то сетевое
  поведение, из-за которого эти две пробы вообще обращаются к `p4`),
  зависал бесконечно, останавливая весь прогон сбора данных целиком.
  Сообщено напрямую по реальному зависанию в продакшне.

## 1.2.0+0 — 2026-09-10

### Добавлено

- Пробы [`p4d`](/ru/configuration/products/p4d/) и
  [`p4p`](/ru/configuration/products/p4p/) — для Perforce Helix Core
  Server и Perforce Proxy. Собственный RPC wire-протокол Perforce был
  полностью реверс-инжинирен, и написанный вручную клиент корректно
  воспроизвёл его рукопожатие против реального прокси, но это же самое,
  подтверждённо корректное рукопожатие молча отбрасывается реальными
  прямыми серверами `p4d` по причинам, не видимым со стороны клиента.
  Обе пробы вместо этого обращаются к собственному CLI `p4` оператора —
  первые пробы в enodia, запускающие внешний процесс вместо того, чтобы
  говорить по wire-протоколу напрямую. Путь к бинарнику настраивается
  для каждого таргета через [`options.binary`](/ru/configuration/#targets)
  (по умолчанию — `p4` из `$PATH`); это работает одинаково и на
  Windows, указывая на `p4.exe`. Ответ прокси отличается от ответа
  прямого сервера по наличию собственного поля `proxyVersion` — каждая
  проба отклоняет форму ответа другой.

### Исправлено

- Парсер вывода `p4 -Ztag` не отбрасывал символы конца строки Windows:
  настоящий `p4.exe` пишет `\r\n`, оставляя хвостовой `\r` внутри
  значений полей вроде `ServerID`.
- `probe.Observation.Resolver` (добавлено в 1.1.0+0 для
  [SonarQube](/ru/configuration/products/sonarqube/)) было обычной
  структурой, а не указателем — у `omitempty` в `encoding/json` нет
  понятия «пусто» для значения-структуры, поэтому каждое наблюдение
  сериализовало в JSON-экспорте лишний `"resolver":{}`, а не только у
  SonarQube. Исправлено на указатель — по той же причине, по которой
  `tlsVerified` уже nullable, а не голый `false`.

## 1.1.1+0 — 2026-09-10

### Исправлено

- [`debian`](/ru/configuration/products/debian/) сообщал голую
  мажорную версию (`13`) вместо реального point-релиза (`13.6`) — поле
  `VERSION_ID` в `/etc/os-release` у Debian никогда не несёт
  point-релиз, даже на полностью пропатченной установке; point-релиз
  живёт только в `/etc/debian_version`. `debian` перешёл с общего
  механизма `osReleaseFamilyProbe` на собственную, отдельную пробу,
  которая читает оба файла и доверяет содержимому `debian_version`
  только после подтверждения `ID=debian` и проверки, что это простое
  число через точки — реальный образ Ubuntu, как подтверждено, несёт
  идентичный файл с унаследованным, бессмысленным содержимым.
- У [`ubuntu`](/ru/configuration/products/ubuntu/) была та же проблема:
  `VERSION_ID` не меняется после выхода релиза, поэтому полностью
  пропатченный хост `22.04` сообщал голый `22.04`, а не `22.04.5`.
  `ubuntu` тоже перешёл с общего механизма на собственную пробу,
  предпочитая point-релиз из поля `VERSION` того же файла, когда оно
  строго точнее `VERSION_ID`. Все остальные продукты общего семейства
  [SSH-проб для определения ОС](/ru/configuration/products/ssh-os-probes/)
  были проверены по той же схеме; такого пробела больше ни у кого нет.

Никаких изменений в конфиге ни для одного из них — то же значение
`product:`, те же credentials, тот же эндпоинт. Точнее стало только
записываемое поле `version`.

## 1.1.0+0 — 2026-09-10

### Добавлено

- Резолвер жизненного цикла `github-tags` — для продукта, у которого
  вообще нет GitHub Releases, только теги в форме, не похожей на
  обычную версию через точки. Благодаря ему у
  [pgAdmin](/ru/configuration/products/pgadmin/) появился первый
  рабочий резолвер (теги `pgadmin-org/pgadmin4` вида `REL-9_17`,
  преобразуются в `9.17`, выбирается тег с максимально разбираемой
  версией, а не первый по списку).
- Переменная окружения **`GITHUB_TOKEN`** — аутентифицирует каждый
  запрос к резолверам на базе GitHub, поднимая
  неаутентифицированный лимит с 60 запросов в час до 5000 в час. См.
  [Поддерживаемые продукты](/ru/products/#приложения-и-инфраструктурные-сервисы).
- Теперь проба может переопределить резолвер жизненного цикла своего
  продукта для отдельного наблюдения — для редкого случая, когда нужный
  календарь можно узнать только после получения ответа с версией от
  самого сервиса. Впервые использовано, чтобы разделить
  [SonarQube](/ru/configuration/products/sonarqube/) на SonarQube Server
  и SonarQube Community Build — два отдельных продукта после разделения
  SonarSource в конце 2024 года, отслеживаемых как две разные страницы
  endoflife.date с разными данными о циклах.

### Исправлено

- Ошибки резолвера раньше показывали в отчёте только `resolver_error`,
  без возможности отличить рейт-лимит GitHub от сбоя DNS или от
  изменившегося API. `enodia check`/`export` теперь печатают реальную
  ошибку в stderr, когда это происходит.
- SonarQube всегда сравнивался с календарём жизненного цикла Community
  Build, даже для инстанса SonarQube Server — версия собиралась
  нормально, но отчёт всё равно показывал несовпавший цикл. Теперь
  резолвится для каждого инстанса отдельно, по самой строке версии.

### Изменено

- Публикация образа контейнера (`ghcr.io/epicmorg/enodia`, также
  зеркалируется в Docker Hub и Quay) полностью перенесена из
  собственного пайплайна релизов этого репозитория в монорепозиторий
  `EpicMorg/docker`, по расписанию этого репозитория. Опубликованный
  адрес образа и теги (`latest`, `1`, точная версия) не изменились, но
  сам образ теперь собирается только под `linux/amd64` и работает от
  root — см. [Начало работы](/ru/getting-started/#установка).

## 1.0.0+0 — 2026-09-09

Первый релиз. `collect → inventory.jsonl → evaluate → assessment →
render`, полностью, проверено на реальной продакшн-инфраструктуре:

- **87 проб**, по одному файлу на каждую, вкомпилированы и явно
  зарегистрированы — большинство говорят по HTTP, некоторые
  ([Redis](/ru/configuration/products/redis/),
  [PostgreSQL](/ru/configuration/products/postgresql/),
  [MySQL](/ru/configuration/products/mysql/),
  [MongoDB](/ru/configuration/products/mongodb/)) — по собственному
  wire-протоколу напрямую, а растущий набор (практически любой
  мейнстримовый дистрибутив Linux, BSD-системы, macOS, OPNsense,
  Proxmox VE, TrueNAS, Synology DSM, сетевые устройства) опрашивается
  через [SSH](/ru/configuration/products/ssh-os-probes/) или
  вендорский HTTP API, а не в расчёте на то, что эндпоинт версии вообще
  существует.
- [`product: generic`](/ru/configuration/products/generic/) — проба
  только на основе конфига для всего самописного, с намеренно
  замороженным словарём (без условий, циклов и шаблонизации).
- Резолвинг жизненного цикла через endoflife.date и GitHub Releases, с
  кешированием на диске, оценка по трём независимым осям (дрейф патча,
  фаза жизненного цикла, более новая ветка), а не по одному
  схлопнутому вердикту — см. [Концепции](/ru/concepts/).
- Четыре [представления отчёта](/ru/views/) в виде таблицы, HTML,
  JSON и вывода для Prometheus.
- [`enodia serve`](/ru/cli-reference/#enodia-serve) — HTTP-сервер,
  отдающий только снапшот; фоновый тикер собирает данные, обработчики
  лишь читают последний снапшот.
- [Схема конфига](/ru/configuration/) с подстановкой
  `${VAR}`/`${VAR:-default}`, отдельным хранилищем credentials и
  закреплением/явным отказом от TLS для каждого таргета.
- Пакеты: `.deb`, `.rpm`, `.apk` и `.pkg.tar.zst` для Arch, отдельный
  непривилегированный системный пользователь `enodia`, man-страницы для
  каждой команды, обычные архивы для Linux/Windows/macOS/Android
  (Termux) и образ контейнера — см. [Начало работы](/ru/getting-started/).
  Контрольные суммы подписаны cosign keyless (OIDC, ключ не нужно ни
  хранить, ни защищать от утечки).
