---
title: "Mac 后端环境配置全记录"
date: 2026-12-21
tags: ["Mac", "Java", "环境配置"]
categories: ["技术"]
draft: false
---

新 Mac 到手，Java 后端开发环境从零配一遍：Homebrew、JDK 21、Maven、Node、MySQL、Redis、Docker、IDEA。适用于 Apple Silicon 芯片。

## 1. Homebrew（先装这个）

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

装完按提示执行（M 芯片路径是 `/opt/homebrew`）：

```bash
echo >> ~/.zprofile
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
```

## 2. 一把装齐开发工具

```bash
brew install openjdk@21 maven node mysql redis
brew install --cask docker intellij-idea maccy
```

- openjdk@21：Java 21 长期支持版
- maven：Java 构建工具
- node：前端和工具链用
- mysql / redis：本地数据库和缓存
- docker：Docker Desktop
- intellij-idea：IDE
- maccy：剪贴板历史，Shift+Command+C 呼出

Git 系统自带，不用装。

## 3. 配置 JAVA_HOME（容易漏的一步）

Homebrew 的 openjdk@21 不会自动注册到系统，先做软链接（会让你输开机密码，输入时不显示字符，输完回车）：

```bash
sudo ln -sfn /opt/homebrew/opt/openjdk@21/libexec/openjdk.jdk /Library/Java/JavaVirtualMachines/openjdk-21.jdk
```

再配 JAVA_HOME：

```bash
echo 'export JAVA_HOME=$(/usr/libexec/java_home -v 21)' >> ~/.zshrc
source ~/.zshrc
```

## 4. 启动服务

```bash
brew services start mysql
brew services start redis
```

这样开机自动启动。Docker 装完打开一次 Docker Desktop，等启动完成。

## 5. 验证一遍

```bash
java -version    # 显示 21
mvn -version
node -v
redis-cli ping   # 回 PONG
mysql -u root    # 能进入 MySQL
docker ps        # 能列出容器（空也行）
```

## 6. 常用命令

```bash
brew update                 # 更新 Homebrew
brew upgrade                # 升级所有包
brew services list          # 看服务状态
brew services stop mysql    # 停 MySQL
brew services stop redis    # 停 Redis
```

## 小贴士

- dmg 装完把磁盘图标右键「推出」，安装包删掉不影响软件
- 桌面不显示磁盘图标：访达 → 设置 → 通用，去掉「外置磁盘」
- Maccy 记得勾选「自动粘贴」，并允许辅助功能权限
