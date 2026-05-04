# DMIT Traceroute 路由追踪完整指南：三网去回程怎么看？CN2 GIA 线路如何验证？附各节点测试 IP 与 Looking Glass 使用教程

买 VPS 之前，很多人会问一句话："这家的路由怎么样？"

然后就没有然后了。大多数人其实不知道怎么看路由，买了机器也不会验证，要么全靠商家一面之词，要么就是看别人发的截图信将疑。

DMIT traceroute 这个话题搜索量不小，说明想搞清楚这件事的人很多。这篇文章就把这件事从头说清楚——什么是路由追踪、怎么做、DMIT 各个节点的回程去程各是什么线路、怎么用官方工具验证、以及看完数据之后怎么选套餐。

---

## Traceroute 是什么：买 VPS 前必须会的一张网络地图

**Traceroute（路由追踪）**是一个网络诊断工具，用来显示数据包从你的设备到达目标服务器所经过的每一个中间节点（路由器），以及每跳的延迟时间。

说人话就是：你发出去的数据包，从家里的路由器出发，经过运营商骨干网、海底光缆、目标机房……它走的每一步都会被记录下来，包括经过了哪些 IP、每一跳花了多少毫秒。

对买 VPS 的人来说，traceroute 最重要的用途有三个：

- **验证商家宣传的线路是否属实**（比如 CN2 GIA，路由里必须出现 59.43 开头的 IP，否则就是忽悠）
- **定位晚高峰卡顿的真实原因**（丢包在哪一跳，问题出在哪段）
- **对比不同节点的路由质量**，选出最适合自己的套餐

DMIT traceroute 测试是判断这家服务商线路质量最直接的方法。

---

## 怎么做 DMIT 路由追踪：三种方法任选

### 方法一：用 DMIT 官方 Looking Glass（最简单）

DMIT 提供了官方 Looking Glass 工具，不需要你有 VPS，打开浏览器就能用：

👉 **[访问 DMIT 官方 Looking Glass：lg.dmit.sh](https://www.dmit.io/aff.php?aff=18446)**

各节点对应链接：

| 节点 | 线路类型 | Looking Glass 地址 |
|------|----------|-------------------|
| 洛杉矶 Premium | CN2 GIA | lg.dmit.sh/?server=lax-pro |
| 洛杉矶 Premium Secure | CN2 GIA + CFMT 高防 | lg.dmit.sh/?server=4 |
| 洛杉矶 Eyeball | CMIN2 | lg.dmit.sh/?server=lax-eb |
| 洛杉矶 Tier 1 | 普通国际线路 | lg.dmit.sh/?server=lax-t1 |
| 香港 Premium | CN2 GIA + AS9929 | lg.dmit.sh/?server=5 |
| 香港 Eyeball | CMI 直连 | lg.dmit.sh/?server=6 |
| 香港 Tier 1 | 国际线路 | lg.dmit.sh/?server=7 |
| 东京 Premium | CN2 GIA + AS9929 + CMI | lg.dmit.sh/?server=tyo-pro |

操作步骤：

1. 打开上方对应节点的 Looking Glass 链接
2. 在输入框里填入你的国内 IP 或目标 IP（比如电信测试 IP `114.114.114.114`）
3. 选择 `Traceroute` 或 `MTR`
4. 点击执行，等待结果输出

这是从 DMIT 服务器**出发**打向国内的路由，也就是**回程路由**。对国内用户来说，回程是最重要的——数据下载走的就是这条路。

---

### 方法二：在 VPS 内执行命令（适合已购买用户）

如果你已经有 DMIT 的机器，直接 SSH 进去跑命令：

**Linux / macOS 格式：**
bash
traceroute -q 1 -n 目标IP


**更推荐用 Best Trace 脚本，带 AS 归属分析：**
bash
curl https://raw.githubusercontent.com/zhucaidan/btrace/main/btrace.sh | bash


这个脚本会自动对电信、联通、移动三网的主要节点同时做路由追踪，输出带 AS 号和归属地的完整结果，比裸 traceroute 直观得多。

---

### 方法三：用在线工具做去程测试

去程测试是从**国内出发**打向 DMIT 服务器，用这些工具：

- **itdog.cn/traceroute**：国内多地节点，支持电信、联通、移动分别测试
- **ipip.net/traceroute**：老牌工具，节点覆盖广

DMIT 各节点测试 IP：

| 节点 | 线路 | 测试 IP |
|------|------|---------|
| LAX.Pro（洛杉矶 CN2 GIA） | 三网回程 CN2 GIA | 154.17.2.2 |
| LAX.Pro.MALIBU | CN2 GIA | 154.17.30.96 |
| LAX.EB（洛杉矶 CMIN2） | 三网回程 CMIN2 | 154.17.229.24 |
| LAX.T1（洛杉矶 Tier 1） | 普通国际 | 174.136.204.135 |
| HKG.Pro（香港 CN2 GIA） | CN2 GIA + AS9929 | 154.3.32.3 |
| TYO.Pro（东京 CN2 GIA） | CN2 GIA + AS9929 + CMI | 193.41.248.195 |

---

## 如何读懂 DMIT Traceroute 的输出结果

拿到数据不会看，等于白测。这里直接说关键点。

### 识别 CN2 GIA 的方法

路由里出现以下特征，说明走的是 CN2 GIA（AS4809）线路：

- IP 以 **59.43** 开头，比如 `59.43.182.78`、`59.43.187.69`
- AS 号显示 **AS4809**（中国电信 CN2 专用 AS）

相比之下，普通 163 骨干网的 IP 以 **202.97** 开头，AS 号是 AS4134。如果你测了 DMIT 的 Pro 系列，路由里出现了大量 202.97，那商家的宣传可能有水分。

### 识别 CMIN2 线路

CMIN2 是移动 CMI 国际出口，路由里会出现：

- CMI 相关节点（AS58453）
- 回程进入国内后走移动骨干网 AS9808/AS56048

### 一条正常的 DMIT LAX.Pro 回程路由长什么样


1  193.41.248.72   (DMIT 洛杉矶节点)
2  193.41.248.130  (DMIT 内网)
3  59.43.184.157   126ms  ← 进入 CN2 GIA（AS4809）
4  59.43.187.69    127ms
5  59.43.130.213   133ms
6  101.95.88.214   130ms  ← 到达上海电信
7  ... 目标节点


第 3 跳出现 59.43 开头的 IP，说明已经进入 CN2 GIA 管道。从这里开始到国内的这段路，走的是中国电信顶级专用通道，不和普通用户共享，所以晚高峰不容易堵。

---

## DMIT 各线路路由表现实测总结

根据多位测评者的实测数据（来源：VPSDeck、主机探长等测评站），DMIT 各系列路由表现如下：

**LAX.Pro（洛杉矶 CN2 GIA）：**

电信去程走 CN2（AS4134+AS4809），联通去程走 AS4837，移动去程走香港 CMI。三网回程全部走 CN2 GIA（AS4809），晚高峰延迟稳定，三网平均 150-180ms。丢包率在测评中普遍显示为 0%，这是很多廉价线路做不到的。

**LAX.EB（洛杉矶 CMIN2）：**

电信联通去程走 CN2，移动去程走 CMIN2，三网回程全部走 CMIN2 线路。性价比比 Pro 高，适合联通和移动用户，价格低不少，流量也更充裕。使用优惠码 `LAX-EB-LAUNCH-NON-MONTHLY-RECURRING-20OFF` 季付及以上可享 8 折循环折扣。

**HKG.Pro（香港 CN2 GIA）：**

电信 CN2 GIA + 联通 AS9929 精品线路 + 移动 CMI，三网全优化。香港机房物理距离近，延迟通常只有 20-50ms，是延迟最低的选择。缺点是库存经常告罄，抢购体验需要耐心。

**TYO.Pro（东京 CN2 GIA）：**

实测电信平均 64ms、联通 52ms、移动 54ms，接近香港 GIA 水平但价格便宜不少。三网回程走 CN2 GIA（CTGnet），适合对日本 IP 有需求、同时又要求国内访问速度的用户。

---

## DMIT 套餐全览与价格对比

👉 [查看 DMIT 所有套餐与当前优惠](https://www.dmit.io/aff.php?aff=18446)

### 洛杉矶 Premium 系列（LAX.Pro）—— 三网 CN2 GIA 回程

| 套餐 | CPU | 内存 | 硬盘 | 流量/带宽 | 价格 | 购买 |
|------|-----|------|------|-----------|------|------|
| LAX.Pro.WEE | 1核 | 1G | 20G | 500G/月@500Mbps | $36.9/年 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=183) |
| LAX.Pro.MALIBU | 1核 | 1G | 20G | 1T/月@1Gbps | $49.9/年 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=186) |
| LAX.Pro.PalmSpring | 2核 | 2G | 40G | 2T/月@2Gbps | $100/年 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=184) |

### 洛杉矶 Eyeball 系列（LAX.EB）—— 三网 CMIN2 回程

优惠码：`LAX-EB-LAUNCH-NON-MONTHLY-RECURRING-20OFF`（季付及以上 8 折循环优惠）

| 套餐 | CPU | 内存 | 硬盘 | 流量/带宽 | 价格 | 购买 |
|------|-----|------|------|-----------|------|------|
| EB.TINY | 1核 | 2G | 20G | 1.2T/月@2Gbps | $28.88/季 | [ 领取 EB 系列优惠价](https://www.dmit.io/aff.php?aff=18446&pid=167) |
| EB.Pocket | 1核 | 2G | 40G | 2T/月@4Gbps | $14.9/月 | [ 领取 EB 系列优惠价](https://www.dmit.io/aff.php?aff=18446&pid=165) |
| EB.STARTER | 2核 | 2G | 40G | 4.5T/月@10Gbps | $29.9/月 | [ 领取 EB 系列优惠价](https://www.dmit.io/aff.php?aff=18446&pid=163) |
| EB.MINI | 2核 | 2G | 80G | 8T/月@10Gbps | $58.8/月 | [ 领取 EB 系列优惠价](https://www.dmit.io/aff.php?aff=18446&pid=162) |

### 洛杉矶 Premium Secure 系列（LAX.sPro）—— CN2 GIA + CFMT 高防

适合建站防 DDoS，5Tbps+ DDoS 保护。

👉 [查看 LAX.sPro 套餐详情](https://www.dmit.io/aff.php?aff=18446)

### 香港 Premium 系列（HKG.Pro）—— CN2 GIA + AS9929 + CMI

| 套餐 | 线路 | 延迟参考 | 购买 |
|------|------|----------|------|
| HKG.Pro 各配置 | 电信 CN2 GIA / 联通 AS9929 / 移动 CMI | 20-50ms | [ 查看香港 Pro 套餐](https://www.dmit.io/aff.php?aff=18446) |

优惠码：`202510_HKG_TYO_PRO_20OFF_RECURRING`（香港/东京 Pro 系列，季付及以上 8 折循环）

### 香港 Tier 1（HKG.T1）—— 性价比最高的香港方案

优惠码：`HKG-T1-ANNUALLY-45OFF-RECUR`（年付 45% 循环折扣 + 规格升级：更多 vCPU、硬盘翻倍、内存+50%）

👉 [以最优价格购入香港 Tier 1](https://www.dmit.io/aff.php?aff=18446)

### 东京 Premium 系列（TYO.Pro）—— 亚洲低延迟首选

| 套餐 | CPU | 内存 | 硬盘 | 流量 | 价格 | 购买 |
|------|-----|------|------|------|------|------|
| TYO.Pro.STARTER | 1核 | 2G | 40G | 1T双向 | $39.9/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=195) |
| TYO.Pro.MINI | 2核 | 2G | 60G | 2T双向 | $79.9/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=196) |

### 圣何塞 Tier 1（SJC.T1）—— 20Gbps DDoS 防御 + 普通优化线路

优惠码：`SJC-Unmetered-Annually-30OFF`（无限流量年付方案 7 折）

👉 [查看圣何塞 T1 套餐](https://www.dmit.io/aff.php?aff=18446)

---

## 路由测试之外：DMIT 还有哪些值得说的

**硬件这块没话说。** 全系 AMD EPYC 处理器，实测单核性能大约是老 Intel Xeon E5 的 4-6 倍。磁盘 IO 实测平均在 839MB/s 左右，跑数据库完全够用。

**原生 IP 这个细节。** DMIT 官方不把流媒体解锁当卖点，但全系标配原生 IP，实际测试可以解锁 Netflix 美区、TikTok、Disney+。具体以实测为准，IP 封禁名单是动态变化的。

**换 IP 政策。** IP 被墙后每 15 天可以免费换一次，其他情况 5 美元一次。这个政策在同类商家里算宽松的。

**退款保证。** 购买后 3 天内没有滥用记录，可以全额退款。想先试试线路质量的用户，试错成本很低。

**支付方式。** 支持支付宝、微信、PayPal、信用卡、加密货币。国内用户没有支付障碍。

---

## 怎么选套餐：根据你的运营商和用途

选 DMIT 套餐，搞清楚三件事就够了：你用的是哪家运营商、你的主要用途是什么、预算是多少。

**电信用户**：优先 LAX.Pro 或 HKG.Pro。电信 CN2 GIA 双程的优势最大，延迟和稳定性都是顶级体验。

**联通用户**：LAX.EB 性价比更高。联通走 CMIN2 同样出色，用 `LAX-EB-LAUNCH-NON-MONTHLY-RECURRING-20OFF` 优惠码年付下来很划算。

**移动用户**：LAX.EB 或 HKG.EB 都行，移动走 CMI 线路，两个系列都有覆盖。

**建站防 DDoS**：LAX.sPro 或 SJC.T1，前者有 5Tbps+ Cloudflare 高防，后者有 20Gbps 防御 + 无限流量可选。

**延迟极致优先**：香港 HKG.Pro，20-50ms，亚洲地区最低。抢不到就考虑东京 TYO.Pro，延迟 50-64ms，价格比香港便宜。

**预算有限但想要 CN2 GIA**：LAX.Pro.WEE，$36.9 一年，入门 CN2 GIA 最低门槛。

👉 [对比所有套餐，选最适合你的方案](https://www.dmit.io/aff.php?aff=18446)

---

## 常见问题

**Q：DMIT traceroute 测试结果里没有 59.43 开头的 IP，是不是线路不对？**

A：不一定。59.43 是 CN2 GIA（AS4809）的标志性 IP 段，但有时候路由中某些节点会返回 `*`（超时不响应），这是正常现象，不代表没走 CN2。判断方法是看有没有 AS4809 的标注，或者整体延迟是否符合 CN2 GIA 的水平（电信到洛杉矶通常在 130-160ms）。

**Q：去程和回程路由有什么区别，哪个更重要？**

A：去程是从你家到 VPS 的路径，回程是从 VPS 到你家的路径。对于下载数据、访问网站这类操作，回程更重要。DMIT Pro 系列保证回程走 CN2 GIA，去程则根据运营商不同有所差异。

**Q：Looking Glass 测出来的是哪个方向的路由？**

A：DMIT 官方 Looking Glass（lg.dmit.sh）测试的是**从 DMIT 服务器出发**打向你指定 IP 的路由，也就是回程。如果你想测去程，需要在国内用 itdog.cn 或 ipip.net 这类工具，输入 DMIT 节点的测试 IP。

**Q：DMIT 的测试 IP 是固定的吗？**

A：DMIT 官方提供的测试 IP 相对稳定，LAX.Pro 系列测试 IP 是 154.17.2.2，LAX.EB 是 154.17.229.24，HKG.Pro 是 154.3.32.3，TYO.Pro 是 193.41.248.195。具体以官网为准，偶尔会随硬件升级更新。

**Q：买之前怎么判断线路适不适合我？**

A：用 itdog.cn 输入 DMIT 各节点的测试 IP，选你本地运营商的节点做 traceroute 测试。看去程经过了哪些节点、延迟多少。再对照本文的回程分析，基本可以判断买了之后的实际体验。DMIT 还提供 3 天退款保证，也可以直接买了测，不满意退款。

---

做路由测试这件事，本质上是把购买决策从"相信商家"变成"相信数据"。DMIT 愿意公开 Looking Glass 工具，说明对自己的线路有信心。数据摆在那里，测一遍，比翻一百篇评测都直接。

👉 [前往 DMIT 获取最佳套餐方案](https://www.dmit.io/aff.php?aff=18446)
