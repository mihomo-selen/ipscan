# IP 质量与纯净度检测 分流检测工具推荐

整理常用的 IP 质量检测、IP 信誉查询与代理分流验证网站，方便在配置代理客户端、检查出口 IP 或排查规则问题时快速定位工具。

> 本项目是检测工具导航与使用说明，不提供代理节点、IP 地址或账号服务。网站功能、免费额度和检测数据源可能随服务方调整，请以各工具官方网站的实际页面为准。

## 目录

- [工具分类](#工具分类)
  - [一、IP 质量与纯净度检测](#一ip-质量与纯净度检测)
  - [二、分流检测工具](#二分流检测工具)
- [推荐检测流程](#推荐检测流程)
- [检测结果如何理解](#检测结果如何理解)
- [参考项目](#参考项目)
- [免责声明](#免责声明)

---

## 工具分类

### 一、IP 质量与纯净度检测

这一类工具主要用于查看当前公网出口 IP 的归属地、运营商、ASN、网络类型、风险评分、滥用记录或黑名单命中情况。

| 序号 | 工具 | 主要用途 | 地址 |
|---|---|---|---|
| 01 | VPS叮 IP 检测 | 查看 IP 基础信息及多维度风险检测；可用于 IP 质量初步排查 | [https://vpsding.com/ip/](https://vpsding.com/ip/) |
| 02 | IP111 | 查询当前公网 IP、IPv4/IPv6 等基础网络信息 | [https://ip111.cn/](https://ip111.cn/) |
| 03 | Webshare IPv4 | 查看当前访问出口的 IPv4 地址 | [https://ipv4.webshare.io/](https://ipv4.webshare.io/) |
| 04 | Claude / Cloudflare Trace | 查看 Cloudflare 请求侧返回的连接与出口相关信息；适合作为辅助检查 | [https://claude.ai/cdn-cgi/trace](https://claude.ai/cdn-cgi/trace) |
| 05 | WhatIsMyIP | 查询当前公网 IP 及相关网络信息 | [https://www.whatismyip.com.tw/](https://www.whatismyip.com.tw/) |
| 06 | Ping0 | 查看 IP 归属地、运营商及风险/网络类型等信息 | [https://ping0.cc/](https://ping0.cc/) |
| 07 | ipdata | 查询 IP 地理位置、网络与安全相关数据 | [https://ipdata.co/](https://ipdata.co/) |
| 08 | IPhey | 检查 IP、浏览器及网络环境相关信息 | [https://iphey.com/](https://iphey.com/) |
| 09 | IP2Location | 查询 IP 地理位置、ISP、域名及代理/VPN 等分类信息 | [https://www.ip2location.com/](https://www.ip2location.com/) |
| 10 | IPIP.la | 查询 IP 归属地、运营商及网络属性等信息 | [https://ipip.la/](https://ipip.la/) |

#### 补充：多源检测比单一评分更有参考价值

IP 质量不应只看一个网站给出的“纯净分”或“住宅 IP”标签。可结合以下维度交叉判断：

- **基础归属信息**：国家/地区、城市、ISP、ASN、网络类型。
- **代理与托管属性**：是否被识别为数据中心、VPN、代理或托管网络。
- **滥用与威胁记录**：是否出现在公开滥用举报库、垃圾邮件库或 DNSBL 黑名单中。
- **邻近网段情况**：同一 `/24` 网段是否存在较多风险记录（如果检测工具提供该能力）。
- **多源一致性**：不同数据库的判断是否相互印证。

例如，[VPS叮 IP 检测](https://vpsding.com/ip/) 对外介绍了多源 IP 信誉检测、DNSBL 检查、同网段风险分析，以及 Claude 相关域名的出口一致性检测。其配套开源项目还提供网页、命令行和 Python 脚本等使用方式。具体检测源、评分算法和服务限制以项目及网站当前说明为准。

### 二、分流检测工具

这一类工具主要用于验证不同网站或网络请求是否按照代理客户端中的规则，经过预期的出口线路。也包括 DNS、IPv6、WebRTC 等辅助检测工具，可帮助排查规则遗漏、出口不一致或流量泄漏。

| 序号 | 工具 | 主要用途 | 地址 |
|---|---|---|---|
| 01 | BrowserLeaks | 检查浏览器暴露的 IP、DNS、WebRTC、IPv6 及其他浏览器网络信息 | [https://browserleaks.com/](https://browserleaks.com/) |
| 02 | Sukka IP / IP.SKK.MOE | 提供网站分流测试、多出口策略路由测试及 IP 查询等入口 | [https://ip.skk.moe/](https://ip.skk.moe/) |
| 03 | ipdet | 多端点网站分流测试，对比不同目标的出口 IP 与网络信息 | [https://ipdet.app/](https://ipdet.app/) |
| 04 | IPLeak | 综合检查公网 IP、DNS、IPv6、WebRTC 等信息 | [https://ipleak.net/](https://ipleak.net/) |
| 05 | DNSLeakTest | 检查 DNS 查询所使用的解析服务器，辅助排查 DNS 泄漏 | [https://dnsleaktest.com/](https://dnsleaktest.com/) |
| 06 | Test IPv6 | 检查当前网络的 IPv6 连通性，辅助发现 IPv6 绕行问题 | [https://test-ipv6.com/](https://test-ipv6.com/) |
| 07 | XProxy Proxy Leak Test | 提供代理连接与泄漏相关检测，作为代理环境辅助检查 | [https://xproxy.io/proxy-leak-test/](https://xproxy.io/proxy-leak-test/) |
| 08 | ProxyField WebRTC Test | 检查浏览器 WebRTC 可能暴露的网络地址信息 | [https://proxyfield.io/tools/webrtc-leak-test](https://proxyfield.io/tools/webrtc-leak-test) |

**其他工具的适用范围：**

- [ipdet](https://ipdet.app/)：适合对多个测试端点进行对比，观察不同目标访问时的出口是否符合预期。具体端点数量和检测项目以网站当前页面为准。
- [IPLeak](https://ipleak.net/)：适合做浏览器侧综合检查，重点关注 IP、DNS、IPv6 和 WebRTC。
- [DNSLeakTest](https://dnsleaktest.com/)：专门观察 DNS 查询使用的解析服务器；它不能单独证明所有应用的 DNS 都走了同一条路径。
- [Test IPv6](https://test-ipv6.com/)：用于确认 IPv6 是否可用，以及代理环境下是否存在未预期的 IPv6 直连。
- [XProxy Proxy Leak Test](https://xproxy.io/proxy-leak-test/)：作为代理连接与泄漏检查的补充工具，具体检测项目以页面实际提供为准。
- [ProxyField WebRTC Test](https://proxyfield.io/tools/webrtc-leak-test)：用于检查浏览器 WebRTC 暴露的地址信息；结果受浏览器和网络配置影响。

**Sukka IP 常用入口：**

- [网站分流测试](https://ip.skk.moe/split-tunnel)：用于对比访问不同测试站点时的出口 IP，辅助检查 Split Tunnel / 域名分流是否按预期生效。
- [多出口策略路由测试](https://ip.skk.moe/multi)：用于检查多出口或策略路由场景下，不同探测目标呈现的出口情况。
- [IP 查询首页](https://ip.skk.moe/)：查看当前出口 IP 等基础信息。

---

## 推荐检测流程

建议按照“先确认出口，再检查 IP 质量，最后验证分流”的顺序进行。不同工具的检测结果可能因数据库、探测节点、缓存和网络环境而不同，建议交叉验证。

### 第一步：确认当前公网出口

1. 打开 [IP111](https://ip111.cn/) 或 [WhatIsMyIP](https://www.whatismyip.com.tw/)。
2. 记录当前 IPv4、IPv6（如果有）以及显示的国家/地区。
3. 对照代理客户端当前选择的节点或出口，确认流量是否已经经过预期线路。

### 第二步：检查 IP 归属与信誉

1. 使用 [VPS叮 IP 检测](https://vpsding.com/ip/)、[Ping0](https://ping0.cc/) 等工具查看 IP 归属、ASN、ISP 和网络类型。
2. 使用 [ipdata](https://ipdata.co/) 或 [IP2Location](https://www.ip2location.com/) 交叉核对地理位置与运营商信息。
3. 如需更深入的风险判断，进一步查看滥用记录、DNSBL 命中情况和网段风险；不要只依据单个评分作结论。

### 第三步：验证分流规则

1. 打开 [IP.SKK.MOE 网站分流测试](https://ip.skk.moe/split-tunnel)。
2. 观察不同测试目标返回的出口 IP 是否符合预期。
3. 如果不同目标的出口不符合规则设计，检查代理客户端的规则顺序、域名匹配范围、策略组选择和 DNS 设置。
4. 使用 [BrowserLeaks](https://browserleaks.com/)、[IPLeak](https://ipleak.net/) 检查 DNS、WebRTC、IPv6 等浏览器侧网络信息。
5. 如怀疑 DNS 或 IPv6 绕行，分别使用 [DNSLeakTest](https://dnsleaktest.com/) 和 [Test IPv6](https://test-ipv6.com/) 进一步排查。
6. 也可以使用 [ipdet](https://ipdet.app/) 对多个目标端点进行交叉验证。

### 第四步：针对 Claude 等服务做专项检查

对于需要访问 Claude 网页版、API 或 Claude Code 的网络环境，可额外检查相关域名的出口是否一致，避免只验证主站而遗漏 API、登录或验证环节的域名。

参考项目：[0xkaka/claude-ip-check](https://github.com/0xkaka/claude-ip-check)

该项目 README 介绍了以下检测方式与能力（以项目当前版本为准）：

- 网页端检测：对照默认出口、Cloudflare 出口和 Claude 相关出口。
- Claude 域名分流检查：并发检查多个 Anthropic / Claude 相关域名的出口情况。
- IP 信誉交叉验证：整合离线威胁情报、实时 DNSBL 与外部 IP 风险数据。
- IPv6、WebRTC 和系统时区等环境检查。
- 命令行查询：项目提供 `curl` 查询入口及 Python 检测脚本。

项目文档中给出的快速查询示例：

```bash
curl -sL https://vpsding.com/check
```

运行前请先阅读原项目说明，确认命令来源、执行内容和本机 Python 环境。不要在不了解脚本内容的情况下直接执行远程脚本。

---

## 检测结果如何理解

| 检测项目 | 需要关注的内容 | 注意事项 |
|---|---|---|
| 国家/地区 | 是否与预期出口位置一致 | GeoIP 数据库可能存在偏差或更新延迟 |
| ISP / ASN | 是否符合购买或配置时的网络类型描述 | “住宅”“ISP”“原生”等标签不能仅凭单一数据库确认 |
| 代理 / VPN 标记 | 是否被数据库识别为代理、VPN 或数据中心 | 不同服务商的识别标准并不相同 |
| 风险评分 | 是否存在异常风险提示 | 评分算法通常不同，不能直接横向等同 |
| 黑名单 / DNSBL | 是否命中滥用或威胁名单 | 命中不必然代表当前用户有恶意行为，也可能是历史记录或共享网段影响 |
| IPv4 / IPv6 | 两种协议的出口是否符合预期 | 仅检查 IPv4 可能遗漏 IPv6 出口 |
| DNS / WebRTC | 是否出现非预期解析出口或浏览器网络信息暴露 | 浏览器、系统 DNS 和代理客户端设置都会影响结果 |
| 分流一致性 | 不同域名是否走预期策略组和出口 | 需要结合客户端日志与规则配置一起排查 |

**重要：** IP 检测结果只能作为网络质量和风险的参考，不能保证某个平台一定允许注册、登录或长期使用，也不能保证账号不会触发平台风控。请遵守目标服务的地区、账号和使用政策。

---

## 参考项目

- [0xkaka/claude-ip-check](https://github.com/0xkaka/claude-ip-check)：Claude 相关 IP 信誉与分流检测项目；本文参考其 README 中的多源检测、域名分流、IPv6/WebRTC 检查和命令行检测思路。
- [VPS叮 IP 检测](https://vpsding.com/ip/)：在线 IP 检测入口。
- [Sukka IP / IP.SKK.MOE](https://ip.skk.moe/)：网站分流与多出口测试入口。
- [BrowserLeaks](https://browserleaks.com/)：浏览器网络与隐私泄露检测。

本仓库为独立整理的工具导航文档，与上述项目及网站没有隶属或官方合作关系。引用其功能介绍时，请以原项目最新文档为准。

---

## 免责声明

- 本项目仅用于网络连接诊断、代理规则验证和 IP 信息查询。
- 本项目不保证任何检测网站的数据完整性、准确性或实时性。
- 请勿将检测结果作为购买 IP、判断账号安全或评估平台封禁风险的唯一依据。
- 使用第三方检测服务时，请留意其隐私政策、日志保留规则及服务条款。
- 本文所列网站由第三方运营，其可用性、功能、免费额度和隐私政策可能随时变化。

---

## 更新记录

- 初版：整理 12 个常用在线检测入口，按“IP 质量与纯净度检测”和“分流检测工具”两类归档。
- 更新：新增 ipdet、IPLeak、DNSLeakTest、Test IPv6、XProxy Proxy Leak Test、ProxyField WebRTC Test 等 6 个辅助检测入口；目前共整理 18 个入口。
