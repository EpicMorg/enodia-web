---
title: Keycloak
description: Configurarea enodia pentru a sonda Keycloak.
---

Citește `GET /admin/serverinfo` pentru versiune.

```yaml
targets:
  - id: keycloak-main
    product: keycloak
    address: https://keycloak.example.com
    credentials: keycloak-client
```

## Autentificare — obligatorie

Keycloak este singurul produs de aici **fără nicio cale anonimă către
versiune**: confirmat live, `/realms/<realm>/.well-known/openid-configuration`
(endpointul pe care fiecare realm îl expune fără token) nu conține niciun
câmp de versiune, iar `/admin/serverinfo` — care îl conține — răspunde
`401` fără token. O țintă fără credențiale configurate este **omisă**, nu
marcată ca eșuată, în momentul colectării.

### Client credentials

Începând cu 2.3.1. Oferiți-i enodia un client propriu, iar aceasta obține un
access token nou la fiecare rulare:

```yaml
credentials:
  keycloak-client:
    kind: client-credentials
    client_id: enodia
    client_secret: "${KEYCLOAK_SECRET}"
    realm: monitoring   # realm-ul în care se află clientul; implicit master
```

Configurarea în Keycloak:

1. Creați un realm gol pentru acesta, aici `monitoring`. Toți pașii următori
   se fac în acel realm.
2. Creați un client `enodia` cu **Client authentication** și **Service
   accounts roles** activate.
3. Acordați contului său de serviciu rolul `manage-realm` din
   `realm-management`. Versiunile mai noi nu arată versiunea niciunui rol mai
   slab, iar într-un realm gol acesta nu dă acces la nimic altceva. Nu îl
   acordați în `master`.
4. Începând cu Keycloak 26.8, adăugați clientului și client scope-ul
   `kc-admin-api`, ca **Default**. Fără el, tokenul este refuzat cu `401`.

Funcționează pe toate versiunile verificate upstream, de la 20 până la 26.8,
cu excepția 26.4.

:::note[Keycloak 26.4]
Își arată versiunea doar clienților din `master`. Creați clientul acolo, cu
rolul `query-realms` din `master-realm`, care nu poate modifica nimic, și
omiteți `realm`. Versiunile 26.7 și ulterioare nu mai arată versiunea acestui
rol, așa că mutați clientul în propriul realm atunci când faceți upgrade.
:::

### Un access token propriu

```yaml
credentials:
  keycloak-token:
    kind: bearer
    value: "${KEYCLOAK_ACCESS_TOKEN}"
```

`bearer` funcționează în continuare, dar enodia nu poate reînnoi un astfel
de token. După ce acesta expiră, ținta răspunde `401`, iar versiunea ei
dispare din raport, așa că ceea ce furnizează tokenul trebuie să îl mențină
actualizat.

### Răspuns fără versiune

Dacă rolul contului este prea slab, Keycloak răspunde `200` și omite
versiunea. În acest caz, enodia semnalează că `/admin/serverinfo` nu conține
`systemInfo.version`: verificați rolul de la pasul 3.

## Câmpuri înregistrate

- `version` — din `systemInfo.version`
- `extra.javaVersion`

## Corelare CVE

Se corelează cu NVD și BDU FSTEC atunci când este configurat un [bloc `cve:`](/ro/cve/).

## Rezolvatorul ciclului de viață

`endoflife:keycloak`.
