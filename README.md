## 参考的项目

- [s60sc/ESP32_AdBlocker](https://github.com/s60sc/ESP32_AdBlocker)：ESP32 DNS 广告拦截固件上游；本手册固定其 v5.1，并附本地补丁。
- [privacy-protection-tools/anti-AD](https://github.com/privacy-protection-tools/anti-AD)：anti-AD 规则项目；主表使用其官方域名源 https://anti-ad.net/domains.txt 。
- [hagezi/dns-blocklists](https://github.com/hagezi/dns-blocklists)：HaGeZi DNS Blocklists；使用 Light 规则及其官方镜像。
- [217heidai/adblockfilters](https://github.com/217heidai/adblockfilters)：217heidai 广告过滤规则；使用其 dist 分支的 Lite 版本（经官方加速通道）。
- [espressif/arduino-esp32](https://github.com/espressif/arduino-esp32) 与 [arduino/arduino-cli](https://github.com/arduino/arduino-cli)：编译、烧录所用官方 Core 4.0.0 与命令行工具。

以上为参考与规则来源，不代表其官方对本部署的推荐或担保；各项目版本、规则和许可以其官方仓库为准。

---

# ESP32-S3 家庭 DNS 广告拦截：Agent 可执行部署与运维手册

> **版本**：v1.1（脱敏公开版） · **依据时点**：2026-12-25（Asia/Hong_Kong）
> **参考实例**：鹿小班 ESP32-S3-N16R8 + 上游 s60sc/ESP32_AdBlocker v5.1 + 中国联通 ZXHN F7615UV3b-E-C 光猫 + Windows。
> 本文只保留通用方法、公开版本号与哈希；真实 SSID、MAC、私网地址、设备序列号、账号口令、密钥、机器路径、用户日志和截图源文件均未收录。公开仓库里只有这份说明，不包含凭据或固件二进制。

## 0. 目标、成功标准与边界

**目标**：让家庭网络中的设备自动使用 ESP32 的 DNS 广告筛选服务，能验证命中域被解析为 0.0.0.0、正常域与白名单域正常解析，并且状态可观察、改动可回滚。

**不是目标 / 不能保证**：只拦截所加载列表里命中的域名；不能去除所有 App 信息流广告、视频内广告或直接 IP 广告。浏览器/系统的 DoH、DoT、DoQ、VPN、手动指定其他 DNS、IPv6 RA/RDNSS、硬编码 DNS/IP 都可能绕过。ESP32 是单点：它离线时，仍以它为唯一 DNS 的客户端可能暂时无法解析域名。没有在参考部署中完成所有终端、常用 App、24–48 小时长稳与 IPv6 绕过审计。

**参考部署已做到的事情（事实与时间均限于该实例）**：

| 项目 | 参考实例结果 |
|---|---|
| 硬件/运行时 | ESP32-S3 rev0.2；16MB Flash；启动日志确认 8MB OPI PSRAM；Arduino-ESP32 Core 4.0.0；第二 USB-C 未验证。 |
| 软件 | 上游 v5.1 commit 03bd4176b0058ca1c9ff1c172df83c1e108b54c5，加本地最小补丁 r5。不是未修改的上游二进制。 |
| 规则 | anti-AD 主表、HaGeZi Light 官方 GitLab 镜像、217heidai dist Lite 官方加速源依次加载，固件内合并去重。首次三表：UI 186365（内部 186379 项含 14 条 @@ 例外），4.2MB/6.2MB；12-25 20:24 HKT 重载成功后 UI 186503。数字随上游更新，不是常量。无 Limit reached/截断/extra failed，maxDomains 保持默认 200000。 |
| 全屋 DNS | 获明确授权后，经光猫临时 root 将 LAN DHCPv4 实际下发的 DNS 指向 ESP32；Windows 经 DHCP 自动得到该 DNS，默认 nslookup 命中域得 0.0.0.0、正常域正常。未买新路由，未开第二 DHCP，未改 WAN/NAT/IPv6/防火墙。 |
| 连接加固 | 修复了错误预扫描；初次关联失败现在会每 30 秒独立重试，r5 三次受控复位后约 60/80/60 秒自动恢复。初始 NO_AP_FOUND 仍可能出现，不等于永久稳定。 |
| LED/看板 | 用户确认板载 WS2812B 在 GPIO48。r5 正常状态为每 60 秒亮 1 秒绿灯，故障类状态红色常亮（灯语见 §8）；灯语已获用户目视认可，未做仪器光学测量。参考实例最后按用户要求保存 lampLevel=0 关灯。本地只读看板绑定 127.0.0.1，跨重启累计观察拦截数。 |

## 1. Agent 必须先遵守的规则

1. **先只读，后写入**。先核对真实硬件、当前网络、已有配置与可回滚点；所有事实标明“已实测/来自日志/来自上游 README/推测”。不要把计划写成完成。
2. **逐级授权**。编译、查规则、只读诊断一般低风险；USB 烧录、改 Wi-Fi/固定 IP/管理密码、刷路由隐藏配置、修改 DHCP DNS、重启光猫或关闭无线等持久副作用，必须得到该步骤的明确同意。参考 Agent 只在用户明确授权后才执行。不要用未授权的新路由、第二 DHCP 或私改防火墙“解决”连通性问题。
3. **不要猜**端口、IP、MAC、SSID、密码或板载引脚。用 Windows 设备枚举、芯片读取、/status 回读、实际扫描/启动日志确认；Wi-Fi 只用目标 2.4GHz。
4. **不擦整片 Flash**；不关 TLS 校验（useSecure 保持 1）；不把 maxDomains 调到最大；不改上游业务代码来硬修硬件问题；无备份/回滚不动光猫或路由器。明文密钥只在本地内存/受 OS 保护的本机存储，绝不写入聊天、Git、日志、URL、截图或最终报告。
5. **验收看结果而非回执**。写后回读、重启后复验、端到端解析、计数/日志、浏览器真实渲染。遇阻断先保留现场和证据；连续无法推进就说明具体阻塞，不把 PARTIAL 写 complete。
6. **最小改动、保留基线**。原始构建、旧版本、证据与回滚候选分开保存；只对最终验证版本称“当前有效”。

## 2. 工作变量、目录与先决条件

Agent 先让用户给出或用只读命令确认下列值，写在**仅本会话内存**，不要提交到仓库：

| 变量 | 含义 / 取值方式 |
|---|---|
| WORK | 项目工作根，建议不含空格的短路径，如 Windows 的 X:\work；只需把本手册中的相对目录建在它下面。 |
| PORT | 实测的 ESP32 串口，如 COMx；不要按设备名猜。 |
| HOME_SSID / HOME_WIFI_KEY | 目标 2.4GHz SSID 与密钥；密钥用本机安全输入/系统保存的配置，不回显。 |
| ESP_IP / GATEWAY / NETMASK | ESP32 的固定 LAN 地址、网关、掩码；从路由器 DHCP 保留/空闲地址实测确认，不以示例或猜测填。 |
| UPSTREAM_DNS1/2 | 用 nslookup 或等效工具先实测可用的公共 DNS；不要填 ESP_IP 自己或会把查询送回 ESP 的网关。参考用 223.5.5.5 与 223.6.6.6；同属阿里服务，不是独立冗余。 |
| ADMIN_USER / ADMIN_PASS | 管理账号与 ≥8 位强随机密码；用户本地输入或安全生成，只存受保护的本机凭据库。 |
| AP_FALLBACK_PASS | 回退配网热点 ≥8 位强随机密码；不是家庭 Wi-Fi 密码。 |
| ONT_USER / ONT_PASS | 仅在批准 root 路线后由用户本地弹窗提供其光猫贴纸/用户账号；绝不能从公开帖子照抄默认密码，不暴力尝试。 |

建议目录：WORK/ESP32_AdBlocker（固定源码）、WORK/arduino-data、WORK/downloads、WORK/build、WORK/logs、WORK/tools、WORK/rule-research、WORK/dashboard。Windows PowerShell 5.1 与原生 exe 的编码/转义容易误读；读取长日志用工具读取，不把密钥回显到终端。可在本机把 WORK 映射到无空格短盘（Windows 的 subst）规避上游构建脚本路径空格问题，最终记得解除。

## 3. G0：先确认真实硬件（只读）

1. 用设备管理器/PnP 枚举确认串口属性和 Windows 串口列表一致：参考第一口经 CH340 桥接，另一个 USB‑C 的口和按键从未验证；不要因为没有第二个 COM 就推断板子坏。
2. 用已安装的 esptool 以只读 flash_id 查询目标口；它会复位下载模式，但不会写 Flash。核对输出芯片为 ESP32-S3、Flash 容量 16MB、MAC/版本；把 MAC 作为后续静态 DHCP 保留与认证里 MAC 的证据。不要公开 MAC。
3. PSRAM 的 8MB OPI 通常要刷入固件后看启动日志确认；仅 esptool 检测不足以证明。开启 8MB OPI 设置后若启动日志不是 “PSRAM 8.0MB mode OPI” 或崩溃，停下排查，不继续烧别的。
4. 硬门：真实板必须是有 16MB Flash 的 ESP32-S3 且运行时确认为 8MB OPI PSRAM；任何不符就停止，不用小于16MB的板套用该分区表。

常用只读入口：Windows 下 Get-PnpDevice -PresentOnly 与 Get-CimInstance Win32_SerialPort、arduino-cli board list --discovery-timeout 10s、Get-NetAdapter/Get-NetIPConfiguration/Get-DnsClientServerAddress。若 netsh wlan show networks 报 Location/权限，改用系统设置或本机 WLAN API；不要靠改系统隐私滥权来绕过。

## 4. G1–G3：固定版本、分区、编译

### 4.1 固定上游版本（G1）

参考时点 2026-12-25，实时 GitHub Releases/Tags/git 均显示 **s60sc/ESP32_AdBlocker v5.1**，main 与 tag v5.1 同为：

固定 commit：03bd4176b0058ca1c9ff1c172df83c1e108b54c5

指南早期写的“Releases 仍 v3.1”当时点已过时；不要照旧选 v3.1。以你执行当日的官方 Release 与 git 结果为准，若版本已变先重新审查差异，不自动跟 main。固定源码：

~~~powershell
git clone https://github.com/s60sc/ESP32_AdBlocker.git "$WORK\ESP32_AdBlocker"
git -C "$WORK\ESP32_AdBlocker" fetch --all --tags --prune
git -C "$WORK\ESP32_AdBlocker" checkout --detach 03bd4176b0058ca1c9ff1c172df83c1e108b54c5
git -C "$WORK\ESP32_AdBlocker" rev-parse HEAD
~~~

核对 APP_VER 为 "5.1"、README 的测试 Core 为 v4.0.0。README 的 Version 字段曾落后于 Release；要交叉核对 Release API、tag、commit 与源码版本，保存证据。

### 4.2 arduino-cli 与 Core 4.0.0

- 参考使用官方 arduino-cli **1.6.1**（Windows 64 位 zip 的官方 SHA-256：af2575009a30a0e7963985322857c8ec2439f8ed026c06f293219ee314f99d87，实算一致）；核心是 esp32:esp32 **4.0.0**，不是机器上原有 3.3.11。
- 官方索引 URL：https://espressif.github.io/arduino-esp32/package_esp32_index.json 。若旧索引看不到 4.0.0，先更新索引；确认 core list 显示已装 4.0.0，再记录版本。
- 若默认用户目录导致下载/解压 Access denied，不改 ACL、不提权：把 ARDUINO_DIRECTORIES_DATA、ARDUINO_DIRECTORIES_DOWNLOADS、TEMP、TMP 指到 WORK 下的专用目录，再 core install。参考的本地 arduino-data 是从官方索引装出的完整 Core 4.0.0，原机器既有 Core 3.3.11 保留。
- 开始编译前用 arduino-cli core list、board details 看可选 FQBN 菜单。参考 FQBN：
  **esp32:esp32:esp32s3:FlashSize=16M,PSRAM=opi,PartitionScheme=custom**。

### 4.3 只对 16MB 板复制分区表（G2）

把固定源码的 extras/partitions_16MB.csv 原样复制到 sketch 根为 **partitions.csv**（不能用于 <16MB 板，也不要在不知差异时自创偏移）。参考文件 SHA-256：c73b8d8e9171e8d2fbf4a8e109650252ee137b1484d4630909d162af3dc51117。

~~~text
nvs,      data, nvs,     0x9000,  0x5000,
otadata,  data, ota,     0xe000,  0x2000,
app0,     app,  ota_0,   0x10000, 0x330000,
app1,     app,  ota_1,   0x340000,0x330000,
spiffs,   data, spiffs,  0x670000,0x980000,
coredump, data, coredump,0xFF0000,0x10000,
~~~

### 4.4 应用本地补丁（相对 v5.1，共 3 个文件）

最终 r5 改动只涉及 **wifiEth.cpp、utils.cpp、appGlobals.h**，另有新的 partitions.csv。完整统一补丁见本文件附录 A；先在工作副本检查 git diff --numstat、逐文件 SHA-256 与参考一致，再构建。要点：

- wifiEth.cpp：删除 ALL_CHANNEL_SCAN 生效前的预扫描 wifiScan()；GOT_IP 停重试定时器；断连日志包含 reason；加入 esp_timer 周期重试；初始 connect 固定用 2.4GHz 信道 3；初始失败才启动重试。
- appGlobals.h：只有定义 BOARD_LUXIAOBAN_S3_N16R8 时启用 GPIO48 / USE_WS2812；不污染其他板。
- utils.cpp：新增非对称 Blink::Minute；READY 绿 1s on/59s off；FAILURE/OFFLINE/AP_MODE 红 Solid；WS2812 状态亮度使用 lampLevel。
- 补丁只对参考硬件/固件基线适用。参考的最终源文件 SHA-256：wifiEth.cpp dc765f706c6488b09b19c54a2cbeaee6a841a748ec3c575d8360e7abc319eda6（42894 B）；appGlobals.h 8b16cc5e1db69ee637e16e9463fb76add1a8bd14a3b957d5e59391db4daae0d4（7626 B）；utils.cpp 31477a6612c6840567f83ce6f77c58ea73957c9e7becc9869ccd8901ccda1277（36233 B）。

### 4.5 编译（G3）——先保存完整日志，exit 0 才算成功

~~~powershell
# 环境变量仅对本次构建进程有效；目录换成你的短路径。
$env:ARDUINO_DIRECTORIES_DATA = "X:\esp32-adblock\arduino-data"
$env:ARDUINO_DIRECTORIES_DOWNLOADS = "X:\esp32-adblock\downloads"
$env:TEMP = $env:TMP = "X:\esp32-adblock\arduino-temp"

& X:\esp32-adblock\tools\arduino-cli-1.6.1\arduino-cli.exe compile --fqbn "esp32:esp32:esp32s3:FlashSize=16M,PSRAM=opi,PartitionScheme=custom" --build-property "compiler.cpp.extra_flags=-DBOARD_LUXIAOBAN_S3_N16R8" --build-path X:\build\r5 --output-dir X:\build\r5-output --warnings all X:\ESP32_AdBlocker --no-color *> X:\logs\compile-r5.log
$LASTEXITCODE
~~~

路径含空格曾导致参考构建末段报 "'X:\a path with spaces' is not recognized" 并 exit 1；用短盘后成功，不归咎于源码。首次构建会做库探测并编译 105 个对象，可能 20–50 分钟，耐心等待同一个后台任务，不重复启动、不拿缺少最终 bin 的目录烧录。成功判据：exit 0；日志含 “Sketch uses ... bytes ... Global variables use ...”；无 error/fatal/undefined reference；只有无害的格式/未使用函数警告（参考 r5 两条 unused-function，不应当漏掉真实错误）。核对 build.options.json 确有 BOARD_LUXIAOBAN_S3_N16R8 宏，并记录每个产物的 SHA-256。

**参考 r5 交付物（build/r5-output）**：ESP32_AdBlocker.ino.bin 1,588,816 B，SHA-256 **0382d25b75aa180638459670f6b4308f57996a170c58ebb185687d3a2ce050d4**；同目录 bootloader 20,096 B SHA-256 57be7946f0ada18ae40cb1fa1e6794ac903bd97ccc0de06e0291fd2a93431e84；分区 bin 55a65a2f1533fe01e173bdf284826fb3e45989339bc57b3d2c2693cf47cd4fcf；ELF 0cda0a0fce104491690f100d2c1316e7fc6c60b9364f603f32af9a37f22a7755；map 4b1fde0ab9d9db731ce2773d2abe54486148700b56a667335ec1d62c28f716e9；merged 6c49526079c632cd2508a6a03cf569c152b7521e217c3c60a1c89a8071eebe71。参考 r5 编译日志只有两条 unused-function 警告，无 error/fatal/undefined。字节受源码、工具链、构建选项影响，不能仅用哈希跨环境宣称同一构建。哈希只用于核对你自己的产物；不要下载来历不明的“同版本”固件代替构建。

## 5. G4：USB 烧录与首次启动证据

在已获用户明确授权、且刚构建出的输出目录已核验后，经真实串口烧录（参考为 COM10 的 CH340 工作口；以你的枚举为准）：

~~~powershell
arduino-cli upload --fqbn "esp32:esp32:esp32s3:FlashSize=16M,PSRAM=opi,PartitionScheme=custom" --port COMx --protocol serial --verify --verbose --no-color --input-dir X:\build\r5-output
~~~

检查 esptool 输出：芯片/MAC 与 G0 一致；bootloader 0x0、partitions 0x8000、boot_app0 0xe000、app 0x10000 写入后出现 “Hash of data verified.”，exit 0。参考用 --verify 没用 merged.bin，也未擦整片 Flash。若端口暂时识别不到，先恢复 PnP/串口占用再重试，不重复发未确认的烧录。

上传后通常自动硬复位。用 115200 8N1、DTR false / RTS 脉冲读取启动日志（.NET SerialPort 记得释放端口）；电源冷启动/供电问题另判定。成功启动应见固件版本、PSRAM 8.0MB OPI、Core 4.0.0、WiFi、LittleFS、规则加载/web server 等。**参考 r5 在部分启动会先报 NO_AP_FOUND，然后回退 AP，另有独立重试在约 60–80s 自恢复**；刚上传后 5s 内 HTTP 不通不能马上断言固件损坏。等待并查串口或 AP；若没有授权保留回退热点，勿长期停在无管理保护的 AP。

## 6. G5：首次配网、固定地址、管理安全

仅在硬件、固件和构建输出已确认后，用首次开放 AP 或用户既有配置进入 /status（初始无账号；固件代码生成 AP_SSID 是 ESP32_AdBlocker_ 加 efuse MAC 后缀，必须以实际扫描到的 SSID 为准，不猜密码）。参考的无线网卡通过系统配置/WLAN API 连接；用 Windows Wi-Fi 无线电 WinRT API 打开原本关闭的 radio；收尾恢复 Off 并删临时 ESP AP profile，不动以太网/USB共享和其他网络。

用固件接受的 HTTP 配置接口 POST /update（Content-Type: application/json，加 X-AdBlocker: 1；初始配网可无 Basic；设置账号后要 Basic）。不要用 URL 查询串传密钥，不要回显请求体。示意 JSON（双花括号只是占位）：

~~~json
{
  "ST_SSID": "{{HOME_SSID}}", "ST_Pass": "{{HOME_WIFI_KEY}}",
  "ST_ip": "{{ESP_IP}}", "ST_gw": "{{GATEWAY}}", "ST_sn": "{{NETMASK}}",
  "ST_ns1": "{{UPSTREAM_DNS1}}", "ST_ns2": "{{UPSTREAM_DNS2}}",
  "Auth_Name": "{{ADMIN_USER}}", "Auth_Pass": "{{ADMIN_PASS}}", "AP_Pass": "{{AP_FALLBACK_PASS}}"
}
~~~

随后 GET /control?save=1，再 GET /control?reset=1（会重启）。**不要设 ST_NS 指向 ESP 自己或会回送到它的网关**；如果用 DHCP 固定分配，先在路由器上确认同一 STA MAC 没被占用/保留冲突。参考先只读确认候选 IP 空闲，并在光猫静态分配页用真实 STA MAC 设了固定保留；固件自己通过 ST_ip 静态配置并持久化。回读 /status 应见地址等非敏感字段正确、密码字段为星号，且新 IP 可达。首次设置后验证：无认证请求被拒（参考无 X-AdBlocker 403，带 X 无认证 401），正确认证 200。保留 USE_EMBEDDED=true，管理页只 LAN；不向公网做端口映射。测试结束后不要把实际密码写日志。

注意 ST_ip 会设置 STA 静态地址，但 /control 改它不会热更新。改后需 save+reboot 生效。回退 AP 的 AP_Pass≥8 已保存；参考正常 STA 在线时 AP 未启动，所以带密码回退 AP 的实连未单独实测，留作待办。切勿把“已保存密码”写成“已实测热点”。

**读状态的小陷阱（v5.1 实测）**：普通 GET /status 原始 JSON 很大，部分运行字段可能是旧值且含配置；不要整包写日志。GET /status?q 返回 clock/up_time/free_heap/rssi 等轻量动态；要刷新动态 blStatus、loadProg、blockCnt、allowCnt、zzzAdblockOn 等，使用长度 ≥12 的查询串，例如 /status?abcdefghijkl。仅白名单取所需字段再写报告。密码字段永远是星号，别试图从设备接口取回明文。

## 7. G6：规则逐层加载、去重与内存验收

### 7.1 配置方法

通过带认证与 X-AdBlocker: 1 的 /control 接口设置；以下只写字段名不写密钥：

1. 主表设为 anti-AD：GET /control?zLoad=<经 URL 编码的 https 主表地址>。参考时 v5.1 能通过 zLoad 保存并触发加载；如果正在下载会拒绝，先 xStop 停旧任务并确认 loadProg 失败/结束，再切。空 zLoad 只重载当前配置。
2. 主表成功后设 fileURL2=<HaGeZi 官方镜像>，GET /control?save=1，回读 fileURLc/2/3 与 useSecure=1。再空 zLoad 重载或重启加载。
3. 两表成功后设 fileURL3=<217heidai Lite>，保存并逐级重载。参考用 217 的官方加速 URL（README 列出），不是把任意第三方镜像当官方。规则地址可能改版，执行前重新查官方 README/Release。

**参考地址（只代表 2026-12-25 当时）**：

- 主表 https://anti-ad.net/domains.txt （当次文件头 #VER=20261223072444，112191 行，2,164,537 B，SHA-256 d3dc2ca2fca571736a18db13be0928633bee7ad026228c4b59f2bd8c47222221）。上游 anti-AD 另有 GitHub 源，但参考设备到 raw.githubusercontent 多次超时；以官方主域为优先。
- HaGeZi Light 的官方镜像之一：https://gitlab.com/hagezi/mirror/-/raw/main/dns-blocklists/adblock/light.txt （从项目官方 README 的 Mirrors 段查到；当次与本机 raw 原件同 SHA-256 cfa1f90f765c86dfb918fe2d32ff900ece8374a58041275f769ea6ed51c5aaf，2,432,878 B，103998 entries）。raw.githubusercontent 的同类 URL 在参考设备上建连失败，不要据此关 TLS 或伪造规则。
- 217heidai 的 dist Lite：本项目 README 说明现用 dist/Releases；原 raw https://raw.githubusercontent.com/217heidai/adblockfilters/dist/adblockdnslite.txt ，官方加速前缀 https://gh-proxy.com/ 拼原 URL。参考最终保存的是加速 URL：https://gh-proxy.com/https://raw.githubusercontent.com/217heidai/adblockfilters/dist/adblockdnslite.txt 。当次 Lite 版本头 20261225132330-d8fdb93，声明 Blocked 6223、unBlocked 14。完整版当时 283k+ blocked 超过默认容量，不用完整版。README 说旧 main/rules 不要用，只跟随其现官方 dist。

### 7.2 预期与实测结果（不是容量承诺）

| 阶段 | 设备实载 | 日志里的去重/存储 |
|---|---|---|
| 仅 anti-AD | UI 111698 域 | Loaded 111698 blocked domains excluding 493 duplicates；using 2.1MB of 6.2MB。 |
| + HaGeZi Light | UI 184852 域 | 累计 Loaded 184852，excluding 31334 duplicates；using 4.1MB of 6.2MB。 |
| + 217heidai dist Lite | UI 186365（内部186379含14例外；相对两表净增1513） | Loaded 186379 blocked domains excluding 36044 duplicates；using 4.2MB of 6.2MB；Of these 14 are exceptions (@@ rules)；primary + 2 of 2 extra。快照 186381 items，4296KB raw → 2786KB enc 64%。无 Limit reached/list cut off/truncated/extra failed。 |

容量由固件：6.2MB PSRAM 规则区、默认 maxDomains=200000 与约 234056 容量估计、单域最大100字符、minMemory128KB 等控制。之后上游每日更新会变数字；参考在 20:24 HKT 重载成功后 UI 186503，仍必须重新看日志是否无截断、是否够内存。**不要为凑数把 Max domains 拉到最大**；只有用户确认实际需求、内存余量且无截断才讨论调整。去重是固件合并去重（domain、@@ 例外计数另算）；参考重复量 36044，同域只占一份。HaGeZi 有 3 个域超过100字符被跳过，属单域上限，不等于全局截断。

### 7.3 每阶段读哪里

- 带认证 GET /status?abcdefghijkl（查询串长度≥12 才会刷新；字段名以该版本为准）：blStatus 例 Blocking · N domains · updated …，loadProg 例 Complete/From Flash/Complete (extra failed)/Failed, using saved list，zzzAdblockOn=1，allowCnt/blockCnt（当前启动累计）。
- GET /control?displayLog=1 取 RAM 日志；关注 Loaded…excluding…、Blocklists loaded: primary + x of y extra、Snap SAVED、Restored…from snapshot；只要出现 Limit reached、Blocklist truncated、cutoff、extra failed 就**不得**报全部加载。重启后应看 Restored 186379 域（3.6MB）等真实日志并回读 blStatus，确认快照持久。
- raw.githubusercontent 从设备可能连接超时、TLS/内存错误代码难解读；在 PC 并行测同一时刻的官方镜像和证书可帮助归因，但不要关闭证书校验。参考网络链路非常不稳定，多次 antiAD 下载超时后仍服务旧快照；最终重启后完整重载成功。每次失败要确认是否是旧快照而非假成功。成功以设备计数/日志为准，不以猜测为准。
- 规则冲突：@@ 例外可使本来匹配的域不被拦截；不要通过改 DNS 代码或删白名单来“让测试通过”。用 /control?wLoad=<domain> 只读 Check 确定域命中/例外/NOT listed。不要调用会改规则的 uLoad/vLoad，除非用户明确要做。
- 首次三表成功后，参考用户要求再次以 lampLevel=0 关灯并触发正常 zLoad 重载，短暂进入 DOWNLOAD 后回到 Blocking。最终留 186503，灯关。重载期间旧快照仍继续 DNS。

## 8. G7：先单机 DNS 实测，再经明确授权做 G8 全屋

### 8.1 单机端到端（仍可直接显式指定 DNS，不必先改 Windows 全局）

用 Windows 自带 nslookup：nslookup -type=A example.com <ESP_IP>。结果要同时有对照、命中、例外：正常域例如 example.com / www.baidu.com / www.bilibili.com / www.qq.com 解析到真实 IP；wLoad 确认在表内的域（如 hm.baidu.com、ad.doubleclick.net、HaGeZi 特有 telemetry.001-studio.com 或 217 特有 sitecount.0577site.com；需以当前列表为准）应返回一组 0.0.0.0。googleadservices.com 在当次 @@ 例外里，正常解析是预期。真实结果参考 8 个命中域全部 0.0.0.0，正常域和例外正常，exit 0，设备 blockCnt/allowCnt 与 /control?recent=1 相符。

**参考环境现实**：Windows 运行在受限管理员令牌，Set-DnsClientServerAddress / netsh 设置报 CIM Access denied / requires elevation；未提权、没绕过，改走显式服务器 nslookup 验证，因此当时系统全局 DNS 一直未变。后来用户批准 G8 才改光猫 DHCP。若你有明确授权并能在 Windows GUI 把以太网 IPv4 DNS 手填 ESP_IP，可以用于自己机器；要记录原自动/DHCP 值，测完恢复自动并 ipconfig /flushdns。绝不要未经授权动网络参数。

### 8.2 G8 要另行批准的变更

修改全屋 LAN DHCP DNS、IPv6 RA/RDNSS、NAT/WAN、防火墙、WLAN 信道、重启光猫、root/临时 telnet 都是持久副作用；先向用户说明影响和回滚，得到**明确批准**才做。参考用户明确批准后采用“原始光猫内置自定义 DHCP DNS”的零新硬件路线。下面只列经验证的参考步骤，不鼓动所有环境照抄。

参考 ONT 是联通 ZXHN F7615UV3b（子型号显示 F7615UV3b-E-C），软件 V3.0.0P1T1，普通用户 UI 的 LAN DHCP 页面没有 DNS 输入。另一条设计方案“新路由下游 NAT+自定义 DHCP DNS”只做评估未采购，相关旧计划已标过时；最终是光猫 root。

**参考成功配置顺序**（只对匹配型号/固件，先备份配置并确认可恢复）：

1. 只读 CLI 检查 /bin/sendcmd 1 DB p DHCPSHostCfg，原 DNSServers1 是网关、DnsServerSource=0，以及 DHCP 静态保留/池范围。先试 DnsServerSource=1 在该版没有生效（抓包 DHCP Option6 仍网关），回滚0；最终实际使 <ESP_IP> 生效的是：保持 ServerSource/DnsServerSource 的原0，令 **DNSServers1=<ESP_IP>**。不同版本语义可能不同，必须用 DHCP 捕获/客户端回读验证，不能只信字段名。
2. 只通过授权 root 路线写此值；先把旧值存内存/受保护本机，每次写后回读；sendcmd 1 DB save；正常 reboot。**不要改 WAN、NAT、桥接、IPv6、防火墙、DHCP 池，也不要开第二 DHCP**。参考只改上述 DNS 值与 2.4G 固定信道（见下）。IPv6/HGWProxy 环境没有专门全量验证 IPv6 DNS 绕过，仍属残余风险。
3. 客户端断开再连/续租或 ipconfig /renew：Windows Get-DnsClientServerAddress 应看到 IPv4 DNS 仅 ESP_IP 且地址 PrefixOriginDhcp；默认 nslookup（不带 server 参数）显示 Server Address 为 ESP_IP，命中归零、正常域成功。参考设备重启后 DHCP DNS 仍在，默认 nslookup 通过；重启 ESP 后也仍有效。若客户端仍缓存，flushdns 并复查来源，不要靠只测显式 DNS 混淆成 DHCP 已生效。
4. 回滚：恢复原 DNS 字段并 save/reboot，或用户在 ONT UI 改回自动 DHCP DNS。参考的整个 G8 回滚方案未实际执行到最终端到端，应如实标注；不要声称已演练。

**参考取得临时 root 的约束**：只在用户同意 root/临时 telnet/写入后做；固定可信 zteOnu 源 commit（含适配 v3 rerand22 修复，别拿旧 release），核对源码/构建哈希，通过真实用户凭据走工具认证。不要暴力试默认超管，不监听公网。临时 telnet 仅 LAN，**不加 --telnet / --telnet-restart 的固化选项**，用完 reboot 或显式关闭，复测 TCP23 不通；参考最终确认关闭。root 后不要将密文配置、临时口令、telnet 抓包或明文 NVRAM 上传公开仓库。保存备份的仅在受保护本机/授权目录中加密或 DPAPI；原始固件/CSF 无法用明文公开。

**2.4G 稳定性观察**：参考光猫 2.4G 的自动信道运行时多次变更且周边拥挤；root 只读诊断后固定 WLANBase row0 Channel=3, AutoChannelEnabled=0，保存/重启并在 iwconfig 回读生效（5G未改）。固定信道前后 ESP 仍有初次 NO_AP_FOUND，不能宣称消除，只是配合 r5 的固定信道连接；是否该改应由现场 RF 证据决定，不盲抄 channel3。Wi‑Fi 稳定性根因是预扫描发生在 ALL_CHANNEL_SCAN 设置生效前，只看到信道6邻居、目标在3导致 NO_AP_FOUND；补丁已删预扫描。r5 的 30s 重试失败会重连，联网后 ping 守护与 GOT_IP 停表；初次失败后可能先回退无路由 AP，重试成功会自动回 STA。参考三次约60/80/60秒恢复，不是立刻恢复；>3分钟持续异常需另查。

## 9. LED 灯语：GPIO48 的 WS2812B（可选但参考已启用）

- 物理证据：用户确认板载是 WS2812B，接在 GPIO48；不要在别的板/未知引脚照用。
- 默认 lampLevel=2 是 Medium，不是最大。参考 boot 默认 lampPin/lampType 来自旧值，因此通过编译开关强制：appGlobals.h 在仅 BOARD_LUXIAOBAN_S3_N16R8 下定义 LED_GPIO_NUM=48、USE_WS2812；build 加 -DBOARD_LUXIAOBAN_S3_N16R8（arduino-cli --build-property "compiler.cpp.extra_flags=-DBOARD_LUXIAOBAN_S3_N16R8"），build.options.json 要回读到宏。使用板级库 rgbLedWrite。
- 状态机（utils.cpp）：kTickMs=125；正常 READY 用 Green + Minute：8 tick=1.0s 高、472 tick=59s 低，480 tick=60s 周期；FAILURE/OFFLINE/AP_MODE 用 Red + Solid；STARTING 青 Medium，DOWNLOAD 蓝 Medium 维持；NA 白 Solid。WS2812 设置状态时用 lampLevel 亮度，否则会无意从 Medium 变 Low。
- 参考用户先目视确认“每60秒亮1秒绿灯”，之后在 20:18 HKT 要求远程关灯。认证 GET /control?lampLevel=0 → save=1 回读；因代码的 lampLevel 设置只改值不立刻重绘，而下一次 setLamp 会使用0亮度，参考再发正常 GET /control?zLoad= 触发三表重载：因为 lampLevel=0，DOWNLOAD 蓝和随后 READY 绿都熄灭；DNS 全程旧快照工作。最终 lampLevel=0 保存，重启后 checkAppReady 的 READY 也为0，所以故障红灯也一并关闭（亮度0，不是停逻辑）。要恢复灯语：/control?lampLevel=2 + save=1；必要时同样触发重载立即应用，或在已获同意下重启。注意以上结果是功能/配置证据，非分光计测量。
- 若只改灯语别动 DNS/规则/TLS/凭据。任何关于效果“已确认”需用户目视或仪器；否则标待验证。OFFLINE 若因 DNS 本身问题可能 LED 状态和 blStatus 并不完全等价，排障不能只看灯。

## 10. 本地网页看板（可选，只读、跨重启累计观察）

参考看板是本地 Windows 的 Python 3.13 后台（pythonw 启动），用 127.0.0.1:8787 提供深色响应页；不把凭据给浏览器、不暴露局域网/公网、不写设备。可由根目录 打开ESP32看板.cmd 双击：先探 HTTP 是否在，没在就启动 pythonw，然后打开默认浏览器。参考实测浏览器渲染、API、重启持久化均通过。公开说明不附真实 state 或截图。

**Agent 如需重建，最小约定**：

1. 守护进程只绑定 loopback，读取本地受 OS 保护的管理凭据（在内存中生成 Authorization: Basic 与 X-AdBlocker: 1；README 不保留明文）。每 2s GET 设备 /status、/status?abcdefghijkl。用白名单提取 fw、IP、rssi、free heap、uptime、blStatus、loadProg、zzzAdblockOn、blockCnt、allowCnt、规则计数。网络异常用超时/退避并显示离线 lastError，不让整个页面崩。
2. 持久化 state.json（原子写 tmp+replace）在 dashboard/data；日志轮转。字段含 installedAt、lastSeenAt、online、onlineSince、offlineSince、totalBlockedObserved（只增不减跨重启）、currentBootBlocked、currentBootAllowed（当前启动累计）、rulesCount、events[]、eventTotalStored、pollCount。累计观测值 = initial baseline + 每次有效设备 blockCnt 的增量；**重启时看到 blockCnt 变小或清零**：把新的 blockCnt 作为当前启动计数，不要当负增量或覆盖总累计。离线帧不读数不计增量，重连后不能误加旧值。若设备可能换机/恢复出厂，应把 total 标为“本看板观察窗口累计”（参考从16:37 reset后开始，不是设备终身拦截数）。
3. 触发记录：GET /control?recent=1 文本每行 时间 域名（设备GMT0/UTC，newest first，参考仅保留/去重最近少量，不是永久完整日志）。看板将设备时间+日期显示本地时间，或按已确认的日期标注；以(device date,time,domain)去重。首轮初始化把现存的最近项标为 backfilled=true（“看板启动时已有”），**不要追加为新增触发**；以后只有新出现的不同键才追加 normal event。参考曾因初始化 seenRecent=[] 把启动已有10条当新增重复，已修为 seenRecent=list(recent) 并归档旧错误状态。用设备 blockCnt delta 与事件数互证，但不要硬称每条都能一一匹配（recent有去重/容量）。
4. 页面用原生 HTML/CSS/JS 周期拉 /api/snapshot（2s）并“立即刷新”；展示总体在线状态、blocking/loadProg、累计拦截、本次启动拦截/允许、规则数、内存/RSSI/uptime、最近触发 timeline 和来源标签。状态栏要区分 online true 与只保持旧状态，不把离线时的旧数继续增长；Pause=Off 或 Updating 单独标识。示例字段：online, overall, lastSeenAt, lastError, onlineSince, totalBlockedObserved, device{metrics{…},…}, metrics.currentBootBlocked, metrics.currentBootAllowed, metrics.rulesCount, events[], eventTotalStored, updatedAt。
5. 已实测端口为本地 loopback；机器休眠不影响设备 DNS，但看板会停轮询并显示离线延迟，不是设备故障。需要随开机启动时由用户决定；参考直到最终是 Python 进程常驻，未做系统服务。
6. 参考 16:37:46 HKT 初始化基线 total=55、backfilled 10；重载/重启后总累计保留，20:45 左右累计约762。数字随时间变化，验收请现取现报；不要只凭一条 early screenshot 报最终。公开 README 无真实看板地址/路径数据。

## 11. 验收清单与故障分层

### 11.1 必验项目（按顺序；未通过不得升级下一门）

| 门 | 判据（均需证据） |
|---|---|
| 硬件/版本 | 芯片 ESP32-S3 rev；Flash16MB；运行时 PSRAM8MB OPI；FW/APP_VER5.1、Core4.0.0；固定commit/SHA。 |
| 构建/烧录 | compile exit0无error；app/ELF/SHA记录；--verify 写各段 Hash verified；启动日志与HTTP fw_version一致。 |
| 配置安全 | 固定地址可达；错误认证被拒正确认证200；useSecure=1、maxDomains=200000、三URL完整；保存后reset回读一致；密码不在日志。 |
| 规则 | 仅antiAD→+HaGeZi→+217逐层实载数；无截断/未达上限；规则存储与free heap有记录；重启From Flash/快照恢复；别把旧快照当新表成功。 |
| DNS | 显式指定ESP DNS：正常、命中、@@例外；设备blockCnt/allowCnt/recent增长；重启后再测。全屋G8后：客户端DNS来源DHCP且为ESP_IP，默认nslookup命中0.0.0.0/正常域正常。 |
| 稳定 | 观察复位/断网后自动恢复；有多周期与 uptime/HTTP/dashboard 同时佐证。参考r5三次约60/80/60秒恢复；24–48小时长稳和常用App全量未完成，仍标待观察。 |
| 灯/看板 | lampPin48 lampType1 回读；LED语义凭用户目视/仪器；lampLevel0时停灯。看板/API在线、实际浏览器截图、重启累计不丢、初始不重复。 |

### 11.2 排障树（先证据后假设）

- 串口工具 None：查实际端口/驱动、Get-PnpDevice；NET/.NET 默认 DTR/RTS 可能让板进下载；串口需独占，读取后释放。不能猜 COM。对刚烧录后联网：短时失败正常，采用受控RTS硬复位抓完整启动日志；不要反复盲刷。
- 上电回退开放 AP、STA 连不上：看串口/日志是否“wifiScan count=3”只列信道6邻居 → 根因是 ALL_CHANNEL_SCAN 尚未生效就预扫描。诊断 r1 证到目标在信道3完全不在结果里、reason=201 NO_AP_FOUND。修复是跳过预扫描，不是改密码/关TLS。若仍偶发初始失败，30s重试每周期核对是否连上；多次长时间失败查 reason/周边射频/信道。
- 上传后 .250 不通：先确认 DHCP .250 只分给ESP的MAC且没有冲突；STA 成功日志会打印 IP；若在 AP 模式则 Windows 用 **实际回退 AP SSID** 连入，固定回退热点网段的网关管理地址（Windows 实际拿到哪一个以 ipconfig 为准） 的管理地址可访问后查 /status，回退 AP 没路由所以设备自身NTP/DNS上游会超时是正常。复位后不必立刻判坏，需在正确接口和正确IP重查。
- /control?zLoad 400/失败：确认 ah 含 Basic 和 X-AdBlocker:1；https URL正确 URL encode；下载中会拒绝。检查displayLog的下载真实状态；若主表失败会保留旧快照（Restored N domains…failed - serving previous）。不要将失败后的 blStatus旧数字误称最新成功；重启能清后台连接/失败计数。不要无限重试烧网络，更不要关TLS。参考最终三表可成，过程多次超时的根因未定，仅记录事实。
- 规则到上限/内存不足：blStatus或loadProg含Limit reached/list cut off/Blocklist truncated → 减表或更新上游快；不要盲加到max。若域名被@@例外命中，以Check为准设计测试，不改固件绕过。
- LED 正常时绿每秒闪：r5应为亮1秒然后隔约59秒，不要用短间隔检查；状态机 tick=125ms。灯颜色亮度受lampLevel影响，0=全部不亮，恢复2。用户已认可后勿擅改闪烁时长。
- DNS 命中0.0.0.0但网页仍显示广告：可能是第一方/CDN、不在黑名单、DoH/DoT绕过、浏览器/App缓存、HTTPS内嵌资源。nslookup只能证明DNS路径，不保证视觉去广告。
- DHCP DNS 还是网关：抓到客户端得到.250才算G8生效；区分路由器本地字段的Static/NAT、DHCP Option6、IPv6。参考 DnsServerSource 与 DNSServers1 联动必须以抓包/客户端验证，别照抄错口径。
- 单机本机不能设DNS：“requires elevation”就是没权限；不绕过，不改系统安全，先用显式 nslookup 验证 DNS。若用户明确允许可手改单机接口/恢复自动。不要私改路由器/全屋配置。
- ESP意外offline：看dashboard lastSeen/uptime；ping/Get-NetNeighbor、确认Windows DNS仍ESP，尝试等自动重连，再查串口/电源。参考多次冷启有短暂失败后自愈，不能保证每次即时；若灯已被关，不能拿红绿判断，必须查HTTP/看板。
- Windows 无线：WLAN radio 初始可能 Software Off；启/关用系统WinRT Radio或设置；连临时AP用已保存的本机网络配置/WLAN API。完成后恢复原Off和删除临时ESP profile，不要动Ethernet/USB共享接口、DNS等。缺Location权限不是设备故障。
- 关键记录：每步保留时间/工具输出到 logs；脱敏后报告。公开文档/仓库不能带私网IP/MAC/SSID/密钥/原始 NVRAM。

## 12. 回滚、清理与收尾

1. **保留基线**：固定上游源码 commit 不动；自己补丁形成可审核 diff；保留最初构建与每个 r版本输出；失败试验的日志不要覆盖。最终报告写清当前有效app SHA等，旧产物只作回滚/历史。
2. **回滚固件**：用已校验旧版 --verify 经同一口烧 app 分区（不擦Flash/不清配置和规则）；参考 r4 自动重试已成功但仅一次222秒，r5是其上固定信道+dns重试的最终候选；不可用未烧过未验证的输出。若换回上游原版，须重新面对原预扫描故障。
3. **配置回滚**：提前保存各字段原值（内存或DPAPI保护）。恢复原WiFi/静态IP/管理账号等要验证连通；参考此回滚未逐项全部执行，报告中应标未实测。全屋DNS回滚到原值并客户端续租/回读为准。
4. **临时残留**：光猫 root 临时 telnet 必须关闭，复测端口拒绝；删除本机临时WiFi profile，radio恢复初始Off（参考原来Off），保留用户原有Wi‑Fi profile不动。无用的root工具、明文临时文件、cookies/登录数据库快照、配置备份密文、私有凭据目录不能上传Git。关闭/移除临时开发预览进程（若有）但保留用户要求的常驻 dashboard。
5. **GitHub发布前脱敏**：只提交 Markdown。用多组真实值/部分片段/编码变体（SSID、BSSID、设备MAC、管理员名、WiFi key、密码、私网IP、eFuse后缀、用户名、Windows账号、机器路径、日志、截图）在最终文件和git历史中扫描；不得包含可逆的密文/DPAPI、可登录链接或构造细节。公开稿变量用双花括号占位，文档不含原始凭据。若曾误上传，应立即撤销/轮换而不只是删文件。
6. **保持诚实**：参考部署核心已落地但常用App回归、24–48h观察、IPv6旁路、回退未全量演练等仍是待验证；公开文档不提供保证或鼓励无授权操作。

## 13. 当前参考实例的交接快照（动态，不作模板）

- 2026-12-25 晚间最后状态：r5 app 已 USB 验证在线；因关灯触发的正常重载后规则为186503 domains（设备 UI 的 updated 25-12 12:24 按设备时区 GMT0，约为当日20:24 HKT；数字现场为准）。lampLevel=0已保存、本地看板127.0.0.1:8787在线，全屋 DHCP DNS 实测通过。不断变化的 uptime、blocked计数不硬编码进验收结论；执行当天现查。
- 若上面时间、数字与现场不同：现场 /status、日志、看板优先。若上游又发布新版本或更新规则，按 G1/G6 重新做版本/截断/内存验证，不能盲目覆盖 r5。此手册只覆盖参考硬件与验证范围，不保证其它固件/地区/光猫可用；改任何现网前重新获批。

## 附录 A：参考 r5 的完整本地补丁（相对 v5.1 基线）

这是最终已验证版本相对上游 commit 03bd4176b0058ca1c9ff1c172df83c1e108b54c5 的 unified diff，只涉及下面三个文件；partitions.csv 是另外从 extras/partitions_16MB.csv 复制，不在 diff 内。补丁用于参考硬件，不应盲目套到其他机型。审核与复现请在固定 commit 工作副本执行：先核对 git status/HEAD，再保存本补丁为 UTF-8 LF 的 .patch，git apply --check 通过后再应用；本地编译方法与验收见正文。

~~~diff
diff --git a/appGlobals.h b/appGlobals.h
index b9f86b7..901d2c1 100644
--- a/appGlobals.h
+++ b/appGlobals.h
@@ -28,6 +28,13 @@
 #define USE_WS2812
 #endif
 
+// Luxiaoban ESP32-S3-N16R8 (onboard WS2812B confirmed by the board owner on GPIO48).
+// Enable per build with: --build-property "compiler.cpp.extra_flags=-DBOARD_LUXIAOBAN_S3_N16R8"
+#ifdef BOARD_LUXIAOBAN_S3_N16R8
+#define LED_GPIO_NUM 48
+#define USE_WS2812
+#endif
+
 // web server ports
 #define HTTP_PORT 80 // app access
 #define HTTPS_PORT 443 // secure app access
diff --git a/utils.cpp b/utils.cpp
index a0d76b0..3f1779f 100644
--- a/utils.cpp
+++ b/utils.cpp
@@ -511,8 +511,9 @@ int lampMode; // how lamp is used
 int lampType = 0; // type of lamp LED 
 int lampActiveHi; // whether lamp lit when pulled Hi (true) or Lo (false)
 
-// Multiples of 2 from Rapid blink duration
-enum class Blink : uint8_t { Solid, Slow, Medium, Fast, Rapid, Count };
+// Symmetric durations are multiples of 2 from Rapid blink duration.
+// Minute is asymmetric: on for kPulseOnTicks, then off for the rest of the minute.
+enum class Blink : uint8_t { Solid, Slow, Medium, Fast, Rapid, Minute, Count };
 enum class Color : uint8_t {
   Red, Orange, Yellow, Lime, Green, Teal, Cyan, 
   Azure, Blue, Violet, Magenta, White, Count
@@ -532,6 +533,8 @@ static LedType thisLedType = (LedType)lampType;
 static DevStatus thisStatus = DevStatus::STARTING; // initial state  DevStatus enum must start with {READY, STARTING, FAILURE, ...
 static const uint32_t pwmFreqHz = 5000; // used by RGB3Pin and Mono
 static constexpr uint32_t kTickMs = 125; // duration of rapid blink in ms
+static constexpr uint16_t kPulseOnTicks = static_cast<uint16_t>(1000 / kTickMs); // 8 ticks = 1 second on
+static constexpr uint16_t kPulseOffTicks = static_cast<uint16_t>(60000 / kTickMs - kPulseOnTicks); // 472 ticks = 59 seconds off
 static bool lampInit = false;
 
 // Predeclared tables 
@@ -557,11 +560,11 @@ constexpr LedStyle kStyles[] = {
   // first entry should always be solid white if different states not used
   {Color::White,  Blink::Solid},
   {Color::Cyan,   Blink::Medium},
-  {Color::Red,    Blink::Rapid},
-  {Color::Blue,   Blink::Medium}, 
-  {Color::Green,  Blink::Solid},
-  {Color::Yellow, Blink::Fast},
-  {Color::Magenta, Blink::Slow},
+  {Color::Red,    Blink::Solid},   // FAILURE: solid red
+  {Color::Blue,   Blink::Medium},
+  {Color::Green,  Blink::Minute},  // READY: 1 second green every minute
+  {Color::Red,    Blink::Solid},   // OFFLINE: solid red
+  {Color::Red,    Blink::Solid},   // AP_MODE: not normally serving, solid red
 };
 static_assert(std::size(kStyles) >= static_cast<size_t>(DevStatus::Count), "LedStyle must have an entry in order of each devStatus");
 
@@ -575,7 +578,8 @@ constexpr uint8_t kBlinkToggleTicks[] = {
   8,   // Slow   (toggle every 1000 ms)
   4,   // Medium (toggle every 500 ms)
   2,   // Fast   (toggle every 250 ms)
-  1    // Rapid  (toggle every 125 ms)
+  1,   // Rapid  (toggle every 125 ms)
+  0    // Minute (asymmetric pulse, handled by kPulseOnTicks/kPulseOffTicks)
 };
 static_assert(std::size(kBlinkToggleTicks) == static_cast<size_t>(Blink::Count), "kBlinkToggleTicks must have one entry per Blink");
 
@@ -603,8 +607,9 @@ static_assert(monoLevel({255, 255, 255}) == 255, "White must map to full level")
 // Shared between API callers and ledTask (guarded by m_mux)
 portMUX_TYPE m_mux  = portMUX_INITIALIZER_UNLOCKED;
 Rgb          m_onColor     = {0, 0, 0};
-uint8_t      m_toggleTicks = 0;  // 0 = solid
-uint8_t      m_tickCount   = 0;
+uint8_t      m_toggleTicks = 0;  // 0 = solid or Minute pulse
+uint16_t     m_periodTicks = 0;  // 0 = symmetric blink or solid; > 0 = asymmetric pulse only
+uint16_t     m_tickCount   = 0;
 bool         m_phaseOn     = true;
 bool         m_change      = false;   // change, redraw on next tick
 
@@ -645,6 +650,14 @@ void ledTask(void*) {
     if (m_change) {  // new status or brightness
       m_change = false;
       doWrite = true;
+    } else if (m_periodTicks != 0) {
+      // Minute pulse: 1 second on, 59 seconds off; repeat independently of setLamp calls.
+      const uint16_t phaseTicks = m_phaseOn ? kPulseOnTicks : kPulseOffTicks;
+      if (++m_tickCount >= phaseTicks) {
+        m_tickCount = 0;
+        m_phaseOn   = !m_phaseOn;
+        doWrite     = true;
+      }
     } else if (m_toggleTicks != 0 && ++m_tickCount >= m_toggleTicks) {
       m_tickCount = 0;
       m_phaseOn   = !m_phaseOn;
@@ -662,10 +675,12 @@ void applyState() {
   const LedStyle& st = styleFor(thisStatus);
   const Rgb     on = render(st.color, thisBright);
   const uint8_t tk = kBlinkToggleTicks[static_cast<size_t>(st.blink)];
+  const uint16_t period = st.blink == Blink::Minute ? kPulseOnTicks + kPulseOffTicks : 0;
 
   portENTER_CRITICAL(&m_mux);
   m_onColor     = on;
   m_toggleTicks = tk;
+  m_periodTicks = period;
   m_tickCount   = 0;
   m_phaseOn     = true;
   m_change       = true;
@@ -757,7 +772,9 @@ void setLamp(DevStatus s, uint8_t lampLevel) {
 }
 
 void setLamp(DevStatus s) {
-  if (lampType == (int)LedType::WS2812) setLamp(s, Brightness::Low);
+  // WS2812 status colours (including the READY pulse and red faults) use the
+  // configured brightness, so later blocklist reloads do not dim the indicator.
+  if (lampType == (int)LedType::WS2812) setLamp(s, (Brightness)lampLevel);
   else setLamp(s, Brightness::High);
 }
 
diff --git a/wifiEth.cpp b/wifiEth.cpp
index 925d426..ec865e0 100644
--- a/wifiEth.cpp
+++ b/wifiEth.cpp
@@ -8,6 +8,7 @@
 
 #include "appGlobals.h"
 #include <esp_task_wdt.h>
+#include <esp_timer.h>
 #include <esp_wifi.h>
 #include <atomic>
 
@@ -62,6 +63,43 @@ esp_ping_handle_t pingHandle = NULL;
 bool usePing = true;
 
 static bool startPing();
+static esp_timer_handle_t wifiRetryTimer = NULL;
+
+// Initial connection failures leave no ping task running. Retry with the saved
+// credentials from a timer until the station receives an IP.
+static void wifiRetryCallback(void *arg) {
+  if (netMode != 0 || !ST_SSID[0] || WiFi.STA.status() == WL_CONNECTED) return;
+  LOG_WRN("WiFi retry: resetting failed association and requesting reconnect ...");
+  esp_err_t derr = esp_wifi_disconnect();
+  LOG_WRN("WiFi retry disconnect: %s (%d)", esp_err_to_name(derr), (int)derr);
+  vTaskDelay(pdMS_TO_TICKS(200));
+  esp_err_t cerr = esp_wifi_connect();
+  LOG_WRN("WiFi retry connect: %s (%d), status %d", esp_err_to_name(cerr), (int)cerr, (int)WiFi.STA.status());
+}
+
+static bool startWifiRetryTimer() {
+  if (wifiRetryTimer == NULL) {
+    esp_timer_create_args_t timerArgs = {};
+    timerArgs.callback = wifiRetryCallback;
+    timerArgs.arg = NULL;
+    timerArgs.dispatch_method = ESP_TIMER_TASK;
+    timerArgs.name = "wifiRetry";
+    esp_err_t err = esp_timer_create(&timerArgs, &wifiRetryTimer);
+    if (err != ESP_OK) {
+      LOG_WRN("WiFi retry timer could not be created: 0x%X", err);
+      return false;
+    }
+  }
+  esp_err_t err = esp_timer_stop(wifiRetryTimer);
+  if (err != ESP_OK && err != ESP_ERR_INVALID_STATE) LOG_WRN("WiFi retry timer stop error: 0x%X", err);
+  err = esp_timer_start_periodic(wifiRetryTimer, (uint64_t)wifiTimeoutSecs * 1000000ULL);
+  if (err != ESP_OK) {
+    LOG_WRN("WiFi retry timer could not be started: 0x%X", err);
+    return false;
+  }
+  LOG_INF("WiFi retry timer started (%us)", (unsigned)wifiTimeoutSecs);
+  return true;
+}
 char timezone[FILE_NAME_LEN] = "GMT0";
 char ntpServer[MAX_HOST_LEN] = "pool.ntp.org";
 
@@ -176,6 +214,7 @@ static void onNetEvent(arduino_event_id_t event, arduino_event_info_t info) {
     }
     case ARDUINO_EVENT_WIFI_STA_GOT_IP:
       LOG_INF("Wifi Station IP, use '%s://%s' to connect", useHttps ? "https" : "http", formatIPstr());
+      if (wifiRetryTimer != NULL) esp_timer_stop(wifiRetryTimer);
       if (pingHandle == NULL) startPing(); // Start ping monitor when IP is guaranteed
 #ifdef IS_ADBLOCKER
       if (APstarted && netMode == 0 && ST_SSID[0]) {
@@ -189,7 +228,11 @@ static void onNetEvent(arduino_event_id_t event, arduino_event_info_t info) {
     case ARDUINO_EVENT_WIFI_STA_LOST_IP: LOG_INF("Wifi Station lost IP"); break;
     case ARDUINO_EVENT_WIFI_AP_STAIPASSIGNED: break;
     case ARDUINO_EVENT_WIFI_STA_CONNECTED: LOG_INF("WiFi Station connection to %s, using hostname: %s", ST_SSID, hostName); break;
-    case ARDUINO_EVENT_WIFI_STA_DISCONNECTED: LOG_INF("WiFi Station disconnected"); break;
+    case ARDUINO_EVENT_WIFI_STA_DISCONNECTED: {
+      unsigned discReason = (unsigned)info.wifi_sta_disconnected.reason;
+      LOG_WRN("WiFi Station disconnected reason %u (%s), status %d", discReason, WiFi.STA.disconnectReasonName((wifi_err_reason_t)discReason), (int)WiFi.STA.status());
+      break;
+    }
     case ARDUINO_EVENT_WIFI_AP_STACONNECTED: LOG_INF("WiFi AP client connection"); break;
     case ARDUINO_EVENT_WIFI_AP_STADISCONNECTED: LOG_INF("WiFi AP client disconnection"); break;
     case ARDUINO_EVENT_WIFI_AP_PROBEREQRECVED: break;
@@ -430,7 +473,8 @@ static bool startWifi(bool firstcall = true) { // firstcall: true on initial inv
     WiFi.mode(WIFI_STA);
     vTaskDelay(1); // Yield to allow Wi-Fi driver task to process initialization.
     if (ST_SSID[0]) {
-      wifiScan(); // get SSID details
+      // The connection below applies ALL_CHANNEL_SCAN and performs its own scan.
+      // Do not pre-scan here, before those settings have been applied.
       // Configure Station (STA) bandwidth to 20 MHz (BW20) for connection stability
 #if ESP_ARDUINO_VERSION < ESP_ARDUINO_VERSION_VAL(4, 0, 0)
       esp_err_t err_sta = esp_wifi_set_bandwidth(WIFI_IF_STA, WIFI_BW_HT20); // Options: WIFI_BW_HT20 - 72.2 Mbps, maximum stability; WIFI_BW_HT40 - 150 Mbps, higher throughput(NA due to hardware limitations).
@@ -488,7 +532,8 @@ static bool startWifi(bool firstcall = true) { // firstcall: true on initial inv
       setWifiIP();
       WiFi.STA.enableIPv6(USE_IP6); 
       WiFi.STA.begin();
-      WiFi.STA.connect(ST_SSID, ST_Pass);
+      // The local 2.4GHz AP is fixed to channel 3; scan only that channel.
+      WiFi.STA.connect(ST_SSID, ST_Pass, 3);
       wlStat = WL_NO_SSID_AVAIL; // Reset status; reconnection is deferred to background ping task.
       
       // Poll connection status with a 5-second timeout to prevent indefinite blocking.
@@ -560,6 +605,10 @@ static bool startWifi(bool firstcall = true) { // firstcall: true on initial inv
     }
   }
   
+  // A failed first connection has not started the ping watchdog yet. Retry from
+  // this independent timer, using the latest configured credentials.
+  if (netMode == 0 && ST_SSID[0] && wlStat != WL_CONNECTED) startWifiRetryTimer();
+
   // Start mDNS on ESP32-S3 / ESP32-P4 if the Station obtained a valid IP address.
 #if CONFIG_IDF_TARGET_ESP32S3 || CONFIG_IDF_TARGET_ESP32P4
   if (netMode == 0) {
~~~
