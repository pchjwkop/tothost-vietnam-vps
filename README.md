# tothost怎么样：$3/月的越南原生IP值不值得买？K11、K Lite、M11怎么选，性能实测、线路、解锁和退款一次说清（附全套餐价格表）

TOTHOST 是越南本土的 VPS 商家，机房在河内，KVM 的 TOT K 系列月付 $3.00 起，卖得最多的 TOT K11 是 $3.56/月：1 核、1GB 内存、20GB 硬盘、100Mbps 不限流量，带 1 个越南原生 IPv4 和 1 个 IPv6。它值钱的地方就是越南原生 IP 和这个价格，性能、中国线路、退款条款这三样不要抱期待，下面逐项说。

> **快速选择**：只要一个最便宜的越南原生 IP，选 TOT K Lite（$3.00/月）；要能跑常规 Linux 服务的 1 核 1GB 起点，选 TOT K11（$3.56/月）；要 VMware 虚拟化和 150Mbps 带宽，看 TOT M11（$5.80/月）。三档都是 1 个 IPv4 + 1 个 IPv6、不限流量。👉 [查看 TOT K 系列当前价格和库存](https://billing.tothost.vn/store/vps-ssd-k-plans?aff=501)

## TOTHOST 套餐和价格：K 系列 12 个规格，M 系列 9 个

官网 K 系列 store 页面目前挂着 12 个规格，从 0.5 核 512MB 到 8 核 16GB；M 系列是 VMware，起价 $5.80。两个系列都是不限流量、1 个 IPv4 + 1 个 IPv6，区别在虚拟化方式、带宽和可选线路。

**TOT K 系列（KVM）**

| 套餐 | 配置（vCPU / 内存 / 硬盘 / 带宽） | 月付价 | 购买 |
| --- | --- | --- | --- |
| TOT K Lite | 1 / 512MB / 8GB SSD / 100Mbps | $3.00 | [ 购买 K Lite](https://billing.tothost.vn/store/vps-ssd-k-plans/k-lite?aff=501) |
| TOT K11 | 1 / 1GB / 20GB SSD / 100Mbps | $3.56 | [ 购买 K11](https://billing.tothost.vn/store/vps-ssd-k-plans/k-11?aff=501) |
| TOT K12 | 1 / 2GB / 20GB SSD / 100Mbps | $4.92 | [ 购买 K12](https://billing.tothost.vn/store/vps-ssd-k-plans/k-12?aff=501) |
| TOT K22F | 2 / 2GB / 20GB SSD / 100Mbps | $6.40 | [ 查看 K22F](https://billing.tothost.vn/store/vps-ssd-k-plans?aff=501) |
| TOT K22 | 2 / 2GB / 40GB SSD / 100Mbps | $7.20 | [ 购买 K22](https://billing.tothost.vn/store/vps-ssd-k-plans/k-22?aff=501) |
| TOT K24F | 2 / 4GB / 20GB SSD / 100Mbps | $7.48 | [ 查看 K24F](https://billing.tothost.vn/store/vps-ssd-k-plans?aff=501) |
| TOT K24 | 2 / 4GB / 40GB SSD / 100Mbps | $8.28 | [ 查看 K24](https://billing.tothost.vn/store/vps-ssd-k-plans?aff=501) |
| TOT K44 | 4 / 4GB / 60GB SSD / 100Mbps | $12.00 | [ 购买 K44](https://billing.tothost.vn/store/vps-ssd-k-plans/k-44?aff=501) |
| TOT K48 | 4 / 8GB / 80GB SSD-NVMe / 100Mbps | $16.56 | [ 查看 K48](https://billing.tothost.vn/store/vps-ssd-k-plans?aff=501) |
| TOT K68 | 6 / 8GB / 80GB SSD-NVMe / 100Mbps | 以结账页为准 | [ 查看 K68](https://billing.tothost.vn/store/vps-ssd-k-plans?aff=501) |
| TOT K612 | 6 / 12GB / 120GB SSD-NVMe / 100Mbps | 以结账页为准 | [ 查看 K612](https://billing.tothost.vn/store/vps-ssd-k-plans?aff=501) |
| TOT K816 | 8 / 16GB / 120GB SSD-NVMe / 100Mbps | 以结账页为准 | [ 查看 K816](https://billing.tothost.vn/store/vps-ssd-k-plans?aff=501) |

K 系列全部是 KVM、100Mbps 共享带宽、Linux 系统，K22 及以上可选 Windows（需额外授权费）。页面上标了库存的几档：K Lite 37 台、K11 34 台、K12 30 台、K22 35 台、K48 剩 5 台、K68 10 台、K612 9 台、K816 5 台；K22F、K24F、K24 没有显示可用数量，下单前自己确认。

**TOT M 系列（VMware）**

| 套餐 | 配置（vCPU / 内存 / 硬盘 / 带宽） | 月付价 | 购买 |
| --- | --- | --- | --- |
| TOT M11 | 1 / 1GB / 20GB SSD / 150Mbps | $5.80 | [ 购买 M11](https://billing.tothost.vn/store/vps-vmware-m-plans/m-11?aff=501) |
| TOT M12 | 1 / 2GB / 20GB SSD / 150Mbps | $7.80 | [ 购买 M12](https://billing.tothost.vn/store/vps-vmware-m-plans/m-12?aff=501) |
| TOT M22 | 2 / 2GB / 40GB SSD / 150Mbps | $13.00 | [ 购买 M22](https://billing.tothost.vn/store/vps-vmware-m-plans/m-22?aff=501) |
| TOT M24 | 2 / 4GB / 40GB SSD / 150Mbps | $16.60 | [ 查看 M24](https://billing.tothost.vn/store/vps-vmware-m-plans?aff=501) |
| TOT M36 | 3 / 6GB / 60GB SSD / 150Mbps | $24.20 | [ 查看 M36](https://billing.tothost.vn/store/vps-vmware-m-plans?aff=501) |
| TOT M44 | 4 / 4GB / 60GB SSD / 150Mbps | $22.20 | [ 购买 M44](https://billing.tothost.vn/store/vps-vmware-m-plans/m-44?aff=501) |
| TOT M46 | 4 / 6GB / 80GB SSD / 150Mbps | $26.60 | [ 查看 M46](https://billing.tothost.vn/store/vps-vmware-m-plans?aff=501) |
| TOT M68 | 6 / 8GB / 100GB SSD / 150Mbps | $33.40 | [ 查看 M68](https://billing.tothost.vn/store/vps-vmware-m-plans?aff=501) |
| TOT M610 | 6 / 10GB / 120GB SSD / 150Mbps | $37.00 | [ 查看 M610](https://billing.tothost.vn/store/vps-vmware-m-plans?aff=501) |

M 系列只有 VNPT 线路，不能选 CMC；带宽统一 150Mbps，比同档 K 系列高。多数人买 M 系列就是买 M11，再往上加钱之前先想清楚自己是不是真的需要 VMware。👉 [查看 TOT M11 的 VMware 套餐详情](https://billing.tothost.vn/store/vps-vmware-m-plans/m-11?aff=501)

以上月付价来自官网 store 页面与公开价格整理的对照，官网随时可能调整，下单时以结账页为准。

**更大的机器**：GT 系列（Global Traffic）走独享带宽和双 ISP IPv4，官方 2026 年 3 月 25 日的调价公告列出四个规格：GT-A（2 核 4GB / 40GB / 250Mbps 独享，最多 3 个双 ISP IPv4）$23.68/月含 VAT，GT-B $42.16，GT-C $90.56，GT-D $187.36。G2 页面上 GT 的起价还写着 $18.40，和官方公告对不上，以购物车为准。VDC 是虚拟数据中心产品，公开价格从 $25.80/月（5 核 10GB / 100GB / 200Mbps）到 $249.48/月（60 核 80GB / 800GB），个人用户基本用不到。

## 优惠码和续费：Hi5TOT 省的只是前两个账单周期

K 系列和 M 系列的默认套餐价格在 2026 年 4 月 1 日那次调价中没有变，官方只调整了升级资源（加 CPU、加内存、加硬盘）的单价和 GT 系列，所以旧文章里的套餐价如果和上面对得上，基本还是有效的。

新用户优惠码 `Hi5TOT` 在 2026 年 4 月的测评里还出现过，规则是 K/M 系列和 VDC 产品前两个账单周期 75 折；`Hi10TOT` 给 GT 和 Duo 系列，前两个账单周期 9 折。年付本身有 10% 折扣、半年付 5%，可以叠在优惠码上。

这里有个容易误解的地方：优惠码不是永久折扣。K11 的标准年付价是 $38.45（年付 10% 折扣已含），这个数字也是第二年续费要付的钱。所谓“首年省 35%”，是把前两个账单周期的 75 折和年付 9 折乘在一起算出来的宣传口径，年付订单里“前两个账单周期”到底怎么切分，公开资料没有写明白。结账页显示减多少就是多少，不要自己按计算器精确到分。

`Hi5TOT` 是 2026 年 4 月确认存在的码，到 12 月是否还在跑，没有官方页面可以佐证。结账时在 Promo Code 里输入，点 Validate Code，能减就是还能用，减不了就按原价买。👉 [在结账页试试 Hi5TOT 开通 TOT K11](https://billing.tothost.vn/store/vps-ssd-k-plans/k-11?aff=501)

## 性能：$3 的机器能跑什么，不能跑什么

2026 年 4 月 23 日有一份针对 TOT D11 的完整实测，配置是 1 vCPU / 1GB / 20GB / 200Mbps，VMware，$9/月。数据：sysbench 单核 871 分，内存单线程读 12463 MB/s、写 6932 MB/s，fio 4K 随机读 2.05 MB/s（513 IOPS）、写 2.07 MB/s（519 IOPS），dd 4K 块写 4.5 MB/s、读 4.2 MB/s。

测这台机器的人给的原话是“石头盘+E5超售机”，“真的别想拿来跑任何高负载应用”。4K 随机读写五百多 IOPS，放在 2026 年属于很差的水平，装个面板都嫌慢。

这是 D11 一台机器的数据，K/M 系列没有同级别的公开实测。但硬件平台都是 Xeon E5 v4，K 系列还是更便宜的 KVM，没有理由期待它能跑得动高并发数据库或视频转码。轻量代理、单个静态站、爬虫落地、测试环境这些用途没问题，跑 WordPress 加几个插件也撑得住，再重就不合适了。

## 线路：越南直连，没有 CN2 优化

TOTHOST 没有 CN2 GIA、9929、IPLC 这类中国优化线路，它卖的是越南本地 ISP 的普通国际出口。

有测评描述回程路由是 AS135905（TOTHOST 自有）→ AS45899（VNPT）→ 香港 → 内地三大运营商骨干，内地延迟普遍在 250-350ms 区间。这个数字会随地区和运营商浮动，但方向可以参考：它不是给中国用户优化过的机器，别按 CN2 机器的延迟预期去买。

另一篇 2026 年 2 月的文章写“上海电信平均 65ms、经 CN2 优化路由”，和上面的路由对不上，而且那篇文章里的胡志明市机房、SolusVM 面板、全系 NVMe 等说法也和官网不符，不建议采信。

能确认的是线路选择逻辑：VNPT 对国内电信、联通相对友好，CMC 更适合移动网络用户；KVM 套餐可以选 CMC 或 VNPT，VMware 只有 VNPT。买之前拿测试 IP 自己 ping 一下最稳：VNPT 线路 103.197.185.252，CMC 线路 103.70.115.252。官网还有 Looking Glass 测试页，可以看具体路由。

## 原生 IP 能解锁什么，不能解锁什么

同一次 4 月 23 日晚上的实测（D11，IPv4）：Netflix 越南区、TikTok 越南区、ChatGPT 越南区、Prime Video 越南区、Steam 商店、DAZN 越南区都能用；Disney+ 不支持，Gemini 不行，YouTube 区域检测失败，Spotify 注册不行，Google Play 商店被识别成中国区，Sora 不行。

IP 库这边，信任得分 100，VPN、代理、欺诈、滥用四项得分都是 0，但 ASN 滥用得分 0.0301 被标为 High；Cloudflare 统计这个 IP 的流量里真人 21%、机器人 78%；304 项 DNS 黑名单检查中了 12 项。

原生 IP 不等于全解锁，也不等于干净 IP。能过 Netflix 和 TikTok 的越南区，不代表 Disney+、Spotify 注册这些也能过。做 TikTok 或电商账号，先买最小的套餐测你要的具体服务，别一次上年付。

## 三个下单前要知道的坑

1. **不限流量，但端口是 fair-shared。** 服务条款写明，一天内连续或累计 6 小时跑满套餐最大带宽，可能被判定为带宽滥用；资源滥用可能导致服务暂停至少 2 天，严重的直接终止。要 7×24 跑满带宽，买它的独享带宽产品，别用共享口硬扛。
2. **退款按产品线不同，K 系列页面直接写了不退款。** 官网 K 系列 store 页面上有一行越南语“Không hoàn tiền”，意思是不退款。另有 GitHub 整理说“7 天内可退，VDC 除外”，G2 上 2023 年的用户评价说“没看到明显的退款保证”。三个说法里官网页面最可信，下单前把服务条款翻一遍，别默认能退。
3. **优惠码只在前两个账单周期有效。** 第一张账单便宜，第三张账单就恢复原价，续费预算按原价做。

## 谁适合买，谁不适合

适合：需要越南原生 IPv4 做 TikTok、Zalo 或东南亚本地服务测试的人；预算 $3-6/月、能接受 E5 平台和普通 SSD 性能的人；轻量代理、单站点、爬虫落地、开发测试环境；需要支付宝付款的人（支持 PayPal、支付宝、信用卡、USDT）。

不适合：要高并发数据库、视频转码、重负载业务；要 CN2 GIA、9929、IPLC 级别的中国优化；要明确的 SLA 和简单的退款流程；要跑正经 Windows 生产环境（部分套餐支持，但授权要另外付费）。

同样预算、只想要亚洲低延迟建站、不在乎越南 IP，新加坡或日本机房的选择更稳，但拿不到越南本地 ISP 的原生地址。

## 常见问题

**TOTHOST 怎么样，值得买吗？**
看你要什么。要越南原生 IP 且预算压得低，$3 的 K Lite 和 $3.56 的 K11 是合理选择；要性能、中国优化或退款保障，它不是。

**TOTHOST 能解锁 Netflix 吗？**
2026 年 4 月的 D11 实测可以看越南区 Netflix、TikTok、Prime Video，Disney+ 和 YouTube 区域检测不行。K/M 系列没有逐项实测，不同 IP 结果可能不同。

**有中国优化线路吗？**
没有 CN2 GIA 这个级别。KVM 可选 VNPT 或 CMC，VMware 只有 VNPT。延迟和路由自己 ping 测试 IP 确认。

**能退款吗？**
K 系列页面写不退款，其他产品线条款不同。下单前查服务条款。

**Hi5TOT 怎么用？**
结账页 Promo Code 输入 Hi5TOT，点 Validate Code。前两个账单周期 75 折，之后恢复原价。

**K 和 M 怎么选？**
要便宜和 CMC 线路选 K；要 VMware 和 150Mbps 带宽选 M，但线路只有 VNPT。

**支持 Windows 吗？**
K22 及以上、M12 及以上的部分套餐支持，需要额外 Windows 授权费。

**流量真的不限吗？**
流量不计费，但端口是 fair-shared，长期跑满会触发滥用条款。

## 最后怎么选

- 只要越南原生 IP、预算压到最低：TOT K Lite，$3.00/月，512MB 内存够跑轻量代理。
- 要一个正常的 1 核 1GB Linux 起点：TOT K11，$3.56/月，也是库存最多的一档。
- 要 VMware 和 150Mbps：TOT M11，$5.80/月，线路只有 VNPT。
- 要双 ISP 家宽落地：D11，第三方测评提到 $9/月，官网当前价格和库存需要问客服确认。

下单前确认三件事：结账页显示的套餐价和计费周期、退款条款、Hi5TOT 是否生效。这三项都确认了再付款，比看十篇测评有用。👉 [以结账页当前价格开通 TOT K11](https://billing.tothost.vn/store/vps-ssd-k-plans/k-11?aff=501)
