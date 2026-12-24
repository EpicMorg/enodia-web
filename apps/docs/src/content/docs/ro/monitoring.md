---
title: Metrici și alerte
description: Metricile Prometheus ale enodia, fișierul de stare care datează fiecare CVE și alertele gata făcute pentru Zabbix și Alertmanager.
---

enodia publică cifre; sistemul dumneavoastră de monitorizare decide când
trebuie trezit cineva. Livrarea, escaladarea, confirmarea și ferestrele de
mentenanță există deja în Zabbix și Alertmanager, așa că enodia nu are
notificări proprii.

## Publicarea metricilor

[`enodia serve`](/ro/cli-reference/#enodia-serve) le oferă la `/metrics`,
reîmprospătate la fiecare `--interval`:

```bash
enodia serve --interval 6h --state /var/lib/enodia/state.json
```

`enodia export --format prometheus` scrie același lucru într-un fișier, pe
care îl poate servi orice server web. Un job cron care generează deja
raportul HTML nu are nevoie de un al doilea proces și nici de o a doua
colectare:

```bash
enodia collect -o inventory.jsonl
enodia export --from inventory.jsonl --format html -o index.html
enodia export --from inventory.jsonl --format prometheus \
  --state /var/lib/enodia/state.json -o metrics.tmp && mv metrics.tmp metrics
```

[Colectorul textfile al `node_exporter`](https://github.com/prometheus/node_exporter)
poate citi și el acel fișier, dacă numele lui se termină în `.prom`.

:::caution[Nu le faceți publice]
Metricile arată ce gazde sunt vulnerabile. Deschideți accesul la ele doar
pentru sistemul de monitorizare: `serve` nu are autentificare proprie.
:::

## Metricile

Fiecare metrică are o etichetă `id`, adică `id`-ul țintei din `enodia.yaml`.

| Metrică | Etichete pe lângă `id` | Valoare |
|---|---|---|
| `enodia_target_info` | `product`, `owner` | întotdeauna 1 |
| `enodia_version_info` | `product`, `owner`, `version`, `latest`, `cycle` | întotdeauna 1; `latest` este cea mai nouă versiune a ramurii (`cycle`) pe care se află ținta; ambele sunt goale dacă nu sunt cunoscute |
| `enodia_patch_status`, `enodia_lifecycle_status`, `enodia_branch_status` | `status` | 1 pentru starea curentă |
| `enodia_severity` | — | 0 none, 1 info, 2 warn, 3 fail; CVE-urile nu o afectează |
| `enodia_eol_timestamp_seconds`, `enodia_support_end_timestamp_seconds` | — | când se încheie suportul |
| `enodia_probe_success` | — | 1 dacă ținta a răspuns, 0 dacă nu |
| `enodia_last_success_timestamp_seconds` | — | când a răspuns ultima dată |
| `enodia_cves` | `owner`, `scope`, `severity`, `fix` | CVE-uri deschise distincte |
| `enodia_cve_oldest_seen_timestamp_seconds` | aceleași ca la `enodia_cves` | când a fost văzut prima dată cel deschis de cel mai mult timp dintre ele; necesită [`--state`](#fișierul-de-stare) |

Ultimele patru sunt noi în 2.3, la fel ca eticheta `owner`. Cele pentru CVE-uri
necesită un [bloc `cve:`](/ro/cve/#configurare).
`enodia_version_info` este nouă în 2.4.

- **`owner`** — echipa responsabilă pentru țintă, din
  [`owner`](/ro/configuration/#targets) în `enodia.yaml`. Direcționați
  alertele după ea.
- **`scope`** — `package` pentru pachetele instalate ale unei gazde,
  `service` pentru versiunea proprie a unui serviciu. Configurați alerte mai
  întâi pentru `package`: `service` numără și CVE-urile pe care distribuția
  le-a corectat deja printr-un backport (consultați
  [Ținte de serviciu și ținte de gazdă](/ro/cve/#ținte-de-serviciu-și-ținte-de-gazdă)).
- **`severity`** — `critical`, `high`, `medium`, `low` sau `unknown`. Pentru
  pachete este ratingul propriu al distribuției, iar acolo unde nu există,
  cel din NVD. Pe Debian, cel din NVD are prioritate, deoarece trackerul
  Debian lasă majoritatea CVE-urilor fără rating. Nici avizele nginx.org nu
  conțin în prezent ratinguri.
- **`fix`** — `available`, `subscription` (publicată doar pentru
  [Ubuntu Pro](/ro/cve/#corecții-care-necesită-ubuntu-pro)) sau `unknown` (fiecare
  CVE cu `service`).

:::caution[Pentru alerte, folosiți versiunea 2.3.2 sau una mai nouă]
Versiunile 2.3.0 și 2.3.1 raportează mult prea multe CVE-uri critice pe Ubuntu,
Linux Mint și familia RHEL: fiecare primea severitatea celui mai grav CVE din
avizul său de securitate.
:::

:::tip[Configurați și `cve.nvd`]
Fără ratingurile din NVD, aproape toate CVE-urile unei gazde Debian au
`severity="unknown"`, iar o alertă pentru cele critice nu se declanșează
niciodată.
:::

**Zero și absent sunt lucruri diferite.** O țintă care a fost verificată și
nu are CVE-uri deschise primește zerouri. Una pentru care enodia nu are date
CVE nu primește deloc `enodia_cves`, așa că nu interpretați o serie absentă
drept „fără probleme”.

## Fișierul de stare

Un singur inventar nu poate arăta de cât timp este deschis un CVE sau ce era
deschis pe o țintă care a încetat să răspundă. `--state <file>`, pentru
`serve` și `export --format prometheus`, le reține pe ambele între rulări:

- când a fost văzut prima dată fiecare CVE pe fiecare țintă, adică ceea ce
  raportează `enodia_cve_oldest_seen_timestamp_seconds`;
- ce era deschis pe o țintă când a răspuns ultima dată. Cât timp aceasta nu
  răspunde, metricile ei `enodia_cves` păstrează acele valori, iar
  `enodia_probe_success` este 0. Fără fișier, ele dispar, ceea ce arată ca o
  corecție.
  Din 2.4, fișierul păstrează și ultima versiune cunoscută a țintei.

Datele calendaristice încep de la prima rulare cu acest fișier. Un CVE care
dispare și revine primește o dată nouă.

Fișierul nu poate fi reconstruit din nimic altceva, așa că faceți-i o copie
de rezervă dacă datele calendaristice contează. Un fișier corupt sau în care
nu se poate scrie este o eroare la pornire, niciodată o resetare tacită, iar
`export` refuză un inventar mai vechi decât ultimul pe care l-a înregistrat.
Într-un container, montați directorul fișierului, nu fișierul însuși: acesta
este înlocuit la fiecare rulare.

## Alerte

Depozitul enodia conține același set de alerte pentru ambele sisteme, în
[`contrib/`](https://github.com/EpicMorg/enodia/tree/master/contrib). Fiecare
alertă conține `owner`-ul țintei.

| Condiție | Zabbix | Prometheus |
|---|---|---|
| CVE-uri critice ale pachetelor, cu o corecție disponibilă | High | critical |
| …deschise de peste 7 zile | Disaster | critical |
| CVE-uri high ale pachetelor, cu o corecție disponibilă | Warning | warning |
| …deschise de peste 30 de zile | High | critical |
| versiunea nu mai are suport | High | critical |
| ramura are o versiune mai nouă | Warning | warning |
| versiunea este cea mai nouă din ramura sa | Information | — |
| o țintă nu a răspuns de 2 zile sau nu a răspuns niciodată | Warning | warning |
| nimic nu a răspuns de 36 de ore sau nu există metrici de o oră | Warning | warning |

Cele două alerte „deschise de peste” necesită `--state`. Un CVE cu termenul
depășit înlocuiește alerta simplă în loc să adauge o a doua, iar o colectare
care s-a oprit înseamnă o singură alertă, nu câte una pentru fiecare țintă.
CVE-urile cu `service` nu declanșează alerte.

O țintă are o singură alertă de versiune din cele trei la un moment dat.
Information nu este o problemă, ci doar oferă câte o linie fiecărei versiuni
cunoscute; pentru a le ascunde, dezactivați prototipul de trigger. În Zabbix,
alertele de versiune rămân deschise și cât timp ținta nu răspunde.

Dacă efectuați colectarea mai rar decât zilnic, măriți pragurile de 36 de ore
și de 2 zile, păstrându-l pe al doilea mai mare.

### Zabbix

1. Importați șablonul:
   [`enodia_zabbix_7.0.yaml`](https://github.com/EpicMorg/enodia/blob/master/contrib/zabbix/enodia_zabbix_7.0.yaml)
   pentru 7.0 și versiunile ulterioare, inclusiv 8.0, sau
   [`enodia_zabbix_6.0.yaml`](https://github.com/EpicMorg/enodia/blob/master/contrib/zabbix/enodia_zabbix_6.0.yaml)
   pentru 6.0.
2. Asociați-l cu o gazdă și setați acolo `{$ENODIA.URL}` la adresa metricilor
   (implicit `http://localhost:8080/metrics`).
3. Pe aceeași gazdă, setați `{$ENODIA.TARGET.MATCHES}`: o expresie regulată
   pentru id-urile din `enodia.yaml`, care stabilește ce ținte afișează gazda.
   Pentru un server și tot ce rulează pe el: `^(web01|web01-nginx|jira-main)$`.
   Pentru o singură gazdă cu toate țintele: `.*`. Până când este setată, nu se
   afișează nimic.

Fiecare gazdă asociată citește întreaga pagină de metrici, așa că, dacă aveți
multe ținte, folosiți o singură gazdă cu `.*`.

:::caution[La actualizarea șablonului din 2.3]
Pe o gazdă care afișa toate țintele, setați `{$ENODIA.TARGET.MATCHES}` la `.*`.
Altfel nu le va mai afișa, nici pe ele, nici alertele lor.
:::

Pragurile sunt și ele macrocomenzi:

| Macrocomandă | Implicit | Semnificație |
|---|---|---|
| `{$ENODIA.CVE.CRITICAL.MIN}` | `1` | raportează CVE-urile critice începând de la acest număr |
| `{$ENODIA.CVE.CRITICAL.OVERDUE}` | `7d` | CVE-urile critice deschise de mai mult timp au termenul depășit |
| `{$ENODIA.CVE.HIGH.MIN}` | `1` | raportează CVE-urile high începând de la acest număr |
| `{$ENODIA.CVE.HIGH.OVERDUE}` | `30d` | CVE-urile high deschise de mai mult timp au termenul depășit |
| `{$ENODIA.SILENT}` | `2d` | raportează o țintă care nu a răspuns de atâta timp |
| `{$ENODIA.STALE}` | `36h` | raportează că nimic nu a răspuns de atâta timp |
| `{$ENODIA.NODATA}` | `1h` | raportează lipsa metricilor după acest interval |
| `{$ENODIA.INTERVAL}` | `10m` | cât de des se citesc metricile |

### Prometheus și Alertmanager

Configurați Prometheus să colecteze metricile enodia și încărcați
[`enodia.rules.yml`](https://github.com/EpicMorg/enodia/blob/master/contrib/prometheus/enodia.rules.yml):

```yaml title="prometheus.yml"
rule_files:
  - enodia.rules.yml
scrape_configs:
  - job_name: enodia
    static_configs:
      - targets: ["enodia.example.com:8080"]
```

Apoi direcționați după `owner` în Alertmanager, ca după orice altă etichetă.
