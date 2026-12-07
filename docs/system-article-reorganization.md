# 系统网络与安全文章调整记录

日期：2026-12-07。按确认的blog-doc方案，将29篇整理为16篇。保留原代码、图示、日志与案例证据；文件和正文标题编号连续，参考合并去重后置于文末，不设关联阅读。

## 当前文章与字数

沿用README统计口径：代码计入，图片文字不计入。预计值为方案阶段估算，实际值以整理后正文计算。

| 子目录 | 文章 | 预计字数 | 实际字数 |
| --- | --- | ---: | ---: |
| 1.Linux | [Linux进程与资源排查：线程、CPU负载与OOM](<../blog/4.系统网络与安全/1.Linux/1.Linux进程与资源排查：线程、CPU负载与OOM.md>) | 2,700 | 2,872 |
| 1.Linux | [Debian包管理与仓库签名验证](<../blog/4.系统网络与安全/1.Linux/2.Debian包管理与仓库签名验证.md>) | 1,150 | 1,214 |
| 1.Linux | [Bash脚本：参数、文本处理与错误判断](<../blog/4.系统网络与安全/1.Linux/3.Bash脚本：参数、文本处理与错误判断.md>) | 500 | 549 |
| 1.Linux | [日志截断后大小恢复：RandomAccessFile案例](<../blog/4.系统网络与安全/1.Linux/4.日志截断后大小恢复：RandomAccessFile案例.md>) | 950 | 992 |
| 2.HTTP与网络 | [网络流量方向与四层、七层负载均衡](<../blog/4.系统网络与安全/2.HTTP与网络/1.网络流量方向与四层、七层负载均衡.md>) | 600 | 687 |
| 2.HTTP与网络 | [从域名到资源：DNS、URI与HTTP重定向](<../blog/4.系统网络与安全/2.HTTP与网络/2.从域名到资源：DNS、URI与HTTP重定向.md>) | 1,300 | 1,253 |
| 2.HTTP与网络 | [HTTP请求体：长度、表单编码与文件上传](<../blog/4.系统网络与安全/2.HTTP与网络/3.HTTP请求体：长度、表单编码与文件上传.md>) | 1,200 | 1,191 |
| 3.Nginx | [Nginx进程模型与事件驱动架构：译文](<../blog/4.系统网络与安全/3.Nginx/1.Nginx进程模型与事件驱动架构：译文.md>) | 3,450 | 3,578 |
| 3.Nginx | [Nginx虚拟主机路由：Host复制导致404](<../blog/4.系统网络与安全/3.Nginx/2.Nginx虚拟主机路由：Host复制导致404.md>) | 850 | 911 |
| 4.文件传输 | [SFTP、FTPS与HTTPS：协议与客户端选择](<../blog/4.系统网络与安全/4.文件传输/1.SFTP、FTPS与HTTPS：协议与客户端选择.md>) | 450 | 502 |
| 4.文件传输 | [SFTP连接异常排查：超时与连接重置](<../blog/4.系统网络与安全/4.文件传输/2.SFTP连接异常排查：超时与连接重置.md>) | 1,200 | 1,175 |
| 5.加密与认证 | [SSH密钥：公钥推导与私钥格式兼容](<../blog/4.系统网络与安全/5.加密与认证/1.SSH密钥：公钥推导与私钥格式兼容.md>) | 1,200 | 1,210 |
| 5.加密与认证 | [RSA加密与随机填充](<../blog/4.系统网络与安全/5.加密与认证/2.RSA加密与随机填充.md>) | 450 | 496 |
| 5.加密与认证 | [Java证书信任：证书链、cacerts与PKIX排查](<../blog/4.系统网络与安全/5.加密与认证/3.Java证书信任：证书链、cacerts与PKIX排查.md>) | 1,900 | 2,022 |
| 6.Web安全 | [浏览器同源与身份状态：Cookie、Session、Token与跨域](<../blog/4.系统网络与安全/6.Web安全/1.浏览器同源与身份状态：Cookie、Session、Token与跨域.md>) | 1,350 | 1,355 |
| 6.Web安全 | [CSRF与XSS：攻击机制与防护边界](<../blog/4.系统网络与安全/6.Web安全/2.CSRF与XSS：攻击机制与防护边界.md>) | 1,000 | 999 |

整理后合计：21,006字。短文是否合并依据主题、代码与图解判断；RSA填充、Bash、协议对比分别保留独立文章。

## 原文章去向

| 原文章 | 当前文章/章节 |
| --- | --- |
| 1.Linux/1.CPU使用率和负载.md | [1.Linux进程与资源排查：线程、CPU负载与OOM](<../blog/4.系统网络与安全/1.Linux/1.Linux进程与资源排查：线程、CPU负载与OOM.md#cpu-and-load>) |
| 1.Linux/11.echo无法清空日志.md | [4.日志截断后大小恢复：RandomAccessFile案例](<../blog/4.系统网络与安全/1.Linux/4.日志截断后大小恢复：RandomAccessFile案例.md#log-truncation>) |
| 1.Linux/2.Debian包管理.md | [2.Debian包管理与仓库签名验证](<../blog/4.系统网络与安全/1.Linux/2.Debian包管理与仓库签名验证.md#debian-packages>) |
| 1.Linux/4.User_vs_Kernel.md | [1.Linux进程与资源排查：线程、CPU负载与OOM](<../blog/4.系统网络与安全/1.Linux/1.Linux进程与资源排查：线程、CPU负载与OOM.md#threads-and-modes>) |
| 1.Linux/6.OOM_Killer.md | [1.Linux进程与资源排查：线程、CPU负载与OOM](<../blog/4.系统网络与安全/1.Linux/1.Linux进程与资源排查：线程、CPU负载与OOM.md#oom-killer>) |
| 1.Linux/7.进程运行信息.md | [1.Linux进程与资源排查：线程、CPU负载与OOM](<../blog/4.系统网络与安全/1.Linux/1.Linux进程与资源排查：线程、CPU负载与OOM.md#process-information>) |
| 1.Linux/8.shell脚本编写.md | [3.Bash脚本：参数、文本处理与错误判断](<../blog/4.系统网络与安全/1.Linux/3.Bash脚本：参数、文本处理与错误判断.md#bash-scripting>) |
| 2.HTTP与网络/1.对Http响应码“302”的误判.md | [2.从域名到资源：DNS、URI与HTTP重定向](<../blog/4.系统网络与安全/2.HTTP与网络/2.从域名到资源：DNS、URI与HTTP重定向.md#redirect-case>) |
| 2.HTTP与网络/1.网络上行和下行.md | [1.网络流量方向与四层、七层负载均衡](<../blog/4.系统网络与安全/2.HTTP与网络/1.网络流量方向与四层、七层负载均衡.md#traffic-directions>) |
| 2.HTTP与网络/13.Http上传文件的Content-Type格式.md | [3.HTTP请求体：长度、表单编码与文件上传](<../blog/4.系统网络与安全/2.HTTP与网络/3.HTTP请求体：长度、表单编码与文件上传.md#multipart-case>) |
| 2.HTTP与网络/2.负载均衡4层和7层区别.md | [1.网络流量方向与四层、七层负载均衡](<../blog/4.系统网络与安全/2.HTTP与网络/1.网络流量方向与四层、七层负载均衡.md#load-balancing>) |
| 2.HTTP与网络/4.签名验证异常.md | [3.HTTP请求体：长度、表单编码与文件上传](<../blog/4.系统网络与安全/2.HTTP与网络/3.HTTP请求体：长度、表单编码与文件上传.md#form-encoding-case>) |
| 2.HTTP与网络/5.DNS和URL重定向.md | [2.从域名到资源：DNS、URI与HTTP重定向](<../blog/4.系统网络与安全/2.HTTP与网络/2.从域名到资源：DNS、URI与HTTP重定向.md#dns-and-redirect>) |
| 2.HTTP与网络/6.URI格式.md | [2.从域名到资源：DNS、URI与HTTP重定向](<../blog/4.系统网络与安全/2.HTTP与网络/2.从域名到资源：DNS、URI与HTTP重定向.md#uri-format>) |
| 2.HTTP与网络/7.Http_trailing_slashes.md | [2.从域名到资源：DNS、URI与HTTP重定向](<../blog/4.系统网络与安全/2.HTTP与网络/2.从域名到资源：DNS、URI与HTTP重定向.md#trailing-slash>) |
| 2.HTTP与网络/8.Http_Content-Length.md | [3.HTTP请求体：长度、表单编码与文件上传](<../blog/4.系统网络与安全/2.HTTP与网络/3.HTTP请求体：长度、表单编码与文件上传.md#content-length>) |
| 3.Nginx/1.Nginx架构翻译.md | [1.Nginx进程模型与事件驱动架构：译文](<../blog/4.系统网络与安全/3.Nginx/1.Nginx进程模型与事件驱动架构：译文.md#nginx-architecture>) |
| 3.Nginx/14.nginx反向代理自调用时小心Header里的host.md | [2.Nginx虚拟主机路由：Host复制导致404](<../blog/4.系统网络与安全/3.Nginx/2.Nginx虚拟主机路由：Host复制导致404.md#nginx-host-case>) |
| 4.文件传输/6.用tcpdump、wireShark分析sftp连接时readtimeout.md | [2.SFTP连接异常排查：超时与连接重置](<../blog/4.系统网络与安全/4.文件传输/2.SFTP连接异常排查：超时与连接重置.md#sftp-timeout>) |
| 4.文件传输/8.STFP报错Connection_reset.md | [2.SFTP连接异常排查：超时与连接重置](<../blog/4.系统网络与安全/4.文件传输/2.SFTP连接异常排查：超时与连接重置.md#sftp-reset>) |
| 5.加密与认证/12.CA认证的证书为什么还需要手动导入？.md | [3.Java证书信任：证书链、cacerts与PKIX排查](<../blog/4.系统网络与安全/5.加密与认证/3.Java证书信任：证书链、cacerts与PKIX排查.md#certificate-chain-case>) |
| 5.加密与认证/14.SFTP和FTPS，HTTPS.md | [1.SFTP、FTPS与HTTPS：协议与客户端选择](<../blog/4.系统网络与安全/4.文件传输/1.SFTP、FTPS与HTTPS：协议与客户端选择.md#transfer-protocols>) |
| 5.加密与认证/3.非对称密码的私钥包含了公钥信息.md | [1.SSH密钥：公钥推导与私钥格式兼容](<../blog/4.系统网络与安全/5.加密与认证/1.SSH密钥：公钥推导与私钥格式兼容.md#public-key-derivation>) |
| 5.加密与认证/4.RSA与Padding模式.md | [2.RSA加密与随机填充](<../blog/4.系统网络与安全/5.加密与认证/2.RSA加密与随机填充.md#rsa-padding>) |
| 5.加密与认证/5.ssh-keygen生成PEM格式密钥.md | [1.SSH密钥：公钥推导与私钥格式兼容](<../blog/4.系统网络与安全/5.加密与认证/1.SSH密钥：公钥推导与私钥格式兼容.md#private-key-format>) |
| 5.加密与认证/6.cacert证书查看和导入.md | [3.Java证书信任：证书链、cacerts与PKIX排查](<../blog/4.系统网络与安全/5.加密与认证/3.Java证书信任：证书链、cacerts与PKIX排查.md#certificate-tools>) |
| 6.Web安全/1.XSRF和XSS.md | [2.CSRF与XSS：攻击机制与防护边界](<../blog/4.系统网络与安全/6.Web安全/2.CSRF与XSS：攻击机制与防护边界.md#csrf-and-xss>) |
| 6.Web安全/2.浏览器跨域.md | [1.浏览器同源与身份状态：Cookie、Session、Token与跨域](<../blog/4.系统网络与安全/6.Web安全/1.浏览器同源与身份状态：Cookie、Session、Token与跨域.md#same-origin-and-cors>) |
| 6.Web安全/3.session_cookie_token.md | [1.浏览器同源与身份状态：Cookie、Session、Token与跨域](<../blog/4.系统网络与安全/6.Web安全/1.浏览器同源与身份状态：Cookie、Session、Token与跨域.md#identity-state>) |

## 内容校正与证据边界

- 区分线程映射、用户态与内核态；CPU使用率不等于平均负载，原活跃任务公式保留为概念示意。
- 校正OOM触发、评分与内核日志说明，dmsg改为dmesg。进程环境说明补充NUL分隔与读取边界。
- APT签名主要验证仓库元数据，apt-key与旧密钥输出保留历史背景。
- Bash逐行读取使用IFS=和带引号输出；保存上一命令退出码后检查非0失败。
- 日志截断案例补充文件偏移、稀疏区域与逻辑大小和磁盘块占用的区别。
- 四层LB不限定为NAT，七层选择依据需求；URI authority不等于认证组件，尾部斜杠不等于真实目录。
- 表单中的加号编码与通用URI编码分开解释，Content-Length按字节和HTTP消息定界理解。
- Nginx架构译文保留背景，校正缓存元数据、Worker线程和重载说明；Host案例区分虚拟主机选择与上游转发。
- 区分SSH与TLS、SFTP与FTP/FTPS客户端；FIN是结束发送方向，RST按原抓包观测说明。
- SFTP连接重置原文未记录最终根因，保留为排查笔记，不混入超时案例的修复结论。
- 旧JSch密钥解析保留版本背景，RSA随机性限定到填充方案，保留历史RFC块格式。
- Java证书链案例保留服务端补齐证书链后的验证，浏览器补链来自缓存或AIA是可能性，OU不是下载地址。
- 校正Cookie作用域、Token含义、同源与CORS边界，补充CSRF与XSS防护；保留原示例与图片。
