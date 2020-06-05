## 系统相关
### 通讯连接
#### SSH连接问题
* 错误提示 ` WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!`  
[解决](https://blog.csdn.net/weixin_40712763/article/details/82292185)  
在PC终端输入`ssh-keygen -R "你的远程服务器ip地址"` 清楚本地缓存。