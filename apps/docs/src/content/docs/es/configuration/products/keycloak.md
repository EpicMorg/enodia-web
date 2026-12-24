---
title: Keycloak
description: Configuración de enodia para sondear Keycloak.
---

Lee `GET /admin/serverinfo` para obtener la versión.

```yaml
targets:
  - id: keycloak-main
    product: keycloak
    address: https://keycloak.example.com
    credentials: keycloak-client
```

## Autenticación — obligatoria

Keycloak es el único producto aquí **sin ninguna ruta anónima hacia la
versión**: confirmado en vivo, `/realms/<realm>/.well-known/openid-configuration`
(el endpoint que todo realm expone sin token) no contiene ningún campo de
versión, y `/admin/serverinfo`, que sí lo contiene, responde `401` sin
uno. Un destino sin credencial configurada se **omite**, no falla, en el
momento de la recopilación.

### Credenciales de cliente

Desde la versión 2.3.1. Asigne a enodia un cliente propio y obtendrá un
token de acceso nuevo en cada ejecución:

```yaml
credentials:
  keycloak-client:
    kind: client-credentials
    client_id: enodia
    client_secret: "${KEYCLOAK_SECRET}"
    realm: monitoring   # donde está el cliente; master de forma predeterminada
```

Configúrelo en Keycloak:

1. Cree un realm vacío para ello, aquí `monitoring`. Todo lo demás se hace
   en ese realm.
2. Cree un cliente `enodia` con **Client authentication** y **Service
   accounts roles** activados.
3. Asigne a su cuenta de servicio el rol `manage-realm` de
   `realm-management`. Las versiones más recientes no muestran la versión a
   ningún rol con menos permisos, y en un realm vacío este no da acceso a
   nada más. No lo conceda en `master`.
4. A partir de Keycloak 26.8, añada también al cliente el client scope
   `kc-admin-api` como **Default**. Sin él, el token se rechaza con un
   `401`.

Esto funciona en todas las versiones comprobadas por el proyecto enodia, de
la 20 a la 26.8, excepto la 26.4.

:::note[Keycloak 26.4]
Solo muestra su versión a los clientes de `master`. Cree el cliente allí,
con el rol `query-realms` de `master-realm`, que no puede modificar nada, y
omita `realm`. Las versiones 26.7 y posteriores ya no muestran la versión a
ese rol, así que traslade el cliente a su propio realm cuando actualice.
:::

### Un token de acceso propio

```yaml
credentials:
  keycloak-token:
    kind: bearer
    value: "${KEYCLOAK_ACCESS_TOKEN}"
```

`bearer` sigue funcionando, pero enodia no puede renovar un token de este
tipo. Cuando caduca, el destino responde `401` y su versión desaparece del
informe, así que lo que lo proporcione debe mantenerlo vigente.

### Sin versión en la respuesta

Si el rol de la cuenta no tiene permisos suficientes, Keycloak responde
`200` y omite la versión. En ese caso, enodia indica que
`/admin/serverinfo` no contiene `systemInfo.version`: compruebe el rol del
paso 3.

## Campos registrados

- `version`: de `systemInfo.version`
- `extra.javaVersion`

## Correlación de CVE

Se contrasta con NVD y BDU FSTEC cuando hay configurado un [bloque `cve:`](/es/cve/).

## Resolvedor del ciclo de vida

`endoflife:keycloak`.
