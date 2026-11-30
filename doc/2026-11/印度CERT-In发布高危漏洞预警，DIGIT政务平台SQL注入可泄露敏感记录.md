#  印度CERT-In发布高危漏洞预警，DIGIT政务平台SQL注入可泄露敏感记录  
 FreeBuf   2026-11-30 10:00  
  
![FreeBuf](https://mmbiz.qpic.cn/mmbiz_gif/icBE3OpK1IX2iaHPjnM0GZC4H4vLmVz07FdejB5OQPtWt8gt9cwqNmeIQjtLYXyXKndicczXQugNHRSKZmtPAwYS5j84AEYcGfKVALHwicnOj7M/640?wx_fmt=gif "")  
  
  
![印度CERT-In发布DIGIT漏洞预警](https://mmbiz.qpic.cn/mmbiz_png/icBE3OpK1IX2ic15icicuCovHCwvRnb4bEjfA2mdbNqNQAVwsZahRVw4u2gxKgE8icRC43q4S0KehxRZk7Dx1FEdoH8bOkHPibxXAub4iaVyGOicV94/640?wx_fmt=png "")  
  
  
印度计算机应急响应小组（CERT-In）发布预警称，DIGIT Core v2.9版本存在SQL注入漏洞，远程攻击者无需登录即可读取、篡改或删除数据库中的敏感记录。  
  
  
该机构在编号为CIVN-2026-0570的官方漏洞公告中将该漏洞评为高危级别，建议相关用户升级至DIGIT Core v2.9.3版本。目前公告未提及该漏洞已遭在野利用，也未确认已有敏感记录泄露。  
  
  
此次漏洞影响平台的用户与访问控制服务组件。DIGIT是一款开源平台，可依托共享软件组件与数据注册中心，帮助地方政府及其他机构搭建数字公共服务系统。  
  
  
受威胁的记录范围取决于各机构数据库的存储内容，以及受影响服务的访问权限。CERT-In溯源确认，漏洞根源在于受影响组件构建数据库查询时，对用户输入的处理逻辑存在缺陷。  
  
  
SQL是应用用于读取、更新数据库信息的编程语言。当应用未对用户输入和数据库指令做有效隔离时，就会引发SQL注入漏洞。  
  
  
Part  
01  
  
SQL注入无需账号即可利用  
  
  
Cyber Security News在其发布的SQL注入攻击与防护指南中解释，这类输入处理缺陷会让攻击者诱导数据库执行应用未授权的操作。本次漏洞的利用门槛极低，攻击者不需要持有平台账号即可发起攻击。  
  
  
该漏洞的风险不止于数据窃取。除了窃取数据，攻击者还可能篡改数据库内容，导致工作人员依赖错误记录开展工作。  
  
  
哪怕没有信息被盗，攻击者删除数据条目的操作也可能直接造成服务中断。  
  
  
目前CERT-In尚未明确受影响的具体机构及记录类型。这一点与此前Cyber Security News报道的Django SQL注入漏洞不同，后者已监测到实际利用活动。  
  
  
本次针对DIGIT平台的公告仅描述了漏洞存在时的潜在风险，并未发现攻击已经发生的证据。  
  
  
Part  
02  
  
官方建议尽快升级修复  
  
  
管理员应首先排查当前运行的版本，使用eGov Foundation发布的DIGIT Core v2.9.3版本升级受影响的部署。  
  
  
版本排查范围需覆盖测试环境、预发布环境与生产环境，尤其要重点排查存有生产数据副本的非生产环境。升级完成后，团队需确认修复版本已正常运行，同时验证用户与访问控制相关功能可正常使用。  
  
  
针对可通过公网访问的受影响部署，团队还需妥善留存应用日志与数据库日志，排查是否存在异常数据库活动或不明原因的记录变更。  
  
  
例如，若出现数据库错误量突增的情况，需要结合应用日志交叉核验。但这类异常本身无法证明已有攻击者访问了敏感数据。  
  
  
打补丁的作用是修复已知漏洞。日志排查则是为了确认升级完成前系统是否已发生异常活动，如果日志留存范围有限，即使排查未发现异常，也无法排除系统此前已遭入侵访问的可能。  
  
  
参考来源：  
  
CERT-In Warns Critical DIGIT Government Platform SQL Injection Flaw Could Expose Sensitive Records  
  
https://cybersecuritynews.com/cert-in-warns-critical-digit-sql-injection-flaw/  
  
###   
  
### 推荐阅读  
  
  
[](https://mp.weixin.qq.com/s?__biz=MjM5NjA0NjgyMA==&mid=2651351016&idx=3&sn=d224081e5f21f76580f08cd93c037d34&scene=21#wechat_redirect)  
  
  
###   
  
### 电报讨论  
  
  
[]()  
  
  
###   
  
  
![扫码加入AI安全交流群](https://mmbiz.qpic.cn/mmbiz_png/icBE3OpK1IX1yIKXfOMczckibBZWP9RYQX7qbBOOm450Ic5j3JSzRPuHNQD2kmjFxUYL7qQwb5nhRkicJ1Bzzuiawibaq8bJDr6QYPpNxBDFIjXY/640?wx_fmt=png "")  
  
  
![下载FreeBuf知识大陆APP](https://mmbiz.qpic.cn/mmbiz_png/icBE3OpK1IX3M7ZHUWxQm5Ip5dKibIh6pvJbJcgPHoaSWVDZ9m2icf8bF9zUOicDjpb8BQdXG1xicH94AZxuibfygnzXK9nia9H2b1Yk87wlVrEicWY/640?wx_fmt=png "")  
  
  
  
