由于个人时间有限，目前Webdav仅测试过IIS、alist、tfcenter和123pan，其他可能会出现问题，欢迎大家提issue，我会尽快修复🙂

### Openlist / Alist

当使用Openlist / Alist作为服务端时，应注意Url格式为 `http[s]://domain:port/dav/`，如果漏掉了`/dav`会连接失败

#### 其他

1. https暂不支持自签证书
2. 尽量不要使用匿名登录，匿名登录Webdav大概率会失败
