![image](https://github.com/user-attachments/assets/89c1d932-eac5-4586-bc40-a9b6506ed5b0)

2024最新 v2rayN 下载及入门使用教程

v2rayN 是 v2ray 系列为 Windows 电脑设计开发的图形化操作应用软件，具备强大功能并支持多种代理协议，包括VMess、VLESS、Trojan、Socks、Shadowsocks等。对于新手们来说使用非常的方便快捷，在本篇教程我们教大家如何配置使用v2rayN，来快速实现代理上网的功能。

官网下载
***


v2rayN官网下载地址：https://github.com/2dust/v2rayN/releases 

蓝奏云下载地址：https://wwdd.lanzouw.com/iwBkj2hwy6sf

前往官方的下载界面后我们可以看到如下的不同版本号的下载内容。
![image](https://github.com/user-attachments/assets/1f857806-e6a2-464a-83db-07d747a885ae)

版本选择

可以看到上图显示当前最新的版本号是6.29，是处于pre-release状态（预发布）。一般来说选择预发布状态的安装包具有最新的功能，但稳定及兼容性较弱，如果下载下来无法使用或者不兼容可以在下载页面往下拉到，找到 Latest 版本（最新发布版）安装。
安装包选择

在下载安装包栏中有很多 zip 压缩包选择，我们推荐第一次安装的用户下载 

●v2rayN-With-Core.zip 压缩包。安装时会自动提示安装[Microsoft .NET 6.0 Desktop Runtime]。

●v2rayN-With-Core.zip :包含所有Core文件，如您第一次请下载此包

●v2rayN-With-Core-SelfContained.7z:包含所有Core文件；独立包，不需要下载安装[Microsoft .NET 6.0 Desktop Runtime]

●v2rayN-32.zip:不包含Core文件

●v2rayN-arm64.zip:不包含Core文件

软件安装
![image](https://github.com/user-attachments/assets/a4d2f323-8e1b-4acd-b579-5f1c907978ae)

最新的软件安装压缩包，解压后文件如图，推荐将文件夹放在非系统盘。

首次安装点击 v2rayN 的 exe 应用程序，因软件依赖于 Microsoft .Net 的软件包，所以当们运行 V2ryN的安装包时，会提示我们需要先安装它的依赖包，我们根据提示点击下载，会自动触发下载任务。如下图：
![image](https://github.com/user-attachments/assets/15d0ead4-7724-4af1-a465-8aa73281d44c)

当 Microsoft .Net的软件包下载后完成安装，我们再次鼠标右键单击以管理员身份运行 v2rayN 即可开始使用。
再次提示如果无法下载可直接选择下载v2rayN-With-Core-SelfContained.7z安装使用。
v2rayN 节点

在下载好软件并安装成功后，我们还需要获取一个节点才能够正常使用。此类节点又分为自建及购买机场订阅。
如果想要自建节点可以查看教程：https://clashxhub.com/banwagon-v2ray/ 。这种一般推荐有点技术能力的同学搭建。一般来说我们推荐新手使用机场订阅服务。

使用教程

接下来的的配置教程我们以fengyeyun的机场节点为例。首先登录机场网站，主界面如下图：
![image](https://github.com/user-attachments/assets/6022bda3-7b33-4d58-9d79-54f0c02fc1de)


获取节点信息

登录注册的账号，找到我们订阅的地址，如图：
![image](https://github.com/user-attachments/assets/76e90d99-8b06-4291-9276-79c47fccfe90)

配置订阅信息

在软件打开的主界面上点击 + 号按钮，在弹窗中别名上随便写上方便记忆的名字，可选地址（url）粘贴我们复制的节点订阅地址，输入完毕后点击确定。
![image](https://github.com/user-attachments/assets/2e5f2854-e121-4a83-9088-ce69539c564b)

操作完成后，界面还是显示空白，需要我们手动刷新下节点，点击订阅分组，选择更新全部订阅（不通过代理）,就可以看到我们所有的节点信息了。
![image](https://github.com/user-attachments/assets/55c4cef2-0157-44f8-9eed-1416ab3ea70d)

手动配置节点

使用机场订阅配置完成的可以跳过此步骤，针对机场没有直接提供订阅的节点链接，提供的可能是以Vmess、ss的协议信息则需要自己手动，具体入口在点击服务器点击添加对应协议的服务器信息。如下图：
![image](https://github.com/user-attachments/assets/aa91e8cd-36b7-4f81-9103-da3feea98087)

开启代理

接下里在节点列表中，我们我们右键选中某个节点，将其设为活动服务器，然后在软件的底部将系统代理设置为自动配置系统代理。
![image](https://github.com/user-attachments/assets/db36e717-fe9e-45fd-99c5-c4c317bdf23d)

如果正常的话，这个时候就能够正常访问外网了。
v2rayN 设置

在V2rayN能够正常使用后，我们在看看其他设置，这样可以让我们之后能够更好的使用软件。
在软件的界面底部我们可以看到主要有三个设置栏分别是：开启/关闭Tun模式、系统代理、路由。
![image](https://github.com/user-attachments/assets/bec9e917-ac81-4cec-b063-bd3f8083a1bb)

Tun模式

默认关闭，一般我们不会开启tun模式，除非在路由为全局模式下还是无法访问或者使用软件时才打开Tun模式。Tun模式的主要工作原理是：
对于不遵循系统代理的软件，开启 TUN 模式会为电脑设置一个虚拟网卡，接管其流量并交由软件处理。
所以，一般我们不需要过多关心Tun模式，只有在某些软件无法打开时使用。
系统代理

系统代理分为：清除系统代理、自动配置系统代理、不改变系统代理、PAC模式
●清除系统代理：关闭代理，恢复原先的网络。
●自动配置系统代理：开启代理
●不改变系统代理：什么都不做.作用就是保留其他软件设定的代理
●PAC模式：也就是智能分流模式，根据规则去匹配你访问的网站，仅加速国外网站，国内网站不受影响。
日常使用时推荐自动配置系统代理即可。
路由

●全局: 所有数据都走代理出站
●黑名单：除了黑名单内的网站，其余网站都通过节点服务器代理上网
●绕过大陆: 从geo文件中判断目标是否cn的,如果是走直连出站,其他走代理出站(局域网也已绕过)
总结下，在我们平时使用过程中保持一下选择即可：
●系统代理 选择 自动配置系统代理
●路由高级功能 选择 绕过大陆
其他问题

Q:如何开启开机启动？
A:在设置→参数设置→v2rayN设置中开启开机启动即可。
![image](https://github.com/user-attachments/assets/574d5200-4ea1-44e9-aa25-6604bf0245f7)


Q:V2rayN支持哪些协议？
A:VMess、VLESS、Trojan、Socks、Shadowsocks等代理协议。



