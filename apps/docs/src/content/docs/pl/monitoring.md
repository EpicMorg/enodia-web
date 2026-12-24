---
title: Metryki i alerty
description: Metryki Prometheus w enodia, plik stanu z datą wykrycia każdego CVE oraz gotowe alerty dla Zabbiksa i Alertmanagera.
---

enodia publikuje liczby, a o tym, kiedy kogoś obudzić, decyduje system
monitoringu. Dostarczanie, eskalacja, potwierdzanie i okna serwisowe
istnieją już w Zabbiksie i Alertmanagerze, więc enodia nie ma własnych
powiadomień.

## Publikowanie metryk

[`enodia serve`](/pl/cli-reference/#enodia-serve) udostępnia je pod
`/metrics` i odświeża co `--interval`:

```bash
enodia serve --interval 6h --state /var/lib/enodia/state.json
```

`enodia export --format prometheus` zapisuje to samo do pliku, który może
udostępniać dowolny serwer WWW. Zadanie cron, które już generuje raport
HTML, nie potrzebuje drugiego procesu ani drugiego zbierania danych:

```bash
enodia collect -o inventory.jsonl
enodia export --from inventory.jsonl --format html -o index.html
enodia export --from inventory.jsonl --format prometheus \
  --state /var/lib/enodia/state.json -o metrics.tmp && mv metrics.tmp metrics
```

[Kolektor textfile w `node_exporter`](https://github.com/prometheus/node_exporter)
również może odczytywać ten plik, jeśli jego nazwa kończy się na `.prom`.

:::caution[Metryki nie powinny być publiczne]
Metryki mówią, które hosty są podatne. Należy udostępnić je wyłącznie
systemowi monitoringu: `serve` nie ma własnego uwierzytelniania.
:::

## Metryki

Każda metryka ma etykietę `id`, czyli `id` celu z `enodia.yaml`.

| Metryka | Etykiety poza `id` | Wartość |
|---|---|---|
| `enodia_target_info` | `product`, `owner` | zawsze 1 |
| `enodia_version_info` | `product`, `owner`, `version`, `latest`, `cycle` | zawsze 1; `latest` to najnowsze wydanie gałęzi (`cycle`), na której jest cel; obie wartości są puste, jeśli nie są znane |
| `enodia_patch_status`, `enodia_lifecycle_status`, `enodia_branch_status` | `status` | 1 dla bieżącego stanu |
| `enodia_severity` | — | 0 none, 1 info, 2 warn, 3 fail; CVE na nią nie wpływają |
| `enodia_eol_timestamp_seconds`, `enodia_support_end_timestamp_seconds` | — | kiedy kończy się wsparcie |
| `enodia_probe_success` | — | 1, jeśli cel odpowiedział, 0, jeśli nie |
| `enodia_last_success_timestamp_seconds` | — | kiedy ostatnio odpowiedział |
| `enodia_cves` | `owner`, `scope`, `severity`, `fix` | liczba różnych otwartych CVE |
| `enodia_cve_oldest_seen_timestamp_seconds` | takie same jak w `enodia_cves` | kiedy po raz pierwszy wykryto to z nich, które jest otwarte najdłużej; wymaga [`--state`](#plik-stanu) |

Cztery ostatnie są nowe w wersji 2.3, podobnie jak etykieta `owner`.
Metryki CVE wymagają [bloku `cve:`](/pl/cve/#konfiguracja).
`enodia_version_info` jest nowa w wersji 2.4.

- **`owner`** — zespół odpowiedzialny za cel, z pola
  [`owner`](/pl/configuration/#targets) w `enodia.yaml`. Według tej
  etykiety należy kierować alerty.
- **`scope`** — `package` dla zainstalowanych pakietów hosta, `service`
  dla własnej wersji usługi. Alerty warto zacząć od `package`: `service`
  liczy także CVE, które dystrybucja już naprawiła backportem (zobacz
  [Cele-usługi i cele-hosty](/pl/cve/#cele-usługi-i-cele-hosty)).
- **`severity`** — `critical`, `high`, `medium`, `low` lub `unknown`. Dla
  pakietów jest to własna ocena dystrybucji, a tam, gdzie jej brak — ocena
  NVD. W przypadku Debiana ocena NVD ma pierwszeństwo, ponieważ tracker
  Debiana pozostawia większość CVE bez oceny. Biuletyny nginx.org również
  nie zawierają obecnie ocen.
- **`fix`** — `available`, `subscription` (poprawka opublikowana tylko dla
  [Ubuntu Pro](/pl/cve/#poprawki-wymagające-ubuntu-pro)) lub `unknown` (każde
  CVE z zakresu `service`).

:::caution[Do alertów potrzebna jest wersja 2.3.2 lub nowsza]
Wersje 2.3.0 i 2.3.1 pokazują o wiele za dużo krytycznych CVE na Ubuntu, Linux
Mint i w rodzinie RHEL: każde otrzymywało poziom najpoważniejszego CVE ze
swojego biuletynu bezpieczeństwa.
:::

:::tip[Warto skonfigurować także `cve.nvd`]
Bez ocen NVD niemal wszystkie CVE hosta z Debianem mają
`severity="unknown"`, a alert o krytycznych CVE nigdy się nie uruchamia.
:::

**Zero i brak to nie to samo.** Cel, który został sprawdzony i nie ma
otwartych CVE, otrzymuje zera. Cel, dla którego enodia nie ma danych CVE,
nie otrzymuje `enodia_cves` w ogóle, więc brakującej serii nie należy
odczytywać jako „czysto”.

## Plik stanu

Z jednego inwentarza nie da się odczytać, jak długo CVE jest otwarte ani
co było otwarte na celu, który przestał odpowiadać. `--state <file>`, dla
`serve` i `export --format prometheus`, zapamiętuje między uruchomieniami
jedno i drugie:

- kiedy każde CVE po raz pierwszy wykryto na każdym celu — to właśnie
  podaje `enodia_cve_oldest_seen_timestamp_seconds`;
- co było otwarte na celu, gdy ostatnio odpowiedział. Dopóki cel milczy,
  jego `enodia_cves` zachowują te wartości, a `enodia_probe_success`
  wynosi 0. Bez tego pliku znikają, co wygląda jak naprawa.
  Od wersji 2.4 plik przechowuje też ostatnią znaną wersję celu.

Daty są liczone od pierwszego uruchomienia z tym plikiem. CVE, które
zniknęło i wróciło, otrzymuje nową datę.

Pliku nie da się odtworzyć z niczego innego, więc jeśli daty są istotne,
należy wykonywać jego kopię zapasową. Plik uszkodzony lub niedający się
zapisać powoduje błąd przy starcie, nigdy ciche wyzerowanie, a `export`
odrzuca inwentarz starszy niż ostatni, który zapisał. W kontenerze należy
zamontować katalog pliku, a nie sam plik: jest on zastępowany przy każdym
uruchomieniu.

## Alerty

Repozytorium enodia zawiera ten sam zestaw alertów dla obu systemów,
w katalogu
[`contrib/`](https://github.com/EpicMorg/enodia/tree/master/contrib).
Każdy z nich zawiera `owner` celu.

| Warunek | Zabbix | Prometheus |
|---|---|---|
| krytyczne CVE pakietów z dostępną poprawką | High | critical |
| …otwarte od ponad 7 dni | Disaster | critical |
| CVE pakietów o ważności high z dostępną poprawką | Warning | warning |
| …otwarte od ponad 30 dni | High | critical |
| wersja nie jest już wspierana | High | critical |
| gałąź ma nowsze wydanie | Warning | warning |
| wersja jest najnowsza w swojej gałęzi | Information | — |
| cel nie odpowiada od 2 dni lub nie odpowiedział nigdy | Warning | warning |
| nic nie odpowiada od 36 godzin lub od godziny nie ma metryk | Warning | warning |

Dwa alerty „otwarte od ponad” wymagają `--state`. Przeterminowane CVE
zastępuje zwykły alert, zamiast dodawać drugi, a zatrzymane zbieranie
danych to jeden alert, a nie po jednym na każdy cel. CVE z zakresu
`service` nie wywołują alertów.

Cel ma naraz tylko jeden z trzech alertów o wersji. Information nie oznacza
problemu, a jedynie daje wiersz każdej znanej wersji; aby je ukryć, należy
wyłączyć prototyp wyzwalacza. W Zabbiksie alerty o wersji pozostają otwarte
także wtedy, gdy cel nie odpowiada.

Jeśli dane są zbierane rzadziej niż raz dziennie, należy zwiększyć progi
36 godzin i 2 dni, zachowując drugi z nich jako większy.

### Zabbix

1. Zaimportować szablon:
   [`enodia_zabbix_7.0.yaml`](https://github.com/EpicMorg/enodia/blob/master/contrib/zabbix/enodia_zabbix_7.0.yaml)
   dla wersji 7.0 i nowszych, w tym 8.0, lub
   [`enodia_zabbix_6.0.yaml`](https://github.com/EpicMorg/enodia/blob/master/contrib/zabbix/enodia_zabbix_6.0.yaml)
   dla 6.0.
2. Podłączyć go do hosta i ustawić tam `{$ENODIA.URL}` na adres metryk
   (domyślnie `http://localhost:8080/metrics`).
3. Na tym samym hoście ustawić `{$ENODIA.TARGET.MATCHES}`: wyrażenie regularne
   dla id z `enodia.yaml`, które określa, jakie cele pokazuje host. Dla serwera i
   wszystkiego, co na nim działa: `^(web01|web01-nginx|jira-main)$`. Dla
   jednego hosta ze wszystkimi celami: `.*`. Dopóki makro nie jest ustawione, nic
   nie jest pokazywane.

Każdy podłączony host odczytuje całą stronę metryk, więc przy dużej liczbie celów
lepiej użyć jednego hosta z `.*`.

:::caution[Aktualizacja szablonu z wersji 2.3]
Na hoście, który pokazywał wszystkie cele, należy ustawić
`{$ENODIA.TARGET.MATCHES}` na `.*`. W przeciwnym razie przestanie pokazywać i
cele, i ich alerty.
:::

Progi również są makrami:

| Makro | Domyślnie | Znaczenie |
|---|---|---|
| `{$ENODIA.CVE.CRITICAL.MIN}` | `1` | zgłaszane są krytyczne CVE od tej liczby |
| `{$ENODIA.CVE.CRITICAL.OVERDUE}` | `7d` | krytyczne CVE otwarte dłużej są przeterminowane |
| `{$ENODIA.CVE.HIGH.MIN}` | `1` | zgłaszane są CVE o ważności high od tej liczby |
| `{$ENODIA.CVE.HIGH.OVERDUE}` | `30d` | CVE o ważności high otwarte dłużej są przeterminowane |
| `{$ENODIA.SILENT}` | `2d` | zgłaszany jest cel, który nie odpowiada od tak dawna |
| `{$ENODIA.STALE}` | `36h` | zgłaszane jest, że od tak dawna nic nie odpowiada |
| `{$ENODIA.NODATA}` | `1h` | zgłaszany jest brak metryk po takim czasie |
| `{$ENODIA.INTERVAL}` | `10m` | jak często odczytywać metryki |

### Prometheus i Alertmanager

Należy dodać enodia do odpytywanych celów i wczytać
[`enodia.rules.yml`](https://github.com/EpicMorg/enodia/blob/master/contrib/prometheus/enodia.rules.yml):

```yaml title="prometheus.yml"
rule_files:
  - enodia.rules.yml
scrape_configs:
  - job_name: enodia
    static_configs:
      - targets: ["enodia.example.com:8080"]
```

Następnie w Alertmanagerze można kierować alerty według `owner`, tak jak
według każdej innej etykiety.
