---
title: Hexo-Githubpages blog 搭建教程
date: 2026-01-27 21:20:41
tags: [技术, Hexo]
---

# Hexo + GitHub Pages 个人博客搭建教程

## 1. 环境准备

- **Node.js**: 运行环境。
    
- **Git**: 代码提交工具。
    
- **GitHub 账号**: 用于托管静态页面。
    

## 2. 安装与初始化

在 PowerShell 中操作时，建议使用管理员身份运行以避免权限问题。

PowerShell

```
# 1. 全局安装 Hexo 命令行工具
npm install -g hexo-cli

# 2. 创建并进入博客目录（避开盘符根目录以防 EPERM 报错）
mkdir E:\BlogProject
cd E:\BlogProject

# 3. 初始化博客（若网络不佳，建议使用 npx 强制启动）
npx hexo init Myblog
cd Myblog

# 4. 安装依赖
npm install
```

## 3. 本地预览

PowerShell

```
npx hexo s
```

访问 `http://localhost:4000` 即可看到初始页面。

## 4. 关联 GitHub 仓库

1. 在 GitHub 上新建仓库，推荐命名为 `用户名.github.io`。
    
2. 修改根目录下的 `_config.yml` 文件底部：
    

YAML

```
deploy:
  type: git
  repo: https://github.com/你的用户名/你的用户名.github.io.git
  branch: main
```

> **注意**：冒号后必须有**空格**，否则会触发 `YAMLException`。

## 5. 部署上线

PowerShell

```
# 1. 安装部署插件
npm install hexo-deployer-git --save

# 2. 一键三连部署
npx hexo clean
npx hexo g
npx hexo d
```

## 6. 更换 Butterfly 主题

由于网络克隆经常失败，建议采用**手动模式**：

1. **下载**：从 GitHub 下载 [Butterfly 主题 ZIP 包](https://www.google.com/search?q=https://github.com/JerryC808/hexo-theme-butterfly)。
    
2. **安置**：解压并重命名为 `butterfly`，放入 `themes/` 文件夹。
    
3. **插件**：在博客根目录运行：
    
    `npm install hexo-renderer-pug hexo-renderer-stylus --save`
    
4. **启用**：修改站点 `_config.yml` 中的 `theme: butterfly`。
    

## 7. 一些问题

- **权限问题**：报错 `EPERM` 时，请以管理员身份运行 PowerShell，且不要在盘符根目录（如 `E:\`）直接初始化。
    
- **脚本限制**：若无法运行 hexo，执行 `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser`。
    
- **网络问题**：若 `git clone` 或 `npx hexo d` 连不上 GitHub，请检查或重置 git 代理：
    
    `git config --global --unset http.proxy`
    
- **格式问题**：`_config.yml` 修改后若报错 `YAML Exception`，请检查冒号后面是否漏掉了空格。
    




