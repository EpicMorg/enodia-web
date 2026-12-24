---
title: Keycloak
description: Konfiguracja enodia do sondowania produktu Keycloak.
---

Odczytuje wersję z `GET /admin/serverinfo`.

```yaml
targets:
  - id: keycloak-main
    product: keycloak
    address: https://keycloak.example.com
    credentials: keycloak-client
```

## Uwierzytelnianie — wymagane

Keycloak to jedyny produkt tutaj, w którym **w ogóle nie ma anonimowej
drogi do wersji**: potwierdzono na żywo, że
`/realms/<realm>/.well-known/openid-configuration` (endpoint udostępniany
przez każdy realm bez tokenu) nigdzie nie zawiera pola wersji, a
`/admin/serverinfo` — który je zawiera — bez tokenu odpowiada `401`. Cel
bez skonfigurowanych poświadczeń jest podczas zbierania **pomijany**, a nie
oznaczany jako błąd.

### Poświadczenia klienta

Od wersji 2.3.1. Wystarczy przydzielić enodia własnego klienta, a przy
każdym uruchomieniu pobierze ona nowy token dostępu:

```yaml
credentials:
  keycloak-client:
    kind: client-credentials
    client_id: enodia
    client_secret: "${KEYCLOAK_SECRET}"
    realm: monitoring   # realm, w którym istnieje klient; domyślnie master
```

Konfiguracja w Keycloak:

1. Utworzyć dla niej pusty realm, tutaj `monitoring`. Pozostałe kroki
   wykonuje się w tym realmie.
2. Utworzyć klienta `enodia` z włączonymi opcjami **Client
   authentication** i **Service accounts roles**.
3. Nadać jego kontu usługi rolę `manage-realm` z `realm-management`.
   Nowsze wersje nie pokazują wersji żadnej słabszej roli, a w pustym
   realmie rola ta nie daje dostępu do niczego innego. Nie należy nadawać
   jej w `master`.
4. Od Keycloak 26.8 dodać też do klienta zakres (client scope)
   `kc-admin-api` jako **Default**. Bez niego token jest odrzucany z `401`.

Działa to na każdej wersji sprawdzonej w projekcie enodia, od 20 do 26.8,
z wyjątkiem 26.4.

:::note[Keycloak 26.4]
Pokazuje swoją wersję tylko klientom w `master`. Należy utworzyć klienta
właśnie tam, z rolą `query-realms` z `master-realm`, która nie pozwala
niczego zmienić, i pominąć `realm`. Wersje 26.7 i nowsze nie pokazują już
wersji tej roli, więc przy aktualizacji trzeba przenieść klienta do
osobnego realmu.
:::

### Własny token dostępu

```yaml
credentials:
  keycloak-token:
    kind: bearer
    value: "${KEYCLOAK_ACCESS_TOKEN}"
```

`bearer` nadal działa, ale enodia nie potrafi odnowić takiego tokenu. Po
jego wygaśnięciu cel odpowiada `401`, a jego wersja znika z raportu, więc
to, co dostarcza token, musi dbać o jego aktualność.

### Brak wersji w odpowiedzi

Jeśli rola konta jest zbyt słaba, Keycloak odpowiada `200` i pomija
wersję. enodia informuje wtedy, że `/admin/serverinfo` nie zawiera
`systemInfo.version`: należy sprawdzić rolę z kroku 3.

## Rejestrowane pola

- `version` — z `systemInfo.version`
- `extra.javaVersion`

## Korelacja CVE

Dopasowywany do NVD i BDU FSTEC, gdy skonfigurowano [blok `cve:`](/pl/cve/).

## Resolver cyklu życia

`endoflife:keycloak`.
