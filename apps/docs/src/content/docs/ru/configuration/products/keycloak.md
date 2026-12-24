---
title: Keycloak
description: Настройка enodia для опроса Keycloak.
---

Читает `GET /admin/serverinfo` для получения версии.

```yaml
targets:
  - id: keycloak-main
    product: keycloak
    address: https://keycloak.example.com
    credentials: keycloak-client
```

## Аутентификация — обязательна

Keycloak — единственный продукт здесь, у которого **вообще нет
анонимного пути к версии**: подтверждено на реальном сервере —
`/realms/<realm>/.well-known/openid-configuration` (эндпоинт, который
любой realm отдаёт без токена) нигде не содержит поля версии, а
`/admin/serverinfo`, которое его содержит, без credential отвечает
`401`. Таргет без настроенного credential будет **пропущен**, а не
провален, во время сбора данных.

### Client credentials

Начиная с 2.3.1. Заведите для enodia отдельного клиента, и она будет получать
свежий access-токен при каждом запуске:

```yaml
credentials:
  keycloak-client:
    kind: client-credentials
    client_id: enodia
    client_secret: "${KEYCLOAK_SECRET}"
    realm: monitoring   # realm, в котором создан клиент; по умолчанию master
```

Настройка в Keycloak:

1. Создайте для этого пустой realm, здесь — `monitoring`. Все остальные шаги
   выполняются в нём.
2. Создайте клиента `enodia` с включёнными **Client authentication** и
   **Service accounts roles**.
3. Выдайте его сервисной учётной записи роль `manage-realm` из
   `realm-management`. Более слабым ролям новые версии Keycloak свою версию не
   показывают, а в пустом realm эта роль больше ни к чему доступа не даёт. Не
   выдавайте её в `master`.
4. Начиная с Keycloak 26.8, также добавьте клиенту client scope
   `kc-admin-api` как **Default**. Без него токен отклоняется с `401`.

Это работает на всех версиях от 20 до 26.8, проверенных в самом проекте enodia,
кроме 26.4.

:::note[Keycloak 26.4]
Эта версия Keycloak показывает свой номер только клиентам из `master`. Создайте
клиента там, выдайте ему роль `query-realms` из `master-realm`, которая ничего
не позволяет менять, и не указывайте `realm`. Версии 26.7 и новее этой роли
номер версии уже не показывают, поэтому при обновлении перенесите клиента в
отдельный realm.
:::

### Собственный access-токен

```yaml
credentials:
  keycloak-token:
    kind: bearer
    value: "${KEYCLOAK_ACCESS_TOKEN}"
```

`bearer` по-прежнему работает, но обновить такой токен enodia не может.
Когда срок его действия истекает, таргет отвечает `401`, а его версия
пропадает из отчёта, поэтому поддерживать токен свежим должно то, что его
подставляет.

### В ответе нет версии

Если роль учётной записи слишком слабая, Keycloak отвечает `200`, но версию
не указывает. Тогда enodia сообщает, что в `/admin/serverinfo` нет
`systemInfo.version`: проверьте роль из шага 3.

## Записываемые поля

- `version` — из `systemInfo.version`
- `extra.javaVersion`

## Сопоставление с CVE

Сверяется с NVD и БДУ ФСТЭК, если настроен [блок `cve:`](/ru/cve/).

## Резолвер жизненного цикла

`endoflife:keycloak`.
