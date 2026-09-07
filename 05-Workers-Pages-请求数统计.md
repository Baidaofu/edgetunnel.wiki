> [!IMPORTANT]
> 本页转载自 **CMLiussss（杨幂的脚）** 的《[🚀 Edgetunnel2.0 全新版本](https://blog.cmliussss.com/p/edt2/)》，依据 **[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hans)** 协议作非商业转载。

← [[🔔 设置 Telegram Bot 通知|04-Telegram-Bot-通知]] · [[📚 教程目录|Edgetunnel2.0-全新版本]] · [[🎉 彩蛋：单面板管理多节点|06-多节点管理]] →

---

<h2>📊 设置 <strong>Workers/Pages 可用请求数统计</strong></h2><p><img alt="可用请求数统计" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel/main/wiki-assets/edt2/cf1-0-1.png"/></p>
<details>
<summary>「 🚀 点击展开 <b>Workers/Pages 可用请求数统计</b> 图文教程 」</summary>
<ol>
<li><p>登录 Cloudflare，点击 <code>计算和 AI</code> &gt; <code>Workers 和 Pages</code> ，复制右下角<code>Account ID</code>备用；</p>
<ul>
<li>例如：<code>9b03a30c471a952197b8b8bb6f113456</code><br/><img alt="复制Account ID" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel/main/wiki-assets/edt2/cf1-1-1.png"/></li>
</ul>
</li>
<li><p>点击左侧<code>管理账户</code> &gt; <code>账户 API 令牌</code> &gt; <code>创建令牌</code>；<br/><img alt="创建API令牌" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel/main/wiki-assets/edt2/cf1-2-1.png"/></p>
</li>
<li><p><strong>API 令牌模板</strong>选择<code>阅读分析数据和日志</code>，点击<code>使用模板</code>；<br/><img alt="选择API令牌模板" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel/main/wiki-assets/edt2/cf1-3-1.png"/></p>
</li>
<li><p>区域资源选择<code>账户的所有区域</code>，再选择你的CF账户邮箱后，点击<code>继续以显示摘要</code>；<br/><img alt="选择区域资源" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel/main/wiki-assets/edt2/cf1-4-1.png"/></p>
</li>
<li><p>点击<code>创建令牌</code>；<br/><img alt="创建令牌" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel/main/wiki-assets/edt2/cf1-5-1.png"/></p>
</li>
<li><p>复制<code>API 令牌</code>备用</p>
<ul>
<li>例如：<code>UQjdE9xzvK4oq32IaYRX7Z1-123YQvl3qLNwLQxE</code><br/><img alt="复制API令牌" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel/main/wiki-assets/edt2/cf1-6-1.png"/></li>
</ul>
</li>
<li><p>返回 Edgetunnel2.0 管理页面，<code>🔔 消息通知设置</code> &gt; <code>Cloudflare Workers/Pages 可用请求数统计</code> &gt; <code>⚙️参数配置</code>；<br/><img alt="进入参数配置" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel/main/wiki-assets/edt2/cf1-7-1.png"/></p>
</li>
<li><p>填写<code>Account ID</code>和<code>API Token</code>参数，并点击<code>可用性验证</code>；<br/><img alt="进入参数配置" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel/main/wiki-assets/edt2/cf1-8-1.png"/></p>
</li>
<li><p>如提示<code>✅ 验证成功！</code>并显示出<code>今天的请求配额</code>，则代表配置无误，点击<code>保存</code>即可；<br/><img alt="保存配置" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel/main/wiki-assets/edt2/cf1-9-1.png"/></p>
</li>
<li><p>等待保存成功后自动刷新加载页面，即可看到<code>Workers/Pages 可用请求数统计</code>信息；<br/><img alt="可用请求数统计" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel/main/wiki-assets/edt2/cf1-0-1.png"/></p>
</li>
</ol>
<ul>
<li>Clash订阅呈现的效果如下：<br/><img alt="可用请求数统计" src="https://raw.githubusercontent.com/Baidaofu/edgetunnel/main/wiki-assets/edt2/cf1-0-2.png"/></li>
</ul>
</details>
<hr/>

---

← [[🔔 设置 Telegram Bot 通知|04-Telegram-Bot-通知]] · [[📚 教程目录|Edgetunnel2.0-全新版本]] · [[🎉 彩蛋：单面板管理多节点|06-多节点管理]] →

---

> **版权声明**  
> 作者：**CMLiussss（杨幂的脚）**  
> 原文：[https://blog.cmliussss.com/p/edt2/](https://blog.cmliussss.com/p/edt2/)  
> 许可协议：[Creative Commons 署名—非商业性使用—相同方式共享 4.0 国际（CC BY-NC-SA 4.0）](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hans)  
> 本 Wiki 页面为非商业转载；正文、图片、折叠结构及原有链接均尽可能按原文保留。
