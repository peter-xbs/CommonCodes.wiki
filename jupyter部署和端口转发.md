


### 远端Jupyter运行前配置
```
jupyter-notebook --generate-config
```
将生成~/.jupter/jupyter_notebook_config.py文件

执行编辑
```
c.NotebookApp.ip = '*'
c.NotebookApp.open_browser = False
c.NotebookApp.port=8889
c.NotebookApp.allow_remote_access = True
```
jupyter-notebook password 设置密码

### 远端jupyter运行
```
jupyter-notebook --allow-root
```
### 本地ssh命令实现端口转发
* REF: https://wangdoc.com/ssh/port-forwarding.html
```
# ssh -L local-port:target-host:target-port tunnel-host 
```
输入远端ECS密码即可
或者使用下图更友好的方式建立一个shell脚本运行进行转发
```
#!/usr/bin/expect

spawn ssh -N -f -L localhost:port_local:localhost:port_server user@host

expect "assword:"

send "xxx\r"
```

interact