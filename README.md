# readme.md

本项目是作为个人(非专业前端开发者)使用 ai 工具完成前端设计落实到可以运行的的练习项目笔记, 目标是使用 ai 快速的从想法到落实具体实现.

主要使用了以下工具(3个):
> [opendesign](https://github.com/nexu-io/open-design)
> [opencode](https://opencode.ai)
> [paper-design](https://paper.design)

## 🚨 解决的问题

直接使用 ai 写页面的时候, 随着项目的页面增多, 页面风格的一致性越来越差, 从开始就没有一个设计系统, 也没有一个设计规范, 导致 ai 生成的页面风格不一致, 甚至同一个页面的不同部分风格也不一致.

## 💡 设计 SOP (ideal 阶段)

step 1 整理下目标 example: 
```
1. 什么产品 
2. 承载形式: web 端? app?
3. 目的: 解决什么问题? 满足什么需求?
4. 功能扩展性设计
```

step 2 初步落实

这一步是为了明确自己喜欢的设计风格

使用 opendesign 选择喜欢的设计体系, 作为后续设计的基础

<img src="./.assets/step-2-01.png" alt="opendesign" width="255" height="400" />

微调相关的页面生成 [html](./stage-records/02-first%20attempt/eduadmin-dashboard-v2.html)

step 3 生成设计系统

使用 `opencode` or `claude code` 使用 `skills` 利用相关的 html 生成相应的设计系统, 包括颜色、字体、组件等

## 🤖 Paper-Design Implement
