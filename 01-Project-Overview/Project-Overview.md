# Project Overview

## 1. 项目背景

企业 IT 基础设施通常由域控制器、员工终端、Linux 服务器和安全监控平台等多个组件构成。

在日常运维和安全运营工作中，需要对用户身份、系统访问权限、终端安全策略和主机日志进行统一管理。

本项目通过 VMware Workstation 搭建一个模拟中小型企业的 IT 环境，实践 Active Directory 域管理、Group Policy 安全策略、Linux 系统管理和 Wazuh SIEM 日志监控。

## 2. 项目目标

本项目主要实现以下目标：

1. 搭建 Windows 域环境，实现集中式身份管理。
2. 使用 OU 和安全组管理不同部门的用户。
3. 使用 GPO 实施统一的密码及账户锁定策略。
4. 将 Windows 终端加入企业域。
5. 配置 Linux 服务器网络、SSH 和防火墙。
6. 部署 Wazuh，实现 Windows 和 Linux 主机日志集中监控。
7. 使用 Sysmon 补充 Windows 进程活动日志。
8. 模拟安全事件并完成日志调查。

## 3. 实验架构

项目由四台虚拟机和一台宿主机构成。

| 主机 | 角色 | 操作系统 | IP 地址 |
|---|---|---|---|
| DC01 | 域控制器、DNS | Windows Server 2022 | 192.168.229.10 |
| CLIENT01 | 域成员客户端 | Windows 11 Pro | DHCP |
| UBUNTU01 | Linux 业务服务器 | Ubuntu Server 24.04.5 | 192.168.229.20 |
| WAZUH01 | SIEM 监控平台 | Ubuntu Server 24.04.5 | 192.168.229.30 |
| Host | 虚拟化宿主机 | Windows 11 | VMware NAT |

域名：`corp.example.com`

网络地址段：`192.168.229.0/24`

## 4. 系统组成与职责

### 4.1 DC01

DC01 是实验环境中的域控制器。

主要职责：

- 提供 Active Directory 域服务。
- 提供内部 DNS 服务。
- 管理域用户和计算机账户。
- 管理组织单位和安全组。
- 通过 GPO 下发域安全策略。
- 记录 Windows Security 安全审计事件。
- 通过 Wazuh Agent 上报日志。

### 4.2 CLIENT01

CLIENT01 是模拟企业员工使用的 Windows 11 域成员客户端。

主要职责：

- 加入 `corp.example.com` 域。
- 使用域账户登录。
- 接收域 GPO。
- 通过 Sysmon 记录进程活动。
- 通过 Wazuh Agent 上报相关日志。

### 4.3 UBUNTU01

UBUNTU01 是模拟企业 Linux 服务器的实验主机。

主要职责：

- 提供 SSH 远程管理。
- 使用 UFW 管理网络访问。
- 记录 SSH 登录和 sudo 操作。
- 通过 Wazuh Agent 上报系统日志。

### 4.4 WAZUH01

WAZUH01 是集中式安全监控平台。

主要职责：

- 部署 Wazuh Manager、Indexer 和 Dashboard。
- 接收各主机 Wazuh Agent 上报的数据。
- 提供日志检索和安全事件分析界面。
- 通过 Threat Hunting 查询主机活动。

## 5. 实施阶段

| 阶段 | 实施内容 |
|---|---|
| 1 | VMware 虚拟机及 NAT 网络准备 |
| 2 | DC01 安装及域控制器配置 |
| 3 | OU、域用户和安全组管理 |
| 4 | GPO 密码及账户锁定策略 |
| 5 | CLIENT01 加入域 |
| 6 | UBUNTU01 网络、SSH 和 UFW 配置 |
| 7 | WAZUH01 部署 Wazuh |
| 8 | Windows 和 Linux Agent 接入 |
| 9 | Sysmon 与 Windows Security 日志采集 |
| 10 | 安全事件模拟、检索和报告编写 |

## 6. 日志采集范围

| 主机 | 日志来源 | 主要用途 |
|---|---|---|
| DC01 | Windows Security | 域账户及身份认证审计 |
| DC01 | Sysmon Operational | 进程活动监控 |
| CLIENT01 | Sysmon Operational | 终端进程活动监控 |
| CLIENT01 | Windows Security | Windows 安全事件 |
| UBUNTU01 | SSH / 系统认证日志 | 登录行为及 sudo 操作 |
 
## 7. 验证方法

项目通过以下方式验证配置结果：

- 使用 Active Directory Users and Computers 检查域对象。
- 使用 PowerShell 检查用户、组和域策略。
- 使用 `gpresult` 检查客户端策略应用情况。
- 使用 `auditpol` 检查 Windows 审计策略。
- 使用 Event Viewer 检查 Windows Security 和 Sysmon 日志。
- 使用 Linux 命令检查网络、防火墙和认证日志。
- 使用 Wazuh Dashboard 检查 Agent 状态及日志检索结果。

## 8. 项目预期成果

- 可运行的模拟企业 IT 环境。
- Active Directory 配置记录。
- GPO 安全策略配置记录。
- Linux 服务器配置记录。
- Wazuh 部署及监控记录。
- Windows 和 Linux 日志采集证据。
- 网络拓扑图。
- 安全事件调查报告。

## 9. 项目范围与限制

本项目使用 VMware NAT 网络搭建个人实验环境，主要验证基础设施配置、日志采集和事件调查流程。

项目不等同于真实企业生产环境，不涉及大规模终端管理、高可用集群、复杂网络分区或完整 SOC 自动化响应体系。

实验中的安全事件均由实验人员在授权环境内模拟产生。