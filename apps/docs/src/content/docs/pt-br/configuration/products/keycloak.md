---
title: Keycloak
description: Como configurar o enodia para sondar o Keycloak.
---

Lê `GET /admin/serverinfo` para obter a versão.

```yaml
targets:
  - id: keycloak-main
    product: keycloak
    address: https://keycloak.example.com
    credentials: keycloak-client
```

## Autenticação — obrigatória

O Keycloak é o único produto aqui **sem nenhum caminho anônimo para a
versão**: confirmado ao vivo, `/realms/<realm>/.well-known/openid-configuration`
(o endpoint que todo realm expõe sem token) não traz campo de versão em
lugar nenhum, e `/admin/serverinfo` — que traz — responde `401` sem um
token. Um alvo sem credencial configurada é **ignorado**, e não marcado
como falha, no momento da coleta.

### Client credentials

Desde a 2.3.1. Dê ao enodia um client próprio, e ele obtém um access token
novo a cada execução:

```yaml
credentials:
  keycloak-client:
    kind: client-credentials
    client_id: enodia
    client_secret: "${KEYCLOAK_SECRET}"
    realm: monitoring   # onde o client fica; master por padrão
```

Configure-o no Keycloak:

1. Crie um realm vazio para ele, aqui `monitoring`. Todo o resto é feito
   nesse realm.
2. Crie um client `enodia` com **Client authentication** e **Service
   accounts roles** ativados.
3. Conceda à service account dele a role `manage-realm` de
   `realm-management`. As versões mais novas não mostram a versão a nenhuma
   role mais fraca e, em um realm vazio, ela não dá acesso a mais nada. Não a
   conceda no `master`.
4. A partir do Keycloak 26.8, adicione também ao client o client scope
   `kc-admin-api` como **Default**. Sem ele, o token é recusado com um `401`.

Isso funciona em todas as versões verificadas pelo projeto enodia, de 20 a
26.8, exceto a 26.4.

:::note[Keycloak 26.4]
Ele mostra a sua versão apenas a clients do `master`. Crie o client lá, com a
role `query-realms` de `master-realm`, que não permite alterar nada, e omita
`realm`. As versões 26.7 e posteriores não mostram mais a versão a essa role,
então mova o client para um realm próprio ao atualizar.
:::

### Um access token próprio

```yaml
credentials:
  keycloak-token:
    kind: bearer
    value: "${KEYCLOAK_ACCESS_TOKEN}"
```

O `bearer` continua funcionando, mas o enodia não consegue renovar um token
desses. Quando ele expira, o alvo responde `401` e a sua versão desaparece do
relatório, então o que quer que forneça o token precisa mantê-lo atualizado.

### Nenhuma versão na resposta

Se a role da conta for fraca demais, o Keycloak responde `200` e omite a
versão. Nesse caso, o enodia informa que `/admin/serverinfo` não traz
`systemInfo.version`: verifique a role do passo 3.

## Campos registrados

- `version` — a partir de `systemInfo.version`
- `extra.javaVersion`

## Correlação de CVEs

Correlacionado com o NVD e o BDU FSTEC quando um [bloco `cve:`](/pt-br/cve/) está configurado.

## Resolvedor de ciclo de vida

`endoflife:keycloak`.
