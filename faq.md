---
- 1 确保server端是最新版本。
- 2 web端确保chrome浏览器为最新版本。

问题反馈（请将每问答案给出），请尽量在github上提issue反馈：

- 1  哪2端进行测试的，比如是Android和web互测，还是Android和iOS互测？是不是自已搭建的服务端程序？

- 2 如果是web端，是什么浏览器，版本是多少，是手机上的浏览器还是pc，mac上的浏览器？

Server端常见问题
---

Android端常见问题
---

iOS端常见问题
---

web端常见问题
---

WIN PC端常见问题
---

其它常见问题
---
-  客户端集成文档在哪里？

https://docs.starrtc.com/en/docs/ 左侧有安卓，ios，web和win pc的集成文档

-  服务端开发文档在哪里？
https://docs.starrtc.com/en/docs/aec-index.html 示例代码在 https://github.com/starrtc/starrtc-server/tree/master/server-api

-  两端无法互通时，怎么排查？
 首先看你测试的什么功能，如果是im消息，就看msgServer的日志，如果是群消息，就看groupServer的日志，如果是聊天室，就看chatRoomServer的日志，如果是观看，就看liveVdnServer的日志，如果是创建直播，创建会议，创建小班课，就看liveSrcServer的日志，可以用命令`tail -f msgServer.log ` 实时查看日志输出，如果在客户端上做相应的操作，后台日志没有任何刷新，可以肯定是网络不通导致的。请自行查防火墙和安全组规则配置。

- 7 群列表，直播列表，会议等列表无法获取
请检查服务端starrtc.conf配置文件的内容（默认是注释状态，表示没有开启aecurl），然后看各客户端设置里面的aecURL
是什么状态。如果服务端没有开启aecurl（即注释状态），各客户端也必须关闭。如果客户端想开启这个aecURL，服务端必须将aecurl前面的注释去掉以开启aecurl,并重启服务端程序。重启命令 `./stop.sh && ./start.sh`
