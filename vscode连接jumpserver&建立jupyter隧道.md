#### 连接含跳板机的远程主机：

* 参考：https://kb.fit2cloud.com/?p=48
![image](https://github.com/peter-xbs/CommonCodes/assets/23775636/e072f95b-187a-4601-9a58-d9a1b7ea2bf2)

& .ssh/config文件含义
![image](https://github.com/peter-xbs/CommonCodes/assets/23775636/14b2173b-50ad-4f21-9f74-843e5a1ab8c4)

#### 为jupyter建立隧道
* 由于有跳板机的存在，如果vscode已连接，可以借助vscode的功能来执行
![image](https://github.com/peter-xbs/CommonCodes/assets/23775636/63ccbea9-ee5a-4b4d-907f-2c4da5a7506d)

* 点击PORT
远端jupyter启动服务后，会形成端口，将这个端口添加到vscode中，本地localhost:port即可访问远端jupyter服务。
![image](https://github.com/peter-xbs/CommonCodes/assets/23775636/60e74fc9-3096-4b51-ae40-3e50081c3fb5)
