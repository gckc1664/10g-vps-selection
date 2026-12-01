# 10G带宽 VPS 怎么选：端口 10G 就等于能跑 10G 吗？持续吞吐、月流量、价格三道坎（附 Frantech 全套餐表与 5 家横向对比）

10Gbps 在 VPS 上一般指网卡协商速率，跟你的业务能不能持续跑 10Gbps 是两回事。共享端口下，厂商自己公布的持续吞吐多在 1–6 Gbps；X-ZoneServers 把“保证 24 小时满 10Gbps”的产品单独拎出来，报价 €659/月起。

价格跨度也大：Frantech 的 1Gbps 不计量套餐页面显示 $2.00/月，Cloudzy 的 2GB 档折后 $7.48/月，X-ZoneServers 的 10Gbps 共享端口 €9.99/月起，HypeHost 圣保罗的 32GB 档 R$479/月。这篇先把端口速率、持续吞吐、月流量额度三个指标拆开，再给 Frantech 当前页面的全部套餐，最后按场景说清楚哪些人该买 10G 端口、哪些人买 1Gbps 不计量更划算。

> **多数人实际该选的**
> 要的是流量不计量、不被超额账单追着跑，Frantech 的 Slice 512（512MB / 10GB SSD / 1Gbps 不计量）页面显示 $2.00/月、年付 $24，跑小站、代理、备份落地区够用。确实需要 10Gbps 端口，先看下面的三个指标，再对照竞品表。
>
> 👉 [查看 Frantech 当前套餐与价格](https://my.frantech.ca/aff.php?aff=7343)

## 端口速率、持续吞吐、月流量：三个常被混着说的指标

这三个数经常出现在同一张宣传图上，含义完全不同。端口速率是网卡协商出来的链路速度；持续吞吐是长时间跑下来实际能维持的带宽；月流量额度是一个月内允许搬运的数据总量。买错的原因，多半是把第一个当成了第二个。

**端口速率**。Cloudzy 的页面展示了一段命令输出：网卡 `Speed: 40000Mb/s`，`iperf3 -c ... -P 8 -t 10` 十秒传了 11.7 GBytes，折算 10.0 Gbits/sec。这是 40Gbps 主机上行、8 条并行流的条件下测出来的端口能力，不是单条连接的成绩。

**持续吞吐**。X-ZoneServers 在每档套餐上直接标了估计值：Starter（€9.99）约 1–2 Gbps，Basic（€18.99）2–3 Gbps，Standard（€34.99）3–4 Gbps，Pro（€59.99）4–5 Gbps，Business 和 Enterprise（€89.99 / €139.99）5–6 Gbps。页面上写得很直白：每个套餐都接 10Gbps 端口，短时突发可以用满；持续传输取决于套餐档位。同一页还说，要保证全天满 10Gbps，得换独立服务器。

**月流量额度**。这一项花样最多。Cloudzy 的入门档含 1TB，最高 16TB，超出按量计费不封停；HypeHost 的基础档是 10TB IN + 10TB OUT，进出方向分开计量，**不合并成一个 10TB**，超出按 TB 加购，从 R$10/TB 递减到 R$5/TB；X-ZoneServers、1DED、Cloudfanatic 和 Frantech 都是不计量，没有月度计数器，也没有超量账单。

还有两个细节值得记住。单条 TCP 流通常跑不满 10Gbps，Cloudzy 的 FAQ 里自己写了这一点，WAN 上要靠多连接、分片客户端并行才能吃满带宽。另外 40Gbps 主机上行是全双工的，进出共用同一条管道，两个方向都能突发到 10Gbps。

## Frantech 全部套餐：1Gbps 不计量，$2 起

Frantech 的消费品牌是 BuyVM，产品线里没有 10Gbps 端口，全部是 1Gbps 不计量。这套配置对不需要 10G 端口、但受不了流量超额账单的人更对路。下表价格按页面显示口径记录，实际以下单结算页为准。

| 套餐 | CPU · 内存 | 硬盘 | 价格与周期 | 下单 |
| --- | --- | --- | --- | --- |
| Slice 512 | 1 核 Fair Share · 512MB | 10GB SSD | $2.00/月，年付 $24 | [开通 Slice 512](https://my.frantech.ca/aff.php?aff=7343) |
| Slice 1024 | 1 核 Fair Share · 1GB | 20GB SSD | $3.50/月 | [开通 Slice 1024](https://my.frantech.ca/aff.php?aff=7343) |
| Slice 2048 | 1 核 Fair Share · 2GB | 40GB SSD | $7.00/月 | [开通 Slice 2048](https://my.frantech.ca/aff.php?aff=7343) |
| Slice 4096 | 1 核独享 · 4GB | 80GB SSD | $15.00/月，年付 $180 | [开通 Slice 4096](https://my.frantech.ca/aff.php?aff=7343) |
| High-Vol 8GB | 2 核独享 · 8GB | 160GB SSD | $30.00/月 | [开通 High-Vol 8GB](https://my.frantech.ca/aff.php?aff=7343) |
| High-Vol 12GB | 3 核独享 · 12GB | 240GB SSD | $45.00/月 | [开通 High-Vol 12GB](https://my.frantech.ca/aff.php?aff=7343) |
| High-Vol 16GB | 4 核独享 · 16GB | 320GB SSD | $60.00/月 | [开通 High-Vol 16GB](https://my.frantech.ca/aff.php?aff=7343) |

前四档的 CPU 是 Fair Share（共享核心），Slice 4096 起才给独享核心——这是选型时容易划错的一条线。跑静态站、WireGuard 节点、小流量 API，Slice 512 或 1024 就够；一旦要压测、编译、跑数据库，共享核心会成为比网络更早撞上的天花板。

👉 [以 $2.00/月开通 Slice 512](https://my.frantech.ca/aff.php?aff=7343)

**附加项和次要参数**

| 项目 | 页面显示 | 说明 |
| --- | --- | --- |
| DDoS 过滤 | $3.00/月/IP | 按受保护 IP 计费，不是按服务器 |
| Block Storage | $1.25/月/256GB | 同机房内可挂载、迁移，不重装 |
| 自动备份 | 基础价 10%，512MB / 1GB 实例 $0.50/月 | 可选附加 |
| 虚拟化 | KVM | 100+ OS 模板，SolusVM 兼容 API |
| 网络功能 | IPv6、failover / floating IP、Anycast、rDNS | 控制面板自助配置 |

机房方面，公开测评资料列出的地区是卢森堡和美国两地，具体落点以下单页可选列表为准。支持渠道是 24/7 工单，多数付费档另有在线聊天；官方页面没有公布响应时长承诺。

## 谁该买 Frantech，谁该绕开

适合的人群很具体：做代理或 VPN 集中器的（每个用户的流量过两遍，不计量比大额度省心）、备份落地区（restic、borg、rsync 长期推数据）、自建同步（Nextcloud、Syncthing 的照片备份会突然拉走几百 GB）、预算卡在每月几美元的小站站长。DDoS 过滤按 IP 收 $3，公开服务加一个也不心疼。

不适合的同样具体：要 10Gbps 端口的，全线 1Gbps 满足不了；用户分散在三大洲、需要就近接入的，两个地区覆盖不过来；要电话支持、要托管运维、要合规资质的，这不是它的产品形态。

👉 [对比 Frantech 各档配置再决定](https://my.frantech.ca/aff.php?aff=7343)

## 5 家 10Gbps 厂商横向对比

如果 1Gbps 确实不够，下面这些是页面上能查到实数的一批。全部为厂商自述口径，没有第三方复测。

| 厂商 | 机房 | 页面显示起价 | 流量政策 | 持续吞吐口径 |
| --- | --- | --- | --- | --- |
| Cloudzy | 13 个（美、欧、中东、亚太） | 2GB 档 $7.48/月（原价 $14.95，标 50% 折扣） | 1–16TB 月度额度，超出按量计费不封停 | 自述 sustained 10 Gbps，主机上行 40Gbps |
| X-ZoneServers | 7 个（法兰克福、阿姆斯特丹、维也纳、华沙、布加勒斯特、索菲亚、阿什本） | €9.99/月（布加勒斯特价） | 不计量 | 按档位 1–2 至 5–6 Gbps |
| Cloudfanatic | 芝加哥 1 个 | 页面列出的 16GB 档 $42.00/月 | 不计量（fair share） | 10Gbit/s 端口，未公布持续值 |
| 1DED | 伊斯坦布尔 1 个 | $4.34/月（1GB，仅 Linux） | 不计量 | 10Gbit/s 端口，未公布持续值 |
| HypeHost | 圣保罗 1 个 | 页面列出的 32GB 档 R$479/月 | 10–400TB 额度，IN/OUT 分开计量 | 额度内不限速 |

几个容易踩的点。Cloudzy 页面显示的 $7.48 是 50% 折扣价，原价 $14.95，续费按什么口径要自己确认；它的 13 个机房是按页面列出的机房代码数的，摘要区写的“12”与正文不一致。X-ZoneServers 的 €9.99 只是布加勒斯特价，其余 6 个机房加收 location fee，结算页才显示最终数字。Cloudfanatic 只做芝加哥一个点，主打的是单一机房深度优化。1DED 只收 USDT/TRX 充值，Windows 镜像是 2022/2025 评估版，得自备授权。HypeHost 的 AntiDDoS 是反应式的，检测到攻击才开始清洗，攻击识别期间服务可能受影响。

## 按场景选档的几条硬规则

**单流传大文件**。先别急着加钱换档，把 BBR 开上、把传输拆成多连接，比换套餐见效快。Cloudzy 自己承认单流到不了线速，这条对任何厂商都成立。

**CDN 源站、ffmpeg 转码、备份落地**。这类负载是持续性的，Cloudzy 建议从 8GB 档起（$26.48/月），理由是流量池更大、网络优先级更高。按 X-ZoneServers 的估计，€34.99 的 Standard 档对应约 3–4 Gbps 持续吞吐，属于同一量级。

**只要便宜能跑**。1DED 的 Cloud-1 每月 $4.34，是这一批里门槛最低的 10Gbps 端口，代价是只在伊斯坦布尔、只支持 Linux、按小时计费取消退未用小时但扣手续费。

**需要 Windows**。1DED 得从 Cloud-3（4GB，$10.63/月）起，Cloud-1 和 Cloud-2 只给 Linux。Cloudfanatic 的 Windows Server 2019/2022 是全档支持。

**要真·24 小时 10Gbps**。共享端口 VPS 全都不合适，X-ZoneServers 自己也是这么说的，指向 €659/月起的独立服务器。

## 常见问题

**单条 TCP 连接能跑满 10Gbps 吗？**
通常不能。Cloudzy 的 FAQ 写明单流达不到线速，要靠多连接、分片客户端并行。买之前先想清楚业务是单流还是多流。

**共享 10Gbps 端口会被限速吗？**
不是硬性限速，是按档位分配。X-ZoneServers 公布 1–2 到 5–6 Gbps 的持续估计，短时突发可以用满端口。Cloudzy 的说法是更大套餐获得更高网络优先级，但没给具体数值。两家的数字都是自述，没有第三方复测。

**unmetered 和“大流量包”差在哪？**
unmetered 没有月度计数器，也没有超量账单，X-ZoneServers、1DED、Cloudfanatic、Frantech 都是这个模式。HypeHost 是买额度：10TB 到 400TB 可选，且 10TB 指的是 10TB IN + 10TB OUT，两个方向分别计数，不是合计 10TB。同样写“10TB”，实际可用量差一倍。

**月付还是年付？**
Frantech 的 Slice 512 月付 $2.00、年付 $24，折算下来一样，年付只是省事。Cloudzy 页面显示的是折扣价，续费价要单独确认。HypeHost 年付最高 30% 折扣，另赠 15% 流量，买得越久单价越低。

**退款怎么算？**
Cloudzy 14 天无理由退款，Cloudfanatic 7 天无风险试用，1DED 取消后未使用小时退回钱包余额但扣小额手续费。Frantech 的公开页面上没有写明退款条款，下单前在结算页或工单里确认清楚再付。

## 最后给一张对照表

- 只要流量不计量、跑小站或代理 → Frantech Slice 512，$2.00/月
- 要 2GB 内存跑正经服务 → Frantech Slice 2048 $7.00/月，或 Cloudzy 2GB $7.48/月（带 14 天退款）
- 要独享 CPU → Frantech Slice 4096 $15.00/月起
- 要 10Gbps 端口加大流量池 → Cloudzy 8GB 档 $26.48/月
- 要不计量加欧洲多机房 → X-ZoneServers €9.99 起，注意 location fee
- 要全天候满速 10Gbps → 共享端口都不用看，直接上独服

下单前确认三件事：机房离你的用户多远、流量额度是合计还是分方向算、续费价和退款窗口各是什么。这三项在宣传页上往往写得最含糊，在结算页上却最清楚。

👉 [查看 Frantech 套餐并下单](https://my.frantech.ca/aff.php?aff=7343)
