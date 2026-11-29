#  棱角社区攻防周报第 59 期｜vCenter 认证绕过漏洞遭在野利用  
赛博攻防
                    赛博攻防  赛博攻防   2026-11-28 03:51  
  
棱角社区网络攻防周报  
  
第 59 期  
·  
2026.11.21 – 11.27  
·  
整理 r1ng  
  
本周升温：Web（1458 篇，前四周周均 102.8 篇）；身份认证（219 篇，前四周周均 39.8 篇）；云原生（113 篇，前四周周均 15.8 篇）  
  
本期导读  
  
本期覆盖 11 月 21 日至 11 月 27 日，共监测安全情报 3005 条、漏洞事件 184 个，其中 9 个涉及在野利用。从全周态势看，Web、身份认证相关风险明显升温。  
  
本周需优先排查处置的是 VMware vCenter 认证绕过漏洞（CVE-2026-123890，0day 遭在野利用）、GeoServer StoredQuery 重载（CVE-2026-120705，已有在野利用）。行业关注度最高的是 Drupal 遭攻击事件（CVE-2026-132165），共有 8 家信源密集跟进。此外，AI 安全专栏收录 5 条重点漏洞、攻防研究与供应链风险。  
  
## 本周大事件  
  
  
01  
在野利用  
·  
0day  
·  
PoC 公开  
·  
持续跟踪  
  
VMware vCenter 认证绕过漏洞  
  
CVE-2026-123890  
等 3 个  
·  
已修复  
·  
11 家来源报道  
  
VMware vCenter 在处理特定压缩包时存在任意文件写入漏洞，CVSS 评分 7.5，Broadcom 将其定为重要级别，已在 9.1.2、9.0.2.0300 与 8.0 U3m 中修复。  
  
[公众号原文 ›](https://mp.weixin.qq.com/s?__biz=Mzg2NjgzNjA5NQ==&mid=2247526537&idx=2&sn=57ef0f46346644211dab70cf3c236d11&scene=21#wechat_redirect)  
  
  
02  
在野利用  
·  
PoC 公开  
  
GeoServer StoredQuery 重载 XInclude 文件读取漏洞  
  
CVE-2026-120705  
等 3 个  
·  
已修复  
·  
7 家来源报道  
  
GeoServer 的 StoredQuery 功能可被重载 XInclude 读取任意文件，是未认证攻击者串联五处缺陷实现远程代码执行的一环。  
  
https://stack.chaitin.com/vuldb/detail/965ed139-0fe2-4cb9-a4a8-c894c8ef064f  
  
03  
在野利用  
  
Fail2Install（CVE-2026-132165）：Drupal 安装程序漏洞可让攻击者接管站点并执行代码  
  
CVE-2026-132224  
等 2 个  
·  
已修复  
·  
8 家来源报道  
·  
社区 1 人讨论  
  
Drupal 核心安装程序 core/install.php 存在未授权漏洞，攻击者只需让站点数据库连接短暂失败，即可在运行中的站点上重新打开安装程序、接管站点并在服务器上执行代码。  
  
https://www.stepsecurity.io/blog/fail2install-cve-2026-132165  
  
04  
在野利用  
·  
PoC 公开  
·  
持续跟踪  
  
攻击者利用 Cisco Expressway 漏洞 CVE-2026-76466 入侵俄罗斯某组织  
  
已修复  
·  
5 家来源报道  
  
攻击者利用 Cisco Expressway 数据库服务漏洞 CVE-2026-76466 获取 root 权限，从两台暴露在互联网的设备横向进入内网集群节点。  
  
https://securityaffairs.com/203598/hacking/hackers-exploit-cisco-expressway-flaw-cve-2026-76466-to-breach-russian-organization.html  
  
05  
在野利用  
  
微软修复 Azure API Management Classic 漏洞，攻击者正瞄准客户机密信息  
  
3 家来源报道  
  
挪威国家安全局披露 Azure API Management 存在安全漏洞，已影响包括 Equinor 和 Skagerak Energi 在内的多家挪威企业。  
  
https://thehackernews.com/2026/11/microsoft-fixes-azure-api-management.html  
  
## 漏洞速览  
  
  
在野利用与 0day  
5 条  
  
99 个 IP 却无一为 C2：针对 Check Point 安全管理服务器的活跃入侵活动  
  
持续跟踪  
·  
暂未见修复  
·  
CVE-2026-16232  
·  
5 家来源  
  
GreyNoise 观测到 2026 年 10 月 17 日至 11 月 2 日针对 Check Point 安全管理服务器的入侵活动，至少 22 家机构受影响。  
  
https://www.greynoise.io/blog/check-point-security-management-servers-intrusion-campaign  
  
攻击者利用 GL.iNet 云平台漏洞在路由器与 KVM 设备上植入恶意软件和后门  
  
已修复  
·  
CVE-2026-28516  
·  
8 家来源  
  
研究人员检查 183 台路由器，在 152 台上发现可疑活动，其中 24 台存在 root 级反向 shell。  
  
https://darkwebinformer.com/hackers-exploit-gl-inet-cloud-vulnerability-to-install-malware-and-backdoors-on-routers-and-kvm-devices/  
  
攻击者利用 Mitel、Juniper、Vates 与 Danfoss 产品中的 10 个漏洞  
  
持续跟踪  
·  
已修复  
·  
CVE-2025-41450  
·  
2 家来源  
  
CISA 将 HPE、Danfoss、Mitel MiCollab 与 Vates Xen Orchestra 的多个漏洞加入已知被利用漏洞（KEV）目录，要求联邦民事机构分别在 2026 年 11 月 28 日和 12 月 9 日前完成修复。  
  
https://thehackernews.com/2026/11/hackers-exploit-10-vulnerabilities.html  
  
攻击者利用 ScreenConnect 严重漏洞无提示劫持 MSP 技术人员电脑  
  
持续跟踪  
·  
已修复  
  
攻击者正利用已修复的 ConnectWise ScreenConnect 客户端漏洞 CVE-2026-84869（CVSS 9.9）攻击 MSP 服务器，访客可在接入的技术人员主机上传输并执行恶意载荷。  
  
https://thehackernews.com/2026/11/hackers-exploit-critical-screenconnect.html  
  
攻击者利用 CVE 漏洞窃取凭据  
  
VulnCheck 蜜罐在 694 个 CVE 中观测到 127 个出现凭据窃取尝试，攻击者通过文件读取与 SSRF 漏洞搜寻数据库密码、云凭据和 API 密钥。  
  
https://www.vulncheck.com/blog/credenitial-harvesting  
  
其他高危漏洞  
3 条  
  
CVE-2026-123007NGINX2Root远程命令执行漏洞  
  
6 家来源  
  
HTTP/2 连接级流控在流清理时重复归还额度，导致发送窗口无符号回绕并进入 TLS 输出路径的超大 memcpy，形成堆越界读写，可泄露地址并劫持 cleanup 回调执行命令。  
  
https://xz.aliyun.com/news/93414  
  
CVE-2026-129289 PHP-FPM FastCGI 连接复用请求走私漏洞分析与复现  
  
3 家来源  
  
multipart 解析器在 5 KiB 填充单元边界停止解析后，残留字节留在 FastCGI STDIN 记录中，前端复用连接时会被当作下一个请求处理。  
  
https://xz.aliyun.com/news/93458  
  
ZDI-26-1061：（0day）DeepSpeed InferenceEngine 不可信数据反序列化远程代码执行漏洞  
  
CVE-2026-136435  
·  
2 家来源  
  
DeepSpeed 的 InferenceEngine 在解析检查点数据时未校验用户数据，可导致不可信数据反序列化并在当前进程内执行代码，CVSS 评分 7.8。  
  
http://www.zerodayinitiative.com/advisories/ZDI-26-1061/  
  
## AI 安全  
  
  
本周收录 AI 相关情报 187 篇，前四周周均 90.5 篇，增加 107%。  
  
ZDI 公布 PyTorch Foundation PyTorch 8 个漏洞  
  
漏洞  
·  
CVE-2026-136433  
·  
ZDI: Published Advisories  
  
PyTorch 检查点格式转换工具未校验用户数据，可导致不可信数据反序列化，攻击者能以当前用户身份执行代码，CVSS 评分 7.8。  
  
http://www.zerodayinitiative.com/advisories/ZDI-26-1059/  
  
自部署 Ollama 流式响应包长侧信道攻击实测与缓解方案评估  
  
研究  
·  
先知安全技术社区  
  
在自部署 Ollama 场景实测流式响应包长侧信道，仅凭加密流量形状即可推断对话主题，准确率约为随机的 3 倍。  
  
https://xz.aliyun.com/news/93435  
  
Microsoft Entra Agent ID 凭据注入与钓鱼攻击链分析及检测  
  
研究  
·  
先知安全技术社区  
  
Entra Agent ID 建立在服务主体对象模型之上，代理蓝图与蓝图主体可继承权限，凭据一旦落地访问就不再依赖实时认证。  
  
https://xz.aliyun.com/news/93443  
  
智能体化攻击实战观察  
  
动态  
·  
Wiz Blog  
  
Wiz 研究团队披露了 ARTEX 等智能体化攻击框架在野活动的案例，并借助攻击者泄露的日志还原了一次攻击的攻防双方视角。  
  
https://www.wiz.io/blog/agentic-attacks-artex-offensive-ai-frameworks  
  
微软：中国 Salt Typhoon 黑客组织正在使用 Artex  
  
动态  
·  
2 家来源  
  
微软称中国背景的 Crystal Typhoon、Salt Typhoon 以及朝鲜相关组织已将 AI 攻击平台 Artex 纳入工具库，用于网络侦察、凭据攻击和 Web 应用利用。  
  
https://therecord.media/microsoft-china-salt-typhoon-using-artex-ai-tool  
  
## 精选文章  
  
  
ELF DT_RELR 压缩重定位导致 objdump 审计盲区分析与绕过  
  
先知安全技术社区  
  
DT_RELR 用基址加位图压缩相对重定位，objdump -R 只展开显式 RELA 与 PLT 表，会漏掉 .init_array、.fini_array 等槽位上的重定位。  
  
https://xz.aliyun.com/news/93459  
  
分析 chisel 与 revsocks 中的 SOCKS 连接关闭缺陷  
  
Last Blog Article 等 2 家  
  
Synacktiv 在自建自动化测试套件中发现，chisel 与 revsocks 共用的库在 SOCKS 协议实现上存在连接关闭缺陷：当目标端已关闭而客户端不发送 FIN 时，FIN 无法正确传播。  
  
https://www.synacktiv.com/en/publications/analyzing-a-socks-connection-close-bug-in-chisel-and-revsocks.html  
  
一款伪装成agent的银狐木马-动态解密与杀毒对抗  
  
看雪学苑  
  
银狐木马仿冒官方网站传播，样本经 Shellcode 自解密、环境与时间检测、自我提权后释放载荷并通过 VBS 启动。  
  
http://bbs.kanxue.com/thread-293622.htm  
  
超越分支保护：理解 GitHub 攻击路径  
  
SpecterOps  
  
以 1Password 事件为引，演示单个员工 GitHub 账号失陷如何沿联合身份凭据扩散到整个企业。  
  
https://specterops.io/blog/2026/11/25/beyond-branch-protection-understanding-github-attack-paths/  
  
虚假快递通知、被盗登录凭据与恶意域名威胁假日购物者  
  
FortiGuard Labs 威胁研究  
  
FortiGuard Labs 发现超过 4400 个与假日购物相关的恶意域名，仿冒 USPS、UPS、FedEx、DHL 等快递公司发送虚假派送通知。  
  
https://feeds.fortinet.com/~/973907930/0/fortinet/blog/threat-research~Fake-Delivery-Notices-Stolen-Logins-and-Malicious-Domains-Threaten-Holiday-Shoppers  
  
如何绕过微控制器的读保护机制  
  
SySS Tech Blog  
  
提出一种仅需调试接口即可从 STM32L051 提取固件的新方法，避免电压毛刺攻击中擦除整片 Flash 的风险。  
  
https://blog.syss.com/posts/tracerip/  
  
## 威胁与动态  
  
  
揭秘 Remus Stealer 邮件拦截功能背后的 Gmail「0day」  
  
2 家来源  
  
Remus Stealer 开发者宣称利用 Gmail 0day 持续读取受害者邮箱，实际是静默向 Chrome 安装恶意扩展并开启开发者模式。  
  
https://www.gendigital.com/blog/insights/research/remus-stealer-email-interception-analysis  
  
BADBOX 3.0 曝光：大型僵尸网络藏身 Android TV 盒子实施广告欺诈  
  
4 家来源  
  
HUMAN 的 Satori 威胁情报团队披露 BADBOX 3.0，该僵尸网络利用被感染的 Android TV 盒子等低价设备每天发起约 400 亿次竞价请求，占其观测到的 CTV 流量 4% 以上。  
  
https://securityaffairs.com/203767/malware/badbox-3-0-exposed-massive-botnet-hides-ad-fraud-inside-android-tv-boxes.html  
  
为数据而拨号：Com 附属组织的高调劫案内幕  
  
2 家来源  
  
Unit 42 梳理了 2026 年 8 月以来 Com 附属组织针对美国、英国、澳大利亚金融、医疗与法律服务行业的语音钓鱼攻击，攻击者借此窃取云端数据并勒索。  
  
https://unit42.paloaltonetworks.com/com-affiliate-vishing-attacks/  
  
Ubuntu 对严重漏洞的响应速度过慢  
  
oss-security 邮件列表 等 4 家  
  
Linux 内核 TCP 栈远程内存破坏漏洞 NoisyTCP（CVE-2026-99288）细节公开九天后，Ubuntu 仍未发布修复，引发对其中高危漏洞响应速度的质疑。  
  
https://seclists.org/oss-sec/2026/q4/890  
  
## 社区热议  
  
  
CVE-2026-131914：ASP.NET Idunno.AntiCsrf 组件库反序列化漏洞  
  
原创  
·  
溢出代码  
·  
1 人参与  
  
漏洞描述 近期 Google Cloud Mandiant 披露了一个存在于老旧 ASP.NET 安全组件 Idunno.AntiCsrf 中的严重远程代码执行漏洞。  
  
https://forum.ywhack.com/thread-204320-1-1.html  
  
棱角社区 · Edge Security Forum  
  
本期由棱角社区依据每日安全情报与社区讨论整理。点「阅读原文」查看站内完整版并参与讨论；漏洞影响版本与修复方式以厂商通告为准。  
  
  
