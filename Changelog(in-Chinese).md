更新日志已迁移至 https://hmcl.huangyuhui.net/changelog/stable.html 和 https://hmcl.huangyuhui.net/changelog/dev.html

2016-3-? v2.4.1
 * Fix ?？?

2016-2-24 v2.4.0
 + Add 整合包自动安装 描述 名称
 + Add 支持Minecraft 1.9
 * Fix 大量问题

2016-2-? v2.3.5.9
 + Add 各版本自有设置

2016-1-30 v2.3.5.8
 + Add 整合包功能

2016-1-2 v2.3.5.7
 * Fix mod列表重复问题
 * Fix 修复linux下某些桌面环境UI全灰的问题
 * Fix 修复一些崩溃
 + Add Linux下读取内存大小
 + Add 下拉列表和选项卡文字颜色和背景随主题变化
 + Add 不同登陆方式拥有单独的用户名

2015-12-13 v2.3.5.6
 * Fix 任务窗口空白的问题（Swing同步问题）
 * Fix 重构代码
 * Fix 尝试修复一些bug
 + Add --proxy

2015-11-16 v2.3.5.5
 * Fix 修复Log无法输出的问题
 + Add Log窗口依据log警告等级变换颜色
 * Fix 修复大量bug

2015-08-25 v2.3.5
 * Fix 修复不读取日志的问题
 * Fix 可能修复了保持启动器开启状态下Forge客户端无法正常打开的问题
 * Fix 在自定义Java路径错误时自动切换默认Java路径

2015-08-13 v2.3.4
 * Fix 修复众多隐藏bug
 * Fix 降级Java6
 * Fix 修改Linux&OpenJDK导致的Headless异常报错提示
 + Add Mod管理，支持禁用mod，查看mod版本作者与介绍
2015-06-29 v2.3.3
 + Add 代理设置
 * Fix 迁移至Java 8环境，使用retrolambda降级到Java 7，不在兼容Java 6
 * Fix 感谢Meow-J修复UI强迫症系列

2015-06-19 v2.3.2  
&nbsp;&nbsp;Add 直入服务器  
&nbsp;&nbsp;Add 前置参数（optirun等）  
&nbsp;&nbsp;Add 允许取消wrapper  
&nbsp;&nbsp;Fix 微调界面  
&nbsp;&nbsp;Fix 修复下载资源取消时无法操作启动器Fix 修复1.6.0~1.7.2下载资源的bug  
2015-05-14 v2.3.1  
&nbsp;&nbsp;Add 关闭阴影开关（并在Linux/Mac下自动禁用阴影解决渲染问题）  
&nbsp;&nbsp;Add 主题颜色  
&nbsp;&nbsp;Add 在未安装Java时自动导向java.com下载Java  
&nbsp;&nbsp;Fix 修复bugs（各种代码问题一直留存然而并没有人报告，不过看了一遍代码查出来了。。）  
&nbsp;&nbsp;Fix 修复调试模式无法启动的问题  
&nbsp;&nbsp;Fix 下载库或解压natives失败时提示是否继续启动  
&nbsp;&nbsp;Fix 修复Java版本获取问题  
&nbsp;&nbsp;Fix 修复MC.jar被修改后自动安装无法获取列表的问题  
&nbsp;&nbsp;Fix 修复1.8.1以后无法识别版本的问题  
&nbsp;&nbsp;Fix 压缩100KB(大小为600KB)  
&nbsp;&nbsp;Fix 更换了背景图，感谢Liberty Dome服务器提供背景图  
2015-05-04 v2.3.0  
&nbsp;&nbsp;Add 版本json不存在时提示是否自动补全  
&nbsp;&nbsp;Add Assets获取方式自动判断  
&nbsp;&nbsp;Fix 解压natives的时候不再解压META-INF  
&nbsp;&nbsp;Fix 修复了一些bug  
&nbsp;&nbsp;Fix 修复了查看日志的中文问题  
2015-03-14 v2.2.8~2015-04-17 v2.2.9  
&nbsp;&nbsp;Add 可以检测无法创建Java 虚拟机  
&nbsp;&nbsp;Add 检测JRE版本和位数  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Add 自动识别Java 9，不添加参数  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Add 64位系统&32位Java弹出警告，32位Java大于1024MB内存分配警告  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Fix 在Java 8&9中不添加-XX:MaxPermSize  
&nbsp;&nbsp;Add 更新资源索引和版本JSON，删除版本，重命名版本  
&nbsp;&nbsp;Add 多线程下载文件，下载库和资源的时候加速极大。  
&nbsp;&nbsp;Add 下载失败后会尝试4次  
&nbsp;&nbsp;Add 判断系统内存大小  
&nbsp;&nbsp;Add 边框阴影（2015-04-11 阴影颜色&1px的边框）  
&nbsp;&nbsp;Fix 更新资源文件，重写英文和繁中语言包  
&nbsp;&nbsp;Fix 在无版本选择的时候不允许下载资源  
&nbsp;&nbsp;Fix 没有assets文件夹时提示下载资源文件  
&nbsp;&nbsp;Fix 启动失败后仍显示启动中  
&nbsp;&nbsp;Fix 在未刷新Forge列表就获取信息报错的问题(2015-03-24)  
&nbsp;&nbsp;Fix 版本分离时当前路径没有改为.minecraft/versions/<version>/内(2015-04-15)  
&nbsp;&nbsp;Del 取消Java路径支持文件夹  
2015-03-10 v2.2.7  
&nbsp;&nbsp;Fix 修改请输入密码的提示形式使界面不混乱  
&nbsp;&nbsp;Fix 混淆问题导致的自动安装问题  
&nbsp;&nbsp;Add 不添加任何虚拟机参数模式（除最大内存），适应Java 9  
2015-03-09 v2.2.6  
&nbsp;&nbsp;Fix 修复自动安装&游戏下载问题；  
&nbsp;&nbsp;Fix 游戏下载中游戏类型会翻译成中文；  
&nbsp;&nbsp;Fix 如果启动器崩溃会先检查是否为最新，若不是最新不予提供错误报告；  
&nbsp;&nbsp;Fix LiteLoader自动安装表头统一成Forge和OptiFine的表头；  
&nbsp;&nbsp;Fix OptiFine自动安装列表适应新OF官网。  
2015-03-08 v2.2.5  
&nbsp;&nbsp;Fix 修复973#的资源下载闪退问题 @少先队队员  
&nbsp;&nbsp;Add 如果版本文件夹格式不规范会提示修改  
&nbsp;&nbsp;Del 删除游戏时启动器提示Mod报错（以启动器崩溃的形式）  
2015-03-02 v2.2.4  
&nbsp;&nbsp;Fix 修复928#等JTable渲染问题(游戏下载)  
2015-02-26 v2.2.3  
&nbsp;&nbsp;Fix 修复928#等JTable渲染问题(自动安装)  
&nbsp;&nbsp;Fix 管理菜单打开文件夹会根据游戏运行目录决定  
&nbsp;&nbsp;Add minecraft.json新增hidden标签，详细见整合包使用方法  
2015-02-14 v2.2.2  
&nbsp;&nbsp;Fix 更彻底地修复下载失败后可能导致的不会重新下载的问题  
&nbsp;&nbsp;Fix 防止多开任务窗口时导致的崩溃  
&nbsp;&nbsp;Fix 修复930# Log窗口关闭结束进程被Forge拦截的问题  
&nbsp;&nbsp;Fix 尝试修复928#等的JTable渲染报错问题(没有JTable样式问题)  
&nbsp;&nbsp;Fix 暂时屏蔽929# TextComponentOutputStream Write Lock的报错  
&nbsp;&nbsp;Fix 超级地压缩启动器文件大小(exe压缩了1MB)  
2015-02-08 v2.2.1  
&nbsp;&nbsp;Fix 修复902# 新增配置或版本后主界面不会刷新的问题  
&nbsp;&nbsp;Fix 修复启动器设置下载源无法设置  
&nbsp;&nbsp;Fix 修复1.7.10及以上的Forge导致的无法强制结束游戏的问题  
&nbsp;&nbsp;Add 正版/Skinme登录若用户名不是邮箱会提示  
2015-02-05 v2.2.0  
&nbsp;&nbsp;Add 新UI  
2015-01-25 v2.1.9  
&nbsp;&nbsp;Fix 小规模重构  
&nbsp;&nbsp;Fix 修复856# 861# 865# 866#  
&nbsp;&nbsp;Fix 修复生成一键启动后点击启动游戏报错的问题  
&nbsp;&nbsp;Fix 修复更新版本文件在选择其他版本后没更新版本号的问题  
2015-01-14 v2.1.8  
&nbsp;&nbsp;Fix 修复启动器运行路径选项bug  
&nbsp;&nbsp;Fix 修复840#  
2015-01-10 v2.1.7  
&nbsp;&nbsp;Add 强制结束游戏进程  
&nbsp;&nbsp;Add 显式导入游戏文件夹  
&nbsp;&nbsp;Add 打开资源包、截图、存档文件夹  
&nbsp;&nbsp;Fix 自动创建resourcepacks文件夹以解决1.8本身的Bug（836#）  
&nbsp;&nbsp;Add 更多的崩溃建议  
2015-01-01 v2.1.6  
&nbsp;&nbsp;Fix 日志窗口显示时不关闭启动器  
&nbsp;&nbsp;Add 自动保存游戏log->hmclmc.log  
&nbsp;&nbsp;Add 强制更新版本(库,Json,Assets/Index.json)  
&nbsp;&nbsp;Fix 修复832#  
&nbsp;&nbsp;Add MC发生SecurityException,ClassNotFoundException时的建议  
2014-12-20 v2.1.5  
&nbsp;&nbsp;Fix 修复资源下载的一些问题, indexes.json下载问题  
2014-12-16 v2.1.4  
&nbsp;&nbsp;Fix 修复815#  
2014-12-14 v2.1.3  
&nbsp;&nbsp;Add 恢复制作启动脚本  
2014-12-13 v2.1.2  
&nbsp;&nbsp;Fix 修复在linux下可能出现的无法创建配置文件的问题  
&nbsp;&nbsp;Fix UI微调  
&nbsp;&nbsp;Add 自动修复json->id与json名不一致  
&nbsp;&nbsp;Add 恢复minecraft参数自定义  
&nbsp;&nbsp;Add 恢复MaxPermSize设置  
2014-11-30 v2.1.1  
&nbsp;&nbsp;Fix 修复{807# 806# 805# 804# 801# 798# 797#} 的资源下载问题  
&nbsp;&nbsp;Add 管理->游戏文件夹  
2014-11-25 v2.1.0  
&nbsp;&nbsp;Fix 修复skinme登录问题  
&nbsp;&nbsp;Fix 修复794#  
2014-11-18 v2.0.9  
&nbsp;&nbsp;Fix 修复正版登陆第一次打开"登出"问题  
&nbsp;&nbsp;Fix 重写自动安装LiteLoader和OptiFine  
&nbsp;&nbsp;Fix 资源下载会下载丢失的indexes.json  
&nbsp;&nbsp;Fix 删除多余开源库  
2014-10-08 v2.0.8  
&nbsp;&nbsp;Fix 修复成就无法保存之问题  
&nbsp;&nbsp;Fix 自动生成launcher_profiles.json  
&nbsp;&nbsp;Fix 暂时隐藏自动安装  
v2.0.7  
&nbsp;&nbsp;Fix 修复Minecraft崩溃问题  
&nbsp;&nbsp;Fix UI变动  
&nbsp;&nbsp;Fix 修复Linux/Mac下Java路径错误（要删除Hmcl.json)  
2014-09-27 v2.0.6  
&nbsp;&nbsp;Fix 压缩启动器体积  
&nbsp;&nbsp;Fix 修复了Minecraft崩溃后卡住（假死）以及启动器留在后台的问题  
&nbsp;&nbsp;Fix 启动器默认minecraft路径改为相对路径以支持文件夹移动  
2014-08-17 v2.0.5  
&nbsp;&nbsp;Fix 恢复密码密文显示、正版登陆记住密码  
&nbsp;&nbsp;Fix 增加输入密码、启动中、第一次进入输入账号的提示  
&nbsp;&nbsp;Fix 修复Natives文件夹路径不对的问题  
&nbsp;&nbsp;Fix 不记得了  
&nbsp;&nbsp;Fix 处理版本依赖时会自动下载缺失的版本依赖  
&nbsp;&nbsp;Fix 兼容最新json  
2014-08-15 v2.0.4  
&nbsp;&nbsp;Fix java路径获取问题  
&nbsp;&nbsp;Fix 没有mc版本报错问题  
2014-08-13 v2.0.3  
&nbsp;&nbsp;Add 新配置文件，原配置会全部丢失  
&nbsp;&nbsp;Fix 整合第一次启动弹出到主界面中  
&nbsp;&nbsp;Fix 兼容最新的json  
&nbsp;&nbsp;Fix 整合设置界面  
2014-08-11 v2.0.2  
&nbsp;&nbsp;Fix 修复库不能下载的问题  
&nbsp;&nbsp;Fix 不能同时有两个Flyout  
&nbsp;&nbsp;Fix 恢复skinme登录  
2014-08-06 v2.0.1  
&nbsp;&nbsp;Del 删除多余开源库  
&nbsp;&nbsp;Fix 修复设置界面没有加载的问题  
&nbsp;&nbsp;Fix 似乎Waila和Railcraft没问题了？  
2014-08-05 v2.0.0  
&nbsp;&nbsp;Fix 修复快照无法启动  
&nbsp;&nbsp;Fix 修改主界面外观  
&nbsp;&nbsp;Del 删除多余开源库  
2014-08-04 v1.9.9  
&nbsp;&nbsp;Fix 修改主界面外观  
&nbsp;&nbsp;Del 删减功能  
&nbsp;&nbsp;Del 取消一键启动（没啥人用。。）  
2014-07-31 v1.9.8  
&nbsp;&nbsp;Fix 修复启动问题（Mac 10.9.4测试通过）  
&nbsp;&nbsp;Add LiteLoader自动安装  
&nbsp;&nbsp;Add 启动器可见性（关闭启动器、保持可见、隐藏）  
&nbsp;&nbsp;Add 游戏目录设置（默认、BMCL模式、MCLauncher模式）  
2014-07-19 v1.9.7  
&nbsp;&nbsp;Fix 修改BMCLAPI  
&nbsp;&nbsp;Fix 转移启动器打开时的操作到必要的时候以加快打开（还是要3秒）  
&nbsp;&nbsp;Fix 修复Minecraft崩溃后进程不退出的问题  
&nbsp;&nbsp;Fix 在Minecraft崩溃后显示StackTrace（但没能显示crash-report）  
&nbsp;&nbsp;Fix 添加guava、log4j、commons-io、commons-codec库  
&nbsp;&nbsp;Fix 使用Gradle构建  
&nbsp;&nbsp;Fix 大改插件api  
&nbsp;&nbsp;Del 删减无用功能  
2014-03-27 v1.9.6  
&nbsp;&nbsp;Fix 添加Java 8判断  
&nbsp;&nbsp;Fix 修复快照问题  
&nbsp;&nbsp;Add 彻底删除版本的功能（无脑删除versions/xxx）  
2014-03-14 v1.9.5-修正  
&nbsp;&nbsp;Fix 修正Java6下的问题  
2014-03-08 v1.9.5  
&nbsp;&nbsp;Fix 修正UI  
&nbsp;&nbsp;Fix 添加初始化  
&nbsp;&nbsp;Fix assets问题  
&nbsp;&nbsp;Fix bgskin文件夹随机背景  
2014-02-06 v1.9.4  
&nbsp;&nbsp;Fix 修复Optifine和Forge获取列表在BMCL和Mojang下载源的问题  
&nbsp;&nbsp;Fix 修整UI  
&nbsp;&nbsp;Fix 修复游戏版本无法识别  
&nbsp;&nbsp;Fix 修复下载窗口部分问题  
&nbsp;&nbsp;Fix 修复第一次启动无法显示游戏下载（我这边不知道怎么就好了）  
2014-01-17 自动更新器  
&nbsp;&nbsp;Add 自动检测是否更新启动器，体积只有20k  
2014-01-16 v1.9.3  
&nbsp;&nbsp;Fix 继续大改插件API  
&nbsp;&nbsp;Add插件并入主文件  
&nbsp;&nbsp;Add 整合包下载  
&nbsp;&nbsp;Fix 增加BMCL源下载  
&nbsp;&nbsp;Fix 增加禁止mods移动  
2013-12-30 v1.9.2  
&nbsp;&nbsp;Fix 全改插件APIAdd插件全部重写Add 启动器日志保存  
&nbsp;&nbsp;Add LoginSet插件（5大登陆）和SettingsSet插件（assets的4种下载）  
&nbsp;&nbsp;最后感谢googlecode。  
2013-12-20 v1.9.1  
&nbsp;&nbsp;Add 添加yggdrasil记住密码功能  
&nbsp;&nbsp;Fix 修复assets下载方式  
2013-12-12 v1.9.0  
&nbsp;&nbsp;Fix 修复1.7.4无法启动，支持twitch直播  
&nbsp;&nbsp;Fix 插件全部重写Add插件API全改，为yggdrasil保存登陆情况“做铺垫”。  
2013-12-01 v1.8.9  
&nbsp;&nbsp;Fix 修复YggdrasilLogin编译版本错误  
&nbsp;&nbsp;Fix 修复下载Assets时切换选项卡的问题导致无法下载assets。。。  
2013-11-29 v1.8.8  
&nbsp;&nbsp;Fix 修复assets地址用http而不是https。。。  
&nbsp;&nbsp;Fix 修改Forge地址为http://files.minecraftforge.net/minecraftforge/index_legacy.html?  
2013-11-20 v1.8.6  
&nbsp;&nbsp;Fix 修复合并语言包后部分找不到旧版语言包的问题。。  
2013-11-19 v1.8.5  
&nbsp;&nbsp;Fix 修改资源下载地址  
&nbsp;&nbsp;Fix 合并两个语言包  
2013-11-18 v1.8.4-插件更新  
&nbsp;&nbsp;Add Yggdrasil正版登陆  
2013-10-26 v1.8.4  
&nbsp;&nbsp;Add 允许隐藏密码框（当选择离线模式时）  
&nbsp;&nbsp;Add 查看Forge的Changelog  
&nbsp;&nbsp;Fix 修复Forge安装问题  
&nbsp;&nbsp;Add Forge根据MC版本过滤  
&nbsp;&nbsp;Fix 修改“盗版”为“离线模式”  
&nbsp;&nbsp;Add 当启动MC时找不到assets时询问是否下载  
2013-09-17 v1.8.3  
&nbsp;&nbsp;Add 按钮作用的解释  
&nbsp;&nbsp;Fix 修改部分强迫症。  
2013-09-12 v1.8.2  
&nbsp;&nbsp;Add 记忆窗体大小  
2013-09-09 v1.8.1  
&nbsp;&nbsp;Fix 修复jar包没有在java6下编译导致Mac下无法使用  
2013-09-08 v1.8.0  
&nbsp;&nbsp;Add 登入方式外置插件化  
&nbsp;&nbsp;Fix 修复Skinme多角色登陆问题  
2013-09-01 v1.7.0  
&nbsp;&nbsp;Add 对BMCL的多版本mod的兼容（mods, coremods, config, moddir）  
&nbsp;&nbsp;Add 查看mods, coremods, config, moddir文件夹  
&nbsp;&nbsp;Fix 修复之前mods, coremods, config不会移动的问题  
&nbsp;&nbsp;Fix 修复有可能使用其他路径的1.6文件夹格式的mc无法启动的问题（无法追其根源。。甚至v0.1就有?）  
2013-08-27 v1.6.0  
&nbsp;&nbsp;Add 修改Minecraft的图标为工作台（1.5及以下的mc原图标为java咖啡杯）；  
&nbsp;&nbsp;Add 判断minecraft.jar的版本，能够在自动安装时自动筛去不匹配mc版本的optifine；  
&nbsp;&nbsp;Add 禁用/启用mod  
&nbsp;&nbsp;Add 正式支持Linux/Mac可以使用非默认路径。  
&nbsp;&nbsp;FixFixFixFixFixFixFixFixFix 修改启动核心，一键启动的代码简洁了很多。。。  
2013-08-25 v1.5.1  
&nbsp;&nbsp;Fix 修复assets不能下载  
&nbsp;&nbsp;Fix 修复1.5及以前的无法启动  
2013-08-24 v1.5  
&nbsp;&nbsp;Fix 修复加入minecraft.jar后没有删除META-INF导致不能启动的问题  
&nbsp;&nbsp;Add 检查更新  
&nbsp;&nbsp;Add 复制版本  
2013-08-23 v1.4  
&nbsp;&nbsp;Add Optifine的自动安装  
2013-08-22 v1.3  
&nbsp;&nbsp;Add Minecraft Forge for Minecraft 1.0~1.5的自动安装（这下齐了）  
2013-08-22 v1.2  
&nbsp;&nbsp;Add Minecraft Forge for Minecraft 1.6的自动安装  
&nbsp;&nbsp;Add 加入minecraft.jar支持调整顺序  
2013-08-20 v1.1  
&nbsp;&nbsp;Add MineLogin登入  
&nbsp;&nbsp;Add 往minecraft.jar内添加mod（optifine等）[这下个magiclauncher差不多了吧？，速度太慢。。。]  
&nbsp;&nbsp;Add 判断mod是forge还是modloader还是forge mod还是modloader mod，其他就是未知。。。  
2013-08-19 v1.0  
&nbsp;&nbsp;Del 删除多版本不同mod的支持  
&nbsp;&nbsp;Add 动态加载模组支持修改是否添加  
&nbsp;&nbsp;Add Skinme多角色选择。  
2013-08-17 v0.9  
&nbsp;&nbsp;Fix 修复bug  
&nbsp;&nbsp;Add Skinme登入  
&nbsp;&nbsp;Add mac启动。  
2013-08-16 v0.8.1  
&nbsp;&nbsp;Fix 修复bug  
&nbsp;&nbsp;Fix macapp可以正常启动  
2013-08-14 v0.8  
&nbsp;&nbsp;Fix 修复bug  
&nbsp;&nbsp;Add 修改背景  
2013-08-12 v0.7.3  
&nbsp;&nbsp;Fix 修复bug  
2013-08-11 v0.7.2  
&nbsp;&nbsp;Fix 修复bug  
&nbsp;&nbsp;Fix 完善服务器列表功能  
&nbsp;&nbsp;Fix 验证正版登陆（此版本终于可以确定一定可以正版登陆了QwQ），优化linux，mac的用户体验  
2013-08-10 v0.7.1  
&nbsp;&nbsp;Fix 修复bug  
&nbsp;&nbsp;2013-08-09 v0.7  
&nbsp;&nbsp;Add 服务器列表  
2013-08-08 v0.6  
&nbsp;&nbsp;Add 资源包（assets文件夹）下载  
2013-08-07 v0.5  
&nbsp;&nbsp;Add 存档备份  
&nbsp;&nbsp;Add 多国语言  
2013-08-06 v0.4  
&nbsp;&nbsp;Add 对原本.minecraft/mods，.minecraft/config，.minecraft/coremods文件夹的管理  
&nbsp;&nbsp;Add 资源包管理  
&nbsp;&nbsp;Add 正版登陆  
&nbsp;&nbsp;Add 下载库文件  
2013-08-05 v0.3  
&nbsp;&nbsp;Add 支持下载MC  
&nbsp;&nbsp;Add 模组管理（类似Magic Launcher的动态加载模组）  
2013-08-04 v0.2  
&nbsp;&nbsp;Add 制作一键启动  
&nbsp;&nbsp;Add 对版本进行定制  
&nbsp;&nbsp;Add 支持多个.minecraft文件夹  
2013-08-03 v0.1  
&nbsp;&nbsp;Add 支持所有版本，Forge，Optifine  