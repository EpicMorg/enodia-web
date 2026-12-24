---
title: Keycloak
description: Configuring enodia to probe Keycloak.
---

Reads `GET /admin/serverinfo` for the version.

```yaml
targets:
  - id: keycloak-main
    product: keycloak
    address: https://keycloak.example.com
    credentials: keycloak-client
```

## Authentication — required

Keycloak is the one product here with **no anonymous path to the version
at all**: confirmed live, `/realms/<realm>/.well-known/openid-configuration`
(the endpoint every realm exposes without a token) carries no version
field anywhere, and `/admin/serverinfo` — which does — answers `401`
without one. A target with no credential configured is **skipped**, not
failed, at collection time.

### Client credentials

Since 2.3.1. Give enodia a client of its own, and it gets a fresh access
token on every run:

```yaml
credentials:
  keycloak-client:
    kind: client-credentials
    client_id: enodia
    client_secret: "${KEYCLOAK_SECRET}"
    realm: monitoring   # where the client lives; master by default
```

Set it up in Keycloak:

1. Create an empty realm for it, `monitoring` here. The rest happens in
   that realm.
2. Create a client `enodia` with **Client authentication** and **Service
   accounts roles** turned on.
3. Give its service account the `realm-management` role `manage-realm`.
   Newer versions show the version to no weaker role, and in an empty realm
   it reaches nothing else. Don't grant it in `master`.
4. From Keycloak 26.8 on, also add the client scope `kc-admin-api` to the
   client as **Default**. Without it the token is refused with a `401`.

This works on every version the enodia project checked, from 20 to 26.8,
except 26.4.

:::note[Keycloak 26.4]
It shows its version only to clients in `master`. Create the client there,
with the `master-realm` role `query-realms`, which can't change anything, and
leave `realm` out. Versions 26.7 and later no longer show the version to that
role, so move the client to its own realm when you upgrade.
:::

### An access token of your own

```yaml
credentials:
  keycloak-token:
    kind: bearer
    value: "${KEYCLOAK_ACCESS_TOKEN}"
```

`bearer` still works, but enodia can't renew such a token. Once it expires,
the target answers `401` and its version disappears from the report, so
whatever supplies it has to keep it fresh.

### No version in the reply

If the account's role is too weak, Keycloak answers `200` and leaves the
version out. enodia then says that `/admin/serverinfo` carries no
`systemInfo.version`: check the role from step 3.

## Recorded fields

- `version` — from `systemInfo.version`
- `extra.javaVersion`

## CVE correlation

Matched against NVD and БДУ ФСТЭК when a [`cve:` block](/en/cve/) is configured.

## Lifecycle resolver

`endoflife:keycloak`.
