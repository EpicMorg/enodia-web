---
title: Métricas e alertas
description: As métricas do Prometheus do enodia, o arquivo de estado que data cada CVE e alertas prontos para o Zabbix e o Alertmanager.
---

O enodia publica números; o seu monitoramento decide quando acordar alguém.
Entrega, escalonamento, reconhecimento e janelas de manutenção já existem no
Zabbix e no Alertmanager, então o enodia não tem notificações próprias.

## Publicando as métricas

O [`enodia serve`](/pt-br/cli-reference/#enodia-serve) as oferece em
`/metrics`, atualizadas a cada `--interval`:

```bash
enodia serve --interval 6h --state /var/lib/enodia/state.json
```

O `enodia export --format prometheus` grava a mesma coisa em um arquivo, que
qualquer servidor web pode entregar. Um job do cron que já gera o relatório
HTML não precisa de um segundo processo nem de uma segunda coleta:

```bash
enodia collect -o inventory.jsonl
enodia export --from inventory.jsonl --format html -o index.html
enodia export --from inventory.jsonl --format prometheus \
  --state /var/lib/enodia/state.json -o metrics.tmp && mv metrics.tmp metrics
```

O [coletor de textfile do `node_exporter`](https://github.com/prometheus/node_exporter)
também consegue ler esse arquivo, se o nome dele terminar em `.prom`.

:::caution[Mantenha-as privadas]
As métricas dizem quais hosts estão vulneráveis. Libere o acesso apenas para o
seu monitoramento: o `serve` não tem autenticação própria.
:::

## As métricas

Toda métrica tem um label `id`, o `id` do alvo no `enodia.yaml`.

| Métrica | Labels além de `id` | Valor |
|---|---|---|
| `enodia_target_info` | `product`, `owner` | sempre 1 |
| `enodia_version_info` | `product`, `owner`, `version`, `latest`, `cycle` | sempre 1; `latest` é a versão mais recente do ramo (`cycle`) em que o alvo está; ambos ficam vazios se forem desconhecidos |
| `enodia_patch_status`, `enodia_lifecycle_status`, `enodia_branch_status` | `status` | 1 para o estado atual |
| `enodia_severity` | — | 0 none, 1 info, 2 warn, 3 fail; as CVEs não a afetam |
| `enodia_eol_timestamp_seconds`, `enodia_support_end_timestamp_seconds` | — | quando o suporte termina |
| `enodia_probe_success` | — | 1 se o alvo respondeu, 0 se não |
| `enodia_last_success_timestamp_seconds` | — | quando ele respondeu pela última vez |
| `enodia_cves` | `owner`, `scope`, `severity`, `fix` | CVEs distintas abertas |
| `enodia_cve_oldest_seen_timestamp_seconds` | os mesmos de `enodia_cves` | quando a que está aberta há mais tempo foi vista pela primeira vez; precisa do [`--state`](#o-arquivo-de-estado) |

As quatro últimas são novas na 2.3, assim como o label `owner`. As de CVE
precisam de um [bloco `cve:`](/pt-br/cve/#configuração).
`enodia_version_info` é nova na 2.4.

- **`owner`** — a equipe responsável pelo alvo, vinda do
  [`owner`](/pt-br/configuration/#targets) no `enodia.yaml`. Use-o para rotear
  os alertas.
- **`scope`** — `package` para os pacotes instalados de um host, `service` para
  a versão do próprio serviço. Comece os alertas por `package`: `service` também
  conta CVEs que a distribuição já corrigiu por backport (consulte
  [Alvos de serviço e alvos de host](/pt-br/cve/#alvos-de-serviço-e-alvos-de-host)).
- **`severity`** — `critical`, `high`, `medium`, `low` ou `unknown`. Para
  pacotes, é a classificação da própria distribuição, com a do NVD onde não há
  nenhuma. No Debian, a do NVD vem primeiro, porque o tracker do Debian deixa a
  maioria das CVEs sem classificação. Os avisos do nginx.org atualmente também
  não trazem classificação.
- **`fix`** — `available`, `subscription` (publicada apenas para o
  [Ubuntu Pro](/pt-br/cve/#correções-que-exigem-o-ubuntu-pro)) ou `unknown` (todas as
  CVEs de `service`).

:::caution[Para alertas, use a versão 2.3.2 ou mais recente]
As versões 2.3.0 e 2.3.1 mostram CVEs críticas demais no Ubuntu, no Linux Mint e
na família RHEL: cada uma recebia a severidade da CVE mais grave do seu aviso de
segurança.
:::

:::tip[Configure também o `cve.nvd`]
Sem as classificações do NVD, quase todas as CVEs de um host Debian ficam com
`severity="unknown"`, e um alerta para as críticas nunca dispara.
:::

**Zero e ausente são coisas diferentes.** Um alvo que foi verificado e não tem
CVEs abertas recebe zeros. Um para o qual o enodia não tem dados de CVE não
recebe nenhum `enodia_cves`, então não interprete uma série ausente como
"limpo".

## O arquivo de estado

Um único inventário não consegue dizer há quanto tempo uma CVE está aberta, nem
o que estava aberto em um alvo que parou de responder. O `--state <file>`, para
`serve` e `export --format prometheus`, guarda as duas coisas entre as
execuções:

- quando cada CVE foi vista pela primeira vez em cada alvo, que é o que
  `enodia_cve_oldest_seen_timestamp_seconds` informa;
- o que estava aberto em um alvo quando ele respondeu pela última vez. Enquanto
  ele está em silêncio, os seus `enodia_cves` mantêm esses valores e
  `enodia_probe_success` é 0. Sem o arquivo, eles desaparecem, o que parece uma
  correção.
  Desde a 2.4, o arquivo também guarda a última versão conhecida do alvo.

As datas começam na primeira execução com o arquivo. Uma CVE que some e volta
recebe uma data nova.

O arquivo não pode ser reconstruído a partir de mais nada, então faça backup
dele se as datas forem importantes. Um arquivo corrompido ou sem permissão de
escrita é um erro na inicialização, nunca uma redefinição silenciosa, e o
`export` recusa um inventário mais antigo do que o último que ele registrou. Em
um contêiner, monte o diretório do arquivo, e não o próprio arquivo: ele é
substituído a cada execução.

## Alertas

O repositório do enodia tem o mesmo conjunto de alertas para os dois sistemas,
em [`contrib/`](https://github.com/EpicMorg/enodia/tree/master/contrib). Cada
um traz o `owner` do alvo.

| Condição | Zabbix | Prometheus |
|---|---|---|
| CVEs críticas de pacotes com correção disponível | High | critical |
| …abertas há mais de 7 dias | Disaster | critical |
| CVEs altas de pacotes com correção disponível | Warning | warning |
| …abertas há mais de 30 dias | High | critical |
| a versão está fora de suporte | High | critical |
| o ramo tem uma versão mais recente | Warning | warning |
| a versão é a mais recente do seu ramo | Information | — |
| um alvo não responde há 2 dias, ou nunca respondeu | Warning | warning |
| nada responde há 36 horas, ou não há métricas há uma hora | Warning | warning |

Os dois alertas "abertas há mais de" precisam do `--state`. Uma CVE com prazo
vencido substitui o alerta simples em vez de acrescentar um segundo, e uma
coleta que parou gera um só alerta, e não um por alvo. As CVEs de `service` não
geram alertas.

Um alvo tem apenas um dos três alertas de versão por vez. Information não é um
problema, apenas dá uma linha a cada versão conhecida; para ocultá-las, desative
o protótipo de trigger. No Zabbix, os alertas de versão também continuam abertos
enquanto o alvo não responde.

Se você coleta com frequência menor que a diária, aumente as 36 horas e os 2
dias, mantendo o segundo valor maior.

### Zabbix

1. Importe o template:
   [`enodia_zabbix_7.0.yaml`](https://github.com/EpicMorg/enodia/blob/master/contrib/zabbix/enodia_zabbix_7.0.yaml)
   para a 7.0 e posteriores, inclusive a 8.0, ou
   [`enodia_zabbix_6.0.yaml`](https://github.com/EpicMorg/enodia/blob/master/contrib/zabbix/enodia_zabbix_6.0.yaml)
   para a 6.0.
2. Vincule-o a um host e defina nele `{$ENODIA.URL}` com o endereço das métricas
   (padrão: `http://localhost:8080/metrics`).
3. No mesmo host, defina `{$ENODIA.TARGET.MATCHES}`: uma expressão regular sobre
   os ids do `enodia.yaml` que indica quais alvos o host mostra. Para um
   servidor e tudo o que roda nele: `^(web01|web01-nginx|jira-main)$`. Para
   um único host com todos os alvos: `.*`. Enquanto ela não for definida, nada é
   mostrado.

Cada host vinculado lê a página de métricas inteira; portanto, se houver muitos
alvos, use um único host com `.*`.

:::caution[Ao atualizar o template a partir da 2.3]
Em um host que mostrava todos os alvos, defina `{$ENODIA.TARGET.MATCHES}` como
`.*`. Caso contrário, ele deixará de mostrá-los, junto com os alertas deles.
:::

Os limites também são macros:

| Macro | Padrão | Significado |
|---|---|---|
| `{$ENODIA.CVE.CRITICAL.MIN}` | `1` | alertar sobre CVEs críticas a partir desta quantidade |
| `{$ENODIA.CVE.CRITICAL.OVERDUE}` | `7d` | CVEs críticas abertas há mais tempo que isto estão com o prazo vencido |
| `{$ENODIA.CVE.HIGH.MIN}` | `1` | alertar sobre CVEs altas a partir desta quantidade |
| `{$ENODIA.CVE.HIGH.OVERDUE}` | `30d` | CVEs altas abertas há mais tempo que isto estão com o prazo vencido |
| `{$ENODIA.SILENT}` | `2d` | alertar sobre um alvo que não responde há este tempo |
| `{$ENODIA.STALE}` | `36h` | alertar que nada responde há este tempo |
| `{$ENODIA.NODATA}` | `1h` | alertar sobre a falta de métricas depois deste tempo |
| `{$ENODIA.INTERVAL}` | `10m` | com que frequência ler as métricas |

### Prometheus e Alertmanager

Configure o Prometheus para coletar as métricas do enodia e carregue o
[`enodia.rules.yml`](https://github.com/EpicMorg/enodia/blob/master/contrib/prometheus/enodia.rules.yml):

```yaml title="prometheus.yml"
rule_files:
  - enodia.rules.yml
scrape_configs:
  - job_name: enodia
    static_configs:
      - targets: ["enodia.example.com:8080"]
```

Depois, faça o roteamento por `owner` no Alertmanager, como com qualquer outro
label.
