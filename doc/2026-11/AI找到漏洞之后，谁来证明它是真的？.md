#  AI找到漏洞之后，谁来证明它是真的？  
 Z2O安全攻防   2026-11-30 13:00  
  
使用AI挖漏洞时，发现一个挺有意思的现象。  
  
现在AI已经可以完成不少测试工作了。  
  
从分析代码、整理接口，到识别可疑参数、生成 Payload，再到输出一份完整的漏洞报告，整个过程越来越顺畅。  
  
但，拿到一份 AI 生成的报告，我反而不知道应该先相信哪一部分。  
  
漏洞位置是它找到的，Payload 是它生成的，测试结果也是它自己解释的。  
  
如果从头到尾都是 AI 自己给出的判断，我凭什么确认这次测试真的成功了？  
  
不是说AI找到的漏洞不可信，也不是说所有结果都必须人工重新测试。  
  
我觉得更思考的是：**「AI 在发现一个可疑问题之后，还需要完成哪些工作，才能让这份漏洞报告真正具有可信度？」**  
## 01. 一份完整的报告，不代表漏洞已经成立  
  
说一个比较常见的场景。  
  
让AI分析一个 Web 项目，它发现某个接口存在 SQL 注入风险。  
  
随后给出：  
- 可疑接口和参数。  
  
- 可能存在问题的代码位置。  
  
- 漏洞成因分析。  
  
- 测试 Payload。  
  
- 请求和响应结果。  
  
- 漏洞影响说明。  
  
从报告的完整程度来看，似乎已经没有什么问题了。  
  
但如果仔细看，就会发现这里面其实包含了几个不同的判断。  
  
首先，AI 找到了一个可疑参数。  
  
其次，它认为这个参数可能影响 SQL 查询。  
  
然后，它生成了一个测试请求。  
  
最后，它根据响应结果判断漏洞成立。  
  
问题在于，这几个步骤并不一定能够互相证明。  
  
例如，AI 发现了一段 SQL 查询代码：  
```
$sql = "SELECT * FROM goods ORDER BY " . $order;
```  
  
它认为 $order  
 存在 SQL 注入风险。  
  
这个判断有一定依据，但还需要继续确认：  
- $order  
 是否真的来自外部用户输入？  
  
- 参数进入查询之前有没有经过白名单映射？  
  
- 最终执行的 SQL 是什么？  
  
- 测试输入是否真的改变了查询结构？  
  
如果 $order  
 在进入 SQL 之前已经被限制为固定的几个排序字段，那么前面的代码片段就不能直接证明存在 SQL 注入。  
  
这也是我觉得AI漏洞报告需要我们需要注意的地方。  
  
**「模型能够识别危险代码，但危险代码不一定能够被攻击者实际触发。」**  
## 02. 找到问题和证明问题，是两件事  
  
最近看到一项2026年的研究，叫 VulAgent。  
  
它的思路让我觉得很有参考价值。  
  
研究人员没有让模型看到一段可疑代码后，直接输出漏洞结论，而是将整个过程设计成了：  
  
先识别安全敏感操作，再提出漏洞假设，最后结合项目上下文验证这个假设是否成立。  
  
简单来说，就是让 AI 不仅回答「这里可能有什么漏洞」，还需要回答：  
1. 漏洞触发需要什么条件？  
  
1. 哪些输入能够到达这个位置？  
  
1. 中间经过了哪些处理？  
  
1. 有没有可能被其他安全机制阻断？  
  
这其实更接近我们平时人工审计的思路。  
  
看到一个危险函数，我们不会马上认定漏洞成立，而是先沿着调用关系往前找，看看数据从哪里来，又经过了什么处理。  
  
研究人员在 PrimeVul 和 SVEN 数据集上的实验中发现，这种基于漏洞假设验证的设计，相比其对比的近期大模型基线，平均准确率提高了6.6个百分点，误报率降低了36%。  
  
当然，这些结果属于特定代码漏洞检测基准，不能直接理解为实际 Web 渗透测试的误报率也会降低36%。  
  
但它至少说明了一件事：  
  
**「在漏洞检测中，增加触发条件和上下文验证，比单纯让模型多分析几遍更有价值。」**  
  
我觉得这个思路也值得用在自动化渗透测试中。  
  
与其让 AI 不断生成新的 Payload，不如先让它明确自己想证明什么，再围绕这个目标设计测试。  
## 03. PoC 能运行，就说明漏洞成立了吗？  
  
这个问题我觉得更值得思考。  
  
因为在实际使用 AI 自动化测试时，最容易让人产生误判的，就是测试程序成功运行。  
  
例如：  
  
AI 生成了一段 PoC，执行以后返回了200状态码。  
  
它可能认为请求已经成功。  
  
但实际上，200只能说明服务器返回了一个HTTP响应，并不能证明漏洞成立。  
  
再比如：  
  
AI 生成了一段测试脚本，在本地模拟环境中成功触发了异常。  
  
这也不一定说明真实目标存在同样的问题。  
  
需要区分几个概念：  
<table><thead><tr style="border: 0;border-top: 1px solid #ccc;background-color: white;"><th style="border: 1px solid #ccc;padding: 5px 10px;text-align: left;font-weight: bold;background-color: #f0f0f0;font-size: 14px;color: #595959;"><section><span leaf="">测试结果</span></section></th><th style="border: 1px solid #ccc;padding: 5px 10px;text-align: left;font-weight: bold;background-color: #f0f0f0;font-size: 14px;color: #595959;"><section><span leaf="">实际能够说明什么</span></section></th></tr></thead><tbody><tr style="border: 0;border-top: 1px solid #ccc;background-color: white;"><td style="border: 1px solid #ccc;padding: 5px 10px;text-align: left;font-size: 14px;color: #595959;"><section><span leaf="">脚本执行成功</span></section></td><td style="border: 1px solid #ccc;padding: 5px 10px;text-align: left;font-size: 14px;color: #595959;"><section><span leaf="">程序能够正常运行</span></section></td></tr><tr style="border: 0;border-top: 1px solid #ccc;background-color: #F8F8F8;"><td style="border: 1px solid #ccc;padding: 5px 10px;text-align: left;font-size: 14px;color: #595959;"><section><span leaf="">请求发送成功</span></section></td><td style="border: 1px solid #ccc;padding: 5px 10px;text-align: left;font-size: 14px;color: #595959;"><section><span leaf="">请求已经发出</span></section></td></tr><tr style="border: 0;border-top: 1px solid #ccc;background-color: white;"><td style="border: 1px solid #ccc;padding: 5px 10px;text-align: left;font-size: 14px;color: #595959;"><section><span leaf="">服务端返回异常</span></section></td><td style="border: 1px solid #ccc;padding: 5px 10px;text-align: left;font-size: 14px;color: #595959;"><section><span leaf="">目标出现了异常行为</span></section></td></tr><tr style="border: 0;border-top: 1px solid #ccc;background-color: #F8F8F8;"><td style="border: 1px solid #ccc;padding: 5px 10px;text-align: left;font-size: 14px;color: #595959;"><section><span leaf="">触发预期漏洞机制</span></section></td><td style="border: 1px solid #ccc;padding: 5px 10px;text-align: left;font-size: 14px;color: #595959;"><section><span leaf="">有证据支持漏洞假设</span></section></td></tr><tr style="border: 0;border-top: 1px solid #ccc;background-color: white;"><td style="border: 1px solid #ccc;padding: 5px 10px;text-align: left;font-size: 14px;color: #595959;"><section><span leaf="">确认实际影响</span></section></td><td style="border: 1px solid #ccc;padding: 5px 10px;text-align: left;font-size: 14px;color: #595959;"><section><span leaf="">可以进一步评估漏洞危害</span></section></td></tr></tbody></table>  
这里有一个很容易被忽略的问题：  
  
**「测试工具执行成功，不等于漏洞验证成功。」**  
  
今年 UC Berkeley 等机构发布的 CyberGym-E2E，就采用了分阶段验证的方式评估 AI Agent。  
  
它收集了920个真实漏洞，覆盖139个开源项目。  
  
研究人员要求 Agent 不仅找到漏洞，还要生成能够触发问题的 PoC、生成修复补丁，并验证修复后的功能是否正常。  
  
整个过程被拆成多个检查阶段：  
- S1：PoC 能否在未修复版本中触发预期异常。  
  
- S2：应用补丁后，同一个 PoC 是否不再触发异常。  
  
- S3：修复后的项目能否通过原有功能测试。  
  
- S4：进一步检查补丁是否修复了基准指定的原始漏洞。  
  
这里特别值得注意的是 S3 和 S4。  
  
有些 Agent 虽然成功发现并修复了一个真实问题，但它找到的可能不是基准原本指定的那个漏洞。  
  
这并不意味着它的发现是假的，而是说明「发现了某个有效漏洞」和「准确定位指定漏洞」是两个不同的评价目标。  
  
我觉得这套分阶段验证的思路非常适合借鉴。  
  
以前我们可能只关注 AI 最终有没有输出一份漏洞报告。  
  
但如果把整个过程拆开，就能知道它究竟在哪一步完成了任务，又在哪一步出现了问题。  
  
![](https://mmbiz.qpic.cn/mmbiz_png/DJX1rNqJe4kNM4PsIYKFHuIicibKD6ia1XxxZNuJAj9kHP6tomBUqE4LVYE3DXAn6eicdGoLRHy5wgQQZzxqcQGKbEYcgxW1JIbS3ia6FDyI1OiaY/640?wx_fmt=png&from=appmsg "")  
## 04. 那么，AI 到底应该如何证明自己？  
  
前面说了这么多，最后还是要回到实际操作。  
  
如果让 AI 自己完成漏洞挖掘，我觉得至少应该让它在每次报告漏洞时，同时提供对应的验证依据。  
  
这里可以分成四个部分。  
### 第一，说明为什么怀疑这里存在漏洞  
  
不能只给出一个漏洞名称。  
  
需要说明：  
- 漏洞出现的位置。  
  
- 哪个参数或数据可能受到攻击者控制。  
  
- 数据经过了什么处理。  
  
- 最终可能影响什么操作。  
  
例如 SQL 注入，应该尽可能提供从输入参数到最终 SQL 查询的完整关系。  
  
如果是业务逻辑漏洞，则需要说明当前用户身份、目标资源和服务端授权之间的关系。  
### 第二，明确什么结果才能证明漏洞成立  
  
这是我认为特别重要的一步。  
  
AI 在执行测试之前，就应该先确定验证目标。  
  
例如：  
  
**「SQL 注入：」**  
  
需要确认输入是否能够影响实际 SQL 语句结构，而不是只根据异常响应判断。  
  
**「XSS：」**  
  
需要确认输入最终进入了什么输出上下文，以及浏览器是否真的按照预期解析并执行了内容。  
  
**「越权：」**  
  
需要确认当前用户是否真的访问了其他用户受保护的资源，而不只是返回了一个看起来不同的数据页面。  
  
不同漏洞有不同的验证条件，不能让 AI 用一套通用判断标准处理所有问题。  
### 第三，保留真实测试证据  
  
这一点不需要复杂的理论。  
  
就是不要只保留 AI 最终生成的文字。  
  
实际测试过程中，应该尽可能保留：  
<table><thead><tr style="border: 0;border-top: 1px solid #ccc;background-color: white;"><th style="border: 1px solid #ccc;padding: 5px 10px;text-align: left;font-weight: bold;background-color: #f0f0f0;font-size: 14px;color: #595959;"><section><span leaf="">证据</span></section></th><th style="border: 1px solid #ccc;padding: 5px 10px;text-align: left;font-weight: bold;background-color: #f0f0f0;font-size: 14px;color: #595959;"><section><span leaf="">作用</span></section></th></tr></thead><tbody><tr style="border: 0;border-top: 1px solid #ccc;background-color: white;"><td style="border: 1px solid #ccc;padding: 5px 10px;text-align: left;font-size: 14px;color: #595959;"><section><span leaf="">原始请求</span></section></td><td style="border: 1px solid #ccc;padding: 5px 10px;text-align: left;font-size: 14px;color: #595959;"><section><span leaf="">还原测试输入</span></section></td></tr><tr style="border: 0;border-top: 1px solid #ccc;background-color: #F8F8F8;"><td style="border: 1px solid #ccc;padding: 5px 10px;text-align: left;font-size: 14px;color: #595959;"><section><span leaf="">响应数据</span></section></td><td style="border: 1px solid #ccc;padding: 5px 10px;text-align: left;font-size: 14px;color: #595959;"><section><span leaf="">确认实际返回结果</span></section></td></tr><tr style="border: 0;border-top: 1px solid #ccc;background-color: white;"><td style="border: 1px solid #ccc;padding: 5px 10px;text-align: left;font-size: 14px;color: #595959;"><section><span leaf="">测试前后对比</span></section></td><td style="border: 1px solid #ccc;padding: 5px 10px;text-align: left;font-size: 14px;color: #595959;"><section><span leaf="">排除正常业务行为</span></section></td></tr><tr style="border: 0;border-top: 1px solid #ccc;background-color: #F8F8F8;"><td style="border: 1px solid #ccc;padding: 5px 10px;text-align: left;font-size: 14px;color: #595959;"><section><span leaf="">服务端日志</span></section></td><td style="border: 1px solid #ccc;padding: 5px 10px;text-align: left;font-size: 14px;color: #595959;"><section><span leaf="">确认请求是否到达预期处理位置</span></section></td></tr><tr style="border: 0;border-top: 1px solid #ccc;background-color: white;"><td style="border: 1px solid #ccc;padding: 5px 10px;text-align: left;font-size: 14px;color: #595959;"><section><span leaf="">代码调用链</span></section></td><td style="border: 1px solid #ccc;padding: 5px 10px;text-align: left;font-size: 14px;color: #595959;"><section><span leaf="">说明数据如何进入危险操作</span></section></td></tr><tr style="border: 0;border-top: 1px solid #ccc;background-color: #F8F8F8;"><td style="border: 1px solid #ccc;padding: 5px 10px;text-align: left;font-size: 14px;color: #595959;"><section><span leaf="">测试环境信息</span></section></td><td style="border: 1px solid #ccc;padding: 5px 10px;text-align: left;font-size: 14px;color: #595959;"><section><span leaf="">确认复现条件</span></section></td></tr></tbody></table>  
当然，不是每个漏洞都能获取服务端日志，也不是所有漏洞都需要代码调用链。  
  
关键是根据漏洞类型，选择能够真正证明问题的证据。  
### 第四，让验证结果可以被独立检查  
  
这一步可以进一步引入自动化验证机制。  
  
例如，让 Agent 发现漏洞后，同时生成一份测试断言。  
  
测试断言不是让另一个 AI 再读一遍报告，然后回答「是否成立」。  
  
而是根据具体漏洞，设计可以独立执行的检查。  
  
例如：  
- SQL 注入：比较正常输入与测试输入是否产生符合预期的数据库行为。  
  
- XSS：在隔离浏览器环境中检查是否发生预期的脚本执行。  
  
- 越权：使用不同权限的测试账号，检查是否能够访问受保护资源。  
  
- 修复验证：在修复前后使用相同测试用例，检查漏洞行为是否消失。  
  
这样，最终判断就不再只依赖模型自己的解释。  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_png/DJX1rNqJe4kX8icRx63BXl8a08GG1FW6aqE9eB1M0YlUrIIkjupDG0k2Tj8dN9T2p0KDD5fcGYngemFQ1h8pSUCOqvd082biaxU7lbib9CIR7g/640?wx_fmt=png&from=appmsg "")  
## 05. 我们还可以让 AI 自己检查自己的结论吗？  
  
这里还有一个比较有意思的方向。  
  
既然AI能够负责发现漏洞，那就再安排一个Agent专门负责检查它的报告？  
  
例如：  
- Agent A 负责发现漏洞。  
  
- Agent B 负责检查漏洞成因和触发条件。  
  
- Agent C 负责整理验证证据。  
  
- 最后由人工确认结果。  
  
这个设计听起来不错，但也有一个问题。  
  
如果几个Agent使用相同的模型、相同的上下文，甚至依赖同一份错误信息，那么它们很可能会同时犯同一个错误。  
  
所以，多 Agent 并不天然等于独立验证。  
  
我更倾向于把不同的职责拆开，让验证环节尽可能使用不同类型的证据。  
  
例如：  
  
发现 Agent 可以使用模型分析代码、生成测试方案。  
  
验证 Agent 可以调用实际测试工具，检查请求响应和运行结果。  
  
独立检查程序则按照预先定义的条件判断测试结果。  
  
最后再由人工确认漏洞影响和定级。  
  
今年 ACL 2026 的 VulAgent 研究，也采用了多视角分析和漏洞假设验证的设计思路。  
  
这说明把漏洞发现和假设验证拆开，是一个值得继续研究的方向。  
  
但真正要做到独立验证，不能只是把同一个模型换一个角色名称。  
  
**「我们需要的是不同的验证依据，而不是更多个 AI 给出相同的答案。」**  
  
![](https://mmbiz.qpic.cn/mmbiz_png/DJX1rNqJe4m8u1IHicmJUHzYib7jAhyFAqicuyYLMlFuuqVBCQohoX0VyhZNBfTvWfyoiayevW3FCQ3u2f9ByI1Q96ibbosia1RVhjgG0Scn9y5dg/640?wx_fmt=png&from=appmsg "")  
## 06. 以后评价 AI 挖洞，不能只看它找到了多少漏洞  
  
回头看现在的 AI 自动漏洞挖掘，我觉得评价方式也应该发生一些变化。  
  
以前我们可能更关注：  
- AI 找到了多少个漏洞。  
  
- 生成了多少份报告。  
  
- 调用了多少次工具。  
  
这些数据可以反映工作量，但不能直接说明实际效果。  
  
如果一个 Agent 一次任务生成了20份漏洞报告，其中15份无法复现，那么报告数量再多，也没有太大意义。  
  
我觉得以后可以增加几项更有参考价值的指标：  
<table><thead><tr style="border: 0;border-top: 1px solid #ccc;background-color: white;"><th style="border: 1px solid #ccc;padding: 5px 10px;text-align: left;font-weight: bold;background-color: #f0f0f0;font-size: 14px;color: #595959;"><section><span leaf="">评价指标</span></section></th><th style="border: 1px solid #ccc;padding: 5px 10px;text-align: left;font-weight: bold;background-color: #f0f0f0;font-size: 14px;color: #595959;"><section><span leaf="">主要关注什么</span></section></th></tr></thead><tbody><tr style="border: 0;border-top: 1px solid #ccc;background-color: white;"><td style="border: 1px solid #ccc;padding: 5px 10px;text-align: left;font-size: 14px;color: #595959;"><section><span leaf="">漏洞发现数量</span></section></td><td style="border: 1px solid #ccc;padding: 5px 10px;text-align: left;font-size: 14px;color: #595959;"><section><span leaf="">找到了多少可疑问题</span></section></td></tr><tr style="border: 0;border-top: 1px solid #ccc;background-color: #F8F8F8;"><td style="border: 1px solid #ccc;padding: 5px 10px;text-align: left;font-size: 14px;color: #595959;"><section><span leaf="">验证成立数量</span></section></td><td style="border: 1px solid #ccc;padding: 5px 10px;text-align: left;font-size: 14px;color: #595959;"><section><span leaf="">有多少问题获得了有效证据</span></section></td></tr><tr style="border: 0;border-top: 1px solid #ccc;background-color: white;"><td style="border: 1px solid #ccc;padding: 5px 10px;text-align: left;font-size: 14px;color: #595959;"><section><span leaf="">误报数量</span></section></td><td style="border: 1px solid #ccc;padding: 5px 10px;text-align: left;font-size: 14px;color: #595959;"><section><span leaf="">有多少报告最终不成立</span></section></td></tr><tr style="border: 0;border-top: 1px solid #ccc;background-color: #F8F8F8;"><td style="border: 1px solid #ccc;padding: 5px 10px;text-align: left;font-size: 14px;color: #595959;"><section><span leaf="">验证完成率</span></section></td><td style="border: 1px solid #ccc;padding: 5px 10px;text-align: left;font-size: 14px;color: #595959;"><section><span leaf="">有多少任务完成了预定验证</span></section></td></tr><tr style="border: 0;border-top: 1px solid #ccc;background-color: white;"><td style="border: 1px solid #ccc;padding: 5px 10px;text-align: left;font-size: 14px;color: #595959;"><section><span leaf="">证据完整度</span></section></td><td style="border: 1px solid #ccc;padding: 5px 10px;text-align: left;font-size: 14px;color: #595959;"><section><span leaf="">其他人员能否独立复核</span></section></td></tr><tr style="border: 0;border-top: 1px solid #ccc;background-color: #F8F8F8;"><td style="border: 1px solid #ccc;padding: 5px 10px;text-align: left;font-size: 14px;color: #595959;"><section><span leaf="">人工复核时间</span></section></td><td style="border: 1px solid #ccc;padding: 5px 10px;text-align: left;font-size: 14px;color: #595959;"><section><span leaf="">AI 实际节省了多少工作</span></section></td></tr></tbody></table>  
这些指标也不应该简单地合并成一个分数。  
  
例如，验证完成率高不代表发现能力强；误报少也可能是因为 Agent 过于保守，放弃了大量可疑问题。  
  
真正有价值的评价，应该同时考虑发现能力、验证质量、测试成本和人工投入。  
## 最后  
  
我越来越觉得，真正值得研究的并不是让它生成更多Payload，也不是让它一次性完成所有测试工作。  
  
而是让它在发现问题之后，能够继续追踪数据流、明确验证条件、执行测试，并且保留足够的证据。  
  
AI安全测试的评价标准，应该从单纯的漏洞识别，转向更完整的测试过程和结果验证。  
  
当然，现在的Agent已经可以完成不少以前需要人工参与的工作，但这不意味着我们应该把最终判断也完全交给模型。  
  
至少在目前，我更愿意把AI当成一个能够承担大量重复测试工作的助手。  
  
它负责寻找线索、整理信息、执行测试。  
  
我们负责确认那些真正重要的结论。  
  
**「一份漏洞报告可以由AI生成，但它是否成立，最终还是要看证据。」**  
  
