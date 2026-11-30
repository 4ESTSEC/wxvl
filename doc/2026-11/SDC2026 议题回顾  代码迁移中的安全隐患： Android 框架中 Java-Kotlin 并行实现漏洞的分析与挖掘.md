#  SDC2026 议题回顾 | 代码迁移中的安全隐患： Android 框架中 Java-Kotlin 并行实现漏洞的分析与挖掘  
SDC2026
                    SDC2026  看雪学苑   2026-11-30 09:59  
  
**SDC2026 议题回顾**  
  
在Android框架逐步从Java向Kotlin迁移的过程中，同一系统组件可能同时保留两套实现。这两套实现虽然服务于相同的功能，却可能因为实现细节的不同而产生语义差异。这些差异可能会暴露出Android底层访问控制和安全校验中的逻辑缺陷。  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/Cpo2XCpI7K08cHvMGZC2mQn5rzmy5Hp1hA4dicJicEicMuoLj8YfByrA5k8XKwmbhgjF4ichXHibUYfDSlbP7F2xD9CtjmvxDCfFPxtHUpkMrJFQ/640?wx_fmt=jpeg&from=appmsg "")  
  
**李蕊**  
  
**新加坡管理大学安全、移动应用与密码学研究中心，研究科学家**  
  
  
在第十届安全开发者峰会（SDC2026）现场，李蕊围绕Android框架中的Java-Kotlin并行实现漏洞，介绍了漏洞出现的原因、漏洞检测面临的挑战、自动化分析工具ParaDroid的实现架构，以及实际攻击案例和代码迁移建议。  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_png/Cpo2XCpI7K0Kp1BlGeOGLicAxYPESHKxNMMheaSNXzfys0L8ddTkfUahE7g3Gg2nDZJZRiaQTibZ7vqFiaoRUjT8Xs1OYIX57EO3d4Wu1GAu6ibU/640?wx_fmt=png&from=appmsg "")  
  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_png/Cpo2XCpI7K1sZJpH38N95UbBR0xhokEO62RqgzTmCnujs2xGeoleteicf1D9TvSRdOR1g8RmtqMktia9mtE7Ts99aMCL4xkVMGYo0umWfbbicY/640?wx_fmt=png&from=appmsg "")  
  
  
![](https://mmbiz.qpic.cn/mmbiz_png/Cpo2XCpI7K2pRDlVC19Jn7Fq4icWxD94HAQe7ckkz4v5uqk9zhnIibpX3TQ6ibIPFHkdOD5wCPm7W8iagEWHetbeDQbzFvnETpn8eBKOAcyibiapE/640?wx_fmt=png&from=appmsg "")  
  
**01**  
  
![](https://mmbiz.qpic.cn/mmbiz_png/Cpo2XCpI7K10iaHUOBtvtPnfJcpZovtTIUwcibql38ZoWlL3CbJkhwMJ9BsGEc3miavMOic5zrtwlH4QYYfYW8EriaPoBjiaFoDrepwLqzBegQMgU/640?wx_fmt=png&from=appmsg "")  
  
  
2026  
  
**并行实现漏洞的出现**  
  
Kotlin是一门现代编程语言，其具有表达能力强、代码简洁等特点，可以减少常见的编码错误，也很容易集成到现有Java应用中，同时提供跨平台支持。因此，在2019年Google I/O大会上，Google提出了Kotlin-first策略，承诺Android开发将逐步优先采用Kotlin，旨在推动Kotlin在Android平台及Google应用开发中的使用。  
  
  
从对AOSP Android 13至16中Java和Kotlin文件数量的统计结果中可以看到，虽然Java仍然是Android框架的主要开发语言，但Kotlin的占比正在逐步增加。随着Java向Kotlin迁移的推进，Android框架中出现了Java-Kotlin并行实现现象。  
  
  
![](https://mmbiz.qpic.cn/mmbiz_png/Cpo2XCpI7K2zmeoA28hjBhBaw2mPURQicUZSavJicAuCia66cf4IbJIetdvP5RIriaHEZSA5RpMaykRPJR1FLpT0pia7gV3n3DcUBc3d0zOftm0c/640?wx_fmt=png&from=appmsg "")  
  
图：Android框架中Java与Kotlin文件占比的变化  
  
  
Java-Kotlin并行实现指的是：在Android框架中，同一系统组件同时存在Java和Kotlin两套实现，旨在服务相同的系统功能。例如，在Android 14中，系统组件PermissionManagerService同时存在Java和Kotlin两套实现。其Kotlin实中的代码注释（/** Modern implementation of [PermissionManagerServiceInterface]. */）表明该组件正在从Java向Kotlin迁移。  
  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_png/Cpo2XCpI7K1RibAKrUodhcfOibv26icg23I6ibw98omAMEofbbs8PU5lpzIgrAFkuicp8fRDOS1wyYOT28foKcIKxVe4ebCGbFoOibZv9nPrTtVgg/640?wx_fmt=png&from=appmsg "")  
  
图：PermissionManagerService同时存在Java和Kotlin两套实现  
  
  
从设计目标来看，这两套实现追求功能对等；但在实际工程重构中，其代码逻辑并非完全一致。研究团队发现了PermissionManagerService的Java-Kotlin并行实现中存在的一个具体的语义差异。  
  
  
![](https://mmbiz.qpic.cn/mmbiz_png/Cpo2XCpI7K18X1kialMYYuA99ftURekoh9zs1Lsg9XA2D5FjJQVPmVasHs9xNibe6GHJEnHuhmkibutl5yh9s1mIHCicjL6DZyGknEv0Fgx3bX0/640?wx_fmt=png&from=appmsg "")  
  
**02**  
  
![](https://mmbiz.qpic.cn/mmbiz_png/Cpo2XCpI7K0mLbAKL2wagLo8zCSWiatC9GTWAZDNCZqterQc5ZVQxHicqaXrUxjK7CDo4ZMbHDqKAFDF8VkOAfk0lLNxXtG8bicaesc3kAwribA/640?wx_fmt=png&from=appmsg "")  
  
  
2026  
  
**一个由缺少return引发的信息泄露问题**  
  
getAppOpPermissionPackages是PermissionManagerService中声明的一个API，用于获取请求了给定AppOp权限的应用列表。研究团队发现，当给定的权限不是 AppOp权限时，该API对应的Java实现会直接返回空集；而其对应的Kotlin实现由于缺少return语句，没有直接返回空集，而是继续执行后续逻辑，最终返回了请求该权限的应用信息，造成了敏感信息的泄露。  
  
  
![](https://mmbiz.qpic.cn/mmbiz_png/Cpo2XCpI7K3eYu8wnN4kd6R78KugLg8b7wK0fGuySczibk5Rjibtibgh1GOuaDFAJ7Hdcnp6vBmPezRQhKqiaKIMiaq1QXOq3KUkoB3OKaiaDiaEw4/640?wx_fmt=png&from=appmsg "")  
  
图：并行实现中存在的语义差异  
  
  
作为演示，研究团队准备了一个名为Test的应用。该应用尝试通过调用 getAppOpPermissionPackages来获取所有请求了CALL_PHONE权限的应用信息。请注意，CALL_PHONE并不是AppOp权限。同时，应用Test本身也请求了 CALL_PHONE权限。  
  
  
演示结果表明，在Java实现中，调用结果没有返回请求了CALL_PHONE权限的应用信息；而在Kotlin实现中，调用结果返回了请求该权限的应用信息，其中包括应用Test。由此可见，Kotlin实现中的逻辑缺陷导致了敏感信息泄露。研究团队也将该问题报告给了Google，并获得了其确认。该缺陷被评定为低危级。  
  
  
![](https://mmbiz.qpic.cn/mmbiz_png/Cpo2XCpI7K2Mv62ICH1IibTNp9gwsIMBIKjYxt93hvtq5uicib6ovjj0NgC3oggHic983PHWibVuYYzNngGnbMFjGUYtbsibOGStMqxmuhhf1sKo4/640?wx_fmt=png&from=appmsg "")  
  
图：语义差异暴露信息泄露漏洞  
  
  
进一步比较getAppOpPermissionPackages的两套实现可以发现，它们虽然服务于相同的系统功能，却采用了不同的实现方式：Java实现基于预先存储的 Mapping查询相应的信息；Kotlin实现则实时查询系统中的权限信息，并进一步遍历应用信息。  
  
  
这个案例表明，并行实现并不是Java向Kotlin迁移过程中的一个纯粹的语言翻译。在实践中，系统开发者可能出于逻辑优化、缺陷修复或采用新语言特性等原因，引入细微的语义差异。这些差异可能为发现系统底层访问控制与安全校验逻辑缺陷提供了关键线索。基于这一发现，研究团队进一步关注：代码迁移过程中存在的语义差异可能暴露出多大的安全风险？为了回答该问题，团队针对Java迁移到Kotlin过程中的协同演化阶段展开了系统性的分析。  
  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_png/Cpo2XCpI7K02qwMm8JMwnjV5bic4UViaqJev2xSicAhlv9icicyz0jic4OpkKohoYsm1iawgDkGtviaDGFOn7kyMV3I7f5UXrmCvImqS1w1Ewica4djw/640?wx_fmt=png&from=appmsg "")  
  
图：并行实现漏洞及研究问题  
  
  
![](https://mmbiz.qpic.cn/mmbiz_png/Cpo2XCpI7K3YQXLnPaov8QZ8gHcE4y8A8tx997dWEEfTyrpynCFVKs60sA1bOZESZfLPKl1c7PYIPwbzCOxIuZjnlrXl9051uTdvcp2m5FM/640?wx_fmt=png&from=appmsg "")  
  
**03**  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_png/Cpo2XCpI7K00shaU5tBJMZ47QdMnGXnTtyLSwuQPBT707KiczlYbPPqCa1ICMfh9HK2Z1ywRV0RCMuVBicjP6NTyWaJ4ahNNNHFWS11HMFmib8/640?wx_fmt=png&from=appmsg "")  
  
  
2026  
  
**系统性分析面临的两个挑战**  
  
要系统性识别Android中Java-Kotlin并行实现存在的语义差异，并对其安全影响进行评估，需要解决两个主要问题：一是并行实现的识别，二是跨语言语义差异的检测。  
  
  
首先，并行实现可能位于不同的包中，采用不同的命名规范，甚至独立演进。以 PermissionManagerService为例，其Java实现与Kotlin实现具有不同的包名和类名，因此不能简单地进行基于包名和类名的匹配。  
  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_png/Cpo2XCpI7K0sEUrc7C1qJDalwb5ZtgdeVazeA3Jy0tY4YnXZKXkNohJetvBq4Mhd2enLiaicdBah6hMZ6M0AMH1z4BicooYqP7a0R7CVJHS5QA/640?wx_fmt=png&from=appmsg "")  
  
图：并行实现识别面临的挑战  
  
  
研究团队从getAppOpPermissionPackages对应的并行实现中观察到，并行函数具有相同的函数签名，即函数名、参数列表和返回类型相同。因此，可以将函数签名作为识别并行实现的线索。但需要注意的是，Android框架中存在大量签名相同的函数，所以函数签名相同并不意味着它们一定是并行函数。  
  
  
为比较Java和Kotlin的函数签名，研究团队利用两种语言最终都会被编译到DEX文件中这一特点，通过构建字节码级别的统一中间表示（IR），来进行基于IR的函数签名比较。  
  
  
与此同时，团队利用Android的userdebug编译类型生成的DEX文件中保留的指向源码文件的metadata，构建Class-to-Source Mapping，将编译后的类与源码文件准确关联起来，以此来确定IR所对应的具体实现语言。  
  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_png/Cpo2XCpI7K2pnf4mLpKFI9LcibibpdiaozzMF1npzXB4uSdI4ictpMHicAiaDEL9vIvZN7pxcQFdDrKmtalCmg7oxtTQv0IMhoSBHzH3uGBYKia6icA/640?wx_fmt=png&from=appmsg "")  
  
图：相同签名的Java-Kotlin函数识别  
  
  
在获得统一IR和Class-to-Source Mapping后，研究团队提取具有相同签名的Java和Kotlin函数进行经验性观察。观察发现，Android中Java到Kotlin的迁移通常表现为一个Java 文件（即一个Java类）迁移到另一个Kotlin文件（即另一个Kotlin类）。  
  
  
为了保证Android框架的后向兼容性，新实现与旧实现需要具有一致的API行为声明。也就是说，Java-Kotlin并行类通常会存在一定程度的函数签名重叠。但存在函数签名重叠仍不足以证明两个类就是并行类，因为Android中还存在大量类继承和接口实现关系。  
  
  
![](https://mmbiz.qpic.cn/mmbiz_png/Cpo2XCpI7K08GvaZ1wn2HB1k1WwMG6riaFuLOUMLpLxgAxByB6LIhWOhTrI7sLR7EicicSaCmgVI3L9bYs9tdia4G2mnmA54febLcyJTZp0pj2s/640?wx_fmt=png&from=appmsg "")  
  
图：Java-Kotlin并行类通常存在函数签名重叠  
  
  
于是，研究团队进一步提取具有一定程度函数签名重叠的Java和Kotlin类，并结合其对应的文件路径、文件说明文档以及AOSP中的提交日志，总结得到两类并行实现。  
  
  
第一类是静态可观察型。这类并行实现可以直接从Java和Kotlin并行文件对应的文件名和文件夹结构中观察到关联关系。该类型又可分为两种子类型：一种是Java与Kotlin并行文件位于相同的文件夹中，Kotlin文件名是Java文件名的变体；另一种是两者具有相同的文件名，但两者的文件夹结构存在一个特定于Kotlin的差异。  
  
  
![](https://mmbiz.qpic.cn/mmbiz_png/Cpo2XCpI7K1vmErDxZZJbk9qzAc8aQFxkdFauC4Aw7TciaZ9EkkKtTW6cbgbHubXg0ibUfXNp4JWLDhmC3EnYa9VXwk2x0R6YcBY2ryCNAf98/640?wx_fmt=png&from=appmsg "")  
  
图：静态可观察型并行实现  
  
  
第二类是运行时控制型。系统在运行过程中根据当前Android版本选择具体实现。例如，PermissionManagerService在Android 15及以上版本选择Kotlin实现，在Android15以下版本选择Java实现。  
  
![](https://mmbiz.qpic.cn/mmbiz_png/Cpo2XCpI7K0FKt5WYURhPvCB8uMJT6l3sZZg2S8nmicyKlzOaLlqic300kFmThrkQ54RyyibibF17XlwvtsbxYZMiabia2h4gMfmVo6URsUxcvut8/640?wx_fmt=png&from=appmsg "")  
  
图：运行时控制型并行实现  
  
  
后续便可基于这两种具体的并行实现类型来定位并行实现的准确位置。  
  
  
第二个挑战是跨语言语义差异检测。研究团队首先考虑了基于传统程序分析方法的解决方案。其通常分为两个步骤：代码行为抽象和代码行为比较。首先可以基于代码的控制流图（CFG）来划分代码行为，再结合统一的IR、抽象语法树（AST）和数据流图（DFG）来提取行为特征；在得到统一的行为特征表示后，即可进行行为比较，或者比较相同行为所导致的执行结果是否一致。  
  
  
但由于并行实现可能采用不同的实现方式，依赖不同的数据来源，并具有不同的控制逻辑，因此其对应的AST、CFG和DFG会存在显著的结构差异。而Kotlin特有的扩展函数和语法糖又进一步加大了该差异，使得传统程序分析方法难以精准对齐跨语言语义。针对这一问题，研究团队利用大语言模型（LLM）的语义推理能力，进行基于源码的跨语言语义比较。  
  
  
![](https://mmbiz.qpic.cn/mmbiz_png/Cpo2XCpI7K01fcmWZFibicibgibC1Cwl3pcmyXCy1E5RupPeAwHdQgL9GAvtcNaOdApAGAt8vlu94ZH9ibMsBiaYuibIrxMo2xjsOujNIEalb1NeeE/640?wx_fmt=png&from=appmsg "")  
  
图：利用大语言模型进行跨语言语义对比  
  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_png/Cpo2XCpI7K0SmjFFIhSH2MhnUjC8nh3MZMAWEyDAllfxicIZEox2Jh4MJgKHlibNSqOAg9jtoxKiaTyRmyZiaOdReKrDuCzMJS4x0mlicia1UWpics/640?wx_fmt=png&from=appmsg "")  
  
**04**  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_png/Cpo2XCpI7K1NPgicrq2elJ5KhV4CxcF6v7WAk9fuIzIYAA1XQIf2XxUH0vtG1wOKM7lJfYHSwogNMAdAg5JF0AogMn8JB15k81sHiaOHvIz2A/640?wx_fmt=png&from=appmsg "")  
  
  
2026  
  
**自动化分析框架ParaDroid**  
  
基于上述两个分析难点对应的解决方案，研究团队设计并实现了自动化并行实现漏洞分析框架ParaDroid。其整体流程包括三个环节：数据预处理与归一化、并行函数识别及安全相关的差异检测。  
  
  
![](https://mmbiz.qpic.cn/mmbiz_png/Cpo2XCpI7K1Cp2H6vBYrgibibPyxhywF8hXsBBUicdzHNzSvicQVVJuXURf31RTqHr8Lh8QTufdeyRRw1qGI33pSu2d9UH1AkFqpS2O3CbTKoh8/640?wx_fmt=png&from=appmsg "")  
  
图：ParaDroid设计架构  
  
  
第一个环节是数据预处理与归一化。研究团队首先以userdebug类型编译AOSP，提取编译得到的DEX文件，并基于Soot构建统一的字节码级IR。随后使用dexdump解析DEX文件，提取其中指向源码文件的metadata，再结合编译得到的类所在的包结构，与其对应的源码文件进行关联，构建Class-to-Source Mapping。  
  
  
![](https://mmbiz.qpic.cn/mmbiz_png/Cpo2XCpI7K2IOFMZ84wZf4jicICRsVZGG29AEIeLhmdJ3eQQREcvFk2vLGkTxVh1OibK5vbNsJEBvb06zPhaGtGiabxRUye7CUJqKYEtoznoM0/640?wx_fmt=png&from=appmsg "")  
  
图：数据预处理与归一化  
  
  
第二个环节是并行函数识别。ParaDroid针对前面总结的两类并行实现分别设计了具体的识别方案。对于静态可观察型并行实现，ParaDroid根据Java与Kotlin 文件的文件夹结构和文件名进行识别，并进一步确定其对应的并行类中至少存在一个函数签名重叠，以减少误报。  
  
  
需要注意的是，对于文件名相同的并行实现，还可能存在命名冲突，导致两套实现无法同时编译到同一个Android build中。此时，无法直接获取未被选择的实现对应的Class-to-Source Mapping。为了应对这一情况，ParaDroid会增加一个单独的编译步骤，编译未被选择的实现，并更新其相应的Class-to-Source Mapping信息。  
  
  
对于运行时控制型，ParaDroid基于代码的CFG，对系统版本判断结果执行数据流分析。ParaDroid首先定位Android框架中的版本判断检测点，然后追踪检测结果。当检测结果传递到if语句时，ParaDroid进一步提取分支语句中涉及的并行类，并同样确定其中至少存在一个相同的函数签名。最终，ParaDroid将并行类中签名相同的函数提取为并行函数，供后续分析。  
  
  
第三个环节是安全相关的差异检测。这一环节的整体分析步骤包括并行函数对应的实现源码提取、基于LLM的行为差异识别和基于LLM的差异安全性评估。由于该环节高度依赖LLM，研究团队重点考虑了如何缓解LLM的幻觉问题，并相应采取了五种措施：统一的结构化输入输出、思维链（CoT）、结果一致性校验、知识增强（RAG）以及多数共识。  
  
  
![](https://mmbiz.qpic.cn/mmbiz_png/Cpo2XCpI7K1JKeftic0SAYicTC2Ja9UWT3IJ0Q3ulRrSVtsAbsRlFpCBYsw2Ez8wqRTF452fpibsddHPK42ibWgHKQhYAkjiciaFmjhP1u3WSxptE/640?wx_fmt=png&from=appmsg "")  
  
图：安全相关的差异检测与LLM幻觉缓解  
  
  
结合这五种措施，该环节的具体分析步骤为上下文提取与统一执行图（UEG）构建、行为差异检测及安全评估与威胁建模。  
  
  
在上下文提取与统一执行图（UEG）构建阶段，ParaDroid基于Soot提取并行函数对应的调用链，再结合Class-to-Source Mapping获取并行函数及其调用函数对应的源码。这些源码构成了并行实现的完整上下文。考虑到LLM输入输出大小限制、Token成本和分析准确性，在实际实现中，ParaDroid会省略两类子函数：一类是通用工具型函数，如add、remove等；另一类是Java和Kotlin共同调用的函数，因为共同调用的函数不存在行为差异。  
  
  
随后，ParaDroid将上下文转化为统一执行图（UEG）。UEG是一种与语言无关的JSON拓扑结构，由函数签名、基本块数组（cfg）以及块级函数调用（calls）构成。UEG为后续的LLM分析提供了聚焦于执行逻辑的统一源码结构，有助于消除跨语言语法差异。  
  
  
在行为差异检测阶段，ParaDroid配置LLM，使其首先基于并行UEGs中的cfg和calls对齐执行路径；考虑到代码迁移可能引入的实现架构调整，LLM随后再进行基于语义的跨函数基本块对齐。完成代码行为对齐后，LLM识别其中存在的行为差异，并输出结构化差异记录（SDR）。SDR要求LLM明确给出必要的分析步骤，以提高分析结果的可靠性和可解释性。  
  
  
在安全评估与威胁建模阶段，ParaDroid配置LLM，使其进一步评估差异的安全性及其实际可利用性。考虑到实现架构调整过大时可能导致差异识别出现误报，LLM首先进行上下文一致性校验，确认差异真实存在。ParaDroid还引入了Android安全等级评判规则，使LLM基于统一的准则进行评估。同时，ParaDroid会执行多次独立的评估过程，确保评估结果达到多数共识。这些措施有助于提高安全评估结果的准确性和可复现性。对于ParaDroid报告的与安全相关的差异，研究团队会进一步结合报告内容，人工审查其实际可利用性。  
  
  
![](https://mmbiz.qpic.cn/mmbiz_png/Cpo2XCpI7K3TcLAhe5IIRs0bwFicnaO87zwD0icKg8z9BJe9tCc2vJSkVX4Aqofwfpz2bkGPTic1PsNVP9dS6ArxGO4ia252E9g85Wv98NFfHns/640?wx_fmt=png&from=appmsg "")  
  
**05**  
  
![](https://mmbiz.qpic.cn/mmbiz_png/Cpo2XCpI7K3B95QYfy4M4u4ZDbcnB3QdZWf9lBdsUJJZsy805ztCJID5OtRq2QPxc7lgAWouuvOWXXnYcfKNv6ibvTwWu3P93D2wQsSTfUUY/640?wx_fmt=png&from=appmsg "")  
  
  
2026  
  
**实验评估结果**  
  
研究团队在Android 14、15和16上对ParaDroid进行了评估。结果显示，ParaDroid共识别出329对并行函数，检测到372个行为差异，其中37个被判定为与安全相关。  
  
  
经过人工审核，研究团队发现了11个唯一且实际可利用的差异，并针对这些差异暴露出的逻辑缺陷设计了具体利用方案，向Google进行了报告。目前，5个问题已获得Google确认，其中2个被评定为高危级。  
  
  
![](https://mmbiz.qpic.cn/mmbiz_png/Cpo2XCpI7K2TFL8cKibcdQ3kicuAib1C04uvu89V9tkIzSiczyibPlaZciacuwA9rNyWosFwwQofsHISK06ib7Cia0Z74h4vc1G7xz9HpicLjJD832z0/640?wx_fmt=png&from=appmsg "")  
  
图：ParaDroid实验评估结果  
  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_png/Cpo2XCpI7K1JEKorBkafTN0vKhpYm5wbibthgnVfl2wlaSWtbzj7dzdIm5rBAia6hp8Xib5WhSUbRqZafSyBV2XSsSkQWnQ5JLuNGic6kvQxqGI/640?wx_fmt=png&from=appmsg "")  
  
**06**  
  
![](https://mmbiz.qpic.cn/mmbiz_png/Cpo2XCpI7K1icDrflHCcLJRb4v5WKXLQ9AJkeDq89ax9B0C10ytX4CTQPhYSy403cn1jCSZkXlG9LiafebvCgYfh6Sia6wtMoP2fCJSSXsbFsQ/640?wx_fmt=png&from=appmsg "")  
  
  
2026  
  
**攻击实例：CVE-2024-43095**  
  
ParaDroid在并行函数onPackageAdded中发现了一处行为差异。onPackageAdded 用于处理应用安装所引发的系统中权限注册信息的更新。  
  
  
在权限发生更新时，该函数对应的Java实现会检查权限是否已被标记为 reconciled。如果已被标记，就不会继续更新系统中的权限注册信息；而其对应的Kotlin实现则会无条件更新系统中的权限注册信息。该差异表明，Java实现可能导致系统中保留过时的权限注册信息，进一步引发不安全的权限相关操作。  
  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_png/Cpo2XCpI7K2uq6KSzNTBYfuOkSrxePfVxiaoPRTM4CEjuHHKtAamgwJX9lhXMLEDkzq9NMnW6ib63QQflibhYKoBgfibmEzOZKIgr3qiacialephA/640?wx_fmt=png&from=appmsg "")  
  
图：CVE-2024-43095：利用权限更新实现特权提升  
  
  
研究团队演示了相应的攻击Demo。演示中首先安装应用Test，该安装过程不需要任何特殊操作。接着检查应用Test的权限授予情况，发现其尚未获得任何权限。随后执行应用更新，更新版本尝试动态请求系统权限CALL_PHONE。更新完成后再次检查应用Test的权限授予情况，发现其已自动获得CALL_PHONE权限，实现特权提升。最后，研究团队打开应用Test并动态请求CALL_PHONE权限。此时，系统并未弹框请求用户的许可。  
  
  
该攻击案例被Google评定为高危级，并分配CVE-2024-43095。该案例表明，onPackageAdded的并行实现中存在的行为差异可以暴露出导致特权提升的严重逻辑缺陷。  
  
  
![](https://mmbiz.qpic.cn/mmbiz_png/Cpo2XCpI7K1JKlcAlONwWRqVpT1yjec5w9cqoAHQQ9kS14gyxhob4ubJWKnHj2MmJmov7cnPg0UjBA8xIsA9Rupb2yv2jkUpWyibMVJl5nBY/640?wx_fmt=png&from=appmsg "")  
  
**07**  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_png/Cpo2XCpI7K3ibqkX5qRre04JYeb1IH1mF2mUT6M7YzZr7cJRgr2SxGZEIHR3clOICYqN7TLcKBPfV3ZAj5ckJsob60c06xicthKTc6ppZcYQ8/640?wx_fmt=png&from=appmsg "")  
  
  
2026  
  
**代码迁移建议**  
  
基于对Android中Java-Kotlin代码迁移安全性的分析，研究团队指出，代码迁移并不是一个纯粹的编码任务，其涉及的安全隐患需要得到全面的考量，并提出了三点代码迁移建议：  
  
1. 制定统一的代码迁移策略。策略需充分考虑迁移过程中涉及的安全隐患。  
  
2. 测试新旧实现的行为一致性。对于迁移得到的新实现，需检查其与旧实现之间的行为是否一致。  
  
3. 确保代码库中的组件仅对应一套实现语言。及时移除代码库中过时的旧实现或避免提前披露未完成的新实现，以降低并行实现暴露出的安全风险。  
  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_gif/Cpo2XCpI7K0JuNpqO2WNDUic0tklhL6vEGhStoSWQxRUiaHcic4iae9N7epib0ID0o95eWfyKcRTHmnGXKJfYibUHF9KicA5xyQpadk2mIEsdl0GxU/640?wx_fmt=gif&from=appmsg "")  
  
往期议题回顾  
  
[SDC2026议题回顾 | 从 LLM 到 Agent：AI 安全攻击面的过去、现在与未来](https://mp.weixin.qq.com/s?__biz=MjM5NTc2MDYxMw==&mid=2458623168&idx=1&sn=c067079a13953815453d84054be125f5&scene=21#wechat_redirect)  
  
  
  
[SDC2026议题回顾 | 一次渗透 Agent 的架构减法实践：大模型、工具和Harness谁更重要？](https://mp.weixin.qq.com/s?__biz=MjM5NTc2MDYxMw==&mid=2458623198&idx=1&sn=a2f7444454ef6dd0e7fd9774e731b005&scene=21#wechat_redirect)  
  
  
  
[SDC2026议题回顾 | Storm: AI审计时代下，Fuzzing还有用吗？](https://mp.weixin.qq.com/s?__biz=MjM5NTc2MDYxMw==&mid=2458623398&idx=1&sn=5313300d03566b0a72a9824d15c96d4e&scene=21#wechat_redirect)  
  
  
  
[SDC2026议题回顾 | 从漏洞检测到利用：知识驱动的 RISC-V 硬件安全分析技术](https://mp.weixin.qq.com/s?__biz=MjM5NTc2MDYxMw==&mid=2458623417&idx=1&sn=6ba9895d501494c5a154b6a8ce5e02ab&scene=21#wechat_redirect)  
  
  
  
[SDC2026议题回顾 | 大语言模型驱动的移动软件安全分析实践](https://mp.weixin.qq.com/s?__biz=MjM5NTc2MDYxMw==&mid=2458623607&idx=1&sn=01da4724621cdfbc360ddb2122f69bab&scene=21#wechat_redirect)  
  
  
  
[SDC2026议题回顾 | 从字节到神经元——一名二进制安全研究员的 AI 安全研究](https://mp.weixin.qq.com/s?__biz=MjM5NTc2MDYxMw==&mid=2458623854&idx=1&sn=477001d7aa1d29a1da1ae75c6d8457c3&scene=21#wechat_redirect)  
  
  
  
[SDC2026议题回顾 | ZeroMDASH：领域自适应的Agent-Native 通用漏洞挖掘工程](https://mp.weixin.qq.com/s?__biz=MjM5NTc2MDYxMw==&mid=2458624076&idx=1&sn=d81e5d15a36449e5a558cd171bb96c1e&scene=21#wechat_redirect)  
  
  
  
[SDC2026议题回顾 | AI Agent 攻防下的代码保护之道](https://mp.weixin.qq.com/s?__biz=MjM5NTc2MDYxMw==&mid=2458624110&idx=1&sn=e2a48f798465227f432e24f6f816f166&scene=21#wechat_redirect)  
  
  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_png/Cpo2XCpI7K0oNtw3yJ43gqY21FltMDto4SMxFAFpZs5f2C3mJI4ia2oJQoHY5YicqWJJPdicQ0JBqxmPzhiaUpphjsJNdpDP72KBib5Pex4mOWnQ/640?wx_fmt=png&from=appmsg "")  
  
  
**PPT下载及视频回放**  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_png/Cpo2XCpI7K3kYvaD38wIHtvFx8Rxl7ZrVicrzr5FWBLkgFAoYy245ZbUcMGb1bjfibFqm3w96z81QclqhvNchzkznqoZuicONOqaicJAoSWWA2w/640?wx_fmt=png&from=appmsg "")  
  
  
峰会议题PPT及回放视频已上传至看雪课程-【看雪2026 SDC】：  
  
https://www.kanxue.com/book-section_list-107.htm  
  
  
【已购票的参会人员可免费获取】：我方已通过手机短信发送“兑换码”  
  
  
免费获取方式：  
  
1. 登录看雪账号，进入上述课程页面。  
  
2. 点击“立即购买”  
  
3. 输入大会于 2026年10月27日 通过手机短信发送的兑换码。  
  
4. 提交订单后，即可免费开通课程查看权限，获取大会演讲PPT及视频。  
  
  
*温馨提示：使用兑换码无需支付任何费用。  
  
  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/Cpo2XCpI7K0xtBqy2HMGOrzT8VMX80jG9yaiaCX9wmVvsPeFz2a3gH9WBJ9c9m5Iwa9iaymGOwskoricG8svWutZiaWE9RxWZKria3gWHLqLibcEY/640?wx_fmt=jpeg&from=appmsg "")  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_gif/Cpo2XCpI7K2GzZ5xA6OT3pZrRYex9R4ctQia4Ly0QrITsV797icRqELTWzFeQvnawbyVk38fn9wic8icmIqsMNibaSa0GAyn4XLXEFssvVgATe0E/640?wx_fmt=gif&from=appmsg "")  
  
**球分享**  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_gif/Cpo2XCpI7K0VFIR6agEZohJjfoDpwpXCsHgOAEAxPG2nM8HRxWEao1EMfkC6MC5Nic86gHz0bHSicwug4HAcDgAu8KwVoXfCQq4QFF6Nye5ibg/640?wx_fmt=gif&from=appmsg "")  
  
**球点赞**  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_gif/Cpo2XCpI7K3g3WunFa8uUHgWibhxr6Ivjpo880ZlHEXgdpAhibMer6hzJqCLRftUAia8K5MICUfrrapcgp257wD4ALnGTQs7tMfOCKwM9Wg34Q/640?wx_fmt=gif&from=appmsg "")  
  
**球在看**  
  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_gif/Cpo2XCpI7K3WRyiaJ4DLZxO2Hwv6w5XPBbiabrOq7BAyyibyiayk9Lia9AMiau7hDm1tvQF8QAtfHdpqhicdmnOsquqkSzyeFyBFkK82zVZZXPks8Q/640?wx_fmt=gif&from=appmsg "")  
  
点击阅读原文查看更多  
  
