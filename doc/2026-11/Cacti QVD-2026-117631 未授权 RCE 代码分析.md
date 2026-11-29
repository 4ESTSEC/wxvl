#  Cacti QVD-2026-117631 未授权 RCE 代码分析  
原创 随风飘动的海棠花
                        随风飘动的海棠花  Kratos Sec   2026-11-28 03:36  
  
11 月 26 日，研究员 ekomsSavior 在 GitHub 放出 Cacti 的 0day 利用链，仓库名叫 4http2shell，README 标题写得直白：Four Requests to Root。截至发稿（11 月 27 日）没有 CVE，没有官方补丁，PoC 和技术细节全公开。  
  
这条链的特殊之处在"未授权"的实现方式：不需要任何凭据，但前提是目标开了 Guest 访客账号（默认关闭），所以有点鸡肋。四个 HTTP 请求，借用一个本该只装数字的设置项，把命令写进轮询任务表，等 popen 把它执行掉。  
## 0x0 事件概述  
  
<table><thead><tr><th style="color: rgb(102, 102, 102);font-size: 16px;line-height: 1.5em;letter-spacing: 0em;text-align: left;font-weight: bold;background: none left top / auto no-repeat scroll padding-box border-box rgb(240, 240, 240);height: auto;border-style: solid;border-width: 1px;border-color: rgba(204, 204, 204, 0.4);border-radius: 0px;padding: 5px 10px;min-width: 85px;"><section><span leaf="">项目</span></section></th><th style="color: rgb(102, 102, 102);font-size: 16px;line-height: 1.5em;letter-spacing: 0em;text-align: left;font-weight: bold;background: none left top / auto no-repeat scroll padding-box border-box rgb(240, 240, 240);height: auto;border-style: solid;border-width: 1px;border-color: rgba(204, 204, 204, 0.4);border-radius: 0px;padding: 5px 10px;min-width: 85px;"><section><span leaf="">内容</span></section></th></tr></thead><tbody><tr style="color: rgb(102, 102, 102);background-attachment: scroll;background-clip: border-box;background-color: rgb(255, 255, 255);background-image: none;background-origin: padding-box;background-position-x: left;background-position-y: top;background-repeat: no-repeat;background-size: auto;width: auto;height: auto;"><td style="padding-top: 5px;padding-right: 10px;padding-bottom: 5px;padding-left: 10px;min-width: 85px;border-top-style: solid;border-bottom-style: solid;border-left-style: solid;border-right-style: solid;border-top-width: 1px;border-bottom-width: 1px;border-left-width: 1px;border-right-width: 1px;border-top-color: rgba(204, 204, 204, 0.4);border-bottom-color: rgba(204, 204, 204, 0.4);border-left-color: rgba(204, 204, 204, 0.4);border-right-color: rgba(204, 204, 204, 0.4);border-top-left-radius: 0px;border-top-right-radius: 0px;border-bottom-right-radius: 0px;border-bottom-left-radius: 0px;"><section><span leaf="">编号</span></section></td><td style="padding-top: 5px;padding-right: 10px;padding-bottom: 5px;padding-left: 10px;min-width: 85px;border-top-style: solid;border-bottom-style: solid;border-left-style: solid;border-right-style: solid;border-top-width: 1px;border-bottom-width: 1px;border-left-width: 1px;border-right-width: 1px;border-top-color: rgba(204, 204, 204, 0.4);border-bottom-color: rgba(204, 204, 204, 0.4);border-left-color: rgba(204, 204, 204, 0.4);border-right-color: rgba(204, 204, 204, 0.4);border-top-left-radius: 0px;border-top-right-radius: 0px;border-bottom-right-radius: 0px;border-bottom-left-radius: 0px;"><section><span leaf="">QVD-2026-117631（无 CVE / GHSA，截至 11 月 27 日）</span></section></td></tr><tr style="color: rgb(102, 102, 102);background-attachment: scroll;background-clip: border-box;background-color: rgb(248, 248, 248);background-image: none;background-origin: padding-box;background-position-x: left;background-position-y: top;background-repeat: no-repeat;background-size: auto;width: auto;height: auto;"><td style="padding-top: 5px;padding-right: 10px;padding-bottom: 5px;padding-left: 10px;min-width: 85px;border-top-style: solid;border-bottom-style: solid;border-left-style: solid;border-right-style: solid;border-top-width: 1px;border-bottom-width: 1px;border-left-width: 1px;border-right-width: 1px;border-top-color: rgba(204, 204, 204, 0.4);border-bottom-color: rgba(204, 204, 204, 0.4);border-left-color: rgba(204, 204, 204, 0.4);border-right-color: rgba(204, 204, 204, 0.4);border-top-left-radius: 0px;border-top-right-radius: 0px;border-bottom-right-radius: 0px;border-bottom-left-radius: 0px;"><section><span leaf="">类型</span></section></td><td style="padding-top: 5px;padding-right: 10px;padding-bottom: 5px;padding-left: 10px;min-width: 85px;border-top-style: solid;border-bottom-style: solid;border-left-style: solid;border-right-style: solid;border-top-width: 1px;border-bottom-width: 1px;border-left-width: 1px;border-right-width: 1px;border-top-color: rgba(204, 204, 204, 0.4);border-bottom-color: rgba(204, 204, 204, 0.4);border-left-color: rgba(204, 204, 204, 0.4);border-right-color: rgba(204, 204, 204, 0.4);border-top-left-radius: 0px;border-top-right-radius: 0px;border-bottom-right-radius: 0px;border-bottom-left-radius: 0px;"><section><span leaf="">Guest 未授权 → 存储污染 → SQL 注入（LIMIT 拼接 + PDO 堆叠）→ poller 命令执行</span></section></td></tr><tr style="color: rgb(102, 102, 102);background-attachment: scroll;background-clip: border-box;background-color: rgb(255, 255, 255);background-image: none;background-origin: padding-box;background-position-x: left;background-position-y: top;background-repeat: no-repeat;background-size: auto;width: auto;height: auto;"><td style="padding-top: 5px;padding-right: 10px;padding-bottom: 5px;padding-left: 10px;min-width: 85px;border-top-style: solid;border-bottom-style: solid;border-left-style: solid;border-right-style: solid;border-top-width: 1px;border-bottom-width: 1px;border-left-width: 1px;border-right-width: 1px;border-top-color: rgba(204, 204, 204, 0.4);border-bottom-color: rgba(204, 204, 204, 0.4);border-left-color: rgba(204, 204, 204, 0.4);border-right-color: rgba(204, 204, 204, 0.4);border-top-left-radius: 0px;border-top-right-radius: 0px;border-bottom-right-radius: 0px;border-bottom-left-radius: 0px;"><section><span leaf="">评分</span></section></td><td style="padding-top: 5px;padding-right: 10px;padding-bottom: 5px;padding-left: 10px;min-width: 85px;border-top-style: solid;border-bottom-style: solid;border-left-style: solid;border-right-style: solid;border-top-width: 1px;border-bottom-width: 1px;border-left-width: 1px;border-right-width: 1px;border-top-color: rgba(204, 204, 204, 0.4);border-bottom-color: rgba(204, 204, 204, 0.4);border-left-color: rgba(204, 204, 204, 0.4);border-right-color: rgba(204, 204, 204, 0.4);border-top-left-radius: 0px;border-top-right-radius: 0px;border-bottom-right-radius: 0px;border-bottom-left-radius: 0px;"><section><span leaf="">CVSS 3.1 9.8（奇安信 CERT 评定；无官方评分）</span></section></td></tr><tr style="color: rgb(102, 102, 102);background-attachment: scroll;background-clip: border-box;background-color: rgb(248, 248, 248);background-image: none;background-origin: padding-box;background-position-x: left;background-position-y: top;background-repeat: no-repeat;background-size: auto;width: auto;height: auto;"><td style="padding-top: 5px;padding-right: 10px;padding-bottom: 5px;padding-left: 10px;min-width: 85px;border-top-style: solid;border-bottom-style: solid;border-left-style: solid;border-right-style: solid;border-top-width: 1px;border-bottom-width: 1px;border-left-width: 1px;border-right-width: 1px;border-top-color: rgba(204, 204, 204, 0.4);border-bottom-color: rgba(204, 204, 204, 0.4);border-left-color: rgba(204, 204, 204, 0.4);border-right-color: rgba(204, 204, 204, 0.4);border-top-left-radius: 0px;border-top-right-radius: 0px;border-bottom-right-radius: 0px;border-bottom-left-radius: 0px;"><section><span leaf="">影响</span></section></td><td style="padding-top: 5px;padding-right: 10px;padding-bottom: 5px;padding-left: 10px;min-width: 85px;border-top-style: solid;border-bottom-style: solid;border-left-style: solid;border-right-style: solid;border-top-width: 1px;border-bottom-width: 1px;border-left-width: 1px;border-right-width: 1px;border-top-color: rgba(204, 204, 204, 0.4);border-bottom-color: rgba(204, 204, 204, 0.4);border-left-color: rgba(204, 204, 204, 0.4);border-right-color: rgba(204, 204, 204, 0.4);border-top-left-radius: 0px;border-top-right-radius: 0px;border-bottom-right-radius: 0px;border-bottom-left-radius: 0px;"><section><span leaf="">Cacti 1.2.31 确认可复现；共用同一代码路径的早期 1.2.x 大概率同病，范围待官方确认</span></section></td></tr><tr style="color: rgb(102, 102, 102);background-attachment: scroll;background-clip: border-box;background-color: rgb(255, 255, 255);background-image: none;background-origin: padding-box;background-position-x: left;background-position-y: top;background-repeat: no-repeat;background-size: auto;width: auto;height: auto;"><td style="padding-top: 5px;padding-right: 10px;padding-bottom: 5px;padding-left: 10px;min-width: 85px;border-top-style: solid;border-bottom-style: solid;border-left-style: solid;border-right-style: solid;border-top-width: 1px;border-bottom-width: 1px;border-left-width: 1px;border-right-width: 1px;border-top-color: rgba(204, 204, 204, 0.4);border-bottom-color: rgba(204, 204, 204, 0.4);border-left-color: rgba(204, 204, 204, 0.4);border-right-color: rgba(204, 204, 204, 0.4);border-top-left-radius: 0px;border-top-right-radius: 0px;border-bottom-right-radius: 0px;border-bottom-left-radius: 0px;"><section><span leaf="">前提</span></section></td><td style="padding-top: 5px;padding-right: 10px;padding-bottom: 5px;padding-left: 10px;min-width: 85px;border-top-style: solid;border-bottom-style: solid;border-left-style: solid;border-right-style: solid;border-top-width: 1px;border-bottom-width: 1px;border-left-width: 1px;border-right-width: 1px;border-top-color: rgba(204, 204, 204, 0.4);border-bottom-color: rgba(204, 204, 204, 0.4);border-left-color: rgba(204, 204, 204, 0.4);border-right-color: rgba(204, 204, 204, 0.4);border-top-left-radius: 0px;border-top-right-radius: 0px;border-bottom-right-radius: 0px;border-bottom-left-radius: 0px;"><section><span leaf="">Guest 账户启用（默认关闭）、Web 接口可达、PDO 允许多语句（MySQL 默认允许）</span></section></td></tr><tr style="color: rgb(102, 102, 102);background-attachment: scroll;background-clip: border-box;background-color: rgb(248, 248, 248);background-image: none;background-origin: padding-box;background-position-x: left;background-position-y: top;background-repeat: no-repeat;background-size: auto;width: auto;height: auto;"><td style="padding-top: 5px;padding-right: 10px;padding-bottom: 5px;padding-left: 10px;min-width: 85px;border-top-style: solid;border-bottom-style: solid;border-left-style: solid;border-right-style: solid;border-top-width: 1px;border-bottom-width: 1px;border-left-width: 1px;border-right-width: 1px;border-top-color: rgba(204, 204, 204, 0.4);border-bottom-color: rgba(204, 204, 204, 0.4);border-left-color: rgba(204, 204, 204, 0.4);border-right-color: rgba(204, 204, 204, 0.4);border-top-left-radius: 0px;border-top-right-radius: 0px;border-bottom-right-radius: 0px;border-bottom-left-radius: 0px;"><section><span leaf="">披露</span></section></td><td style="padding-top: 5px;padding-right: 10px;padding-bottom: 5px;padding-left: 10px;min-width: 85px;border-top-style: solid;border-bottom-style: solid;border-left-style: solid;border-right-style: solid;border-top-width: 1px;border-bottom-width: 1px;border-left-width: 1px;border-right-width: 1px;border-top-color: rgba(204, 204, 204, 0.4);border-bottom-color: rgba(204, 204, 204, 0.4);border-left-color: rgba(204, 204, 204, 0.4);border-right-color: rgba(204, 204, 204, 0.4);border-top-left-radius: 0px;border-top-right-radius: 0px;border-bottom-right-radius: 0px;border-bottom-left-radius: 0px;"><section><span leaf="">2026-11-26，ekomsSavior（Sad-Girls-0day-Club）公开 PoC，watchtowr 同日发 FAQ</span></section></td></tr><tr style="color: rgb(102, 102, 102);background-attachment: scroll;background-clip: border-box;background-color: rgb(255, 255, 255);background-image: none;background-origin: padding-box;background-position-x: left;background-position-y: top;background-repeat: no-repeat;background-size: auto;width: auto;height: auto;"><td style="padding-top: 5px;padding-right: 10px;padding-bottom: 5px;padding-left: 10px;min-width: 85px;border-top-style: solid;border-bottom-style: solid;border-left-style: solid;border-right-style: solid;border-top-width: 1px;border-bottom-width: 1px;border-left-width: 1px;border-right-width: 1px;border-top-color: rgba(204, 204, 204, 0.4);border-bottom-color: rgba(204, 204, 204, 0.4);border-left-color: rgba(204, 204, 204, 0.4);border-right-color: rgba(204, 204, 204, 0.4);border-top-left-radius: 0px;border-top-right-radius: 0px;border-bottom-right-radius: 0px;border-bottom-left-radius: 0px;"><section><span leaf="">修复</span></section></td><td style="padding-top: 5px;padding-right: 10px;padding-bottom: 5px;padding-left: 10px;min-width: 85px;border-top-style: solid;border-bottom-style: solid;border-left-style: solid;border-right-style: solid;border-top-width: 1px;border-bottom-width: 1px;border-left-width: 1px;border-right-width: 1px;border-top-color: rgba(204, 204, 204, 0.4);border-bottom-color: rgba(204, 204, 204, 0.4);border-left-color: rgba(204, 204, 204, 0.4);border-right-color: rgba(204, 204, 204, 0.4);border-top-left-radius: 0px;border-top-right-radius: 0px;border-bottom-right-radius: 0px;border-bottom-left-radius: 0px;"><section><span leaf="">无补丁；缓解为禁用 Guest 账户、限制 Web 访问来源</span></section></td></tr><tr style="color: rgb(102, 102, 102);background-attachment: scroll;background-clip: border-box;background-color: rgb(248, 248, 248);background-image: none;background-origin: padding-box;background-position-x: left;background-position-y: top;background-repeat: no-repeat;background-size: auto;width: auto;height: auto;"><td style="padding-top: 5px;padding-right: 10px;padding-bottom: 5px;padding-left: 10px;min-width: 85px;border-top-style: solid;border-bottom-style: solid;border-left-style: solid;border-right-style: solid;border-top-width: 1px;border-bottom-width: 1px;border-left-width: 1px;border-right-width: 1px;border-top-color: rgba(204, 204, 204, 0.4);border-bottom-color: rgba(204, 204, 204, 0.4);border-left-color: rgba(204, 204, 204, 0.4);border-right-color: rgba(204, 204, 204, 0.4);border-top-left-radius: 0px;border-top-right-radius: 0px;border-bottom-right-radius: 0px;border-bottom-left-radius: 0px;"><section><span leaf="">资产</span></section></td><td style="padding-top: 5px;padding-right: 10px;padding-bottom: 5px;padding-left: 10px;min-width: 85px;border-top-style: solid;border-bottom-style: solid;border-left-style: solid;border-right-style: solid;border-top-width: 1px;border-bottom-width: 1px;border-left-width: 1px;border-right-width: 1px;border-top-color: rgba(204, 204, 204, 0.4);border-bottom-color: rgba(204, 204, 204, 0.4);border-left-color: rgba(204, 204, 204, 0.4);border-right-color: rgba(204, 204, 204, 0.4);border-top-left-radius: 0px;border-top-right-radius: 0px;border-bottom-right-radius: 0px;border-bottom-left-radius: 0px;"><section><span leaf="">奇安信鹰图：国内风险资产 2933 个 / 767 IP，全球 16725 个 / 5297 IP</span></section></td></tr></tbody></table>  
  
今年 6 月 Cacti 刚修过 CVE-2026-40079，lib/rrd.php 的 escape_command() 失效导致命令注入，1.2.31 是修复版。这次 4HTTP2ROOT 确认可打的目标，恰好就是 1.2.31。上一次修在"转义函数"上，这条新链换了条路，终点还是同一片执行出口。  
## 0x1 未授权从哪来：Guest 账户的访客逻辑  
  
Cacti 有个 Guest 机制：建一个特殊用户，让没登录的人也能看图。默认不启用，但"把监控大盘匿名开放给全公司看"是真实需求，生产上开它不算少见。 看 include/auth.php 的实现（L127-146）：  
```
if (isset($guest_account)) {    $guest_user_id = get_guest_account();    /* find guest user */    if (!empty($guest_user_id)) {        if (empty($_SESSION['sess_user_id'])) {            $_SESSION['sess_user_id'] = $guest_user_id;        }        $current_user = db_fetch_row_prepared('SELECT *            FROM user_auth            WHERE id = ?',            array($_SESSION['sess_user_id']));        returntrue;    }}
```  
  
页面脚本先声明 $guest_account = true  
，认证流程看到空会话，就自动把 guest 的用户 id 填进去，直接 return true。没有密码，没有凭据，一次不带 Cookie 的 GET 就是一个"已登录"会话。配套的授权判断在 lib/auth.php 的 auth_user_has_access()（L4612-4627）：guest 用户只要 show_tree、show_list、show_preview 任意一项开着，图形区域全部放行。  
  
PoC 的第一个请求打的就是 auth_profile.php?tab=general&header=false，空 Cookie 进去，带出来一个 guest 会话和 CSRF token。四个请求里的第一个，花在办一张访客证上。  
## 0x2 存储污染：一个本该是数字的设置项  
  
拿着访客会话能干什么？改设置。auth_profile.php 的 update_data 分支（L50-58）：  
```
case 'update_data':    $name  = get_nfilter_request_var('name');    $value = get_nfilter_request_var('value');    $current_tab = get_nfilter_request_var('tab');    if ($current_tab == 'general') {        api_auth_update_user_setting($name, $value);
```  
  
注意取参数用的是 get_nfilter_request_var，名字里 nfilter 的意思就是不过滤。name 和 value 原样进到 api_auth_update_user_setting()（L185-213）：  
```
function api_auth_update_user_setting($name, $value) {    global $settings_user;    $user = $_SESSION['sess_user_id'];    if (!empty($user)) {        ...        foreach($settings_user as $tab => $settings) {            if (isset($settings[$name])) {                db_execute_prepared('REPLACE INTO settings_user                    (name, value, user_id)                    VALUES (?, ?, ?)',                    array($name, $value, $user));
```  
  
只要 name 是 settings_user 表里的合法键，value 想是什么是什么。preview_graphs_per_page 正是其中一个合法键，字面意思是"预览页每页显示几张图"，设计上只该接受数字。写入本身走预编译，SQL 注不进去，但没人拦着把一串非数字的载荷存进去。  
  
Cacti 不是没有校验，是校验只盖了一个入口。graph_view.php 自己的 save 分支（L211）里，graphs 参数走 get_filter_request_var，默认 FILTER_VALIDATE_INT，非数字直接拒绝。可这只管住图形页前端表单那一个入口。auth_profile 的 update_data 通道上没有这层校验，guest 会话又够得着它。同一个值，两个写入口，一个验类型，一个不验。  
## 0x3 从 LIMIT 到 popen  
  
存进去的脏值在哪触发？第三个请求：graph_view.php?action=preview，并且刻意不带 graphs 参数。看调用侧（graph_view.php L487-490）：  
```
$limit      = (get_request_var('graphs')*(get_request_var('page')-1)) . ',' . get_request_var('graphs');$order      = 'gtg.title_cache';$graphs     = get_allowed_graphs($sql_where, $order, $limit, $total_graphs);
```  
  
请求里没有 graphs 时，get_request_var 回落去读用户设置，读到的正是第二个请求写进 settings_user 的 preview_graphs_per_page。请求侧的 FILTER_VALIDATE_INT 在 save 入口那里，管不到从数据库默认值回落这条读路径。于是载荷被拼成 LIMIT 子句传进 get_allowed_graphs()（lib/auth.php L1458 签名，L1477-1480 拼接）：  
```
if ($sql_limit != '') {    $sql_limit = "LIMIT $sql_limit";} else {    $sql_limit = '';}
```  
  
随后整个语句经 db_fetch_assoc() 非预编译执行（L1519-1526），$sql_limit 原样内插。tree 视图 L781-783 还有一处同型拼接。PDO 的 MySQL 驱动默认允许一条连接里发多条语句，LIMIT 后面跟分号再跟一条 UPDATE，一起发出去。注入的 UPDATE 改写 poller_item 表：把某行的 action 换成脚本类型、arg1 字段填上十六进制编码的命令。hex 编码顺手解决了引号和转义的所有麻烦。  
  
poller_item 是轮询任务表，arg1 是"这条任务要执行的脚本参数"。消费它的人在两处。系统 cron 驱动的 poller.php 每分钟扫一遍表；Web 侧还有个 realtime 通道，graph_realtime.php?action=init 立即触发。realtime 这条路在 cmd_realtime.php，按 graph_id 反查 local_data_id 后取记录，执行分支在 L220-221：  
```
case POLLER_ACTION_SCRIPT: /* script (popen) */    $output = trim(exec_poll($item['arg1']));
```  
  
arg1 原样交给 exec_poll()（lib/poller.php L32-58）：  
```
function exec_poll($command) {    global $config;    if (function_exists('popen')) {        if ($config['cacti_server_os'] == 'unix') {            $fp = popen($command, 'r');        } else {            $fp = popen($command, 'rb');        }        ...        $output = fgets($fp, 8192);        pclose($fp);    } else {        $output = shell_exec($command);    }
```  
  
popen 走 shell，$command 是什么就执行什么，没有白名单。这就是第四个请求。执行身份看部署：realtime 通道是 Web 服务用户即时执行；cron 驱动的周期 poller 在生产上普遍配 root，写进 poller_item 的行下一轮也会被它执行。PoC 标题里的 Root 从这来。  
  
把四个请求连起来看一遍：第一个办访客证，第二个往设置表里塞一串"数字"，第三个不带参数访问图形页让脏值流进 LIMIT 并顺带 UPDATE 任务表，第四个请求 realtime 执行，收工。全程没有文件落地，没有畸形请求，唯一说得出口的痕迹是 limit 计算处一条 PHP non-numeric value warning，多数部署的日志里它安静得像不存在。  
## 0x4 没有补丁的一周  
  
官方代码仓库截至 11 月 27 日没有针对这条链的提交，GHSA 和 NVD 都是空白。watchtowr 的 FAQ 给的缓解就两条，禁用 Guest 账户，限制 Web 接口访问来源。奇安信通告同口径。  
  
如何修复，倒是可以从链上四个点位反推。写入侧给 update_data 通道补上和 save 分支同款的类型校验，preview_graphs_per_page 非数字拒绝；读取侧 get_request_var 回落数据库默认值之后补一道 intval，让脏值死在读路径上；LIMIT 这类没法参数化的子句用白名单格式校验，只放行 \d+(\s*,\s*\d+)?  
 一类的形态；再往里，PDO 连接显式关掉多语句，执行侧给 poller 命令上白名单。四个点位收掉任何一个，链都断。历史经验看 Cacti 大概率修在校验层，poller 的执行出口从 1.2.x 早期就是这个形态，动它的成本高得多。  
  
等补丁的日子里，缓解只有那两条，但它们恰好都打在前提上：Guest 不开，访客证办不出来；来源限制了，四个请求一个都进不来。  
## 0x5 PoC 验证  
  
第一段探测利用前提：Guest 账户是否对匿名请求开放。只发一次不带 Cookie 的 GET，看回来的是登录页还是设置页。不写任何载荷，无副作用：  
```
#!/usr/bin/env python3# QVD-2026-117631 前提探测：Guest 账户是否匿名开放（无害，仅一次 GET）# 用法: python3 probe.py "http://host/cacti"import sys, requestsdef probe(base):    s = requests.Session()   # 空 Cookie 会话    r = s.get(base.rstrip('/') + '/auth_profile.php',              params={'tab': 'general', 'header': 'false'},              timeout=15, allow_redirects=False)    if r.status_code == 200and'csrfMagicToken'in r.text and'login_username'notin r.text:        print("判定：Guest 匿名开放，访客会话与 CSRF token 已下发，利用前提满足，按高危处理")    elif r.status_code in (301, 302):        print(f"判定：跳转 {r.headers.get('Location', '')} —— 匿名不可达，Guest 未启用或路径不对")    else:        print(f"HTTP {r.status_code}——结合部署确认（注意 base 路径是否正确）")if __name__ == "__main__":    probe(sys.argv[1])
```  
  
判读的坑说两个。base 路径要带 Cacti 的安装子目录，路径错了拿到 404 别急着下结论；判据别用页面里的设置项字样，general 页的 HTML 里其实搜不到 preview_graphs_per_page 这个词，能站住的信号是页面下发了 csrfMagicToken 脚本且不含登录表单字段，上面的脚本按这个写。  
  
第二段POC：  
```
# 4HTTP2ROOT 已公开完整链1. 办证：auth_profile.php?tab=general&header=false 空 Cookie → guest 会话 + CSRF token    # 见 0x12. 污染：POST auth_profile.php?action=update_data，name=preview_graphs_per_page，value=<载荷>   # 缺：载荷字符串3. 注入：GET graph_view.php?action=preview（不带 graphs）→ LIMIT 拼接 → 堆叠 UPDATE poller_item ... arg1=0x<命令 hex>   # 缺：堆叠 SQL 完整构造与写表条件4. 执行：GET graph_realtime.php?action=init → POLLER_ACTION_SCRIPT → exec_poll → popen(arg1)   # 缺：graph_id 选择与回连
```  
  
第三段是防御侧验证。缓解做完后重跑第一段，预期匿名请求吃到 302 跳登录。再看两处存量：settings_user 表里 guest 用户的 preview_graphs_per_page 值是否还是纯数字；poller_item 表有没有 action 被改成脚本类型、arg1 是十六进制长串的行。官方补丁出来前没有版本可核，盯住 Cacti 仓库的 release 和 GHSA 页面，出来第一时间升级，四个点位里校验层占两个，升级后这两处自然闭合。  
## 0x6 漏洞复现  
  
实验环境用官方 Docker 镜像起的 Cacti 1.2.31 加 MariaDB，控制台里把 guest 账户启用，其余保持默认。  
  
先证注入。脚本把 guest 用户的 preview_graphs_per_page 先后设成 10 和 10;SELECT SLEEP(5)，各访问一次 graph_view.php?action=preview 并计时，跑完还原：  
  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_png/v2ibZczxX3MB9ncspSVdbB0s4aLiaCtSPONR4UhricJdh0hRC9XgCibue1W8zs5hgfKicOLc17w4iciaibBicUGRXQ2Iaibvj9c4WDSFpQ5n1mSNN5iaYc/640?wx_fmt=png&from=appmsg "")  
  
时间盲注验证  
  
基线 0.2s，污染后 5.2s，延时差 5.1s。SLEEP 是作为独立语句被执行的，LIMIT 拼接加 PDO 堆叠这条路径成立。全程只动 settings_user 一个值，还原成 10 后现场干净。  
  
再证执行。载荷无害，只做一件事：id 的输出写进 /tmp/qvd_117631_proof.txt，十六进制编码后塞进 arg1。四个请求发完，到目标容器里取证：  
  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_png/v2ibZczxX3MDibJUNb8D7krfu95Dawibq8D7NARxPeQnQoQwSPAnyicKbzhicLdFAPBckFbHvS1J7FchSguFbPmQ1ziaPsbRZ6bBB7E3I8nxHH3ibs/640?wx_fmt=png&from=appmsg "")  
  
四请求链与落地证据  
  
第三、四个请求耗时 0.2s 和 0.9s，容器里读到 uid=33(www-data) gid=33(www-data)，命令确实从 popen 走出去了。这个身份是 Web 服务用户；PoC 标题里的 root 指向 cron 驱动的周期 poller，生产上那类任务普遍配 root，0x3 里算过这笔账。收尾把 poller_item 的 arg1 改回原来的 unix_processes.pl，settings_user 还原成 10，截图末尾的 SELECT 就是还原后的行。  
## 0x7 自查与处置  
  
**暴露面自查。**  
 先定位资产：Cacti 的 Web 接口是否公网可达，全球 1.6 万、国内近 3千的数字说明这事不罕见。然后跑一遍 0x5 第一段的探测，Guest 是否匿名开放一分钟出结论。控制台里 Console → User Management 看 guest 用户的启用状态，确认不了就查 user_auth 表里 guest 那一行的 enabled 字段。反向代理层查有没有访问控制。  
  
**失陷痕迹。**  
 这条链痕迹少，把能查的都查一遍。PHP 错误日志搜 non-numeric value，重点看 graph_view.php 相关行；数据库查 settings_user 表 guest 用户的 preview_graphs_per_page 值，非纯数字即中招；poller_item 表巡检 action 字段异常变更和 arg1 里的十六进制长串、管道符、base64；Web 访问日志拉 auth_profile.php?action=update_data 的 POST、graph_realtime.php?action=init 的非常规来源 IP，guest 会话的 SessionID 串起来看时间线。主机侧照例查异常进程和对外连接。PoC 公开一天即出现各路扫描器的说法目前没有实据，但探测脚本的门槛已经低到"装个 Python"，别赌时间差。  
  
**处置优先级。**  
 立即做两件事：禁用或删除 Guest 账户，Web 接口加访问控制（VPN、白名单、至少一层认证）。这两条在补丁出来前就是全部的官方缓解。有 WAF 的加一条特征：update_data 请求里 name=preview_graphs_per_page 而 value 非纯数字的，直接拦。Grafana/Zabbix 迁移成本低的团队可以把匿名大盘的诉求挪过去，别让监控面板自己变成入口。补丁发布后立即升级，别在 1.2.31 上停留——它现在是已确认的可打版本。  
  
**参考**  
- https://github.com/ekomsSavior/Sad-Girls-0day-Club（4http2shell PoC，Four Requests to Root: A Cacti 0day，2026-11-26）  
  
- https://github.com/Cacti/cacti（1.2.31 源码，本文行号实测依据）  
  
**免责声明**  
：本文仅用于安全研究与学习，探测脚本只发一次不带载荷的 GET、对目标无副作用。未经授权不得用于任何非法渗透测试活动。  
  
