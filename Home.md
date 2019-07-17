请点击右侧菜单进入相应文档。

私有部署详细步骤

- 1  下载服务端程序

` git clone https://github.com/starrtc/starrtc-server.git`

如果下载速度慢，可以使用`git clone https://gitee.com/starRTC/starrtc-server.git`

下载完成后，进入目录`cd starrtc-server ` 会看到2个目录。一个是“do-not-support-web”，这个目录里面的程序只支持Android,iOS和Win PC，不支持web端。另一个是“web-supported”，这个目录里面是所有平台（Android,iOS，Win PC和web）都支持的。

根据自已的情况进入相应目录，下面我们以全平台支持的“web-supported”为例,进入目录
`cd web-supported`

进入目录后，里面有个start.sh是一键启动所有服务端的脚本。由于服务器程序会写日志，需要权限，所以最好以root用户启动服务端程序，

切换为root用户命令：`sudo su`, 查看当前用户命令：`whoami`，如果输出为root说明切换成功。

我们给脚本加上执行权限后，运行即可。`chmod +x *.sh && ./start.sh`

如果想确认服务端程序是否已成功启动，可以通过命令` ps -aux | grep Server`看看是否有相应的服务端进程(下图中因为没有启动录制服务端，有8个进程)

![](https://github.com/opensourceworker/assets/raw/master/2019/07/server_state.png)

- 2 开放端口
测试时为了方便，建议先关闭防火墙，测试通过后再详细配置防火墙规则。

CentOS7关闭防火墙：`systemctl stop firewalld`， CentOS6关闭防火墙： `service iptables stop`

如果服务器在阿里云或腾讯云上，还需要配置好安全组。

阿里云：配置入方向规则，出方向不用配置，测试时先全部放开：即协议类型选择“全部”，授权对象填“0.0.0.0/0”（表示所有IP地址）。具体请参考：https://help.aliyun.com/document_detail/25471.html

- 3 服务端部署好后，可以下载各个客户端示例程序进行测试，所有端是互通的。

安卓：https://github.com/starrtc/starrtc-android-demo 或https://gitee.com/starRTC/starrtc-android   设置里面改ip

iOS:https://github.com/starrtc/starrtc-ios-demo 或https://gitee.com/starRTC/starrtc-ios

Web（带音视频功能）：https://github.com/starrtc/starrtc-web-demo 或 https://gitee.com/starRTC/starrtc-web

web（不带音视频功能，只有im示例）：https://github.com/starrtc/starrtc-webim-demo 或https://gitee.com/starRTC/starrtc-webim

win pc：https://github.com/starrtc/starrtc-windows-demo 或 https://gitee.com/starRTC/starrtc-windows  修改param.ini配置文件

- 4 两端无法互通时，怎么排查？
 首先看你测试的什么功能，如果是im消息，就看msgServer的日志，如果是群消息，就看groupServer的日志，如果是创建直播，创建会议，就看liveSrcServer的日志，可以用命令`tail -f msgServer.log ` 实时查看日志输出，如果在客户端上做相应的操作，后台日志没有任何刷新，可以肯定是网络不通导致的。如果是vmware，请使用桥接网络。请自行查防火墙和安全组规则配置。

- 5 客户端集成文档在哪里？
https://docs.starrtc.com/en/docs/ 左侧有安卓，ios，web和pc的集成文档

- 6 服务端开发文档在哪里？
https://docs.starrtc.com/en/docs/aec-index.html 示例代码在 https://github.com/starrtc/starrtc-server/tree/master/server-api

- 7 如果列表无法获取，请检查服务端starrtc.conf配置文件的内容（默认是注释状态，表示没有开启aecurl），然后看看各客户端设置里面的aecURL
是什么状态。如果服务端没有打开（即是注释状态），各客户端也必须关闭。如果客户端想开启这个aecURL，服务端必须将aecurl前面的注释去掉。开启aecurl,并重启服务端程序。重启命令 `./stop.sh && ./start.sh`


问题反馈（请将每问答案给出）：

- 1  哪2端进行测试的，比如是Android和web互测，还是Android和iOS互测？是不是自已搭建的服务端程序？




