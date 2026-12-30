# security-notes

> 网络安全学习笔记 —— 记录从零基础到打靶场、写复现的过程。

---

## 关于我

| 项 | 内容 |
| --- | --- |
| 身份 | 2028 届本科生（计算机相关专业） |
| 目标 | 2027 年秋招进入安全岗（渗透测试 / 安全服务方向） |
| 学习起点 | 2026 年 12 月 |

## 目录

| 目录 | 内容 | 状态 |
| --- | --- | --- |
| [`03-靶场/portswigger/`](./03-靶场/portswigger/) | PortSwigger Web Security Academy 靶场笔记，按完成顺序编号 | 进行中 |
| `01-基础/` | HTTP 协议、Burp 使用、SQL 语法 | 规划中 |
| `02-DVWA/` | DVWA 低难度关卡 | 规划中 |
| `04-CVE复现/` | 公开漏洞本地复现 | 规划中 |
| `05-SRC/` | SRC 漏洞报告 | 规划中 |
| `00-速查/` | SQL 注入、XSS 等速查表 | 规划中 |

## 进度

| 日期 | 靶场 | 笔记 |
| --- | --- | --- |
| 2026-12-08 | SQL injection vulnerability in WHERE clause allowing retrieval of hidden data | [001](./03-靶场/portswigger/001-sql注入-隐藏数据.md) |

当前：已完成 1 个 PortSwigger lab，持续更新中。

## 笔记格式

每篇包含：基本信息 / 漏洞原理 / 复现步骤（截图）/ Payload / 复现结果 / 危害 / 修复建议 / 我的疑问

## 原则

- 不跳题、不抄答案；打不出来先看提示阶梯
- 每篇附可复现的 payload 和带地址栏的截图
- 每完成 1 个 lab 写 1 篇并提交
