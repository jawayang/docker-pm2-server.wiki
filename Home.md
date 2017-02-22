## 指令參考：

建立 image
```
$ docker build --rm -t james/pm2 .
```
執行 container
```
$ docker run -it -p 80:80 -p 443:443 -p 43554:43554 --name nodeServer james/pm2  
```