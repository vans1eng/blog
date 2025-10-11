---
title: git clone时出现连接错误
published: 2025-10-05
description: 'git clone时出现Failed to connect to github.com port 443 after 21097 ms: Could not connect to github.com报错'
image: ''
tags: [git,网络连接,报错]
category: '编程'
draft: false 
lang: ''
---

># 解决方法
## 开了vpn的情况
```shell
git config --global http.proxy http://127.0.0.1:7897

git config --global https.proxy https://127.0.0.1:7897

ipconfig/flushdns
```

## 没开vpn的情况
```shell
git config --global --unset http.proxy

git config --global --unset https.proxy

ipconfig/flushdns
```
### [文章来源](https://blog.csdn.net/weixin_43278612/article/details/144727935)