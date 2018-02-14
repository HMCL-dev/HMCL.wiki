```
[align=center][size=5][color=#ff0000][b][u]若启动器出现故障请于此反馈（不处理游戏崩溃）：[/u][/b][/color][/size][/align][align=center][size=5][color=#ff0000][b][u]提问时请确认启动器版本为2.7.9/3.0[/u][/b][/color][/size][/align][align=center][size=5][color=#ff0000][b][u]2.3、2.4版本的启动器问题不予回复
[url=https://github.com/huanghongxun/HMCL/issues]https://github.com/huanghongxun/HMCL/issues[/url][/u][/b][/color][/size][/align][align=center][size=5][color=#ff0000][b]打不开启动器的请于本帖重新下载[/b][/color][/size][/align]

[align=center][size=5][color=red][b]{:hardened_cla_red:}====介绍===={:hardened_cla_red:}[/b][/color][/size][/align]

[align=left][b][size=5]折叠部分不必查看[/size][/b][/align]

[quote][color=#ff0000]欢迎提出bug！[/color]

Hello Minecraft! Launcher已突破1.5亿次使用！节假日一日内150万次使用！工作日一日内55万次使用！直接下载63万次（未统计被包含在整合包内的有效下载量）！
Linux用户请使用终端打开HMCL，请不要直接双击jar文件启动，这样会造成配置文件保存问题[/quote]
[size=5][b]兼容测试[/b][/size]
[quote]Microsoft Windows: Windows 10/8.1/8, Windows 7, Windows XP
Linux: Debian(Linux Mint 17, Ubuntu 15.10), Red Hat(Cent OS 7, Fedora)
Apple Mac OS X: 10.9.4, 10.10.1
操作系统语言不同无论简繁都与软件兼容性无关。

本启动器支持1.0~1.11所有版本(也包括beta，alpha和早期版本)。
本启动器[b][u][color=#ff0000]不[/color][/u][/b]需要.Net Framework的支持。
[/quote]
[b][size=5]功能[/size][/b]
[quote][list=1]
[*]支持Windows(XP/Vista/7/8/8.1/10)/Mac OS X/Linux(Debain/Ubuntu,Red Hat/Cent OS,SUSE,etc...)；
[*]简单的操作；
[*]离线模式、正版；
[*]下载原版客户端及资源文件；
[*]支持所有的Forge，Optifine，LiteLoader的自动安装；
[*]自动下载缺失的库和minecraft.jar以减小整合包体积/不违反EULA；
[*]支持选择已安装Java版本（此功能不支持Linux系统）和自定义Java路径；
[*]修改游戏窗口大小(分辨率)，全屏；
[*]生成一键启动，快速运行游戏；
[*]支持更换启动器主题、背景；
[*]版本隔离，允许.minecraft内存有多个游戏版本，且各有独立文件夹储存游戏内容；
[*]在1个启动器内（指只有一个启动器副本文件）管理多个.minecraft文件夹（不一定要起这个名）；
[*]支持BMCLAPI国内下载源，使下载速度更快，同时可自设定启动器/游戏用代理；
[*]方便的调试输出，支持高亮警告、错误控制台信息，可一定程度替代Eclipse等IDE；
[*]一键清理游戏文件夹，方便整合包使用；
[*]一键导航游戏各种文件夹；
[*]一键删除版本、更新游戏资源列表。
[/list]

[color=red][b]注：正版登录不会保存密码！无须担心密码泄露！[/b][/color]
[b]要求Oracle Java 7及以上版本运行本启动器，推荐Java 8。(OpenJDK不适用)[/b]
[/quote]
[b][size=4]默认路径：[/size][/b]
[size=3][b]Default配置的路径为[/b][/size][i]启动器所在目录/.minecraft[/i]
[size=3][b]Home配置的路径为[/b][/size]
[i]Windows: %appdata%/Roaming/.minecraft/
Linux: ~/.minecraft
Mac: /Users/<用户名>/Library/Application Support/minecraft/[/i]

[b][size=4]整合包事项[/size][/b]
[url=http://huangyuhui.duapp.com/modpack.html]http://huangyuhui.duapp.com/modpack.html[/url]

[b][size=4]关于启动器背景[/size][/b]
[spoiler]1. 启动器自动随机读取启动器同目录下的bg文件夹里的图片。
2. 启动器自动读取同目录下的background.png。
3.背景图分辨率推荐800*480。
4. 制作整合包时建议使用以上1、2方式，减少麻烦，如果非要使用启动器设置->背景设置，请务必使用相对路径，相对路径含义请百度。
[/spoiler]

[b][size=4]关于插件API[/size][/b]
[spoiler]你制作的插件必须通过在打开启动器时将你的jar添加到classpath里并添加参数--plugin=你的插件主类
并且主类必须实现接口org.jackhuang.hellominecraft.launcher.api.IPlugin
API通过事件驱动，所有事件详见
[url=https://github.com/huanghongxun/HMCL]https://github.com/huanghongxun/HMCL[/url]
[/spoiler]

[b][size=4]卸载HMCL更新[/size][/b]
在Windows资源管理器中进入%AppData%，删除.hmcl文件夹即可
[b][size=4]使用出现的问题[/size][/b]
[quote]Q1：为何无法启动？
A1：可能是您的设置问题或文件夹格式以及json错误，如果是使用某整合包，请联系整合包作者，我有时间也可以帮您调试。
Q2：任务窗口报错
A2：请先阅读报错信息确认问题所在，如果实在搞不清再来回帖询问。
Q3：为何在资源下载或游戏下载没有东西？
A3：请稍等，或刷新一下即可，官方服务器有时候会挂。
4：为什么下载游戏后没有声音中文？
A4：你没有下载资源文件，自行下载或使用启动器：设置->资源下载。
Q5：为什么Minecraft一闪而过/没有打开？
A5：
1)客户端不完整，请检查.minecraft/libraries文件夹，可以尝试删除。
2)[color=red][b](重要)[/b]安装了Java 1.8.0_12及以后的Java运行时而Forge未更新所致,请卸载Java8更换Java 8u11或Java 7，或者对于1.6.4，1.7.10和1.8的玩家可以更新Forge。[/color]
Q6：不能打开启动器！
A6：使用通用版。
Q7：我遇到了这个问题！
[img]http://ww4.sinaimg.cn/large/005GStl5jw1eqfuiomjguj30g4082aaf.jpg[/img]
A7：没装Java或装了Java以后删除导致了注册表出问题（注册表问题可以进入regedit删除所有Java项再重装Java安装版），请勿使用绿色Java，如果宁要使用绿色Java请使用通用版。
Q8：启动器中文乱码了怎么办？
A8：修复系统字体库，如果是深度系统参考[url=https://bbs.deepin.org/forum.php?mod=viewthread&tid=22746]这里[/url]，具体百度；
Q9：Mac系统下打开HMCL通用版弹出错误提示。
A9：更新Java到Java 8。
QA10：如果您遇到希望使用旧版本而打开旧版本变成新版本的情况，请使用通用版并使用命令行命令：
[code]java -jar HMCL-???.jar nofound[/code]
QA11：如果遇到了在中文路径下不能打开而英文路径下可以打开的情况，请检查自己电脑设置（如编码等）
Q12：HMCL在高分屏下界面好小
A12：更新Java 9

[i][u][b][size=3]不接受游戏崩溃(包括Minecraft Crash Report和JVM 崩溃)提问。
也就是Minecraft本体提示的错误而不是HMCL提示的错误。
此类问题一律不回答。一般是电脑问题或游戏配置问题。
此类问题请重做系统、驱动或下载做好的整合包。
一律不解答使用OpenJDK出现的问题（OpenJDK的GUI渲染与Oracle JDK不同，易出现问题）
请务必使用Oracle JDK。

如果问题含有本文中所有提到的内容，一律不回复。无法理解回复意思的，请百度提升您的计算机使用能力。[/size][/b][/u][/i][/quote]
[align=center][size=5][color=green][b]{:wool_colored_lime:}====截图===={:wool_colored_lime:}[/b][/color][/size][/align]
[align=center][img]http://p1.bqimg.com/4851/57ddb50b975fa13d.png[/img][/align]

[align=center][size=5][color=#2f4f4f][b]{:wool_colored_silver:}====启动器使用介绍===={:wool_colored_silver:}[/b][/color][/size][/align]

[align=center][spoiler]
[img]http://i3.tietuku.com/c0fc789ddb85f18e.png[/img]
[img]http://i3.tietuku.com/d2758b43f5f1836a.png[/img]
[img]http://i3.tietuku.com/b8bf75b1b0ca16b2.png[/img]
[img]http://i3.tietuku.com/b2a19826332c4a80.png[/img]
[img]http://i1.tietuku.com/8696c946d6465335.png[/img][/spoiler][/align]

[align=left]在b站上搜到了一些神奇的视频教程。。（启动器还有视频教程，惊了）
1. [url=http://www.bilibili.com/video/av2946495/]http://www.bilibili.com/video/av2946495/[/url]
2. [url=http://www.bilibili.com/video/av2255080/index_5.html]http://www.bilibili.com/video/av2255080/index_5.html[/url][/align]

[align=center][size=5][color=#ff8c00][b]{:wool_colored_orange:}====代码==={:wool_colored_orange:}[/b][/color][/size][/align]
[align=left][size=4][b]代码总计(2.6.0.0)[/b][/size][spoiler]
[table=322]
[tr][td]总行数[/td][td]34082[/td][/tr]
[tr][td]代码行数[/td][td]20584[/td][/tr]
[tr][td]注释行数[/td][td]8989[/td][/tr]
[tr][td]空行数[/td][td]4164[/td][/tr]
[/table][/spoiler][/align]
[size=3][b]杀毒报告[/b][/size][spoiler]Virscan [url=http://r.virscan.org/report/be246d95f6a3c9a01745d9265b1cf258]1.9.7[/url]
[url=http://r.virscan.org/report/9454612daa416cc7f64bdbbb66b63da5]2.0.1[/url] [url=http://r.virscan.org/report/5a48ecdc534b93f43f8785571b48d38e]2.0.5[/url] [url=http://r.virscan.org/report/767029f8af03bde1e5df6b2643bfa739]2.0.7[/url]
[url=http://r.virscan.org/report/7de44d4930d9e40f56990b0dfc71b451]2.1.2[/url] [url=http://r.virscan.org/report/d937ac4029e80a861548e183ea6f068c]2.2.2[/url] [url=http://r.virscan.org/report/381f077b8e82ee7ce16b869352d9ee71]2.2.8[/url] [url=http://r.virscan.org/report/569c5da23f4051a53c7fed456dc718f6]2.2.9[/url]
[url=http://r.virscan.org/report/c4c62b871022d78b25edc4e439c0f4ea]2.3.1[/url] [url=http://r.virscan.org/report/4ecb0fbd6b8aa073bed34e0675836128]2.3.3[/url] [url=http://r.virscan.org/report/02243046bfbcd028556c4ee07cac04bf]2.3.4.11[/url] [url=http://r.virscan.org/language/zh-cn/report/53df3b0ce5afd2d5a73bdcc28bc3c79a]2.3.5.0[/url] [url=http://r.virscan.org/report/535909f1884330ef9a5a68da50a17c56]2.3.5.4[/url] [url=http://r.virscan.org/language/zh-cn/report/e68169501384d9ee7662392611feb90a]2.3.5.6[/url]
[url=http://r.virscan.org/report/6e27b686e9b4e09fc69efa73bc8bcd34]2.4.0.233[/url]
[url=http://r.virscan.org/report/1492bf9c6e11f3d590ad8761dea78386]2.4.1.6[/url] [url=http://r.virscan.org/language/en/report/479b0ed27c253769a1b312a8593e75aa]2.4.1.38[/url]
火眼 [url=http://fireeye.ijinshan.com/analyse.html?md5=f4a12745411f36f2a4801fc9654e045e&sha1=1f4828a59e0c5fbfa6fec0f2c91595f2004ba142#full]2.2.4[/url] [url=http://fireeye.ijinshan.com/analyse.html?md5=5974afe6e200399059fbe748eb11003d&sha1=d6d2f2e3ff8c3df4bf9fcf38dcf21ea2bcb0e69b#full]2.3.5.4[/url]
哈勃 [url=http://habo.qq.com/file/showdetail?md5=4ef8056d7a6b6f57fcf8993726fcb172]2.3.5.5[/url] [url=http://habo.qq.com/file/showdetail?md5=5974afe6e200399059fbe748eb11003d]2.3.5.4[/url] [url=http://habo.qq.com/file/showdetail?md5=e9568e9da4980800ecb0ea6b29659459]2.3.2.0[/url] [url=http://habo.qq.com/file/showdetail?md5=bd219357b2aecc8d6b00048cc67e0bd3]2.2.1[/url] [url=http://habo.qq.com/file/showdetail?md5=7e8bcbd3dc679e32dfc36f4fab733650]2.1.9[/url] [/spoiler]

[size=3][b]开源（没事star一下也行）：[/b][/size][url=https://github.com/huanghongxun/HMCL]https://github.com/huanghongxun/HMCL[/url]
如果您对代码有任何问题恕不回复，不了解如何使用代码只能说明您不适合GitHub/软件开源。

[color=#000000]更新记录：[/color][color=#000000]2.7.9:[/color]
[color=#000000]+ 支持1.13快照的启动
[/color][font=Tahoma][color=#000000]2.7.7:[/color][/font]
[font=Tahoma][color=#000000]* 修复“等待游戏启动”状态[/color][/font]
[font=Tahoma][color=#000000]* 修复库未下载完成时不弹出询问窗口[/color][/font]
[font=Tahoma][color=#000000]* 修复禁用后按钮的样式[/color][/font]
[font=Tahoma][color=#000000]* 修复关闭动画后仍有动画[/color][/font]
[font=Tahoma][color=#000000]* 修复重命名游戏版本[/color][/font]
[font=Tahoma][color=#000000]* 日志窗口的字体默认为Consolas[/color][/font]
[font=Tahoma][color=#000000]* 非Java 8用户现会被警告
[/color][/font][font=Tahoma][color=#000000]2.7.6:
+ 自动安装和游戏下载显示进度
+ 新按钮、下拉框、文本框和滚动条淡入淡出动画特效
+ 新启动器可见性模式：游戏启动后关闭启动器窗口并在游戏结束后打开
+ 在游戏窗口打开后再关闭启动器窗口
* 修复检查更新时的崩溃
* 在不支持透明窗口的系统中禁用透明设置
* 在浏览文件夹对话框被取消后不再执行修改操作
2.7.4:
+ 新页面切换动画特效
* 修复typesafe等库的下载
* 修复无法启动游戏
* 修复无法检测资源文件
* 修复检查更新失败时空指针异常
* 对jar签名减少自动更新失败问题
2.7.2:
* 修复切换到启动器设置时主题被自动换回橙色
* 修复制作整合包崩溃
* 修复no lwjgl64 in java.library.path
* 修订API
2.7.1:
+ 可关闭公共文件夹的选项
2.7:
+ 统一存放库和资源文件减少多个整合包带来的重复文件。
+ 新增全局配置，现在一个Profile里的所有版本都可以共用配置文件
+ 插件API
+ 新增阿里云下载源（仅下载typesafe库）
+ 恢复动画效果
* 主界面的版本下拉框菜单宽度自适应
* 消息框不太丑了
* 现在使用OpenJDK会被警告
* 修复Forge安装
* 修复导出整合包崩溃
* 修复不能拖动文件安装Mod
* 修复游戏版本文件格式错误时不能自动补全
* 修复中文用户名
* 修复了无版本时不能自动导航到游戏下载
* 忽略了下载游戏列表超时可能的崩溃
2.6.0.4
* 现在香港、澳门地区自动使用繁体中文，未知国家和地区默认使用英文
2.6.0.3~2.6.0.1:
* 修复BMCLAPI的OptiFine下载功能
+ 支持BMCLAPI的LiteLoader下载功能
* 修复澳大利亚地区官方下载源下载资源文件时无反应的情况
+ 新增越南语语言文件，改进英语语言文件语法和拼写问题（感谢dxNeil及其社区 [url=http://deviantsmc.com/]http://deviantsmc.com/[/url]）
* 修复资源文件下载失败的问题（https->http）
* 修复Forge列表获取失败的问题
* 修复Forge版本自动补全资源文件时补全1.6版本资源的问题
* 清理代码，体积更小
2.6.0.0:
* 启动器和游戏设置界面使用背景图
* 主页版本下拉框菜单宽度调大
* 直接从2.4.1.450更新而来（也就是删了广告）
* 更改文件目录选择对话框的样式
[/color]

[align=center][color=royalblue][b][size=5]{:wool_colored_blue:}====下载链接===={:wool_colored_blue:}[/size][/b][/color][/align]使用更加人性化的HMCL 3.0目前处于开发状态，拥有更完善的功能，支持CurseForge，MultiMC整合包导入。[/font][url=https://ci.to2mbn.org/job/HMCLKotlin/]https://ci.to2mbn.org/job/HMCLKotlin/[/url][font=Tahoma]

[b]下载地址（EXE文件 & Windows用户）[/b]
[url=http://pan.baidu.com/s/1cEcBLW]http://pan.baidu.com/s/1cEcBLW[/url]
[b]如果你是Ubuntu/Mac用户亦或是想要通用版Jar的链接：[/b]
[url=http://pan.baidu.com/s/1kULB5av]http://pan.baidu.com/s/1kULB5av[/url][/font]
[font=Tahoma]TO2MBN[/font]
[url=https://ci.to2mbn.org/job/HMCL/]https://ci.to2mbn.org/job/HMCL/[/url][font=Tahoma]
Mega
[url=https://mega.nz/#F!hwwFTQQZ!wx4SeVUYl2fwf4Ho0J_6JA]https://mega.nz/#F!hwwFTQQZ!wx4SeVUYl2fwf4Ho0J_6JA[/url]
Dropbox
[url=https://www.dropbox.com/sh/ff94kldq0xbzrqr/AAB4iwoCPX-MiYCaYsUfuGqVa?dl=0]https://www.dropbox.com/sh/ff94kldq0xbzrqr/AAB4iwoCPX-MiYCaYsUfuGqVa?dl=0[/url]
开发版本（下载此版本您可以快速获得最新特性以及最新Bug修复）
[/font][font=Tahoma][color=#336699][url=https://ci.to2mbn.org/job/HMCL/]https://ci.to2mbn.org/job/HMCL/[/url][/color][/font]

如果你觉得这个启动器不错就评个分吧！
[align=center][align=left][img=360,164]https://t.williamgates.net/image-410E_54707FD4.jpg[/img][/align]
[align=left]（加人气是不扣自己人气的，万分感谢哦）[/align][/align]
```