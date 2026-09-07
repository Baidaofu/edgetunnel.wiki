> [!IMPORTANT]
> **转载与版权说明**：本文完整转载自 **CMLiussss（杨幂的脚）** 的《[🚀 Edgetunnel2.0 全新版本，🎯 就是这么简单！✨ 就是这么方便！](https://blog.cmliussss.com/p/edt2/)》。原文及图片版权归原作者所有，依据 **[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hans)** 协议作非商业转载。转载请继续保留作者署名、原文链接，并以相同方式共享。

---
<h1>🚀 Edgetunnel2.0 全新版本，就是这么简单！ 就是这么方便！</h1><p>全新版本完全升级，集百家之所长，力求打造最强大的 Edgetunnel 解决方案！<br/><img alt="demo" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/demo.png"/></p>
<p><strong>Demo面板预览：<a href="https://edt-pages.github.io/admin">Edgetunnel2.0 WebUI</a></strong></p>
<details>
<summary>「 🚀 点击展开 <b>详细更新内容</b> 」</summary>
<h4>✨ 有哪些改进呢？</h4><ol>
<li><strong>全新传输架构</strong>：Edgetunnel 2.0 采用了全新的传输架构，提升了兼容和稳定性。</li>
<li><strong>更简化的配置流程</strong>：新增了 WebUI用户界面，修改配置无需改动变量重试部署，点击保存即刻生效。</li>
<li><strong>多协议支持</strong>：一次部署，在线切换VLESS、Trojan传输协议，满足不同用户的需求。</li>
<li>内置<strong>三网优选IP</strong>，根据三网自动分配优选IP，优选IP想要多少就有多少！</li>
<li><strong>自定义优选</strong> 支持 <strong>在线优选</strong>，自选落地国家，手机浏览器一点就跑，跑完就用！<ul>
<li>感谢 <a href="https://t.me/Lfreea">白嫖哥</a> 提供的服务支持在线优选功能</li>
</ul>
</li>
<li><strong>自定义优选</strong> 支持 <strong>优选API</strong> 接入，搭配自动化实时优选！</li>
<li>反代除了支持ProxyIP，还支持<strong>SOCKS5</strong>/<strong>HTTP</strong>出口(<strong>启用全局代理，即可实现链式代理效果</strong>)！<ul>
<li>感谢 <a href="https://t.me/Alexandre_Kojeve">AK大佬</a> 提供的<a href="https://t.me/Enkelte_notif">SOCKS5/HTTP服务</a></li>
<li>感谢 <a href="https://t.me/otc006">OTC大佬</a> 提供的<a href="https://socks5.qqqqqq.tk/">SOCKS5</a>/<a href="https://http.qqqqqq.tk/">HTTP服务</a></li>
</ul>
</li>
<li>配置 <strong>Telegram Bot 通知</strong>设置，即可实时获取项目访问登录订阅等消息；</li>
<li>配置 <strong>CF Account ID/API Token</strong> 通知设置，即可实时获取当天 <strong>Workers/Pages 请求使用情况</strong>；</li>
<li>添加 <strong>日志中心</strong>，查看所有可疑登录订阅操作；</li>
</ol>
<p>…太多太多的新功能太多了，这里就不一一赘述，望自行探索！</p>
</details>
<hr/>
<h2>🛠️ 部署教程</h2><p>支持 <strong>Workers</strong>、<strong>Pages GitHub</strong>、<strong>Pages 上传</strong> 三种部署方式，本教程将以 <strong>Pages 上传</strong> 方式为例，因为该方式部署无需任何门槛。</p>
<p>如需了解其他部署方式，请自行查看：<a href="https://github.com/cmliu/edgetunnel">https://github.com/cmliu/edgetunnel</a> 项目文档</p>
<details>
<summary>「 🚀 点击展开 <b>Pages 上传部署</b> 图文教程 」</summary>
<h3>1️⃣ 创建 Pages 应用程序</h3><ol>
<li><p>点击 <a href="https://github.com/cmliu/edgetunnel/archive/refs/heads/main.zip">edgetunnel-main.zip</a> 下载最新版本项目压缩包备用；</p>
</li>
<li><p>准备一个 Cloudflare 账号，点击 <code>计算和AI</code> &gt; <code>Workers 和 Pages</code> &gt; <code>创建应用程序</code> ；<br/><img alt="创建Pages应用程序" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/1-2-1.png"/><br/>或<br/> <img alt="创建Pages应用程序" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/1-2-0.png"/></p>
</li>
<li><p>选择 <code>Pages</code> 选项卡，点击 <code>拖放文件</code> &gt; <code>开始使用</code> ；<br/><img alt="创建Pages应用程序" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/1-3-1.png"/></p>
</li>
<li><p>项目名称 <strong>填写任意值</strong>，<strong>但必须是全新的名字</strong>，<strong>避免出现1101错误</strong>，推荐末尾补上任意数字，如 <code>edt123123123</code> ；<br/><img alt="创建Pages应用程序" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/1-4-1.png"/> </p>
</li>
<li><p>点击 <code>从计算机中选择</code> &gt; <code>上传压缩文件</code>，选择第一步下载的 <code>direct-upload-demo.zip</code> 压缩包，等待上传完成；<br/><img alt="上传项目压缩包" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/1-5-1.png"/></p>
</li>
<li><p>点击 <code>部署站点</code>，等待部署完成；<br/><img alt="部署Pages应用程序" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/1-6-1.png"/></p>
</li>
<li><p>提示成功，代表初始化部署完成！点击 <code>继续处理项目</code> 进入下一步设置变量绑定KV的操作；<br/><img alt="部署成功" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/1-7-1.png"/></p>
</li>
</ol>
<hr/>
<h3>2️⃣ 设置管理员变量</h3><ol>
<li><p>进入项目设置页面，点击 <code>设置</code> 选项卡，添加变量和机密：<br/><img alt="进入项目设置页面" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/2-1-1.png"/></p>
</li>
<li><p>点击 <code>+ 添加</code>，类型 <code>文本</code> 变量名称 <code>ADMIN</code> 变量，变量值为<strong>WebUI管理员密码</strong>，建议设置复杂密码，避免被暴力破解；<br/><img alt="添加ADMIN变量" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/2-2-1.png"/></p>
</li>
<li><p>变量即可设置完成，如忘记密码可返回此页面查看<br/><img alt="ADMIN变量设置完成" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/2-3-1.png"/></p>
</li>
</ol>
<hr/>
<h3>3️⃣ 绑定 KV 命名空间</h3><ol>
<li><p>点击 <code>存储和数据库</code> &gt; <code>Workers KV</code> &gt; <code>+ Create Instance</code> 创建一个命名空间；<br/><img alt="创建KV命名空间" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/3-1-1.png"/></p>
</li>
<li><p>命名空间名称可自定义，建议命名为 <code>EDT2</code> 以便区分，点击 <code>创建</code> 完成创建<br/><img alt="命名空间创建完成" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/3-2-1.png"/></p>
</li>
<li><p>返回项目设置页面，点击 <code>设置</code> &gt; <code>绑定</code> &gt; <code>+ 添加</code> &gt; <code>KV 命名空间</code>；<br/><img alt="绑定命名空间" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/3-3-1.png"/><br/><img alt="绑定命名空间" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/3-3-2.png"/></p>
</li>
<li><p>变量名称必须填写大写 <strong>KV</strong> ，命名空间选择刚刚创建的 <code>EDT2</code>，点击 <code>保存</code> 完成绑定；<br/><img alt="完成绑定" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/3-4-1.png"/></p>
</li>
<li><p>返回项目设置页面，确认绑定成功；<br/><img alt="绑定成功" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/3-5-1.png"/></p>
</li>
</ol>
<hr/>
<h3>4️⃣ <strong>重试部署，使其变量生效！</strong></h3><ol>
<li><p>点击右上角 <code>创建部署</code> ，上传<strong>上一步刚刚下载</strong>的 <code>edgetunnel-main.zip</code> 压缩包；<br/><img alt="重试部署" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/4-1-1.png"/></p>
</li>
<li><p>部署环境选择 <code>生产</code>，点击 <code>从计算机中选择</code> &gt; <code>上传压缩文件</code>，选择第一步下载的 <code>edgetunnel-main.zip</code> 压缩包，等待上传完成；<br/><img alt="重试部署上传压缩包" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/4-2-1.png"/></p>
</li>
<li><p>点击 <code>保存并部署</code>，等待部署完成；<br/><img alt="重试部署保存并部署" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/4-3-1.png"/><br/><img alt="重试部署等待完成" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/4-3-2.png"/></p>
</li>
</ol>
<ul>
<li>注意：如需修改管理员密码，修改完变量之后<strong>必须重新上传部署，否则变量无法生效！</strong></li>
</ul>
<hr/>
<h3>5️⃣ 绑定 自定义域名</h3><ul>
<li><strong>可免费注册的CNAME域名</strong><ol>
<li><strong>DNSHE</strong>：<a href="https://my.dnshe.com/aff.php?aff=41810">https://www.dnshe.com/</a> <em>部分域名可托管CF</em>，邀请码：<code>CY483A4A4B</code></li>
<li><strong>DigitalPlat</strong>: <a href="https://domain.digitalplat.org/">https://domain.digitalplat.org/</a> <em>部分域名可托管CF</em></li>
<li><strong>ClouDNS</strong>：<a href="https://www.cloudns.net/index/lang/chs">https://www.cloudns.net/index/lang/chs</a></li>
<li><strong>dynv6</strong>：<a href="https://dynv6.com/">https://dynv6.com/</a></li>
<li><strong>ZoneABC</strong>：<a href="https://zoneabc.net/">https://zoneabc.net/</a></li>
<li><strong>Dynu</strong>: <a href="https://www.dynu.com/zh-CN/ControlPanel">https://www.dynu.com/</a> <em>注册门槛最低的域名</em></li>
<li><strong>Nodeloc</strong>: <a href="https://domain.nodeloc.com/register?ref=7f5738b49c066dba">https://domain.nodeloc.com/</a> <em>免费短域名 loc.cc</em></li>
</ol>
<ul>
<li><a href="https://blog.zrf.me/p/Free-Domains/">更多免费域名资源汇总 - 发哥整理</a></li>
</ul>
</li>
</ul>
<p>若无域名可使用以上免费域名注册商注册一个CNAME域名使用，图文教程使用ClouDNS域名演示：</p>
<ol>
<li><p>进入 Pages 应用程序，点击 <code>自定义域</code> 选项卡，点击 <code>设置自定义域</code> ；<br/><img alt="设置自定义域" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/5-1-1.png"/></p>
</li>
<li><p>添加自定义域</p>
<ul>
<li>注意！你的域名如果是 <strong>fxxk.cloudns.org</strong> ，则<strong>必须必须必须</strong>多加一级域名，例如 <strong>edt2.</strong>fxxk.cloudns.org<br/><img alt="添加自定义域" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/5-2-1.png"/></li>
</ul>
</li>
<li><p>选择<code>开始 CNAME 设置</code>；<br/><img alt="开始CNAME设置" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/5-3-1.png"/></p>
</li>
<li><p>记录名称 <code>edt2</code> 和 CNAME 记录值 <code>edt123123123.pages.dev</code> ；<br/><img alt="CNAME记录值" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/5-4-1.png"/></p>
</li>
<li><p>添加前往域名服务商添加CNAME记录；<br/><img alt="添加自定义记录" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/5-5-1.png"/></p>
</li>
<li><p>返回 <code>自定义域</code> 选项卡，点击 <code>稍后完成 DNS 设置</code> 等待域名验证成功；<br/><img alt="等待域名验证成功" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/5-6-1.png"/></p>
</li>
<li><p><strong>等待10~30分钟</strong>，域名验证成功后即可看到域名绑定成功提示；<br/><img alt="域名绑定成功" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/5-7-1.png"/></p>
</li>
</ol>
<hr/>
<h3>6️⃣ 登录 EDT2 管理页面</h3><ul>
<li>访问<code>/admin</code>即可登录管理页面，例如您绑定的自定义域名 <code>edt2.fxxk.cloudns.org</code> ，则您需访问 <code>https://edt2.fxxk.cloudns.org/admin</code>；</li>
</ul>
<ol>
<li><p>输入管理员密码，点击 <code>登录</code> 即可进入管理页面；<br/><img alt="登录" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/6-1-1.png"/></p>
</li>
<li><p>登录成功后，即可看到管理页面，如果您是小白，无需折腾直接订阅使用即可；<br/><img alt="登录" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/6-2-1.png"/></p>
</li>
</ol>
<hr/>
<h3>⚠️ 注意事项</h3><ol>
<li>部署成功后访问主页提示<code>Welcome to nginx!</code>，这只是默认伪装页，说明你已部署成功，请访问 <code>/admin</code> 进入管理页面；<br/><img alt="nginx欢迎页" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/7-1-1.png"/></li>
</ol>
</details>
<hr/>
<h2>🔀 自助优选订阅</h2><p>当前 Edgetunnel2.0 自带了三种优选订阅生成方式，分别是：</p>
<h3>🎲 随机优选 - <strong>简单</strong></h3><ul>
<li><strong>内置三网优选IP</strong>，根据订阅时的网络自动自动分配对应三网优选IP，优选IP想要多少就有多少！</li>
</ul>
<details>
<summary>「 🚀 点击展开 <b>随机优选</b> 图文教程 」</summary>
<p><img alt="随机优选" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/2-1-1-1.png"/></p>
<ul>
<li><code>随机优选数量</code>：<strong>优选IP要多少就填多少</strong>，但是建议不要过多，过多会导致触发域名真链接响应 <code>-1</code>；</li>
<li><code>指定优选端口</code>：随机端口可抑制真链接响应 <code>-1</code>，也可指定<code>443</code>、<code>2053</code>、<code>2083</code>、<code>2087</code>、<code>2096</code>、<code>8443</code>端口；</li>
</ul>
<blockquote>
<p><strong>注意：</strong>更新订阅时<strong>不可使用代理更新订阅</strong>，否则会导致<strong>无法识别对应三网优选IP</strong>，会自动降级为三网优选订阅！也就是会<strong>同时下发所有三网优选IP</strong>！</p>
</blockquote>
<ul>
<li>订阅呈现的效果如下：<br/><img alt="呈现效果" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/2-1-1-2.png"/></li>
</ul>
</details>
<hr/>
<h3>⚙️ 自定义优选 - <strong>折腾</strong></h3><ul>
<li>自由度最高，适合喜欢折腾的选手，提供<strong>在线优选</strong>和<strong>优选API</strong>，等多种优选接入方式，在线优选可以自选落地国家，使用优选API可以实现自动化实时优选！</li>
</ul>
<details>
<summary>「 ✍️ 点击展开 <b>自定义优选 - 手动添加</b> 图文教程 」</summary>
<h4>✍️ 手动添加</h4><ul>
<li>您可以手动添加你的优选域名IP，格式：<code>IP域名:端口#备注</code>，每行一条记录，例如：  <pre><code>104.18.38.47:2053#这是优选IPv4案例
104.18.42.98:2096
172.64.145.158
[2a06:98c1:3101::ac40:919e]:2087#这是优选IPv6案例
[2a06:98c1:3108::6812:2a62]:8443
[2a06:98c1:3108::6812:919e]
www.visa.cn:443#这是优选域名案例
mfa.gov.ua:8443
www.shopify.com</code></pre>
<blockquote>
<p><strong>IPv6地址</strong>必须使用方括号<code>[]</code>括起来。<br/>缺少<code>端口</code>时，默认为<code>443</code>。<br/>缺少<code>备注</code>时，将直接显示<code>IP域名</code>。</p>
<p>更多优选域名可通过<a href="https://cf.090227.xyz/">CloudFlare 优选域名汇总</a>获取；</p>
</blockquote>
<img src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/2-1-2-1.png"/><ul>
<li>订阅呈现的效果如下：<br/> <img src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/2-1-2-2.png"/></li>
</ul>
</li>
</ul>
<hr/>
</details>
<details>
<summary>「 🌐 点击展开 <b>自定义优选 - 在线优选</b> 图文教程 」</summary>
<h4>🌐 在线优选</h4><ul>
<li><p><strong>在线优选</strong>：点击 <code>在线优选</code> 按钮，注意必须关闭代理并且使用国内网络直连，才能进行在线优选！</p>
<ul>
<li><strong>IP库</strong>：默认为<code>CF官方列表</code>，推荐使用<code>CM整理列表</code>即可，该列表包含了大部分三网优选IP段，且会不定期更新维护；</li>
<li><strong>端口</strong>：默认为<code>443</code>，可自行修改为其他端口；</li>
<li><strong>测试线程数</strong>：默认为<code>8</code>，电脑浏览器推荐<code>16</code>线程以上，手机浏览器推荐<code>8</code>~ <code>16</code>线程；</li>
</ul>
<ol>
<li>选择好参数后，点击 <code>开始优选</code> 按钮，等待优选结果；<br/> <img src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/z2-1-1.png"/></li>
<li>点击你所需国家的标签，点击 <code>追加保存</code> 按钮后点击 <code>关闭</code> 返回上级菜单；<br/> <img src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/z2-1-2.png"/></li>
<li>点击 <code>保存</code> 自定义优选结果；<br/> <img src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/z2-1-3.png"/></li>
</ol>
<ul>
<li>订阅呈现的效果如下：<br/> <img src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/z2-1-4.png"/></li>
</ul>
<blockquote>
<ul>
<li>如果你当前网络再非<code>CN</code>环境下，将不被允许使用<strong>在线优选</strong>功能，因为<strong>在代理环境下进行在线优选只会得到你代理的优选</strong>，选出来的地区基本上都是你<strong>代理所属地区</strong>，而延迟也是你<strong>代理延迟</strong>，可以说是毫无意义的。</li>
<li>如果你是身处国外并且直连尝试在线优选，也毫无意义，因为也就只有在<code>CN</code>环境下，因为国内没有CF数据中心，所以才能实现直连多国数据中心，所以才需要优选。<br/><img src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/z2-1-0.png"/></li>
</ul>
</blockquote>
</li>
</ul>
<hr/>
</details>
<details>
<summary>「 🔌 点击展开 <b>自定义优选 - 优选API</b> 图文教程 」</summary>
<h4>🔌 优选API</h4><ol>
<li>接入<strong>普通文本API</strong></li>
</ol>
<ul>
<li><p>例如 <code>https://cf.090227.xyz/ct</code>，后点击<code>可用性验证</code>按钮；<br/><img src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/z3-1-1.png"/></p>
</li>
<li><p>如返回格符合<code>IP域名:端口#备注</code>，每行一条记录格式，则代表API可用；<br/><img src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/z3-2-1.png"/></p>
</li>
<li><p>如果仅是一次性导入，无需实时自动更新，则点击<code>追加结果</code>，需要实时获取数据，则点击<code>追加API</code>，然后点击<code>保存</code>；<br/><img src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/z3-2-2.png"/></p>
</li>
<li><p>订阅呈现的效果如下：<br/><img src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/z3-3-1.png"/></p>
</li>
</ul>
<hr/>
<ol start="2">
<li>接入<a href="https://github.com/XIU2/CloudflareSpeedTest">XIU2/CloudflareSpeedTest</a>项目，测速csv结果文件</li>
</ol>
<ul>
<li><p>例如 <code>https://github.com/cmliu/WorkerVless2sub/raw/refs/heads/main/CloudflareSpeedTest.csv</code>，填写测速对应的<code>默认端口</code>后，点击<code>可用性验证</code>按钮；<br/><img src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/z4-1-1.png"/></p>
</li>
<li><p>如返回格符合<code>IP域名:端口#备注</code>，每行一条记录格式，则代表API可用，；<br/><img src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/z4-2-1.png"/></p>
</li>
<li><p>如果仅是一次性导入，无需实时自动更新，则点击<code>追加结果</code>，需要实时获取数据，则点击<code>追加API</code>，然后点击<code>保存</code>；<br/><img src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/z4-2-2.png"/></p>
</li>
<li><p>订阅呈现的效果如下：<br/><img src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/z4-3-1.png"/></p>
</li>
</ul>
<hr/>
<ol start="3">
<li>接入<strong>iptest</strong>项目，测速csv结果文件</li>
</ol>
<ul>
<li><p>例如 <code>https://raw.githubusercontent.com/cmliu/WorkerVless2sub/refs/heads/main/addressescsv.csv</code>，点击<code>可用性验证</code>按钮；<br/><img src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/z5-1-1.png"/></p>
</li>
<li><p>如返回格符合<code>IP域名:端口#备注</code>，每行一条记录格式，则代表API可用；<br/><img src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/z5-2-1.png"/></p>
</li>
<li><p>如果仅是一次性导入，无需实时自动更新，则点击<code>追加结果</code>，需要实时获取数据，则点击<code>追加API</code>，然后点击<code>保存</code>；<br/><img src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/z5-2-2.png"/></p>
</li>
<li><p>订阅呈现的效果如下：<br/><img src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/z5-3-1.png"/></p>
</li>
</ul>
</details>
<hr/>
<h3>🛋️ 优选订阅生成器 - <strong>偷懒</strong></h3><ul>
<li>让大佬坐上来自己动，站在巨人的肩膀上，<strong>直接使用大佬的优选订阅生成器的优选结果</strong>，<a href="https://t.me/CMLiussss">CMLiussss 技术交流群</a>置顶里收集了众多大佬的优选订阅生成器，大家可以自行选择。</li>
</ul>
<details>
<summary>「 🚀 点击展开 <b>优选订阅生成器</b> 图文教程 」</summary>
<ol>
<li><p>加入<a href="https://t.me/CMLiussss">CMLiussss 技术交流群</a>，在群组置顶信息里找到<strong>优选订阅按钮</strong><br/><img alt="优选订阅生成器" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/2-1-3-1.png"/></p>
</li>
<li><p>复制优选订阅器的<code>变量SUB</code>对应的值备用<br/><img alt="复制变量SUB" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/2-1-3-2.png"/></p>
</li>
<li><p>填入<strong>优选订阅生成器</strong>，点击保存即可<br/><img alt="填写优选订阅生成器" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/2-1-3-3.png"/></p>
</li>
</ol>
<ul>
<li>订阅呈现的效果如下：<br/><img alt="呈现效果" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/2-1-3-4.png"/></li>
</ul>
</details>
<hr/>
<h2>🧪 VLESS/Trojan 协议切换</h2><p><img alt="呈现效果" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/vt1-1-0.png"/></p>
<details>
<summary>「 🚀 点击展开 <b>VLESS/Trojan 协议切换</b> 图文教程 」</summary>
<ol>
<li><p>返回 Edgetunnel2.0 管理页面，<code>⚙️ 详细配置信息</code> &gt; <code>节点协议</code>，选择你需要的代理协议后，<br/><img alt="协议切换" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/vt1-1-1.png"/></p>
</li>
<li><p>点击<code>保存</code>后，更新订阅即可生效；<br/><img alt="保存协议" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/vt1-2-1.png"/></p>
</li>
</ol>
</details>
<hr/>
<h2>🔔 设置 <strong>Telegram Bot 通知</strong></h2><p><img alt="可用请求数统计" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/t1-1-0.png"/></p>
<details>
<summary>「 🚀 点击展开 <b>Telegram Bot 通知</b> 图文教程 」</summary>
<ol>
<li><p>添加 <a href="https://t.me/BotFather">@BotFather</a> ，发送<code>/newbot</code> 创建Bot，复制<code>Bot Token</code>备用；</p>
<ul>
<li>例如：<code>8598918055:AAH50RfGC9tGTRoNKu9GaNSWcEfawUk5eh0</code><br/><img alt="创建Bot" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/t1-1-1.png"/></li>
</ul>
</li>
<li><p>点击你的bot链接，例如 <code>t.me/cm_edt2_bot</code> ，点击<code>开始 / start</code>按钮，启用你的机器人；<br/><img alt="启用机器人" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/t1-2-1.png"/></p>
</li>
<li><p>加入 <a href="https://t.me/CMLiussss">CMLiussss 技术交流群</a>，发送 <code>/id@nmnmfunbot</code> 命令获取你的 <code>Chat ID</code>，复制备用；</p>
<ul>
<li>例如：<code>6946996027</code><br/><img alt="获取Chat ID" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/t1-3-1.png"/></li>
</ul>
</li>
<li><p>返回 Edgetunnel2.0 管理页面，<code>🔔 消息通知设置</code> &gt; <code>Telegram Bot 通知</code> &gt; <code>⚙️参数配置</code>，<br/><img alt="参数配置" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/t1-4-1.png"/></p>
</li>
<li><p>填写<code>Bot Token</code>和<code>Chat ID</code>参数，并点击<code>可用性验证</code>；<br/><img alt="参数填写" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/t1-5-1.png"/></p>
</li>
<li><p>如提示<code>✅ Bot Token 和 Chat ID 均有效</code>，则代表配置无误，点击<code>保存</code>即可，<br/><img alt="保存" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/t1-6-1.png"/></p>
<ul>
<li>同时机器人也会同步提示<code>✅ Telegram 通知配置已验证成功！</code>；<br/><img alt="机器人提示" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/t1-6-2.png"/></li>
</ul>
</li>
<li><p>配置完成后，勾选 <code>Telegram Bot 通知</code> &gt; <code>启用</code> &gt; <code>保存</code> 即可，<br/><img alt="启用通知" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/t1-7-1.png"/></p>
</li>
</ol>
<ul>
<li>之后<strong>登录管理页面</strong>或<strong>获取订阅</strong>等操作时，均会同步收到机器人通知；</li>
</ul>
</details>
<hr/>
<h2>📊 设置 <strong>Workers/Pages 可用请求数统计</strong></h2><p><img alt="可用请求数统计" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/cf1-0-1.png"/></p>
<details>
<summary>「 🚀 点击展开 <b>Workers/Pages 可用请求数统计</b> 图文教程 」</summary>
<ol>
<li><p>登录 Cloudflare，点击 <code>计算和 AI</code> &gt; <code>Workers 和 Pages</code> ，复制右下角<code>Account ID</code>备用；</p>
<ul>
<li>例如：<code>9b03a30c471a952197b8b8bb6f113456</code><br/><img alt="复制Account ID" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/cf1-1-1.png"/></li>
</ul>
</li>
<li><p>点击左侧<code>管理账户</code> &gt; <code>账户 API 令牌</code> &gt; <code>创建令牌</code>；<br/><img alt="创建API令牌" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/cf1-2-1.png"/></p>
</li>
<li><p><strong>API 令牌模板</strong>选择<code>阅读分析数据和日志</code>，点击<code>使用模板</code>；<br/><img alt="选择API令牌模板" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/cf1-3-1.png"/></p>
</li>
<li><p>区域资源选择<code>账户的所有区域</code>，再选择你的CF账户邮箱后，点击<code>继续以显示摘要</code>；<br/><img alt="选择区域资源" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/cf1-4-1.png"/></p>
</li>
<li><p>点击<code>创建令牌</code>；<br/><img alt="创建令牌" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/cf1-5-1.png"/></p>
</li>
<li><p>复制<code>API 令牌</code>备用</p>
<ul>
<li>例如：<code>UQjdE9xzvK4oq32IaYRX7Z1-123YQvl3qLNwLQxE</code><br/><img alt="复制API令牌" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/cf1-6-1.png"/></li>
</ul>
</li>
<li><p>返回 Edgetunnel2.0 管理页面，<code>🔔 消息通知设置</code> &gt; <code>Cloudflare Workers/Pages 可用请求数统计</code> &gt; <code>⚙️参数配置</code>；<br/><img alt="进入参数配置" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/cf1-7-1.png"/></p>
</li>
<li><p>填写<code>Account ID</code>和<code>API Token</code>参数，并点击<code>可用性验证</code>；<br/><img alt="进入参数配置" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/cf1-8-1.png"/></p>
</li>
<li><p>如提示<code>✅ 验证成功！</code>并显示出<code>今天的请求配额</code>，则代表配置无误，点击<code>保存</code>即可；<br/><img alt="保存配置" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/cf1-9-1.png"/></p>
</li>
<li><p>等待保存成功后自动刷新加载页面，即可看到<code>Workers/Pages 可用请求数统计</code>信息；<br/><img alt="可用请求数统计" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/cf1-0-1.png"/></p>
</li>
</ol>
<ul>
<li>Clash订阅呈现的效果如下：<br/><img alt="可用请求数统计" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/cf1-0-2.png"/></li>
</ul>
</details>
<hr/>
<h2>🎉 彩蛋：10w请求次数不够用？<strong>单面板</strong>管理<strong>多节点</strong>！</h2><ul>
<li><strong>无敌！</strong>且可以有效降低SNI域名阻断情况(就是批量测试会出现-1的情况)，就是这么简单！就是这么方便！！！</li>
</ul>
<blockquote>
<p><strong>2个账号</strong>部署即可实现<strong>20w请求数</strong>，<strong>同理3个就是30w</strong>，不够就自行续杯；</p>
</blockquote>
<ul>
<li>域名可以使用同一个域名绑定多个自定义域，如：<ul>
<li><code>edt2.fxxk.cloudns.org</code> 绑定 <strong>第一个 EDT2.0</strong> 作为 <strong>面板</strong></li>
<li><code>edt2-2.fxxk.cloudns.org</code> 绑定 <strong>第二个 EDT2.0</strong> 作为 <strong>节点</strong></li>
<li><code>edt2-3.fxxk.cloudns.org</code> 绑定 <strong>第三个 EDT2.0</strong> 作为 <strong>节点</strong></li>
<li>…</li>
</ul>
</li>
</ul>
<details>
<summary>「 🚀 点击展开 <b>部署EDT2.0节点 绑定EDT2.0面板</b> 图文教程 」</summary>
<ol>
<li><p>前往 <strong>Edgetunnel2.0 管理页面</strong>，复制保存 <code>⚙️ 详细配置信息</code> 内的 <code>UUID</code> 参数备用，例如：</p>
<ul>
<li><code>UUID</code>：<strong>8fc6a982-9862-4362-846f-a7039c5e2e47</strong><br/><img alt="复制UUID" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/m1-1-1.png"/></li>
</ul>
</li>
<li><p><strong>换号换号换号</strong>，用第二个CF账号部署第二个 <strong>Edgetunnel2.0 节点</strong>，依旧需要 <a href="https://github.com/cmliu/edgetunnel/archive/refs/heads/main.zip">edgetunnel-main.zip</a> 压缩包：<br/><img alt="创建Pages应用程序" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/1-2-0.png"/><br/><img alt="创建Pages应用程序" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/1-3-1.png"/><br/><img alt="创建Pages应用程序" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/m1-2-1.png"/><br/><img alt="上传项目压缩包" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/1-5-1.png"/><br/><img alt="部署Pages应用程序" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/1-6-1.png"/><br/><img alt="部署成功" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/m1-2-2.png"/></p>
</li>
<li><p>进入项目设置页面，点击 <code>设置</code> 选项卡，添加变量和机密：<br/><img alt="进入项目设置页面" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/2-1-1.png"/></p>
</li>
<li><p>点击 <code>+ 添加</code>，类型 <code>文本</code> 变量名称 <code>UUID</code> 变量，变量值为刚才复制出来备用的<strong>UUID</strong>后，点击<code>保存</code>；<br/><img alt="添加UUID变量" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/m1-4-1.png"/></p>
</li>
<li><p>点击右上角 <code>创建部署</code> ，重新上传项目压缩包 <code>edgetunnel-main.zip</code> ；<br/><img alt="重试部署" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/4-1-1.png"/></p>
</li>
<li><p>部署环境选择 <code>生产</code>，点击 <code>从计算机中选择</code> &gt; <code>上传压缩文件</code>，选择第一步下载的 <code>edgetunnel-main.zip</code> 压缩包，等待上传完成；<br/><img alt="重试部署上传压缩包" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/4-2-1.png"/></p>
</li>
<li><p>点击 <code>保存并部署</code>，等待部署完成；<br/><img alt="重试部署保存并部署" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/4-3-1.png"/><br/><img alt="重试部署等待完成" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/m1-7-1.png"/></p>
</li>
<li><p>进入 Pages 应用程序，点击 <code>自定义域</code> 选项卡，点击 <code>设置自定义域</code> ；<br/><img alt="设置自定义域" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/m1-8-1.png"/></p>
</li>
<li><p>添加自定义域，<strong>必须必须必须</strong>不和面板域名一样即可，例如 <strong>edt2-2.</strong>fxxk.cloudns.org<br/><img alt="添加自定义域" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/m1-9-1.png"/></p>
</li>
</ol>
<ul>
<li>后续步骤同上绑定CNAME记录，等待域名验证成功即可；<br/><img alt="等待提示绑定成功" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/m1-9-2.png"/></li>
</ul>
<ol start="10">
<li>点击修改 <code>⚙️ 详细配置信息</code> 内的 <code>HOST</code> 参数，加上你的 <strong>第二个EDT2 节点</strong> 的 <strong>HOST</strong>，例如 <code>edt2-2.fxxk.cloudns.org</code>，然后点击 <code>保存</code> 即可；<br/><img alt="修改HOST" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/m1-10-1.png"/><br/><img alt="修改HOST" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/m1-10-2.png"/><br/><img alt="修改HOST" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/m1-10-3.png"/></li>
</ol>
<ul>
<li>订阅呈现的效果如下：<br/><img alt="呈现效果" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel.wiki/master/assets/edt2/m0-1-1.png"/></li>
</ul>
</details>
<hr/>
<p>新人<a href="https://www.youtube.com/@CMLiussss">Youtuber</a>，需要您的支持，请务必帮我<strong>点赞</strong>、<strong>关注</strong>、<strong>打开小铃铛</strong>，<em><strong>十分感谢！！！</strong></em></p>

---

> **版权声明**  
> 作者：**CMLiussss（杨幂的脚）**  
> 原文：[https://blog.cmliussss.com/p/edt2/](https://blog.cmliussss.com/p/edt2/)  
> 许可协议：[Creative Commons 署名—非商业性使用—相同方式共享 4.0 国际（CC BY-NC-SA 4.0）](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hans)  
> 本 Wiki 页面为非商业转载；正文、图片、折叠结构及原有链接均尽可能按原文保留。
