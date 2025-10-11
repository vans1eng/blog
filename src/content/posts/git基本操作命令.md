---
title: git基本操作命令
published: 2025-10-05
description: 'git必用命令'
image: ''
tags: [git]
category: '编程'
draft: false 
lang: ''
---

## 配置用户名和邮箱
>初次使用时配置
```cmd
git config --global user.name "username"

git config --global user.email user@example.com
```

## 创建仓库
>使用`init`在想要创建仓库的文件夹中打开git bash
```cmd
git init
```

## 克隆仓库
>使用`clone`复制GitHub仓库
```cmd
git clone https://github.com/example/project.git
```

## 操作文件/目录
>使用`add`来跟踪一个文件或者目录
```cmd
git add <name>
```
>使用`rm`来删除一个文件或者目录
```cmd
git rm <name>
```
:::tip
在`rm`语句中使用`--cache`选项取消跟踪但不删除文件或者目录
:::
```cmd
git rm --cache <name>
```
>对一个已跟踪的文件使用`add`将该文件标记为缓存状态
```cmd
git add <file-name>
```
>使用`reset HEAD`取消缓存状态
```cmd
git reset HEAD <file-name>
```
>使用`commit`来提交此次修改
```cmd
git commit
```
输入`i`进入修改模式，写入更新内容
按下`esc`后输入`:wq`退出并保存
:::tip
使用`commit -m`可以简洁地提交修改
:::
```cmd
git commit -m 'message'
```
>使用`reset head~ --soft`来取消本次提交
:::warning
不能撤回第一次提交
:::

## 查看文件状态
>使用`status`来查询文件状态
```cmd
git status
```
>使用`diff`来查询文件具体修改内容
```cmd
git diff
```
>使用`log`来查询历史提交
```cmd
git log
```
:::tip
使用`log --pretty`模式来美化输出

使用`log --graph`模式来以图形化形式输出
:::
```cmd
git log --pretty=oneline
git log --graph
```

## 远程操作仓库
>使用`remote`