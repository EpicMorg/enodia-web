---
title: Keycloak
description: 配置 enodia 探测 Keycloak。
---

读取 `GET /admin/serverinfo` 获取版本。

```yaml
targets:
  - id: keycloak-main
    product: keycloak
    address: https://keycloak.example.com
    credentials: keycloak-client
```

## 身份验证 — 必需

Keycloak 是这里唯一一个**完全没有匿名途径获取版本**的产品：已实测确认，`/realms/<realm>/.well-known/openid-configuration`
（每个 realm 无需令牌即可访问的端点）中没有任何版本字段，而包含版本的 `/admin/serverinfo` 在没有令牌时返回 `401`。未配置凭据的目标在采集时会被**跳过**，而不是算作失败。

### 客户端凭据

自 2.3.1 起。为 enodia 创建一个专用客户端，它就会在每次运行时获取新的访问令牌：

```yaml
credentials:
  keycloak-client:
    kind: client-credentials
    client_id: enodia
    client_secret: "${KEYCLOAK_SECRET}"
    realm: monitoring   # 客户端所在的 realm；默认为 master
```

在 Keycloak 中进行设置：

1. 为它创建一个空的 realm，这里是 `monitoring`。其余步骤都在该 realm 中进行。
2. 创建客户端 `enodia`，并启用 **Client authentication** 和 **Service accounts roles**。
3. 为其服务账户授予 `realm-management` 的 `manage-realm` 角色。较新的版本不会向权限更低的角色显示版本，而在空的 realm 中，该角色也接触不到其他任何内容。请勿在 `master` 中授予该角色。
4. 从 Keycloak 26.8 起，还需将客户端作用域 `kc-admin-api` 以 **Default** 类型添加到该客户端。否则令牌会被拒绝，并返回 `401`。

除 26.4 外，这种方式适用于上游验证过的 20 至 26.8 的所有版本。

:::note[Keycloak 26.4]
该版本只向 `master` 中的客户端显示自己的版本。请在 `master` 中创建客户端，授予 `master-realm` 的 `query-realms` 角色（该角色无法更改任何内容），并省略 `realm`。26.7 及更高版本不再向该角色显示版本，因此升级时请将客户端迁移到它自己的 realm。
:::

### 自行提供访问令牌

```yaml
credentials:
  keycloak-token:
    kind: bearer
    value: "${KEYCLOAK_ACCESS_TOKEN}"
```

`bearer` 仍然可用，但 enodia 无法更新这样的令牌。令牌过期后，目标会返回 `401`，其版本也会从报告中消失，因此提供令牌的机制必须保持其有效。

### 响应中没有版本

如果账户的角色权限过低，Keycloak 会返回 `200`，但不包含版本。此时 enodia 会提示 `/admin/serverinfo` 中没有 `systemInfo.version`：请检查第 3 步中的角色。

## 记录的字段

- `version` — 来自 `systemInfo.version`
- `extra.javaVersion`

## CVE 关联

配置了 [`cve:` 块](/zh-cn/cve/)时，会与 NVD 和 BDU FSTEC 进行匹配。

## 生命周期解析器

`endoflife:keycloak`。
