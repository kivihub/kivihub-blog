# 研发工具文章调整记录

日期：2026-12-07。按确认的blog-doc方案，将45篇整理为25篇。Git综合文章按章节分配，Maven短文按主题合并；开发环境和案例保留各自背景。文件和正文标题连续编号，参考合并去重后置于文末，不设关联阅读。

## 当前文章与字数

沿用README统计口径，代码计入、图片文字不计入。预计为方案阶段估算，实际以整理后正文计算。

| 子目录 | 文章 | 预计字数 | 实际字数 |
| --- | --- | ---: | ---: |
| 1.Git | [版本控制与Git快照模型](<../blog/6.研发工具/1.Git/1.版本控制与Git快照模型.md>) | 2,300 | 1,840 |
| 1.Git | [Git配置与远程协作：忽略规则、认证与refspec](<../blog/6.研发工具/1.Git/2.Git配置与远程协作：忽略规则、认证与refspec.md>) | 2,450 | 2,488 |
| 1.Git | [Git日常提交与差异查看](<../blog/6.研发工具/1.Git/3.Git日常提交与差异查看.md>) | 2,600 | 2,633 |
| 1.Git | [Git暂存区与仓库结构：index和底层命令](<../blog/6.研发工具/1.Git/4.Git暂存区与仓库结构：index和底层命令.md>) | 2,950 | 3,095 |
| 1.Git | [Git对象与引用：内容寻址、提交图和标签](<../blog/6.研发工具/1.Git/5.Git对象与引用：内容寻址、提交图和标签.md>) | 2,500 | 2,742 |
| 1.Git | [Git分支整合：merge、rebase与cherry-pick](<../blog/6.研发工具/1.Git/6.Git分支整合：merge、rebase与cherry-pick.md>) | 4,200 | 4,343 |
| 1.Git | [Git撤销与历史恢复：reset、revert和reflog](<../blog/6.研发工具/1.Git/7.Git撤销与历史恢复：reset、revert和reflog.md>) | 3,700 | 3,927 |
| 1.Git | [Git工作区组织：stash、稀疏检出与子模块](<../blog/6.研发工具/1.Git/8.Git工作区组织：stash、稀疏检出与子模块.md>) | 1,000 | 1,222 |
| 1.Git | [Git工作流与提交规范](<../blog/6.研发工具/1.Git/9.Git工作流与提交规范.md>) | 1,800 | 1,256 |
| 1.Git | [Git历史排查与仓库维护](<../blog/6.研发工具/1.Git/10.Git历史排查与仓库维护.md>) | 1,100 | 990 |
| 1.Git | [Git仓库迁移与手动整合](<../blog/6.研发工具/1.Git/11.Git仓库迁移与手动整合.md>) | 1,100 | 1,182 |
| 2.Maven | [Maven仓库：下载、更新与发布](<../blog/6.研发工具/2.Maven/1.Maven仓库：下载、更新与发布.md>) | 2,000 | 2,059 |
| 2.Maven | [Maven依赖管理：版本调停与缺失依赖排查](<../blog/6.研发工具/2.Maven/2.Maven依赖管理：版本调停与缺失依赖排查.md>) | 1,250 | 1,256 |
| 2.Maven | [EffectivePOM与依赖解析：继承、属性和Resolver](<../blog/6.研发工具/2.Maven/3.EffectivePOM与依赖解析：继承、属性和Resolver.md>) | 3,300 | 3,145 |
| 2.Maven | [Maven执行流程：源码模块、生命周期与Mojo](<../blog/6.研发工具/2.Maven/4.Maven执行流程：源码模块、生命周期与Mojo.md>) | 2,450 | 2,478 |
| 2.Maven | [Maven构件打包：classifier、Assembly与SNAPSHOT命名](<../blog/6.研发工具/2.Maven/5.Maven构件打包：classifier、Assembly与SNAPSHOT命名.md>) | 2,050 | 2,177 |
| 2.Maven | [Maven构建操作：命令、并行与模块依赖图](<../blog/6.研发工具/2.Maven/6.Maven构建操作：命令、并行与模块依赖图.md>) | 1,250 | 1,258 |
| 3.开发环境 | [Ubuntu开发环境：软件、桌面与常见问题](<../blog/6.研发工具/3.开发环境/1.Ubuntu开发环境：软件、桌面与常见问题.md>) | 2,650 | 2,662 |
| 3.开发环境 | [macOS开发环境：终端、键盘与工具配置](<../blog/6.研发工具/3.开发环境/2.macOS开发环境：终端、键盘与工具配置.md>) | 1,150 | 1,177 |
| 3.开发环境 | [JetBrainsIDE：插件、项目配置与排查](<../blog/6.研发工具/3.开发环境/3.JetBrainsIDE：插件、项目配置与排查.md>) | 1,100 | 1,154 |
| 3.开发环境 | [Chrome使用：扩展、开发工具与脚本冲突](<../blog/6.研发工具/3.开发环境/4.Chrome使用：扩展、开发工具与脚本冲突.md>) | 550 | 586 |
| 3.开发环境 | [Vim编辑：导航、寄存器、窗口与撤销树](<../blog/6.研发工具/3.开发环境/5.Vim编辑：导航、寄存器、窗口与撤销树.md>) | 1,550 | 1,615 |
| 4.远程访问 | [SSH与代理访问：sshuttle、HTTP代理与FTP排查](<../blog/6.研发工具/4.远程访问/1.SSH与代理访问：sshuttle、HTTP代理与FTP排查.md>) | 1,250 | 1,345 |
| 4.远程访问 | [openfortivpn连接与配置](<../blog/6.研发工具/4.远程访问/2.openfortivpn连接与配置.md>) | 500 | 521 |
| 4.远程访问 | [Windows向Ubuntu共享网络：配置与故障恢复](<../blog/6.研发工具/4.远程访问/3.Windows向Ubuntu共享网络：配置与故障恢复.md>) | 900 | 904 |

整理后合计：48,055字。篇幅同时考虑代码与图示，不仅按字数决定合并。

## 原文章去向

综合文章列出各章节的去向，其他文章指向合并后的对应章节。

| 原文章 | 原章节 | 当前文章/章节 |
| --- | --- | --- |
| 1.Git/0.Git分享.md | 分享背景 | [1.版本控制与Git快照模型](<../blog/6.研发工具/1.Git/1.版本控制与Git快照模型.md#source-1-1>) |
| 1.Git/0.Git分享.md | VCS对比 | [1.版本控制与Git快照模型](<../blog/6.研发工具/1.Git/1.版本控制与Git快照模型.md#source-1-11>) |
| 1.Git/0.Git分享.md | Git的特性 | [1.版本控制与Git快照模型](<../blog/6.研发工具/1.Git/1.版本控制与Git快照模型.md#source-1-12>) |
| 1.Git/0.Git分享.md | Git目录结构 | [4.Git暂存区与仓库结构：index和底层命令](<../blog/6.研发工具/1.Git/4.Git暂存区与仓库结构：index和底层命令.md#source-1-13>) |
| 1.Git/0.Git分享.md | 工作区，暂存区和仓库的概念 | [4.Git暂存区与仓库结构：index和底层命令](<../blog/6.研发工具/1.Git/4.Git暂存区与仓库结构：index和底层命令.md#source-1-14>) |
| 1.Git/0.Git分享.md | 高级命令和低级命令 | [4.Git暂存区与仓库结构：index和底层命令](<../blog/6.研发工具/1.Git/4.Git暂存区与仓库结构：index和底层命令.md#source-1-15>) |
| 1.Git/0.Git分享.md | Git的四大对象：blob，tree，commit，tag | [5.Git对象与引用：内容寻址、提交图和标签](<../blog/6.研发工具/1.Git/5.Git对象与引用：内容寻址、提交图和标签.md#source-1-16>) |
| 1.Git/0.Git分享.md | 基于内容存储和Hash碰撞 | [5.Git对象与引用：内容寻址、提交图和标签](<../blog/6.研发工具/1.Git/5.Git对象与引用：内容寻址、提交图和标签.md#source-1-17>) |
| 1.Git/0.Git分享.md | 三路合并（**3-way merge**） | [6.Git分支整合：merge、rebase与cherry-pick](<../blog/6.研发工具/1.Git/6.Git分支整合：merge、rebase与cherry-pick.md#source-1-18>) |
| 1.Git/0.Git分享.md | Merge策略概览 | [6.Git分支整合：merge、rebase与cherry-pick](<../blog/6.研发工具/1.Git/6.Git分支整合：merge、rebase与cherry-pick.md#source-1-19>) |
| 1.Git/0.Git分享.md | Diff算法概览 | [6.Git分支整合：merge、rebase与cherry-pick](<../blog/6.研发工具/1.Git/6.Git分支整合：merge、rebase与cherry-pick.md#source-1-20>) |
| 1.Git/0.Git分享.md | 配置SSH登陆 | [2.Git配置与远程协作：忽略规则、认证与refspec](<../blog/6.研发工具/1.Git/2.Git配置与远程协作：忽略规则、认证与refspec.md#source-1-21>) |
| 1.Git/0.Git分享.md | 配置sparse checkout | [8.Git工作区组织：stash、稀疏检出与子模块](<../blog/6.研发工具/1.Git/8.Git工作区组织：stash、稀疏检出与子模块.md#source-1-22>) |
| 1.Git/0.Git分享.md | 常用命令及参数 | [3.Git日常提交与差异查看](<../blog/6.研发工具/1.Git/3.Git日常提交与差异查看.md#source-1-21>) |
| 1.Git/0.Git分享.md | 特殊符号 | [7.Git撤销与历史恢复：reset、revert和reflog](<../blog/6.研发工具/1.Git/7.Git撤销与历史恢复：reset、revert和reflog.md#source-1-22>) |
| 1.Git/0.Git分享.md | 使用场景 | [7.Git撤销与历史恢复：reset、revert和reflog](<../blog/6.研发工具/1.Git/7.Git撤销与历史恢复：reset、revert和reflog.md#source-1-23>) |
| 1.Git/0.Git分享.md | Git规范 | [9.Git工作流与提交规范](<../blog/6.研发工具/1.Git/9.Git工作流与提交规范.md#source-1-43>) |
| 1.Git/0.Git分享.md | Git工作流 | [9.Git工作流与提交规范](<../blog/6.研发工具/1.Git/9.Git工作流与提交规范.md#source-1-44>) |
| 1.Git/1.VCS简介.md | 三类版本控制系统 | [1.版本控制与Git快照模型](<../blog/6.研发工具/1.Git/1.版本控制与Git快照模型.md#source-2-1>) |
| 1.Git/1.VCS简介.md | Git基础 | [1.版本控制与Git快照模型](<../blog/6.研发工具/1.Git/1.版本控制与Git快照模型.md#source-2-2>) |
| 1.Git/1.VCS简介.md | Git操作清单 | [3.Git日常提交与差异查看](<../blog/6.研发工具/1.Git/3.Git日常提交与差异查看.md#source-2-3>) |
| 1.Git/1.VCS简介.md | 参考资料 | [1.版本控制与Git快照模型](<../blog/6.研发工具/1.Git/1.版本控制与Git快照模型.md#source-2-4>) |
| 1.Git/10.查看文件变更.md | 查看文件变更 | [10.Git历史排查与仓库维护](<../blog/6.研发工具/1.Git/10.Git历史排查与仓库维护.md#source-6-1>) |
| 1.Git/11.手动合并分支的技巧.md | 手动合并分支的技巧 | [11.Git仓库迁移与手动整合](<../blog/6.研发工具/1.Git/11.Git仓库迁移与手动整合.md#source-8-1>) |
| 1.Git/12.检出文件夹时注意事项.md | 检出文件夹时注意事项 | [7.Git撤销与历史恢复：reset、revert和reflog](<../blog/6.研发工具/1.Git/7.Git撤销与历史恢复：reset、revert和reflog.md#source-10-1>) |
| 1.Git/13.合并两个仓库.md | 合并两个仓库 | [11.Git仓库迁移与手动整合](<../blog/6.研发工具/1.Git/11.Git仓库迁移与手动整合.md#source-13-1>) |
| 1.Git/2.Git配置.md | Git配置 | [2.Git配置与远程协作：忽略规则、认证与refspec](<../blog/6.研发工具/1.Git/2.Git配置与远程协作：忽略规则、认证与refspec.md#source-21-1>) |
| 1.Git/3.Git内部原理.md | 前言 | [4.Git暂存区与仓库结构：index和底层命令](<../blog/6.研发工具/1.Git/4.Git暂存区与仓库结构：index和底层命令.md#source-25-1>) |
| 1.Git/3.Git内部原理.md | Git目录结构 | [4.Git暂存区与仓库结构：index和底层命令](<../blog/6.研发工具/1.Git/4.Git暂存区与仓库结构：index和底层命令.md#source-25-2>) |
| 1.Git/3.Git内部原理.md | Git命令 | [4.Git暂存区与仓库结构：index和底层命令](<../blog/6.研发工具/1.Git/4.Git暂存区与仓库结构：index和底层命令.md#source-25-3>) |
| 1.Git/3.Git内部原理.md | Git对象 | [5.Git对象与引用：内容寻址、提交图和标签](<../blog/6.研发工具/1.Git/5.Git对象与引用：内容寻址、提交图和标签.md#source-25-4>) |
| 1.Git/3.Git内部原理.md | 内容寻址 | [5.Git对象与引用：内容寻址、提交图和标签](<../blog/6.研发工具/1.Git/5.Git对象与引用：内容寻址、提交图和标签.md#source-25-5>) |
| 1.Git/3.Git内部原理.md | hash碰撞 | [5.Git对象与引用：内容寻址、提交图和标签](<../blog/6.研发工具/1.Git/5.Git对象与引用：内容寻址、提交图和标签.md#source-25-6>) |
| 1.Git/3.Git内部原理.md | Git版本机制 | [5.Git对象与引用：内容寻址、提交图和标签](<../blog/6.研发工具/1.Git/5.Git对象与引用：内容寻址、提交图和标签.md#source-25-7>) |
| 1.Git/3.Git内部原理.md | 引用规格（refspec） | [2.Git配置与远程协作：忽略规则、认证与refspec](<../blog/6.研发工具/1.Git/2.Git配置与远程协作：忽略规则、认证与refspec.md#source-25-8>) |
| 1.Git/3.Git内部原理.md | 垃圾回收 | [10.Git历史排查与仓库维护](<../blog/6.研发工具/1.Git/10.Git历史排查与仓库维护.md#source-25-9>) |
| 1.Git/3.Git内部原理.md | 参考资料 | [5.Git对象与引用：内容寻址、提交图和标签](<../blog/6.研发工具/1.Git/5.Git对象与引用：内容寻址、提交图和标签.md#source-25-10>) |
| 1.Git/4.Git标签和分支.md | 标签 | [5.Git对象与引用：内容寻址、提交图和标签](<../blog/6.研发工具/1.Git/5.Git对象与引用：内容寻址、提交图和标签.md#source-28-1>) |
| 1.Git/4.Git标签和分支.md | 分支 | [6.Git分支整合：merge、rebase与cherry-pick](<../blog/6.研发工具/1.Git/6.Git分支整合：merge、rebase与cherry-pick.md#source-28-2>) |
| 1.Git/4.Git标签和分支.md | 附注 | [6.Git分支整合：merge、rebase与cherry-pick](<../blog/6.研发工具/1.Git/6.Git分支整合：merge、rebase与cherry-pick.md#source-28-3>) |
| 1.Git/4.Git标签和分支.md | 参考资料 | [6.Git分支整合：merge、rebase与cherry-pick](<../blog/6.研发工具/1.Git/6.Git分支整合：merge、rebase与cherry-pick.md#source-28-4>) |
| 1.Git/5.Git基础操作之正常提交.md | Git基础操作之正常提交 | [3.Git日常提交与差异查看](<../blog/6.研发工具/1.Git/3.Git日常提交与差异查看.md#source-32-1>) |
| 1.Git/6.Git基础操作之撤销操作.md | 修改最后一次提交 | [7.Git撤销与历史恢复：reset、revert和reflog](<../blog/6.研发工具/1.Git/7.Git撤销与历史恢复：reset、revert和reflog.md#source-36-1>) |
| 1.Git/6.Git基础操作之撤销操作.md | reset、revert和checkout | [7.Git撤销与历史恢复：reset、revert和reflog](<../blog/6.研发工具/1.Git/7.Git撤销与历史恢复：reset、revert和reflog.md#source-36-2>) |
| 1.Git/6.Git基础操作之撤销操作.md | 提交树 | [7.Git撤销与历史恢复：reset、revert和reflog](<../blog/6.研发工具/1.Git/7.Git撤销与历史恢复：reset、revert和reflog.md#source-36-3>) |
| 1.Git/6.Git基础操作之撤销操作.md | 储藏和恢复 | [8.Git工作区组织：stash、稀疏检出与子模块](<../blog/6.研发工具/1.Git/8.Git工作区组织：stash、稀疏检出与子模块.md#source-36-4>) |
| 1.Git/6.Git基础操作之撤销操作.md | 清除未跟踪文件 | [7.Git撤销与历史恢复：reset、revert和reflog](<../blog/6.研发工具/1.Git/7.Git撤销与历史恢复：reset、revert和reflog.md#source-36-5>) |
| 1.Git/6.Git基础操作之撤销操作.md | 非本地私有分支恢复至某个版本 | [7.Git撤销与历史恢复：reset、revert和reflog](<../blog/6.研发工具/1.Git/7.Git撤销与历史恢复：reset、revert和reflog.md#source-36-6>) |
| 1.Git/6.Git基础操作之撤销操作.md | 参考资料 | [7.Git撤销与历史恢复：reset、revert和reflog](<../blog/6.研发工具/1.Git/7.Git撤销与历史恢复：reset、revert和reflog.md#source-36-7>) |
| 1.Git/7.git工作流.md | git工作流 | [9.Git工作流与提交规范](<../blog/6.研发工具/1.Git/9.Git工作流与提交规范.md#source-39-1>) |
| 1.Git/8.Git补充内容.md | 祖先引用（^和～区别） | [7.Git撤销与历史恢复：reset、revert和reflog](<../blog/6.研发工具/1.Git/7.Git撤销与历史恢复：reset、revert和reflog.md#source-41-1>) |
| 1.Git/8.Git补充内容.md | 提交范围 | [7.Git撤销与历史恢复：reset、revert和reflog](<../blog/6.研发工具/1.Git/7.Git撤销与历史恢复：reset、revert和reflog.md#source-41-2>) |
| 1.Git/8.Git补充内容.md | git cherry-pick | [6.Git分支整合：merge、rebase与cherry-pick](<../blog/6.研发工具/1.Git/6.Git分支整合：merge、rebase与cherry-pick.md#source-41-3>) |
| 1.Git/8.Git补充内容.md | git rebase | [6.Git分支整合：merge、rebase与cherry-pick](<../blog/6.研发工具/1.Git/6.Git分支整合：merge、rebase与cherry-pick.md#source-41-4>) |
| 1.Git/8.Git补充内容.md | git filter-branch | [10.Git历史排查与仓库维护](<../blog/6.研发工具/1.Git/10.Git历史排查与仓库维护.md#source-41-5>) |
| 1.Git/8.Git补充内容.md | git stash | [8.Git工作区组织：stash、稀疏检出与子模块](<../blog/6.研发工具/1.Git/8.Git工作区组织：stash、稀疏检出与子模块.md#source-41-6>) |
| 1.Git/8.Git补充内容.md | sparse checkout | [8.Git工作区组织：stash、稀疏检出与子模块](<../blog/6.研发工具/1.Git/8.Git工作区组织：stash、稀疏检出与子模块.md#source-41-7>) |
| 1.Git/8.Git补充内容.md | 子模块 | [8.Git工作区组织：stash、稀疏检出与子模块](<../blog/6.研发工具/1.Git/8.Git工作区组织：stash、稀疏检出与子模块.md#source-41-8>) |
| 1.Git/8.Git补充内容.md | 补丁 | [8.Git工作区组织：stash、稀疏检出与子模块](<../blog/6.研发工具/1.Git/8.Git工作区组织：stash、稀疏检出与子模块.md#source-41-9>) |
| 1.Git/8.Git补充内容.md | Git调试 | [10.Git历史排查与仓库维护](<../blog/6.研发工具/1.Git/10.Git历史排查与仓库维护.md#source-41-10>) |
| 1.Git/8.Git补充内容.md | git提交规范 | [9.Git工作流与提交规范](<../blog/6.研发工具/1.Git/9.Git工作流与提交规范.md#source-41-11>) |
| 1.Git/8.Git补充内容.md | Git分析工具 | [10.Git历史排查与仓库维护](<../blog/6.研发工具/1.Git/10.Git历史排查与仓库维护.md#source-41-12>) |
| 1.Git/8.Git补充内容.md | 命令语义补充 | [8.Git工作区组织：stash、稀疏检出与子模块](<../blog/6.研发工具/1.Git/8.Git工作区组织：stash、稀疏检出与子模块.md#source-41-13>) |
| 1.Git/9.常见问题.md | 设置BC为Diff工具 | [2.Git配置与远程协作：忽略规则、认证与refspec](<../blog/6.研发工具/1.Git/2.Git配置与远程协作：忽略规则、认证与refspec.md#source-44-1>) |
| 1.Git/9.常见问题.md | 认证失败 | [2.Git配置与远程协作：忽略规则、认证与refspec](<../blog/6.研发工具/1.Git/2.Git配置与远程协作：忽略规则、认证与refspec.md#source-44-2>) |
| 1.Git/9.常见问题.md | 删除远程分支失败 | [2.Git配置与远程协作：忽略规则、认证与refspec](<../blog/6.研发工具/1.Git/2.Git配置与远程协作：忽略规则、认证与refspec.md#source-44-3>) |
| 1.Git/9.常见问题.md | 切换分支时对工作去要求 | [8.Git工作区组织：stash、稀疏检出与子模块](<../blog/6.研发工具/1.Git/8.Git工作区组织：stash、稀疏检出与子模块.md#source-44-4>) |
| 1.Git/9.常见问题.md | 路径通配符 | [8.Git工作区组织：stash、稀疏检出与子模块](<../blog/6.研发工具/1.Git/8.Git工作区组织：stash、稀疏检出与子模块.md#source-44-5>) |
| 1.Git/9.常见问题.md | 合并时无法忽略文件 | [6.Git分支整合：merge、rebase与cherry-pick](<../blog/6.研发工具/1.Git/6.Git分支整合：merge、rebase与cherry-pick.md#source-44-6>) |
| 1.Git/9.常见问题.md | Mac/Windows不区分大小写带来的困惑 | [7.Git撤销与历史恢复：reset、revert和reflog](<../blog/6.研发工具/1.Git/7.Git撤销与历史恢复：reset、revert和reflog.md#source-44-7>) |
| 1.Git/9.常见问题.md | 撤销git commit --amend | [7.Git撤销与历史恢复：reset、revert和reflog](<../blog/6.研发工具/1.Git/7.Git撤销与历史恢复：reset、revert和reflog.md#source-44-8>) |
| 1.Git/9.常见问题.md | Git merge策略 | [6.Git分支整合：merge、rebase与cherry-pick](<../blog/6.研发工具/1.Git/6.Git分支整合：merge、rebase与cherry-pick.md#source-44-9>) |
| 2.Maven/1.mvn_clean_deploy出错.md | mvn_clean_deploy出错 | [1.Maven仓库：下载、更新与发布](<../blog/6.研发工具/2.Maven/1.Maven仓库：下载、更新与发布.md#source-3-1>) |
| 2.Maven/10.打包后-JAR包名为时间戳orSNAPSHOT.md | 打包后-JAR包名为时间戳orSNAPSHOT | [5.Maven构件打包：classifier、Assembly与SNAPSHOT命名](<../blog/6.研发工具/2.Maven/5.Maven构件打包：classifier、Assembly与SNAPSHOT命名.md#source-5-1>) |
| 2.Maven/11.Maven生命周期和插件MOJO.md | Maven生命周期和插件MOJO | [4.Maven执行流程：源码模块、生命周期与Mojo](<../blog/6.研发工具/2.Maven/4.Maven执行流程：源码模块、生命周期与Mojo.md#source-7-1>) |
| 2.Maven/12.Maven分类classifier使用.md | Maven分类classifier使用 | [5.Maven构件打包：classifier、Assembly与SNAPSHOT命名](<../blog/6.研发工具/2.Maven/5.Maven构件打包：classifier、Assembly与SNAPSHOT命名.md#source-9-1>) |
| 2.Maven/13.Maven源码-模块说明.md | Maven源码-模块说明 | [4.Maven执行流程：源码模块、生命周期与Mojo](<../blog/6.研发工具/2.Maven/4.Maven执行流程：源码模块、生命周期与Mojo.md#source-11-1>) |
| 2.Maven/13.Maven间接依赖未下载.md | Maven间接依赖未下载 | [2.Maven依赖管理：版本调停与缺失依赖排查](<../blog/6.研发工具/2.Maven/2.Maven依赖管理：版本调停与缺失依赖排查.md#source-12-1>) |
| 2.Maven/14.Maven源码-调试方法.md | Maven源码-调试方法 | [4.Maven执行流程：源码模块、生命周期与Mojo](<../blog/6.研发工具/2.Maven/4.Maven执行流程：源码模块、生命周期与Mojo.md#source-14-1>) |
| 2.Maven/15.Maven源码-主流程.md | Maven源码-主流程 | [4.Maven执行流程：源码模块、生命周期与Mojo](<../blog/6.研发工具/2.Maven/4.Maven执行流程：源码模块、生命周期与Mojo.md#source-15-1>) |
| 2.Maven/16.Maven源码-依赖解析.md | Maven源码-依赖解析 | [3.EffectivePOM与依赖解析：继承、属性和Resolver](<../blog/6.研发工具/2.Maven/3.EffectivePOM与依赖解析：继承、属性和Resolver.md#source-16-1>) |
| 2.Maven/17.Maven并行参数加快编译.md | Maven并行参数加快编译 | [6.Maven构建操作：命令、并行与模块依赖图](<../blog/6.研发工具/2.Maven/6.Maven构建操作：命令、并行与模块依赖图.md#source-17-1>) |
| 2.Maven/18.Maven如何处理循环依赖.md | Maven如何处理循环依赖 | [6.Maven构建操作：命令、并行与模块依赖图](<../blog/6.研发工具/2.Maven/6.Maven构建操作：命令、并行与模块依赖图.md#source-18-1>) |
| 2.Maven/19.Maven查看模块依赖图.md | Maven查看模块依赖图 | [6.Maven构建操作：命令、并行与模块依赖图](<../blog/6.研发工具/2.Maven/6.Maven构建操作：命令、并行与模块依赖图.md#source-19-1>) |
| 2.Maven/2.mvn_dependency_tree和assembly不一致.md | mvn_dependency_tree和assembly不一致 | [5.Maven构件打包：classifier、Assembly与SNAPSHOT命名](<../blog/6.研发工具/2.Maven/5.Maven构件打包：classifier、Assembly与SNAPSHOT命名.md#source-22-1>) |
| 2.Maven/20.Maven3.x兼容笔记.md | Maven3.x兼容笔记 | [5.Maven构件打包：classifier、Assembly与SNAPSHOT命名](<../blog/6.研发工具/2.Maven/5.Maven构件打包：classifier、Assembly与SNAPSHOT命名.md#source-24-1>) |
| 2.Maven/3.maven插件的依赖的查找顺序.md | maven插件的依赖的查找顺序 | [1.Maven仓库：下载、更新与发布](<../blog/6.研发工具/2.Maven/1.Maven仓库：下载、更新与发布.md#source-26-1>) |
| 2.Maven/4.Maven仓库类型.md | Maven仓库类型 | [1.Maven仓库：下载、更新与发布](<../blog/6.研发工具/2.Maven/1.Maven仓库：下载、更新与发布.md#source-29-1>) |
| 2.Maven/5.Maven仓库更新策略.md | Maven仓库更新策略 | [1.Maven仓库：下载、更新与发布](<../blog/6.研发工具/2.Maven/1.Maven仓库：下载、更新与发布.md#source-33-1>) |
| 2.Maven/6.DependencyManagment作用.md | DependencyManagment作用 | [2.Maven依赖管理：版本调停与缺失依赖排查](<../blog/6.研发工具/2.Maven/2.Maven依赖管理：版本调停与缺失依赖排查.md#source-35-1>) |
| 2.Maven/7.Maven属性替换.md | Maven属性替换 | [3.EffectivePOM与依赖解析：继承、属性和Resolver](<../blog/6.研发工具/2.Maven/3.EffectivePOM与依赖解析：继承、属性和Resolver.md#source-38-1>) |
| 2.Maven/8.Maven常用命令.md | Maven常用命令 | [6.Maven构建操作：命令、并行与模块依赖图](<../blog/6.研发工具/2.Maven/6.Maven构建操作：命令、并行与模块依赖图.md#source-42-1>) |
| 2.Maven/9.Maven依赖协调原则及依赖顺序的影响.md | Maven依赖协调原则及依赖顺序的影响 | [2.Maven依赖管理：版本调停与缺失依赖排查](<../blog/6.研发工具/2.Maven/2.Maven依赖管理：版本调停与缺失依赖排查.md#source-43-1>) |
| 3.开发环境/1.日常使用-Ubuntu.md | 日常使用-Ubuntu | [1.Ubuntu开发环境：软件、桌面与常见问题](<../blog/6.研发工具/3.开发环境/1.Ubuntu开发环境：软件、桌面与常见问题.md#source-4-1>) |
| 3.开发环境/2.日常使用-Mac.md | 日常使用-Mac | [2.macOS开发环境：终端、键盘与工具配置](<../blog/6.研发工具/3.开发环境/2.macOS开发环境：终端、键盘与工具配置.md#source-23-1>) |
| 3.开发环境/3.日常使用-JetbrainsIDE.md | 日常使用-JetbrainsIDE | [3.JetBrainsIDE：插件、项目配置与排查](<../blog/6.研发工具/3.开发环境/3.JetBrainsIDE：插件、项目配置与排查.md#source-27-1>) |
| 3.开发环境/4.日常使用-Chrome.md | 日常使用-Chrome | [4.Chrome使用：扩展、开发工具与脚本冲突](<../blog/6.研发工具/3.开发环境/4.Chrome使用：扩展、开发工具与脚本冲突.md#source-30-1>) |
| 3.开发环境/5.Vim笔记.md | Vim笔记 | [5.Vim编辑：导航、寄存器、窗口与撤销树](<../blog/6.研发工具/3.开发环境/5.Vim编辑：导航、寄存器、窗口与撤销树.md#source-34-1>) |
| 4.远程访问/2.FTP和sshuttle的故事.md | FTP和sshuttle的故事 | [1.SSH与代理访问：sshuttle、HTTP代理与FTP排查](<../blog/6.研发工具/4.远程访问/1.SSH与代理访问：sshuttle、HTTP代理与FTP排查.md#source-20-1>) |
| 4.远程访问/4.笔记本通过网线分享网络给台式机.md | 笔记本通过网线分享网络给台式机 | [3.Windows向Ubuntu共享网络：配置与故障恢复](<../blog/6.研发工具/4.远程访问/3.Windows向Ubuntu共享网络：配置与故障恢复.md#source-31-1>) |
| 4.远程访问/6.sshuttle使用.md | sshuttle使用 | [1.SSH与代理访问：sshuttle、HTTP代理与FTP排查](<../blog/6.研发工具/4.远程访问/1.SSH与代理访问：sshuttle、HTTP代理与FTP排查.md#source-37-1>) |
| 4.远程访问/7.openfortivpn使用.md | openfortivpn使用 | [2.openfortivpn连接与配置](<../blog/6.研发工具/4.远程访问/2.openfortivpn连接与配置.md#source-40-1>) |
| 4.远程访问/9.请求代理配置.md | 请求代理配置 | [1.SSH与代理访问：sshuttle、HTTP代理与FTP排查](<../blog/6.研发工具/4.远程访问/1.SSH与代理访问：sshuttle、HTTP代理与FTP排查.md#source-45-1>) |

## 内容校正与证据边界

- Git综合文章按真实标题边界分配，原Git代码、图片、命令输出与引用跟随章节保留。
- 修正gitignore模式和注释、refspec拼写、checkout/stash命令拼写与路径/修订分隔。
- 区分HEAD符号引用、提交图、log与diff范围、reflog保留和GC可达性；Hash碰撞表保留为未验证的原推演。
- 区分-s ours、-X ours与自定义merge driver，旧合并策略与filter-branch标明背景。
- 仓库迁移补齐git add -A及无共同祖先合并前提，目录恢复使用现代restore语义并保留原树形示例。
- Maven仓库与插件依赖按有效配置判断，重复直接依赖不当作推荐覆盖方式。
- Maven修正-N示例的-f、源码方法起始括号及BOM XML闭合标签；Assembly历史描述符标明命名空间问题。
- DependencyManagement不自动添加依赖，EffectivePOM与Resolver收集和Reactor循环区分阶段。
- 原Maven/插件版本、加速耗时、classifier与SNAPSHOT文件名分析保留背景；artifactProject跟踪TODO未补造。
- Ubuntu与macOS配置按原环境保留；sudoers使用visudo、APT修正--reinstall；IDE字符集与进程环境分别说明。
- Vim按操作主题组织，修正argdo、bfirst等拼写，原书籍引用移到文末。
- 修复sshuttle原代码围栏，完整保留NAT输出；FTP的9/8地址不是RFC1918私网，DNAT是原案例恢复记录。
- openfortivpn限定Fortinet SSL VPN兼容范围，HTTP代理脚本与网络共享恢复步骤保留环境边界。
