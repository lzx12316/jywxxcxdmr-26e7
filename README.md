# 基于微信小程序的美容院管理系统

> 🎓 **计算机毕业设计 · 基于微信小程序的美容院管理系统**
>
> 本仓库只放**项目介绍 + 运行截图**（截图是站点带水印的原图，存在仓库 `images/` 里）。
>
> 👉 **完整可运行源码 / 数据库脚本 / 部署文档：[点我获取](https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E7%BE%8E%E5%AE%B9%E9%99%A2%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F?utm_source=github)**
>
> 💬 咨询微信：**ir9372**　|　🌐 更多项目：[极客代码 geekcode.top](https://geekcode.top/?utm_source=github)
>
> 📌 项目详情页：<https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E7%BE%8E%E5%AE%B9%E9%99%A2%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F?utm_source=github>


<table><td width="230" align="center"><a href="https://geekcode.top/?utm_source=github"><img src="images/35.jpg" alt="微信名片" width="220"></a><br><b>扫码加微信 ir9372</b></td><td valign="middle">📦 源码 = 项目介绍 + 全部运行截图 + 数据库 + 部署文档<br>👉 点上方任意截图，直接跳到 <b>极客代码 geekcode.top</b> 详情页</td></table>

---

<h1>基于微信小程序的美容院管理系统</h1>
<h2>项目概述</h2>
<p>本项目旨在构建一个基于微信小程序的美容院管理系统，解决传统美容院在客户预约、服务管理及订单处理上的效率低下问题。系统采用前后端分离架构，后端基于 Spring Boot 框架，前端包含微信小程序用户端及 Vue 管理后台。核心功能涵盖产品服务展示、在线预约、购物车下单、订单管理及公告发布等。适用人群包括美容院经营者（管理员）和到店消费或线上选购产品的顾客（普通用户）。通过数字化手段实现业务流程闭环，提升门店运营效率与用户体验。</p>
<h2>技术架构</h2>
<p>系统采用典型的 B/S 架构，分为小程序端、Web 管理端和后端服务层。</p>
<p><strong>1. 后端技术栈</strong></p>
<ul>
<li><strong>核心框架</strong>：Spring Boot，提供快速开发能力，集成 Spring Core, Context, Web, MVC, AOP, JDBC 等模块。</li>
<li><strong>持久层</strong>：MyBatis-Plus，简化 CRUD 操作，提高数据库交互效率。</li>
<li><strong>连接池</strong>：Druid，用于高性能数据库连接管理及监控。</li>
<li><strong>测试框架</strong>：JUnit，确保代码逻辑的正确性。</li>
</ul>
<p><strong>2. 前端技术栈</strong></p>
<ul>
<li><strong>用户端</strong>：微信小程序原生框架，提供轻量级、无需安装的用户体验。</li>
<li><strong>管理端</strong>：Vue.js 框架，结合路由管理实现后台页面的动态加载与权限控制。</li>
</ul>
<p><strong>3. 通信机制</strong>
前后端通过 RESTful API 进行数据交互，使用 JSON 格式传输数据，保证接口的一致性与可扩展性。</p>
<p><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E7%BE%8E%E5%AE%B9%E9%99%A2%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/01.jpg" alt="架构图"></a></p>
<h2>功能模块</h2>
<p>根据源码中的 Controller 列表及路由配置，系统主要功能模块如下：</p>
<h3>1. 小程序用户端功能</h3>
<ul>
<li><strong>首页与资讯</strong>：展示美容院公告信息 (<code>News</code>)，引导用户浏览。</li>
<li><strong>产品服务</strong>：</li>
<li>浏览产品信息列表 (<code>Chanpinxinxi</code>) 及详情。</li>
<li>查看产品分类 (<code>Chanpinfenlei</code>) 及服务类型 (<code>Fuwuleixing</code>)。</li>
<li>浏览产品服务 (<code>Chanpinfuwu</code>) 详情。</li>
<li><strong>交易流程</strong>：</li>
<li>加入购物车 (<code>Cart</code>)。</li>
<li>确认订单并提交 (<code>Orders</code>)。</li>
<li>账户充值支付 (<code>PayConfirm</code>)。</li>
<li><strong>个人中心</strong>：</li>
<li>用户注册、登录及忘记密码 (<code>Yonghu</code>)。</li>
<li>个人信息维护。</li>
<li>收货地址管理 (<code>Address</code>)，支持新增、编辑、删除及设为默认。</li>
<li>我的订单查询，包含订单状态跟踪及物流信息查看 (<code>Logistics</code>)。</li>
<li>预约信息管理 (<code>Yuyuexinxi</code>)，查看预约列表及详情。</li>
<li>产品评论互动 (<code>Discusschanpinxinxi</code>)。</li>
</ul>
<h3>2. Web 管理后台功能</h3>
<ul>
<li><strong>基础信息管理</strong>：</li>
<li>用户管理：查看注册用户信息 (<code>/yonghu</code>)。</li>
<li>配置管理：系统参数配置 (<code>/config</code>)。</li>
<li><strong>业务内容管理</strong>：</li>
<li>公告管理：发布、编辑、删除新闻公告 (<code>/news</code>)。</li>
<li>产品分类管理：维护分类树结构 (<code>/chanpinfenlei</code>)。</li>
<li>服务类型管理：定义美容服务项目类别 (<code>/fuwuleixing</code>)。</li>
<li>产品信息管理：上架、下架美容产品，管理库存与详情 (<code>/chanpinxinxi</code>)。</li>
<li>产品服务管理：管理服务类项目的详细信息 (<code>/chanpinfuwu</code>)。</li>
<li>评论管理：审核与管理用户对产品的评论 (<code>/discusschanpinxinxi</code>)。</li>
<li><strong>订单与预约管理</strong>：</li>
<li>订单管理：查看所有订单状态，处理发货或退款 (<code>/orders/:status</code>)。</li>
<li>预约管理：查看并处理用户的到店预约请求 (<code>/yuyuexinxi</code>)。</li>
</ul>
<h2>用户角色与权限</h2>
<p>系统主要包含两种角色，权限划分明确：</p>
<h3>1. 管理员 (Admin)</h3>
<ul>
<li><strong>访问入口</strong>：Web 浏览器访问后台管理页面。</li>
<li><strong>权限范围</strong>：拥有最高权限，可对系统所有数据进行增删改查操作。具体包括管理用户账号、发布公告、维护产品与服务信息、审核评论、处理订单状态以及管理预约信息。</li>
<li><strong>认证方式</strong>：通过后台登录页 (<code>admin/login</code>) 进行身份验证。</li>
</ul>
<h3>2. 普通用户 (User)</h3>
<ul>
<li><strong>访问入口</strong>：微信小程序。</li>
<li><strong>权限范围</strong>：仅能访问个人相关数据及公开的商业信息。</li>
<li><strong>浏览权限</strong>：查看公告、产品、服务及分类信息。</li>
<li><strong>操作权限</strong>：注册/登录、修改个人信息、管理收货地址、添加商品至购物车、提交订单、进行账户充值、发起产品评论、创建预约记录。</li>
<li><strong>数据隔离</strong>：只能查看和操作属于自己的订单、预约和地址信息。</li>
</ul>
<h2>项目特色与创新点</h2>
<ol>
<li><strong>多端协同生态</strong>：实现了“小程序 C 端 + Vue B 端”的完整闭环。C 端利用微信生态的高渗透率降低获客成本，B 端提供强大的后台管理能力，两者数据实时同步。</li>
<li><strong>精细化业务场景覆盖</strong>：针对美容院行业特性，设计了“产品购买”与“服务预约”双轨制业务流。既支持实物产品的电商化销售（含购物车、物流），又支持虚拟服务的线下履约（含预约信息管理），满足多元化消费需求。</li>
<li><strong>高可维护性架构</strong>：后端采用 MyBatis-Plus 简化数据层代码，配合 Druid 连接池保障高并发下的稳定性；前端模块化设计使得功能扩展（如新增评论模块 <code>Discusschanpinxinxi</code>）更加便捷。</li>
<li><strong>完整的用户生命周期管理</strong>：从注册登录、浏览决策、下单支付、地址管理到售后评价、再次预约，覆盖了用户全流程行为轨迹，有助于提升用户粘性和复购率。</li>
</ol>
<h2>部署环境</h2>
<p>为确保系统正常运行，需准备以下软硬件环境：</p>
<ol>
<li><strong>操作系统</strong>：Windows 10/11 或 Linux (CentOS 7+)。</li>
<li><strong>Java 运行环境</strong>：JDK 1.8 或以上版本。</li>
<li><strong>数据库</strong>：MySQL 5.7 或 MySQL 8.0。</li>
<li><strong>构建工具</strong>：Maven 3.6+（用于后端依赖管理与打包）。</li>
<li><strong>Node.js 环境</strong>：Node.js 14+ 及 npm/yarn（用于前端 Vue 项目编译）。</li>
<li><strong>开发/调试工具</strong>：</li>
</ol>
<ul>
<li>IntelliJ IDEA 或 Eclipse（后端开发）。</li>
<li>Visual Studio Code（前端开发）。</li>
<li>微信开发者工具（小程序调试与预览）。</li>
</ul>
<ol start="7">
<li><strong>服务器</strong>：若需公网访问，需配置 Nginx 反向代理及 SSL 证书（微信小程序强制要求 HTTPS）。</li>
</ol>
<h2>五、技术特性</h2>
<ul>
<li>前后端集成部署，前端资源打包至后端 static 目录</li>
<li>使用 MyBatis-Plus 简化数据访问层开发</li>
</ul>
<h2>六、功能模块截图</h2>
<h3>前台用户端</h3>
<h4>前台首页框架</h4>
<p><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E7%BE%8E%E5%AE%B9%E9%99%A2%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/02.jpg" alt="前台首页框架"></a></p>
<h3>微信小程序用户端</h3>
<div>
<figure><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E7%BE%8E%E5%AE%B9%E9%99%A2%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/03.jpg" alt="小程序-产品服务"></a><figcaption>小程序-产品服务</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E7%BE%8E%E5%AE%B9%E9%99%A2%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/04.jpg" alt="小程序-产品服务详情"></a><figcaption>小程序-产品服务详情</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E7%BE%8E%E5%AE%B9%E9%99%A2%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/05.jpg" alt="小程序-产品信息列表"></a><figcaption>小程序-产品信息列表</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E7%BE%8E%E5%AE%B9%E9%99%A2%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/06.jpg" alt="小程序-产品信息详情"></a><figcaption>小程序-产品信息详情</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E7%BE%8E%E5%AE%B9%E9%99%A2%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/07.jpg" alt="小程序-登录"></a><figcaption>小程序-登录</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E7%BE%8E%E5%AE%B9%E9%99%A2%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/08.jpg" alt="小程序-个人信息"></a><figcaption>小程序-个人信息</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E7%BE%8E%E5%AE%B9%E9%99%A2%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/09.jpg" alt="小程序-公告信息"></a><figcaption>小程序-公告信息</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E7%BE%8E%E5%AE%B9%E9%99%A2%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/10.jpg" alt="小程序-购物车"></a><figcaption>小程序-购物车</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E7%BE%8E%E5%AE%B9%E9%99%A2%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/11.jpg" alt="小程序-确认订单"></a><figcaption>小程序-确认订单</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E7%BE%8E%E5%AE%B9%E9%99%A2%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/12.jpg" alt="小程序-收货地址"></a><figcaption>小程序-收货地址</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E7%BE%8E%E5%AE%B9%E9%99%A2%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/13.jpg" alt="小程序-收货地址详情"></a><figcaption>小程序-收货地址详情</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E7%BE%8E%E5%AE%B9%E9%99%A2%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/14.jpg" alt="小程序-首页"></a><figcaption>小程序-首页</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E7%BE%8E%E5%AE%B9%E9%99%A2%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/15.jpg" alt="小程序-忘记密码"></a><figcaption>小程序-忘记密码</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E7%BE%8E%E5%AE%B9%E9%99%A2%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/16.jpg" alt="小程序-我的"></a><figcaption>小程序-我的</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E7%BE%8E%E5%AE%B9%E9%99%A2%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/17.jpg" alt="小程序-我的订单"></a><figcaption>小程序-我的订单</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E7%BE%8E%E5%AE%B9%E9%99%A2%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/18.jpg" alt="小程序-我的订单logistics"></a><figcaption>小程序-我的订单logistics</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E7%BE%8E%E5%AE%B9%E9%99%A2%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/19.jpg" alt="小程序-预约信息列表"></a><figcaption>小程序-预约信息列表</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E7%BE%8E%E5%AE%B9%E9%99%A2%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/20.jpg" alt="小程序-预约信息详情"></a><figcaption>小程序-预约信息详情</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E7%BE%8E%E5%AE%B9%E9%99%A2%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/21.jpg" alt="小程序-账户充值payconfirm"></a><figcaption>小程序-账户充值payconfirm</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E7%BE%8E%E5%AE%B9%E9%99%A2%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/22.jpg" alt="小程序-注册"></a><figcaption>小程序-注册</figcaption></figure>
</div>
<h3>微信小程序管理端</h3>
<div>
<figure><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E7%BE%8E%E5%AE%B9%E9%99%A2%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/23.jpg" alt="小程序-管理端-产品分类列表"></a><figcaption>小程序-管理端-产品分类列表</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E7%BE%8E%E5%AE%B9%E9%99%A2%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/24.jpg" alt="小程序-管理端-服务类型列表"></a><figcaption>小程序-管理端-服务类型列表</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E7%BE%8E%E5%AE%B9%E9%99%A2%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/25.jpg" alt="小程序-管理端-用户列表"></a><figcaption>小程序-管理端-用户列表</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E7%BE%8E%E5%AE%B9%E9%99%A2%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/26.jpg" alt="小程序-管理端-用户详情"></a><figcaption>小程序-管理端-用户详情</figcaption></figure>
</div>
<h3>后台管理端</h3>
<h4>后台-产品分类</h4>
<p><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E7%BE%8E%E5%AE%B9%E9%99%A2%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/27.jpg" alt="后台-产品分类"></a></p>
<h4>后台-产品信息</h4>
<p><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E7%BE%8E%E5%AE%B9%E9%99%A2%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/28.jpg" alt="后台-产品信息"></a></p>
<h4>后台-产品信息评论</h4>
<p><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E7%BE%8E%E5%AE%B9%E9%99%A2%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/29.jpg" alt="后台-产品信息评论"></a></p>
<h4>后台-登录页</h4>
<p><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E7%BE%8E%E5%AE%B9%E9%99%A2%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/30.jpg" alt="后台-登录页"></a></p>
<h4>后台-订单</h4>
<p><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E7%BE%8E%E5%AE%B9%E9%99%A2%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/31.jpg" alt="后台-订单"></a></p>
<h4>后台-公告信息</h4>
<p><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E7%BE%8E%E5%AE%B9%E9%99%A2%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/32.jpg" alt="后台-公告信息"></a></p>
<h4>后台首页</h4>
<p><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E7%BE%8E%E5%AE%B9%E9%99%A2%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/33.jpg" alt="后台首页"></a></p>
<h4>后台-用户</h4>
<p><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E7%BE%8E%E5%AE%B9%E9%99%A2%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/34.jpg" alt="后台-用户"></a></p>

---

## 获取完整源码

| 项目 | 说明 |
| --- | --- |
| 项目名 | 基于微信小程序的美容院管理系统 |
| 运行截图 | 本文 34 张（站点带水印原图，仓库 `images/` 目录） |
| 完整源码 | [https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E7%BE%8E%E5%AE%B9%E9%99%A2%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F?utm_source=github](https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E7%BE%8E%E5%AE%B9%E9%99%A2%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F?utm_source=github) |
| 咨询微信 | **ir9372**（备注：jingpin-yuanma） |
| 更多项目 | [极客代码 geekcode.top](https://geekcode.top/?utm_source=github) |

> 需要源码、部署、改配置、跑不起来等问题，加微信 ir9372 沟通，说明项目名即可。
