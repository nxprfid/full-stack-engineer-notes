---
title: Wi-Fi 无线网络笔记
---

# Wi-Fi

Wi-Fi 是基于 IEEE 802.11 系列标准的无线局域网（WLAN）技术，工作在 2.4 GHz / 5 GHz / 6 GHz 免许可频段，典型覆盖范围 10～100 m。相比 BLE、Zigbee 等低速率无线技术，Wi-Fi 的优势是**原生承载 IP、带宽高、可直接接入现有路由器**，代价是功耗和成本更高。

嵌入式领域最常见的形态是 **Wi-Fi + BLE 二合一 SoC**（如 ESP32、BK7231N、BK7258），Wi-Fi 负责上云，BLE 负责配网或近场控制。

相关笔记：

- [ESP-IDF 笔记中的 WiFi-STA 代码](../ESP-IDF/代码.md#wifi-sta)
- [BLE 笔记](../BLE/BLE.md)
- [Matter 笔记](../Matter/Matter.md)
- [涂鸦模组 SDK 开发笔记](../../Tuya_note/涂鸦智能模组SDK开发.md)
- [BK7258 笔记](../../Chips/Beken/BK7258.md)

---

## 1. 标准、频段与信道

### 1.1 802.11 标准演进

| 标准 | 代际名称 | 频段 | 关键技术 | 理论峰值速率 |
| --- | --- | --- | --- | --- |
| 802.11b | — | 2.4 GHz | DSSS / CCK | 11 Mbps |
| 802.11a | — | 5 GHz | OFDM | 54 Mbps |
| 802.11g | — | 2.4 GHz | OFDM | 54 Mbps |
| 802.11n | Wi-Fi 4 | 2.4 / 5 GHz | MIMO、40 MHz、短 GI | 600 Mbps（4×4） |
| 802.11ac | Wi-Fi 5 | 5 GHz | 80/160 MHz、下行 MU-MIMO、256-QAM | 6.9 Gbps（8×8） |
| 802.11ax | Wi-Fi 6 / 6E | 2.4 / 5 / 6 GHz | OFDMA、MU-MIMO、1024-QAM、TWT、BSS Coloring | 9.6 Gbps |
| 802.11be | Wi-Fi 7 | 2.4 / 5 / 6 GHz | 320 MHz、4096-QAM、MLO、Multi-RU | 46 Gbps |

要点：

- 物联网模组绝大多数是 **802.11b/g/n、1×1 天线、2.4 GHz、20 MHz 带宽**，理论 PHY 速率 72 Mbps 左右。
- Wi-Fi 6 对 IoT 真正有价值的是 **TWT（目标唤醒时间）** 和 **OFDMA**：前者省电，后者提升密集设备场景的效率。
- “Wi-Fi 4/5/6/7” 是 Wi-Fi Alliance 的营销代际名，芯片手册通常直接写 802.11ax / 802.11be。
- 11b 与 11g 不能同时高效工作：11b 设备会触发保护机制（RTS/CTS 或 CCK 回退），拖慢整个 AP。老设备多时，优先把 AP 设为 11g/n only。

### 1.2 三个频段对比

| 频段 | 频率范围 | 可用信道（中国） | 特点 | IoT 支持情况 |
| --- | --- | --- | --- | --- |
| 2.4 GHz | 2400～2483.5 MHz | 1～13 | 穿墙强、覆盖远、干扰多、只有 3 个互不重叠信道 | 几乎所有 Wi-Fi 模组 |
| 5 GHz | 5150～5850 MHz | 36～64、149～165 等 | 信道多、干扰少、带宽大、穿墙弱 | 多数 IoT 模组不支持 |
| 6 GHz | 5925～7125 MHz | 1～233 | Wi-Fi 6E/7 专用、干净、覆盖更短 | 极少 |

> 绝大多数配网失败的第一原因是：**手机连的是 5 GHz SSID，而设备只支持 2.4 GHz**。很多路由器会把 2.4G/5G 合并成同一个 SSID（Band Steering），配网时应临时拆开或关闭 5 GHz。

### 1.3 2.4 GHz 信道规划

- 信道中心频率：`f = 2412 + 5 × (ch - 1) MHz`，例如 ch1 = 2412 MHz、ch6 = 2437 MHz、ch11 = 2462 MHz。
- 每个信道带宽 20 MHz，但信道间隔只有 5 MHz，因此 **1/6/11 是唯一一组互不重叠的信道**。
- 国内可用 1～13；若路由器/设备国家码设置不当，可能扫描不到 12、13 信道。
- 2.4 GHz 不建议开 40 MHz：它会占掉大半个频段，干扰下反而更容易降速。
- 5 GHz 信道公式：`f = 5000 + 5 × ch MHz`；52～64、100～144 属于 DFS 信道，需要雷达检测，部分 IoT 芯片不支持。

选择信道的实用方法：用 Wi-Fi Analyzer 类 App 或 `iw dev wlan0 scan` 看周围 AP 分布，选最空闲的 1/6/11；不要选 2/3/4 这类“半重叠”信道。

### 1.4 网络架构与角色

| 概念 | 含义 |
| --- | --- |
| STA（Station） | 工作站/客户端，如手机、传感器节点 |
| AP（Access Point） | 接入点，提供 BSS 并桥接到有线网络 |
| BSS | 一个 AP 及其关联 STA 组成的基本服务集 |
| BSSID | AP 的 MAC 地址，BSS 的唯一标识 |
| SSID | 网络名称，最长 32 字节，可隐藏但并非安全手段 |
| ESS | 多个 BSS 使用同一 SSID 组成的扩展服务集，支持漫游 |
| IBSS / Ad-hoc | 无 AP 的点对点网络，实际很少用 |
| Mesh（802.11s） | 多 AP 自组网，家用 Mesh 路由多为厂商私有实现 |

漫游相关标准：

- **802.11k**：AP 向 STA 提供邻居报告，减少扫描时间。
- **802.11v**：BSS Transition Management，AP 可建议 STA 切换到更合适的 AP。
- **802.11r**：Fast BSS Transition（FT），省略完整四次握手，显著缩短切换时间；对语音、视频类设备重要。

### 1.5 工作模式

| 模式 | 说明 | 典型用途 |
| --- | --- | --- |
| STA | 作为客户端连接路由器 | 绝大多数联网设备 |
| AP / SoftAP | 自己开热点，其他设备接入 | AP 配网、本地直连控制 |
| AP + STA | 同时开热点并连接上级路由器 | 配网过渡、Wi-Fi 中继 |
| Monitor / Promiscuous | 监听空口所有帧 | 抓包、SmartConfig 配网 |
| WDS / Repeater | 无线桥接/中继 | 扩展覆盖 |

AP + STA 并发时，两个角色通常共用同一个射频和信道，**吞吐会明显下降**，且信道由 STA 侧决定；不要把它当成稳定的双链路方案。

---

## 2. 协议栈与帧结构

### 2.1 分层关系

```mermaid
flowchart TB
    A[应用层：HTTP / MQTT / CoAP / TLS] --> B[传输层：TCP / UDP]
    B --> C[网络层：IP / ICMP / DHCP / DNS / ARP]
    C --> D[数据链路层：802.11 MAC + LLC]
    D --> E[物理层：OFDM / DSSS / CCK]
```

关键认知：

- **802.11 只定义物理层和 MAC 层**（L1/L2），IP 及以上由协议栈实现：MCU 上通常是 lwIP，Linux 上是内核网络栈。
- 家用路由器/AP 通常承担 **DHCP 服务器、DNS 代理、NAT**；STA 侧一般只是 DHCP 客户端。
- Wi-Fi 帧里没有 IP 地址，IP 封装在 802.11 数据帧的 Frame Body 中（LLC/SNAP 头之后）。

### 2.2 MAC 帧格式

| 字段 | 长度 | 说明 |
| --- | --- | --- |
| Frame Control | 2 B | 协议版本、Type/Subtype、ToDS/FromDS、重传、省电、加密等标志 |
| Duration / ID | 2 B | 用于 NAV（虚拟载波监听），或 PS-Poll 中的 AID |
| Address 1 | 6 B | 接收端 RA |
| Address 2 | 6 B | 发送端 TA |
| Address 3 | 6 B | 视 ToDS/FromDS 为 DA、SA 或 BSSID |
| Sequence Control | 2 B | 12 bit 序号 + 4 bit 分片号 |
| Address 4 | 6 B | 仅 WDS（ToDS=1 且 FromDS=1）时存在 |
| QoS Control | 2 B | QoS 数据帧才存在，含 TID |
| HT Control | 4 B | 802.11n 及以上，部分帧存在 |
| Frame Body | 0～2304 B | 载荷，最大 MSDU 2304 字节 |
| FCS | 4 B | CRC32 校验 |

四个地址的含义由 ToDS/FromDS 决定：

| ToDS | FromDS | Address 1 | Address 2 | Address 3 | Address 4 |
| --- | --- | --- | --- | --- | --- |
| 0 | 0 | DA = RA | SA = TA | BSSID | — |
| 1 | 0 | BSSID = RA | SA = TA | DA | — |
| 0 | 1 | DA = RA | BSSID = TA | SA | — |
| 1 | 1 | RA | TA | DA | SA |

> 抓包时看到同一个包里有 3 个 MAC 不要惊讶：STA→AP 的帧中，Addr1 是 AP、Addr2 是 STA、Addr3 才是最终目的地址。

### 2.3 帧类型

| 大类 | Type | 常见子类型 | 作用 |
| --- | --- | --- | --- |
| 管理帧 | 00 | Beacon、Probe Request/Response | 发现网络、广播能力与安全参数 |
| 管理帧 | 00 | Authentication、Association Request/Response | 认证与关联 |
| 管理帧 | 00 | Deauthentication、Disassociation | 断开连接（常被攻击者伪造） |
| 管理帧 | 00 | Action | 频谱测量、块确认、BSS 切换等 |
| 控制帧 | 01 | RTS / CTS | 解决隐藏节点问题，预约信道 |
| 控制帧 | 01 | ACK | 单播数据确认 |
| 控制帧 | 01 | PS-Poll | 省电站点取回 AP 缓存的数据 |
| 控制帧 | 01 | Block Ack / Trigger | 块确认、Wi-Fi 6 上行触发 |
| 数据帧 | 10 | Data、QoS Data、Null | 承载 LLC/IP 数据；Null 用于省电状态通知 |

Beacon 帧是最重要的管理帧：

- 默认每 **100 TU** 发送一次，1 TU = 1024 μs，即约 **102.4 ms**。
- 携带 SSID、支持的速率、当前信道、RSN/WPA 安全信息、TIM（哪些 STA 有缓存数据）、HT/VHT/HE 能力等。
- 抓包过滤：`wlan.fc.type_subtype == 0x08`（Beacon）。

### 2.4 连接建立流程

```mermaid
sequenceDiagram
    participant STA as STA（设备）
    participant AP as AP（路由器）
    Note over STA,AP: ① 扫描：被动听 Beacon 或主动发 Probe Request
    STA->>AP: Probe Request
    AP-->>STA: Probe Response
    Note over STA,AP: ② 802.11 认证（Open System，与 WPA 密码无关）
    STA->>AP: Authentication
    AP-->>STA: Authentication Response
    Note over STA,AP: ③ 关联，AP 分配 AID
    STA->>AP: Association Request
    AP-->>STA: Association Response（AID）
    Note over STA,AP: ④ 密钥协商：WPA2-PSK 四次握手 / WPA3-SAE
    AP->>STA: EAPOL-Key 1/4（ANonce）
    STA->>AP: EAPOL-Key 2/4（SNonce + MIC）
    AP->>STA: EAPOL-Key 3/4（GTK + MIC）
    STA->>AP: EAPOL-Key 4/4（ACK）
    Note over STA,AP: ⑤ 获取 IP
    STA->>AP: DHCP Discover（广播）
    AP-->>STA: DHCP Offer
    STA->>AP: DHCP Request
    AP-->>STA: DHCP ACK
    Note over STA,AP: ⑥ ARP / DNS / 业务连接
```

各阶段耗时（经验值，受环境影响）：

| 阶段 | 典型耗时 | 说明 |
| --- | --- | --- |
| 被动扫描 | 每个信道 100 ms 以上 | 听 Beacon，省电但慢 |
| 主动扫描 | 每个信道 30～120 ms | 发 Probe Request，快但耗电 |
| 认证 + 关联 | 几 ms～几十 ms | 通常 2～4 个帧 |
| 四次握手 | 10～100 ms | 受信号质量和重传影响 |
| DHCP | 100 ms～数秒 | 路由器 DHCP 慢或地址池满会很久 |

### 2.5 “连上 Wi-Fi”不等于“能上网”

嵌入式开发中必须区分两个事件：

1. **链路层连接成功**：完成关联和密钥协商，能收到 AP 的帧。ESP-IDF 中是 `WIFI_EVENT_STA_CONNECTED`。
2. **网络层可用**：拿到 IP 且能访问目标。ESP-IDF 中是 `IP_EVENT_STA_GOT_IP`；严格来说还需要 DNS 可用、路由可达。

即使拿到 IP，仍可能：

- 路由器没有外网（WAN 未拨号）；
- 需要 Portal 认证（酒店、机场）；
- DNS 配置错误；
- 防火墙/AP 隔离阻止设备互访；
- 路由器做了 MAC 黑白名单或达到最大客户端数。

因此产品上建议增加**云端心跳/应用层探活**，而不是只凭 `WIFI_EVENT_STA_CONNECTED` 判断在线。

---

## 3. 安全与加密

### 3.1 加密方式对比

| 模式 | 加密算法 | 认证方式 | 安全性 | 说明 |
| --- | --- | --- | --- | --- |
| 开放网络 | 无 | 无 | 无 | 任何人可接入，可配合 OWE 加密 |
| WEP | RC4 + CRC32 | 共享密钥 | 已破解 | 几分钟即可破解，禁止使用 |
| WPA | TKIP | PSK / 802.1X | 已淘汰 | TKIP 有已知漏洞 |
| WPA2 | AES-CCMP | PSK / 802.1X (EAP) | 目前主流 | 强密码下安全；四次握手可被离线字典攻击 |
| WPA3 | AES-CCMP / GCMP-256 | SAE / 802.1X | 推荐 | 前向保密、抗离线字典攻击，强制 PMF |
| WPA2/WPA3 混合 | 两者 | PSK + SAE | 兼容性好 | 新旧设备共存时的过渡方案 |
| OWE | AES-CCMP | 无（机会式） | 中 | 开放网络的加密增强，无需密码 |

### 3.2 WPA2-PSK 四次握手

- `PMK = PBKDF2-SHA1(passphrase, SSID, 4096, 256)`，即 256 bit 的预主密钥。
- `PTK = PRF(PMK, ANonce, SNonce, AP MAC, STA MAC)`，用于加密单播数据。
- GTK 由 AP 生成，用于加密广播/组播。
- 抓包拿到完整的 4 次 EAPOL 握手后，可以离线暴力猜密码，因此 **WPA2 的安全性完全取决于密码强度**。
- 常见攻击：KRACK（重装密钥）、PMKID 抓取、Deauth 强制重连后抓握手。

### 3.3 WPA3-SAE

- SAE（Simultaneous Authentication of Equals）基于 Dragonfly PAKE，认证过程不泄露可用于离线猜测的材料。
- 每次连接生成独立的 PMK，支持**前向保密**：即使密码泄露，也无法解密历史流量。
- 强制启用 PMF（802.11w），保护 Deauth/Disassoc 等管理帧。
- 注意：WPA3 的 SAE 握手会在关联前完成（Commit / Confirm），与 WPA2 的流程不同。

### 3.4 PMF（802.11w）

保护单播管理帧（Deauth、Disassoc、Action），防止攻击者伪造断开帧。配置项通常为：

- `capable = true, required = false`：支持 PMF，也兼容不支持 PMF 的 AP（WPA2 场景推荐）。
- `required = true`：只连接支持 PMF 的 AP（WPA3 强制）。

### 3.5 企业级认证

- 802.1X + EAP，由 RADIUS 服务器完成认证，常见 EAP 类型：PEAP、EAP-TTLS、EAP-TLS。
- 每用户独立账号/证书，适合企业、园区；IoT 模组往往只支持 PSK，选型时要确认。
- EAP-TLS 需要设备证书，量产时涉及证书注入和生命周期管理。

### 3.6 实践建议

- 使用 WPA2/WPA3，密码至少 12 位，避免纯数字和常见词。
- 关闭 WPS：8 位 PIN 可被暴力破解（Pixie Dust 等）。
- 开启 PMF（capable），有条件直接上 WPA3。
- IoT 设备放入独立 VLAN / 访客网络，限制其访问内网主机。
- 隐藏 SSID 不是安全措施，MAC 白名单也可被伪造。
- 定期升级路由器与设备固件；WPA2 的 KRACK 补丁要确认。

---

## 4. 配网（Provisioning）

### 4.1 为什么需要配网

Wi-Fi 设备没有键盘屏幕，出厂时不知道用户路由器的 SSID/密码，需要通过手机或其它通道把凭证传给设备。配网的本质是：**安全地把 SSID + 密码写入设备，并让设备连上路由器、绑定到云端账号**。

### 4.2 常见配网方式

| 方式 | 原理 | 优点 | 缺点 | 典型实现 |
| --- | --- | --- | --- | --- |
| AP / SoftAP 配网 | 设备开热点，手机连上后通过 HTTP/UDP 下发凭证 | 成功率高、可传大量配置、可做网页 | 用户需手动切换 Wi-Fi；iOS 可能提示无网络 | 涂鸦 AP 模式、ESP-IDF `softap_prov` |
| SmartConfig / 一键配网 | 设备进入混杂模式，监听手机 App 编码的 UDP 广播/组播 | 用户操作简单 | 依赖 App 和 2.4 GHz；不同厂商不通用；无反馈或反馈弱 | ESP-Touch、涂鸦 EZ 模式 |
| BLE 配网 | 手机通过 GATT 写入 Wi-Fi 凭证 | 成功率高、有双向确认、体验好 | 需要 BLE 硬件与 App 协议 | ESP-IDF `ble_prov`、Matter BLE Commissioning |
| 二维码配网 | 手机扫码，把 SSID/密码或配网 Token 传给设备 | 快速、适合带屏/带摄像头设备 | 需要摄像头/屏幕或 App 扫码 | 涂鸦扫码配网、Matter 二维码 |
| WPS 按键 | 路由器与设备按 WPS 键自动交换凭证 | 无需输入密码 | 不安全、很多路由器已移除 | 家用路由器 |
| 有线/烧录配置 | 产线直接写入配置文件 | 适合批量、可预置 | 不适合终端用户 | 产测工装 |

### 4.3 AP 配网流程

```mermaid
flowchart LR
    A[设备进入配网模式] --> B[开启 SoftAP<br/>SSID 如 Tuya_xxxx]
    B --> C[手机连接该热点]
    C --> D[App 通过 HTTP/UDP<br/>下发 SSID + 密码]
    D --> E[设备切换为 STA<br/>尝试连接路由器]
    E -->|成功| F[关闭 SoftAP<br/>上报云端并绑定]
    E -->|失败| B
```

要点：

- SoftAP 的 SSID 通常带设备 MAC 后缀，便于用户识别。
- 配网页面要做**超时退出**（如 3～5 分钟）和**失败重试**，避免设备永远停在 AP 模式。
- 下发凭证的接口必须校验来源（Token/随机数），防止邻居误配或恶意配网。
- 连接成功后保存凭证到 NVS/Flash，并支持恢复出厂设置时清除。

### 4.4 SmartConfig 原理

1. 设备进入混杂模式（Promiscuous），监听空口中的所有 802.11 帧。
2. 手机 App 把 SSID 和密码按约定编码进 UDP 报文的**长度、目标地址、前导码**等字段，通过广播或组播发送。
3. 设备解析报文，还原 SSID/密码，切换为 STA 连接路由器。
4. ESP-Touch v2 会增加设备向手机的 ACK，App 可显示配网结果；v1 基本没有可靠反馈。

局限：

- 各厂商编码规则不同，ESP-Touch、AirKiss（微信）、涂鸦 EZ 互不兼容。
- 只能用于 2.4 GHz；5 GHz 手机连着的网络无法配网。
- 路由器开启 AP 隔离、组播过滤、无线隔离时可能失败。
- 广播包容易被环境干扰，成功率不如 AP/BLE 配网。

### 4.5 BLE 配网

- 设备广播自定义 GATT 服务，手机连接后通过加密特征值写入 Wi-Fi 凭证。
- 典型协议：ESP-IDF `protocomm` + `wifi_provisioning`；Matter 则使用 BLE + PASE 建立安全会话，再写入 Wi-Fi 凭证和 NOC。
- 优点：双向确认、可传输更多信息（地区、时区、Token）、不受 2.4G/5G SSID 混淆影响。
- 缺点：需要 BLE 协议栈和 App 配合；BLE 与 Wi-Fi 共存时要注意分时调度。

### 4.6 配网状态机建议

```text
UNPROVISIONED（未配网）
    │ 触发配网（按键/上电首次/App 指令）
    ▼
PROVISIONING（AP/BLE/SmartConfig 广播中）
    │ 收到凭证
    ▼
CONNECTING（STA 连接 + DHCP）
    │ 成功                     │ 失败/超时
    ▼                          ▼
CONNECTED（已联网）         回退到 PROVISIONING 或 UNPROVISIONED
    │ 云端绑定成功
    ▼
BOUND（已绑定账号）
```

产品上还应处理：配网超时、错误密码、路由器不在范围、云端绑定失败、用户中途取消、恢复出厂。

---

## 5. 低功耗设计

### 5.1 功耗状态

| 状态 | 射频 | CPU | 典型电流（ESP32 系列参考） | 说明 |
| --- | --- | --- | --- | --- |
| 主动收发 | 开 | 运行 | RX 约 100 mA，TX 峰值 200～300 mA | 峰值电流大，电源要能扛住 |
| Modem Sleep |  Beacon 间休眠 | 运行 | 约 15～30 mA（随 DTIM 变化） | 默认省电模式，连接保持 |
| Light Sleep | 关 | 暂停 | 约 0.8 mA | 可被 Beacon/GPIO 唤醒，RAM 保持 |
| Deep Sleep | 关 | 关 | 约 10 μA | 唤醒后需重新联网 |
| 关机 | 关 | 关 | 接近 0 | — |

> 上表为 ESP32 系列的常见量级，具体以芯片数据手册为准。BK7258 的模组资料给出：Wi-Fi 保活待机约 **80 μA**、深度休眠约 **20 μA**（见 [BK7258 笔记](../../Chips/Beken/BK7258.md)），但整机供电仍需按 ≥500 mA 设计以应对射频脉冲。

### 5.2 DTIM 与省电机制

- AP 在每个 Beacon 中携带 TIM 位图，标记哪些 STA 有缓存的下行数据。
- **DTIM（Delivery Traffic Indication Message）** 每隔 N 个 Beacon 出现一次，广播/组播数据在 DTIM 后发送。
- STA 在 sleep 期间关闭射频，按 DTIM 周期醒来听 Beacon；若有自己的数据，发 **PS-Poll** 取回。
- DTIM 周期越大越省电，但下行延迟越大、组播越晚收到。

```mermaid
flowchart LR
    A[AP 每 100 ms 发 Beacon] --> B{到达 DTIM?}
    B -->|否| C[STA 射频休眠]
    B -->|是| D[STA 唤醒收 Beacon]
    D --> E{TIM 标记本机有数据?}
    E -->|是| F[发 PS-Poll 取数据]
    E -->|否| C
    F --> C
```

### 5.3 其它省电手段

- **WMM-PS / U-APSD**：用触发帧批量取回数据，减少唤醒次数。
- **TWT（Wi-Fi 6）**：STA 与 AP 协商唤醒时间表，比 DTIM 更灵活，适合电池设备。
- **延长 MQTT keepalive / 合并上报**：减少心跳和空口交互。
- **静态 IP**：跳过 DHCP，缩短联网时间（但灵活性下降）。
- **快速重连**：保存信道、BSSID、PMK 缓存，减少扫描和握手。
- **关闭不用的射频**：BLE 与 Wi-Fi 二选一时，用 BLE 做近场控制，Wi-Fi 按需开启。
- **降低 TX 功率**：在满足覆盖的前提下降低发射功率，可减少峰值电流和干扰，但不要盲目调到最低。

### 5.4 功耗与实时性的权衡

| 策略 | 省电效果 | 代价 |
| --- | --- | --- |
| 增大 DTIM 周期 | 明显 | 下行延迟增大，组播延迟 |
| Modem Sleep | 中等 | 吞吐下降、延迟抖动 |
| Light Sleep | 明显 | 需要正确处理唤醒源和外设状态 |
| Deep Sleep | 最大 | 每次唤醒重新联网，适合周期上报 |
| TWT | 明显 | 需要 AP 支持 Wi-Fi 6 |
| 降低 TX 功率 | 中等 | 覆盖和链路余量下降 |

---

## 6. 开发实战

### 6.1 ESP-IDF（STA 模式）

初始化顺序：

```mermaid
flowchart LR
    A[nvs_flash_init] --> B[esp_netif_init]
    B --> C[esp_event_loop_create_default]
    C --> D[esp_netif_create_default_wifi_sta]
    D --> E[esp_wifi_init]
    E --> F[注册 WIFI_EVENT / IP_EVENT]
    F --> G[esp_wifi_set_mode STA]
    G --> H[esp_wifi_set_config]
    H --> I[esp_wifi_start]
    I --> J[WIFI_EVENT_STA_START → esp_wifi_connect]
    J --> K[IP_EVENT_STA_GOT_IP]
```

最小可用代码：

```c
#include "esp_event.h"
#include "esp_log.h"
#include "esp_netif.h"
#include "esp_wifi.h"
#include "nvs_flash.h"

static const char *TAG = "wifi";

static void wifi_event_handler(void *arg, esp_event_base_t base,
                               int32_t id, void *data)
{
    if (base == WIFI_EVENT && id == WIFI_EVENT_STA_START) {
        esp_wifi_connect();
    } else if (base == WIFI_EVENT && id == WIFI_EVENT_STA_DISCONNECTED) {
        wifi_event_sta_disconnected_t *e = (wifi_event_sta_disconnected_t *)data;
        ESP_LOGW(TAG, "disconnected, reason=%d", e->reason);
        esp_wifi_connect();   // 生产环境应加退避，避免高频重连
    } else if (base == IP_EVENT && id == IP_EVENT_STA_GOT_IP) {
        ip_event_got_ip_t *e = (ip_event_got_ip_t *)data;
        ESP_LOGI(TAG, "got ip: " IPSTR, IP2STR(&e->ip_info.ip));
    }
}

void wifi_sta_start(void)
{
    ESP_ERROR_CHECK(nvs_flash_init());
    ESP_ERROR_CHECK(esp_netif_init());
    ESP_ERROR_CHECK(esp_event_loop_create_default());
    esp_netif_create_default_wifi_sta();

    wifi_init_config_t init_cfg = WIFI_INIT_CONFIG_DEFAULT();
    ESP_ERROR_CHECK(esp_wifi_init(&init_cfg));

    ESP_ERROR_CHECK(esp_event_handler_register(WIFI_EVENT, ESP_EVENT_ANY_ID,
                                               wifi_event_handler, NULL));
    ESP_ERROR_CHECK(esp_event_handler_register(IP_EVENT, IP_EVENT_STA_GOT_IP,
                                               wifi_event_handler, NULL));

    wifi_config_t cfg = {
        .sta = {
            .ssid = "your-ssid",
            .password = "your-password",
            .threshold.authmode = WIFI_AUTH_WPA2_PSK,
            .pmf_cfg = { .capable = true, .required = false },
        },
    };
    ESP_ERROR_CHECK(esp_wifi_set_mode(WIFI_MODE_STA));
    ESP_ERROR_CHECK(esp_wifi_set_config(WIFI_IF_STA, &cfg));
    ESP_ERROR_CHECK(esp_wifi_start());
}
```

> 完整代码与逐行解释见 [ESP-IDF 笔记 · WIFI-STA](../ESP-IDF/代码.md#wifi-sta)。

常用 API：

| API | 作用 |
| --- | --- |
| `esp_wifi_set_mode()` | 设置 STA / AP / APSTA |
| `esp_wifi_set_config()` | 配置 SSID、密码、认证方式、信道等 |
| `esp_wifi_start()` / `esp_wifi_stop()` | 启动/停止 Wi-Fi |
| `esp_wifi_connect()` / `esp_wifi_disconnect()` | 连接/断开 AP |
| `esp_wifi_scan_start()` / `esp_wifi_scan_get_ap_records()` | 扫描周边 AP 并取结果 |
| `esp_wifi_sta_get_ap_info()` | 获取当前 AP 的 RSSI、信道、认证方式 |
| `esp_wifi_set_ps()` | 设置省电模式（NONE / MIN_MODEM / MAX_MODEM） |
| `esp_wifi_set_max_tx_power()` | 设置最大发射功率，单位 0.25 dBm |
| `esp_wifi_set_bandwidth()` | 设置 20/40 MHz 带宽 |
| `esp_wifi_set_country()` | 设置国家码，影响可用信道和功率 |
| `esp_wifi_set_promiscuous()` | 开启混杂模式（抓包/SmartConfig） |
| `esp_smartconfig_start()` | 启动 SmartConfig |
| `esp_wifi_restore()` | 清除 NVS 中的 Wi-Fi 配置 |

常用事件：

| 事件 | 含义 |
| --- | --- |
| `WIFI_EVENT_STA_START` | STA 启动完成，可以发起连接 |
| `WIFI_EVENT_STA_CONNECTED` | 已关联 AP、密钥协商完成（尚未拿 IP） |
| `WIFI_EVENT_STA_DISCONNECTED` | 断开，事件中带 `reason` |
| `WIFI_EVENT_SCAN_DONE` | 扫描完成 |
| `IP_EVENT_STA_GOT_IP` | 获取到 IP，通常认为网络可用 |
| `IP_EVENT_STA_LOST_IP` | IP 丢失 |
| `WIFI_EVENT_AP_STACONNECTED` / `AP_STADISCONNECTED` | 有客户端接入/离开 SoftAP |

### 6.2 Arduino（ESP32）

```cpp
#include <WiFi.h>

void setup() {
  Serial.begin(115200);
  WiFi.mode(WIFI_STA);
  WiFi.begin("your-ssid", "your-password");

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.printf("\nIP: %s, RSSI: %d dBm\n",
                WiFi.localIP().toString().c_str(), WiFi.RSSI());
}

void loop() {
  if (WiFi.status() != WL_CONNECTED) {
    WiFi.reconnect();
  }
  delay(1000);
}
```

常用接口：`WiFi.scanNetworks()`、`WiFi.softAP(ssid, pass)`、`WiFi.macAddress()`、`WiFi.setSleep(true/false)`、`WiFi.setTxPower()`。

### 6.3 涂鸦 TuyaOS / TuyaOpen

涂鸦 Wi-Fi 模组（T1/T2/T3/T5/T7/T9）基于 TuyaOS，配网、激活、DP 上报都由 SDK 封装：

- 常见配网模式：AP 配网、EZ（SmartConfig）配网、BLE 配网、扫码配网，由产品配置和 App 决定。
- 例如幻彩灯带项目只启用 AP 配网（`TY_WIFI_START_MODE=0`），具体见 [涂鸦模组 SDK 开发笔记](../../Tuya_note/涂鸦智能模组SDK开发.md)。
- 量产前必须完成烧录授权，否则模组无法正常配网激活。
- Wi-Fi 状态、配网结果、云端连接状态通过 TuyaOS 的事件/回调获取，不需要直接操作 802.11 驱动。

### 6.4 Linux 常用命令

```bash
# 查看网卡与连接状态
iw dev
iw dev wlan0 link
ip addr show wlan0

# 扫描
iw dev wlan0 scan | grep -E "SSID|signal|DS Parameter set"
nmcli dev wifi list

# 连接（NetworkManager）
nmcli dev wifi connect "SSID" password "PASSWORD"

# wpa_supplicant 方式
wpa_passphrase "SSID" "PASSWORD" > /etc/wpa_supplicant.conf
wpa_supplicant -i wlan0 -c /etc/wpa_supplicant.conf -B
udhcpc -i wlan0

# 吞吐测试
iperf3 -s            # 服务端
iperf3 -c <server>   # 客户端
```

用 Linux 做 SoftAP（hostapd + dnsmasq）：

```ini
# /etc/hostapd/hostapd.conf
interface=wlan0
driver=nl80211
ssid=test-ap
hw_mode=g
channel=6
wpa=2
wpa_passphrase=12345678
wpa_key_mgmt=WPA-PSK
rsn_pairwise=CCMP
```

```ini
# /etc/dnsmasq.conf
interface=wlan0
dhcp-range=192.168.4.10,192.168.4.100,12h
```

---

## 7. 芯片与模组选型

### 7.1 ESP32 系列

| 型号 | 内核 | Wi-Fi | 蓝牙 | 备注 |
| --- | --- | --- | --- | --- |
| ESP32 | Xtensa 双核 | 2.4 GHz b/g/n | BT 4.2 + BLE | 经典款，外设丰富 |
| ESP32-S2 | Xtensa 单核 | 2.4 GHz b/g/n | 无 | 带 USB OTG，适合 HID |
| ESP32-S3 | Xtensa 双核 | 2.4 GHz b/g/n | BLE 5.0 | AI 指令、LCD/Camera 常用 |
| ESP32-C2 | RISC-V 单核 | 2.4 GHz b/g/n | BLE 5.0 | 低成本、小封装 |
| ESP32-C3 | RISC-V 单核 | 2.4 GHz b/g/n | BLE 5.0 | 替代 ESP8266 的主力 |
| ESP32-C6 | RISC-V | 2.4 GHz Wi-Fi 6 | BLE 5.3 + 802.15.4 | 支持 Thread/Zigbee/Matter |
| ESP32-H2 | RISC-V | 无 | BLE 5.3 + 802.15.4 | 纯 Thread/Zigbee 节点 |

### 7.2 涂鸦 T 系列与 Beken SoC

| 平台 | 底层 SoC | Flash（工具预设） | Wi-Fi 能力 | 备注 |
| --- | --- | --- | --- | --- |
| BK7231N | BK7231N | 2 MiB | 2.4 GHz b/g/n + BLE | CBU 等模组常用 |
| T1 | BK7238 | 8 MiB | 2.4 GHz Wi-Fi + BLE | 音视频/灯带类产品 |
| T2 | BK7231T | 2 MiB | 2.4 GHz Wi-Fi + BLE | 低成本方案 |
| T3 | BK7236 | 4 MiB | 2.4 GHz Wi-Fi + BLE | — |
| T5 | BK7258 | 8 MiB | 802.11b/g/n/ax 1×1，2.4 GHz，20/40 MHz | Wi-Fi 6，BLE 5.4，音视频 SoC |
| T7 | BK7239N | 4 MiB | 2.4 GHz Wi-Fi + BLE | — |
| T9 | BK7268 | 8 MiB | 2.4 GHz Wi-Fi + BLE | — |

> 授权区、烧录地址、固件产物等细节见 [涂鸦模组 SDK 开发笔记](../../Tuya_note/涂鸦智能模组SDK开发.md)；BK7258 的完整规格见 [BK7258 笔记](../../Chips/Beken/BK7258.md)。

### 7.3 选型关注点

- **频段与标准**：是否只需 2.4 GHz b/g/n，是否需要 Wi-Fi 6 / 5 GHz。
- **Wi-Fi + BLE 是否共存**：共存需要 PTA/分时机制，独立天线还是共享天线。
- **内存**：Wi-Fi 协议栈 + TLS + 应用对 RAM 要求较高，注意 SRAM/PSRAM 余量。
- **低功耗**：是否有 Modem Sleep/Light Sleep/TWT，保活电流多少。
- **配网方式**：SDK 是否支持 AP/BLE/SmartConfig，App 与云端是否配套。
- **认证**：模组是否已过 SRRC/CE/FCC，能否直接复用认证。
- **生态**：ESP-IDF、TuyaOS、Armino 等 SDK 的成熟度和资料完整度。

---

## 8. 调试与排错

### 8.1 RSSI 与链路质量

| RSSI | 质量 | 建议 |
| --- | --- | --- |
| -30～-50 dBm | 极好 | 距离很近，注意接收饱和 |
| -50～-60 dBm | 好 | 稳定高速 |
| -60～-70 dBm | 一般 | 可用，速率可能下降 |
| -70～-80 dBm | 弱 | 易丢包/重传，建议调整位置 |
| -80～-90 dBm | 很差 | 连接不稳定 |
| < -90 dBm | 不可用 | 基本无法连接 |

- 一般要求 **SNR > 20～25 dB**。
- RSSI 只反映信号强度，不反映干扰；同频干扰下 RSSI 很好也可能丢包。
- `esp_wifi_sta_get_ap_info()` 可读取 `rssi`、`channel`、`authmode`；Linux 用 `iw dev wlan0 link`。

### 8.2 抓包

- ESP32：`esp_wifi_set_promiscuous(true)` + `esp_wifi_set_promiscuous_rx_cb()`，可把 802.11 帧转发到 PC。
- Linux：`iw dev wlan0 set monitor control`，或用支持监听模式的网卡 + Wireshark。
- Wireshark 常用过滤：
  - `wlan.fc.type_subtype == 0x08`：Beacon
  - `wlan.fc.type_subtype == 0x0b`：Authentication
  - `wlan.fc.type_subtype == 0x00`：Association Request
  - `eapol`：四次握手
  - `wlan.addr == xx:xx:xx:xx:xx:xx`：按 MAC 过滤
- 抓包时注意锁信道，否则跳频会漏包；2.4 GHz 建议固定在目标 AP 的信道。

### 8.3 常见问题排查

| 现象 | 常见原因 | 排查方法 |
| --- | --- | --- |
| 扫描不到 SSID | 设备只支持 2.4G，路由器只有 5G；信道 12/13 与国家码不匹配；SSID 隐藏；距离太远 | 拆分 2.4G/5G；设置正确国家码；靠近路由器；显式扫描隐藏 SSID |
| 认证失败 | 密码错误；加密方式不支持（如仅 WPA3）；企业级认证未配置 | 看 `reason`（202）；改用 WPA2-PSK；确认 `threshold.authmode` |
| 关联失败 | AP 达到最大客户端数；MAC 过滤；信号太弱 | 看路由器客户端列表；关闭 MAC 过滤；检查 RSSI |
| 连上但拿不到 IP | DHCP 地址池满；AP 隔离；VLAN 配置错误 | 抓 DHCP；换路由器；检查 AP 设置 |
| 拿到 IP 但不能上网 | 路由器 WAN 未联网；DNS 错误；Portal 认证 | ping 网关、ping 8.8.8.8、nslookup |
| 频繁掉线 | 信号弱；同频干扰；省电模式；路由器 Band Steering | 看断开 reason（200/201）；固定信道；关闭/调整省电 |
| 吞吐低 | 20 MHz/1×1；干扰；AP+STA 并发；TCP 窗口小 | 换信道；靠近 AP；关闭并发；用 iperf3 分段测试 |
| 延迟大/抖动 | Modem Sleep/DTIM；重传；隐藏节点 | 关闭省电测试；抓包看重传；启用 RTS/CTS |
| SmartConfig 失败 | 手机连 5G；AP 隔离/组播过滤；厂商协议不匹配 | 手机连 2.4G；关闭 AP 隔离；确认 App 协议 |
| OTA 失败 | 信号差；Flash 分区不足；TLS 证书/时间错误；断电 | 分段下载；检查分区表；同步时间；保证供电 |

### 8.4 ESP-IDF 常见断开原因码

| reason | 宏 | 含义 |
| --- | --- | --- |
| 2 | `WIFI_REASON_AUTH_EXPIRE` | 认证超时 |
| 8 | `WIFI_REASON_ASSOC_LEAVE` | STA 主动离开 |
| 15 | `WIFI_REASON_4WAY_HANDSHAKE_TIMEOUT` | 四次握手超时（常见于密码错误） |
| 200 | `WIFI_REASON_BEACON_TIMEOUT` | 长时间收不到 Beacon（信号丢失） |
| 201 | `WIFI_REASON_NO_AP_FOUND` | 找不到 AP（SSID/信道/距离问题） |
| 202 | `WIFI_REASON_AUTH_FAIL` | 认证失败（密码或加密方式） |
| 203 | `WIFI_REASON_ASSOC_FAIL` | 关联失败 |
| 204 | `WIFI_REASON_HANDSHAKE_TIMEOUT` | 握手超时 |
| 205 | `WIFI_REASON_CONNECTION_FAIL` | 连接失败 |

> 生产代码不要无限快速重连：建议指数退避（1s → 2s → 4s … 上限 30～60s），并在连续失败后重新扫描或提示用户。

---

## 9. 射频与天线设计

### 9.1 基础尺寸

- 2.4 GHz 自由空间波长：`λ = c / f ≈ 3×10⁸ / 2.45×10⁹ ≈ 12.2 cm`。
- 四分之一波长单极子：约 **3.1 cm**，PCB 天线长度通常就在 30～31 mm 量级。
- 5 GHz 波长约 5.5 cm，四分之一波长约 1.4 cm。
- 天线尺寸还受介质、地平面、匹配网络影响，不能只按理论值画。

### 9.2 匹配与指标

- 常见匹配网络：π 型（串联 + 两个并联到地），预留 0 Ω/NC 位置便于调试。
- 目标：`VSWR ≤ 2:1`，回波损耗 `S11 ≤ -10 dB`，天线效率尽量 > 50%。
- 量产关注 **TRP（总辐射功率）/ TIS（总全向灵敏度）**，需要 OTA 暗室测试。
- 晶振频偏会影响连接和吞吐：Wi-Fi 常用 40 MHz，Beken 部分平台用 26 MHz，按芯片要求选型（通常 ±10 ppm）。

### 9.3 PCB 布局要点

- 天线区域**所有层禁铺铜**，下方和周围留净空（keep-out），一般 ≥5 mm。
- 天线远离电池、金属外壳、屏幕排线、DC-DC 电感和晶振。
- 外壳到天线至少留 2～3 mm，塑料外壳介电常数会让谐振频率偏移，需实测调整。
- 射频走线用 50 Ω 阻抗控制，尽量短、直，少过孔；匹配网络靠近天线。
- 地平面完整，射频模块下方不要被分割；电源入口加 10 μF + 100 nF 去耦。
- 未使用的射频端口要按数据手册端接，不要悬空。

### 9.4 Wi-Fi / BLE 共存

- Wi-Fi 和 BLE 都在 2.4 GHz，同一芯片内通常共享射频，通过 **PTA（Packet Traffic Arbitration）** 分时。
- 典型策略：Wi-Fi 有业务时 BLE 让步；BLE 广播/连接事件与 Wi-Fi Beacon 错开。
- 共存会导致 BLE 延迟增大、Wi-Fi 吞吐下降，语音/实时控制类产品要重点评估。
- 若用两颗独立芯片，天线隔离度建议 ≥15 dB，并做滤波/布局隔离。

### 9.5 认证与合规

- 国内销售需 SRRC 型号核准；出口需 CE/FCC 等。
- 2.4 GHz 常见 EIRP 限制约 20 dBm（100 mW），以当地法规和认证要求为准。
- 使用已认证模组可以简化整机认证，但天线、外壳、走线变更仍可能要求重新测试。
- MAC 地址需使用 IEEE 分配的 OUI，不要随意伪造。

---

## 10. 速查表

### 10.1 关键数字

| 项目 | 数值 |
| --- | --- |
| 2.4 GHz 波长 / 四分之一波长 | ≈12.2 cm / ≈3.1 cm |
| 2.4 GHz 信道中心频率 | `2412 + 5 × (ch - 1) MHz` |
| 互不重叠信道 | 1 / 6 / 11 |
| Beacon 间隔 | 100 TU ≈ 102.4 ms |
| 最大 MSDU | 2304 字节 |
| 典型 MTU | 1500 字节 |
| 2.4 GHz 20 MHz 1×1 11n PHY | 72 Mbps（短 GI） |
| 2.4 GHz 40 MHz 1×1 11n PHY | 150 Mbps |
| 5 GHz 80 MHz 1×1 11ac PHY | 433 Mbps |
| 2.4 GHz 80 MHz 1×1 11ax PHY | 约 600 Mbps |
| 常用 Wi-Fi 端口 | DHCP 67/68、DNS 53、HTTP 80、HTTPS 443、MQTT 1883/8883 |

### 10.2 经验吞吐（TCP，受环境影响大）

| 场景 | 实测参考 |
| --- | --- |
| 802.11b 11 Mbps | 4～6 Mbps |
| 802.11g 54 Mbps | 20～25 Mbps |
| 11n 1×1 20 MHz | 20～35 Mbps |
| 11n 1×1 40 MHz | 40～70 Mbps |
| 11ac 1×1 80 MHz | 200～300 Mbps |
| 11ax 1×1 80 MHz | 300～400 Mbps |

### 10.3 排查顺序

1. 看供电和复位：电压是否稳定、峰值电流是否够。
2. 看扫描：能否看到目标 SSID，信道和加密方式是否正确。
3. 看关联：认证/关联 reason code。
4. 看 DHCP：是否拿到 IP、网关、DNS。
5. 看路由：ping 网关 → ping 公网 IP → DNS 解析。
6. 看应用：TLS 时间、证书、云端地址、端口。
7. 看射频：RSSI、SNR、同频干扰、天线匹配。

---

## 参考

- IEEE 802.11 标准系列：<https://standards.ieee.org/ieee/802.11/>
- Wi-Fi Alliance：<https://www.wi-fi.org/>
- ESP-IDF Wi-Fi 驱动文档：<https://docs.espressif.com/projects/esp-idf/zh_CN/latest/esp32/api-reference/network/esp_wifi.html>
- ESP-IDF Wi-Fi 配网文档：<https://docs.espressif.com/projects/esp-idf/zh_CN/latest/esp32/api-reference/provisioning/wifi_provisioning.html>
- ESP-IDF SmartConfig：<https://docs.espressif.com/projects/esp-idf/zh_CN/latest/esp32/api-reference/network/esp_smartconfig.html>
- 涂鸦开发者文档：<https://developer.tuya.com/cn/docs/iot>
- Wireshark WLAN 分析：<https://wiki.wireshark.org/WLAN>
