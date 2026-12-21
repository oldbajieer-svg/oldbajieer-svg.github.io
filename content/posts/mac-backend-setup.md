---
title: "Mac 后端环境配置全记录"
date: 2026-12-21
tags: ["Mac", "Java", "环境配置"]
categories: ["技术"]
draft: false
---

新电脑到了。Java 后端那一套重新配一遍，记一下，省得下次又忘。

## 先装 Homebrew

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

装完它会让你敲两行，照着敲就行。M 芯片的路径是 `/opt/homebrew`，别写错。

```bash
echo >> ~/.zprofile
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
```

## 一把装齐

```bash
brew install openjdk@21 maven node mysql redis
brew install --cask docker intellij-idea maccy
```

Java 21、Maven、Node、MySQL、Redis、Docker、IDEA。Maccy 是剪贴板历史，Shift+Command+C 呼出来，挺好用。

Git 系统自带，不用装。

## JAVA_HOME 这个坑

brew 装的 JDK 不会自动注册，`java -version` 可能不对。先做个软链接：

```bash
sudo ln -sfn /opt/homebrew/opt/openjdk@21/libexec/openjdk.jdk /Library/Java/JavaVirtualMachines/openjdk-21.jdk
```

输密码的时候屏幕上不显示字符，别慌，输完回车就行。

再配 JAVA_HOME：

```bash
echo 'export JAVA_HOME=$(/usr/libexec/java_home -v 21)' >> ~/.zshrc
source ~/.zshrc
```

## 把服务开起来

```bash
brew services start mysql
brew services start redis
```

这样开机自己启动。Docker 打开一次，等它转完。

## 检查一下

```bash
java -version    # 21 就对了
mvn -version
node -v
redis-cli ping   # 回 PONG
mysql -u root    # 能进去就行
docker ps
```

都正常就配完了。

## 常用命令

```bash
brew update                 # 更新
brew upgrade                # 升级所有包
brew services list          # 看服务状态
brew services stop mysql    # 停 MySQL
brew services stop redis    # 停 Redis
```

## 几个小事

dmg 装完把磁盘图标右键推出，安装包删了没事。

桌面老有磁盘图标看着烦：访达 → 设置 → 通用，把「外置磁盘」去掉。

Maccy 记得勾自动粘贴，还要给辅助功能权限，不然粘贴不了。

就这些。配完开 IDEA 写代码吧。
