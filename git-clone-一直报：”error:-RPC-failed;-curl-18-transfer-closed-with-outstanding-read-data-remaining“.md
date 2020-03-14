### git clone 一直报：”error: RPC failed; curl 18 transfer closed with outstanding read data remaining“
git 报这个一般是因为，github限制了大小，太大的包无法clone下来。
所以网上很多方法是修改config的大小：
```
git config --global http.postBuffer 524288000
```

但是经过实践，这个方法解决不了我的问题。所以使用以下方法：
```
 //先clone浅层次的东西
 $ git clone /github_com/project --depth 1 
 //结束后，进入到项目里面
 $ cd /project 
 //下载其他文件，如果执行一次仍然报这个错，则多执行几次。
 $ git fetch --unshallow

```