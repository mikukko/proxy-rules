# Proxy Rules

[![License: MITNC-1.1](https://img.shields.io/badge/License-MITNC--1.1-red.svg)](https://github.com/the-shop/mitnc/blob/v1.1/LICENSE)

个人维护的代理分流规则列表。

## 规则列表

| 规则 | 文件 | 订阅地址 |
| --- | --- | --- |
| Apple APNs | [`apple_apns.list`](rules/apple/apple_apns.list) | [Raw](https://raw.githubusercontent.com/mikukko/proxy-rules/master/rules/apple/apple_apns.list) |
| Apple Direct | [`apple_direct.list`](rules/apple/apple_direct.list) | [Raw](https://raw.githubusercontent.com/mikukko/proxy-rules/master/rules/apple/apple_direct.list) |
| Apple Proxy | [`apple_proxy.list`](rules/apple/apple_proxy.list) | [Raw](https://raw.githubusercontent.com/mikukko/proxy-rules/master/rules/apple/apple_proxy.list) |
| APTV Domain | [`aptv_domain.list`](rules/aptv/aptv_domain.list) | [Raw](https://raw.githubusercontent.com/mikukko/proxy-rules/master/rules/aptv/aptv_domain.list) |
| APTV Stream | [`aptv_stream.list`](rules/aptv/aptv_stream.list) | [Raw](https://raw.githubusercontent.com/mikukko/proxy-rules/master/rules/aptv/aptv_stream.list) |
| ByteDance Direct | [`bytedance_direct.list`](rules/bytedance/bytedance_direct.list) | [Raw](https://raw.githubusercontent.com/mikukko/proxy-rules/master/rules/bytedance/bytedance_direct.list) |
| Crypto | [`crypto.list`](rules/crypto/crypto.list) | [Raw](https://raw.githubusercontent.com/mikukko/proxy-rules/master/rules/crypto/crypto.list) |
| Mikukko | [`mikukko.list`](rules/mikukko/mikukko.list) | [Raw](https://raw.githubusercontent.com/mikukko/proxy-rules/master/rules/mikukko/mikukko.list) |

> `Apple APNs` 应优先于其他 Apple 规则加载，以便为推送流量指定独立策略。`Apple Direct` 是地区无关基础设施白名单，放在 `Apple APNs` 之后，仅让已完成商店鉴权的 App 下载、静态 CDN、系统更新和证书等已确认地区无关的流量直连。`Apple Proxy` 紧跟其后，承接 Apple Account、App Store 商店与支付、iCloud、地图和天气等地区敏感服务，并用 Apple 根域名兜底代理所有未明确列入直连白名单的新服务。AppleMusic 和 Apple-AI 等上游代理规则放在两者之后。`APTV Domain` 收录海外 IPTV / PPV 入口及 EPG 域名，建议放在 NON-IP 区（`GEOIP,CN,DIRECT` 之前）并指向单跳代理以避开链式代理与本地 DNS 冷解析延迟；`APTV Stream` 通过播放器 `USER-AGENT` 与流媒体边缘机房 `IP-ASN` 兜底 302 跳转后的动态裸 IP 与非标端口，需放在国内直连规则及 `GEOIP,CN,DIRECT` 之后、`FINAL` 之前，以免影响国内源直连（macOS 上可直接用 `PROCESS-NAME,APTV`）。`ByteDance Direct` 需放在 TikTok 等字节系代理规则之前，避免抖音国内 API 与 CDN 域名被误送入代理。`Mikukko` 收录个人自有域名及其子域名，建议放在通用代理规则之前，并在客户端为其指定普通代理策略，无需链式代理。

规则文件使用通用 Rule Set 写法，目前主要维护域名后缀规则：

```text
DOMAIN-SUFFIX,example.com
```

仓库只提供匹配规则，不包含 `DIRECT`、`PROXY` 等具体策略。请在所使用的代理配置中自行指定策略。

`Crypto` 覆盖交易所及备用/API/CDN 域名、钱包、行情、DeFi、区块浏览器和 RPC 服务，需放在通用 Cloudflare、Proxy、Global、Direct 和 IP 规则之前，并指定 `Crypto` 策略。`DOMAIN-SUFFIX,bybit.biz` 已覆盖 `api3.bybit.biz:443`；域名规则不写端口。来源、覆盖范围及 Surge 接入说明见 [Crypto 说明](rules/crypto/README.md)。

## 维护

新增服务时，在 `rules/` 下创建对应的服务目录和 `.list` 文件，并同步更新上方的规则列表。例如：

```text
rules/example/example.list
```

规则约定：

- 文件名使用小写字母和连字符。
- 每行只放一条规则。
- 域名使用小写字母，不包含协议和路径。
- 同一文件中不要添加重复规则。

## 许可

本仓库的原创规则和文档采用 [MITNC-1.1](LICENSE) 许可，`rules/crypto/` 目录除外。Crypto 规则采用 [GPL-2.0](rules/crypto/LICENSE)，来源及署名见[第三方声明](rules/crypto/THIRD-PARTY-NOTICES.md)。
