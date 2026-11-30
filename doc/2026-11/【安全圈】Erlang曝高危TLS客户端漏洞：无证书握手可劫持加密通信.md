#  【安全圈】Erlang曝高危TLS客户端漏洞：无证书握手可劫持加密通信  
安全圈
                    安全圈  安全圈   2026-11-30 11:00  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_png/aBHpjnrGylgOvEXHviaXu1fO2nLov9bZ055v7s8F6w1DD1I0bx2h3zaOx0Mibd5CngBwwj2nTeEbupw7xpBsx27Q/640?wx_fmt=other&from=appmsg&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1 "")  
  
**关键词**  
  
  
  
漏洞  
  
  
**核心事实**  
：开源电信级高并发运行时平台 Erlang/OTP 官方披露严重安全漏洞 CVE-2026-124286，CVSS 3.1 基础评分高达 9.1。该漏洞存在于 Erlang 内置的 TLS 客户端实现中。当 Erlang 客户端明确配置了完整的服务端证书认证机制时，攻击者只需在 TLS 1.2 握手阶段省略发送数字证书，并下发未经签名的密钥交换参数，即可诱骗客户端盲目完成握手。处于中间人（AitM）网络位置的黑客无需掌握目标私钥或持有 CA 根证书，即可无感拦截、解密并篡改所有加密通信流量。  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/sbq02iadgfyFDpJPHTZiaKhPU3FXP9LKhrmTGDmNaSJXkDnbEKd3UFXxpBo1lzZvYM3MKeacR4OaYQajDR5Lj2U3yLmNNhTKYiajouwicqMxv88/640?wx_fmt=other&from=appmsg "")  
  
该漏洞由安全研究员 Philip Calvin 独立发现并向官方提报。由于 Erlang/OTP 广泛作为全球电信路由系统、金融交易清算及主流消息队列中间件（如 RabbitMQ）的底层基石，其客户端安全防线失守直接威胁大量企业级后端链路。  
## 🔍 漏洞机理剖析：状态机盲区与未签名密钥交换绕过  
  
在标准的 TLS 1.2 握手规范中，当双方协商使用前向安全密码套件（如 ECDHE_RSA）时，协议流程强制要求执行双重验证：  
- **标准合规流程**  
：服务端向客户端依次发送 `Certificate`（包含合法的 X.509 公钥证书链）以及 `ServerKeyExchange`（包含临时 ECDH 椭圆曲线公钥参数，且必须使用证书对应的 RSA 私钥生成数字签名）。客户端首先核验证书有效性，再利用证书公钥核验密钥交换参数的签名真伪。  
  
- **Erlang ssl 模块的状态机逻辑缺陷**  
：在易受攻击的 Erlang 版本中，当恶意服务器故意不发送 `Certificate` 报文，而是直接跨步发送一份未签名的 `ServerKeyExchange`（即匿名 ECDH 参数）时，Erlang 客户端的状态机未抛出协议中断异常，反而误将此次通信视作合法的握手会话，直接派生对称加密会话密钥并建立安全信道。  
  
- **中间人透明伪造破坏力**  
：这种“无证书即放行”的严重逻辑穿透，使得网络监听者只要能在 DNS 劫持、BGP 路由劫持或内网 ARP 欺骗下截获握手请求，就能以任意身份冒充服务端，导致端到端传输加密完全形同虚设。  
  
## ⚡ 受影响范围：电信与分布式中间件大盘承压  
  
官方通告确认，该缺陷对 Erlang/OTP 历史主流版本形成大面积穿透：  
- **受影响组件版本**  
：Erlang/OTP >= 17.0（涵盖过去数年的所有核心稳定分支），以及底层 `ssl` 库版本 >= 5.3.4。  
  
- **重灾区应用场景**  
：凡是作为 TLS 客户端对外发起出站连接的 Erlang 应用程序均处于暴露面。包括 RabbitMQ 联邦集群同步（Federation / Shovel 互联插件）、ejabberd 即时通信跨域路由、EMQX 物联网 MQTT 桥接出站，以及金融量化系统对接外部行情交易网关的 Erlang 客户端。  
  
## 🛡️ 应急处置与技术加固方案  
  
针对 CVE-2026-124286 的威胁面，运维与架构团队应立即执行以下加固步骤：  
- **立即升级到官方修复版本**  
：  
OTP 29 分支：升级至 29.0.3  
（对应 ssl 11.7.3）；  
OTP 28 分支：升级至 28.5.0.9  
（对应 ssl 11.6.0.8）；  
OTP 27 分支：升级至 27.3.4.14  
（对应 ssl 11.2.12.10）。  
  
- **配置级强制限制为 TLS 1.3**  
：若产线环境受制于发版窗口无法即刻重启更新，应修改 Erlang TLS 客户端参数，显式将支持协议限制为仅允许 TLS 1.3（例如配置 {versions, ['tlsv1.3']}  
）。TLS 1.3 规范对握手机制进行了重构，天然免疫该绕过漏洞。  
  
- **切勿采用静态 RSA 降级替代**  
：官方明确警告，虽然限制为静态 RSA 密码套件可以规避未签名密钥交换，但静态 RSA 不提供前向保密性且已被现代服务器大面积弃用，强行使用会引发广泛的握手断连故障，不可作为合规解法。  
  
  END    
  
  
阅读推荐  
  
  
[【安全圈】教育系统内鬼出卖3.5万学生信息 黑产链条被斩断](https://mp.weixin.qq.com/s?__biz=MzIzMzE4NDU1OQ==&mid=2652080115&idx=1&sn=d9c7979b5b8b4b19ab8ccc7ca2f01724&scene=21#wechat_redirect)  
  
  
   
  
[【安全圈】电子政务平台 DIGIT 曝出严重 SQL 注入漏洞](https://mp.weixin.qq.com/s?__biz=MzIzMzE4NDU1OQ==&mid=2652080115&idx=2&sn=8a01cdd9eb26ba4a0e08e3b376b08566&scene=21#wechat_redirect)  
  
  
   
  
[【安全圈】黑客利用 AI 工具入侵美国大学理事会系统，部分用户账号信息泄露](https://mp.weixin.qq.com/s?__biz=MzIzMzE4NDU1OQ==&mid=2652080115&idx=3&sn=5485b99eeac2ab6ba513f302c553b4f2&scene=21#wechat_redirect)  
  
  
   
  
[【安全圈】“微软 2026 最大宕机”事件后，Outlook 和 GitHub 再次反馈出现服务故障](https://mp.weixin.qq.com/s?__biz=MzIzMzE4NDU1OQ==&mid=2652080104&idx=1&sn=6bf9da482c8a864832eb8b0639faf4fd&scene=21#wechat_redirect)  
  
  
   
  
![](https://mmbiz.qpic.cn/mmbiz_gif/aBHpjnrGylgeVsVlL5y1RPJfUdozNyCEft6M27yliapIdNjlcdMaZ4UR4XxnQprGlCg8NH2Hz5Oib5aPIOiaqUicDQ/640?wx_fmt=gif "")  
  
  
  
![](https://mmbiz.qpic.cn/mmbiz_png/aBHpjnrGylgeVsVlL5y1RPJfUdozNyCEDQIyPYpjfp0XDaaKjeaU6YdFae1iagIvFmFb4djeiahnUy2jBnxkMbaw/640?wx_fmt=png "")  
  
**安全圈**  
  
![](https://mmbiz.qpic.cn/mmbiz_gif/aBHpjnrGylgeVsVlL5y1RPJfUdozNyCEft6M27yliapIdNjlcdMaZ4UR4XxnQprGlCg8NH2Hz5Oib5aPIOiaqUicDQ/640?wx_fmt=gif "")  
  
  
←扫码关注我们  
  
**网罗圈内热点 专注网络安全**  
  
**实时资讯一手掌握！**  
  
  
![](https://mmbiz.qpic.cn/mmbiz_gif/aBHpjnrGylgeVsVlL5y1RPJfUdozNyCE3vpzhuku5s1qibibQjHnY68iciaIGB4zYw1Zbl05GQ3H4hadeLdBpQ9wEA/640?wx_fmt=gif "")  
  
**好看你就分享 有用就点个赞**  
  
**支持「****安全圈」就点个三连吧！**  
  
![](https://mmbiz.qpic.cn/mmbiz_gif/aBHpjnrGylgeVsVlL5y1RPJfUdozNyCE3vpzhuku5s1qibibQjHnY68iciaIGB4zYw1Zbl05GQ3H4hadeLdBpQ9wEA/640?wx_fmt=gif "")  
  
  
