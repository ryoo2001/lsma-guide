# AI 应用与终身学习题（满分 10 分）

## 目录

- [1. 提示词五要素](#1-提示词五要素)
- [2. 通用提示词模板](#2-通用提示词模板)
- [3. 结合本项目的示例](#3-结合本项目的示例)
  - [3.1 DNS 场景](#31-dns-场景)
  - [3.2 MariaDB 主从场景](#32-mariadb-主从场景)
  - [3.3 LVS-DR 场景](#33-lvs-dr-场景)
  - [3.4 Zabbix 场景](#34-zabbix-场景)
- [4. AI 输出必须验证](#4-ai-输出必须验证)
  - [4.1 风险控制四步](#41-风险控制四步)
  - [4.2 本项目中的验证命令](#42-本项目中的验证命令)
  - [4.3 不能让 AI 编造的内容](#43-不能让-ai-编造的内容)
- [5. AI 的作用和局限](#5-ai-的作用和局限)
  - [5.1 能做什么](#51-能做什么)
  - [5.2 不能替代什么](#52-不能替代什么)
- [6. 终身学习规划](#6-终身学习规划)
- [7. 考场答题范文](#7-考场答题范文)

---



## 1. 提示词五要素

一个好的提示词包含：

```text
角色：让 AI 扮演什么专家。
任务：明确要完成什么。
上下文：给系统版本、服务版本、IP、已有配置或报错。
约束：限定命令、版本、禁止编造、先备份等。
输出格式：要求按步骤、表格、配置文件、排错顺序输出。
```

记忆：

```text
给身份、说任务、带背景、立规矩、定格式。
```

---

## 2. 通用提示词模板

```text
你是一名熟悉 Rocky Linux 9 的 Linux 运维工程师。

我需要你帮我完成【任务】。

环境信息：
- 操作系统：Rocky Linux 9
- 服务：BIND / Nginx / MariaDB / LVS / Keepalived / Zabbix
- 主机和 IP：按题目或主机表填写
- 已有配置或报错：粘贴真实内容

要求：
- 不要编造 IP、密码、binlog File、Position 等动态值
- 只使用当前环境支持的命令
- 涉及配置变更时先提醒备份
- 给出语法检查、验证命令和常见排错方向

输出格式：
1. 操作步骤
2. 核心配置
3. 验证命令
4. 常见故障与处理
```

---

## 3. 结合本项目的示例

### 3.1 DNS 场景

```text
你是熟悉 BIND 的 Linux 运维工程师。
请根据以下环境，帮我检查智能 DNS View 配置思路：
内网网段 10.4.1.0/24，域名 yuuyan.101.com，内网用户可以解析 www 和 oa，外网用户只能解析 www。
请按 named.conf、内网 zone、外网 zone、named-checkconf、dig 验证命令输出。
注意不要编造我没有给出的 IP。
```

### 3.2 MariaDB 主从场景

```text
你是 MariaDB 主从复制排错专家。
从库 SHOW SLAVE STATUS\G 中 Slave_IO_Running: No，Last_IO_Error 如下：【粘贴真实错误】。
请按网络、防火墙、复制用户、MASTER_HOST、MASTER_LOG_FILE 和 MASTER_LOG_POS 的顺序排查。
不要编造 File 和 Position，说明它们必须来自主库 SHOW MASTER STATUS。
```

### 3.3 LVS-DR 场景

```text
你是熟悉 LVS-DR 的 Linux 运维工程师。
客户端访问 VIP 超时，但 ipvsadm -Ln 能看到规则。
请按以下顺序给出排查命令和判断标准：
1. 检查 Director 的 VIP 和 LVS 规则
2. 检查 Real Server 的 lo:VIP
3. 检查 ARP 抑制
4. 检查 Web 服务和防火墙
5. 用普通客户端 curl VIP 验证
```

### 3.4 Zabbix 场景

```text
你是熟悉 Zabbix 7.0 的监控工程师。
我需要为项目 7 的 MariaDB、NFS、LVS、Nginx、Web 主机设计自动注册。
请输出 HostMetadata、主机组、模板、触发器和企业微信告警动作规划。
注意 MySQL 主从状态来自 MySQL by Zabbix agent 模板，slave_status 值可能是 Yes/No，不要手写错误表达式。
```

---

## 4. AI 输出必须验证

AI 只能辅助整理思路，不能替代人工判断。在 Linux 运维中尤其要注意：命令执行后可能直接影响服务可用性，AI 给的命令有时对版本或环境不适用，必须自己看懂再执行。

### 4.1 风险控制四步

```text
1. 先理解：看懂每条命令和配置项。
2. 先备份：cp 配置文件 .bak，必要时做虚拟机快照。
3. 先测试：在测试环境执行语法检查和访问验证。
4. 再上线：确认可回滚后再应用到正式环境。
```

### 4.2 本项目中的验证命令

```bash
sshd -t
named-checkconf /etc/named.conf
named-checkzone 域名 区域文件
nginx -t
httpd -t
keepalived -t -f /etc/keepalived/keepalived.conf
ipvsadm -Ln
SHOW SLAVE STATUS\G
zabbix_get -s Agent-IP -k agent.ping
```

### 4.3 不能让 AI 编造的内容

```text
IP、主机名、VIP —— 这些是你自己环境里的值，AI 不知道。
数据库密码、Webhook 地址 —— 敏感信息，也不应该喂给 AI。
MariaDB MASTER_LOG_FILE 和 MASTER_LOG_POS —— 必须来自主库 SHOW MASTER STATUS 的真实输出，每次不一样。
Zabbix 真实监控项的 key —— 不同版本的 Zabbix 模板 key 可能有差异，AI 容易给错。
证书路径、网卡名、实际业务域名 —— 都和你具体环境绑定，AI 猜的不可信。
```

---

## 5. AI 的作用和局限

### 5.1 能做什么

```text
整理部署步骤。
根据报错给排查顺序。
生成配置模板。
解释原理图和访问流程。
把项目材料整理成复习提纲。
```

### 5.2 不能替代什么

```text
不能替代对生产环境风险的判断。
不能替代真实命令验证。
不能自动知道当前服务器的真实 IP、密码、端口和服务状态。
不能保证生成配置完全符合本机版本。
```

---

## 6. 终身学习规划

```text
短期：掌握 Linux 基础命令、网络服务、Apache/Nginx、MariaDB、DNS、NFS、LVS、Keepalived、Zabbix。

中期：学习 Shell 脚本、Ansible 自动化、Docker、Kubernetes、CI/CD 和常见云平台。

长期：向 SRE 或运维开发方向发展，掌握监控告警、容量规划、故障演练和自动化平台建设。

学习方法：动手实验 + 阅读官方文档 + 记录故障案例 + 用 AI 辅助总结，但关键配置必须自己验证。
```

---

## 7. 考场答题范文

```text
我会用 AI 辅助 Linux 运维，但不会直接复制 AI 输出到服务器执行。
一个好的提示词应包含角色、任务、上下文、约束和输出格式。
例如在排查 LVS-DR 访问失败时，我会告诉 AI 当前系统版本、VIP、Director、Real Server、ipvsadm 输出和报错现象，并要求它按网络、LVS 规则、lo:VIP、ARP 抑制、Web 服务和防火墙顺序给出排查命令。

AI 的价值在于快速整理步骤、解释原理、生成配置模板和提供排错思路。
但 AI 可能编造 IP、binlog position、Zabbix key 或使用不符合版本的语法，所以必须通过 sshd -t、nginx -t、named-checkconf、SHOW SLAVE STATUS\G、zabbix_get 等命令验证。
涉及配置变更时要先备份，再测试，最后上线。

未来我会继续学习 Linux、网络服务、数据库、负载均衡、高可用、监控告警和自动化运维，把 AI 作为学习和排错助手，但核心目标仍然是理解原理、会验证、能承担变更风险。
```
