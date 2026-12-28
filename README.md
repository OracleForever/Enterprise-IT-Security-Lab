# Enterprise IT Infrastructure and Security Operations Lab

## 1. 项目简介

本项目基于 VMware Workstation 搭建模拟中小型企业 IT 基础设施与安全运营环境，整合 Windows Active Directory、Group Policy、Linux Server、Wazuh SIEM 和 Sysmon 等技术。

项目围绕企业日常 IT 管理和安全运营场景，完成域用户及权限管理、终端接入、系统安全策略配置、日志采集、集中监控以及安全事件调查。

通过模拟用户登录失败、账户锁定、用户创建和安全组成员变更等行为，验证 Windows 和 Linux 主机的日志采集与集中分析能力。

## 2. 项目目标

- 搭建企业内部 Windows 域环境。
- 实现域用户、组织单位和安全组管理。
- 使用 GPO 配置域密码及账户锁定策略。
- 配置 Windows 和 Linux 主机的基础安全措施。
- 部署 Wazuh SIEM 平台，实现多主机日志集中管理。
- 使用 Sysmon 采集 Windows 终端进程活动。
- 通过安全事件模拟验证日志采集和检索。
- 编写安全事件调查报告，形成可展示的项目成果。

## 3. 实验环境

| 组件 | 操作系统 / 软件 | 地址或配置 |
|---|---|---|
| Host | Windows 11 | VMware Workstation 17.5.2 |
| DC01 | Windows Server 2022 | 192.168.229.10 |
| CLIENT01 | Windows 11 Pro | NAT 网络，DHCP |
| UBUNTU01 | Ubuntu Server 24.04.5 LTS | 192.168.229.20 |
| WAZUH01 | Ubuntu Server 24.04.5 LTS | 192.168.229.30 |
| SIEM | Wazuh 5.0.0 | https://192.168.229.30 |
| Hypervisor | VMware Workstation | NAT Network |

域名：`corp.example.com`

NetBIOS 域名：`CORP`

网络：`192.168.229.0/24`

## 4. 技术栈

- Windows Server 2022
- Active Directory Domain Services
- DNS
- Group Policy
- Windows 11 Pro
- Ubuntu Server 24.04.5 LTS
- SSH
- UFW
- Wazuh 5.0.0
- Wazuh Agent
- Sysmon
- Windows Event Viewer
- PowerShell
- VMware Workstation

## 5. 项目实施内容

### 5.1 Active Directory 域环境

在 DC01 上安装 Active Directory Domain Services 和 DNS，创建域 `corp.example.com`。

完成以下配置：

- 创建 Departments、IT、HR、Finance 等组织单位。
- 创建域用户。
- 创建部门安全组。
- 将用户加入相应安全组。
- 将 CLIENT01 加入域。
- 验证域用户登录和计算机对象注册。

### 5.2 Group Policy 安全策略

创建域 GPO：`GPO_Domain_Password_Lockout`。

配置域密码策略：

| 策略 | 配置 |
|---|---:|
| Minimum password length | 12 |
| Password history | 10 |
| Maximum password age | 90 days |
| Minimum password age | 1 day |
| Password complexity | Enabled |

配置账户锁定策略：

| 策略 | 配置 |
|---|---:|
| Account lockout threshold | 5 |
| Account lockout duration | 15 minutes |
| Reset account lockout counter after | 15 minutes |

通过 Group Policy Management 和 PowerShell 验证策略。

### 5.3 Linux 服务器安全配置

在 UBUNTU01 上完成：

- 配置静态 IP。
- 配置 SSH 远程管理。
- 启用 UFW 防火墙。
- 配置 SSH 访问规则。
- 检查 SSH 登录成功和失败记录。
- 检查 sudo 操作日志。
- 接入 Wazuh Agent。

### 5.4 Wazuh SIEM 部署

在 WAZUH01 上部署 Wazuh 5.0.0 All-in-one 环境。

接入以下主机：

| 主机 | Wazuh Agent ID |
|---|---:|
| UBUNTU01 | 001 |
| CLIENT01 | 002 |
| DC01 | 003 |

通过 Wazuh Dashboard 查看 Agent 状态、系统活动和安全事件。

### 5.5 Windows 终端监控

在 DC01 和 CLIENT01 上部署 Sysmon，并将 Sysmon Operational 日志通道配置为 Wazuh Agent 的日志采集来源。

重点监控：

- Process Create（Event ID 1）。
- Process Terminated（Event ID 5）。

通过 Wazuh Threat Hunting 检索相关进程活动。

### 5.6 Windows 安全事件审计

在 DC01 配置 Advanced Audit Policy，审计重要账户和身份认证活动。

模拟并验证：

| 事件 | Event ID |
|---|---:|
| 用户账户创建 | 4720 |
| 登录失败 | 4625 |
| 账户锁定 | 4740 |
| 全局安全组成员添加 | 4728 |
| 全局安全组成员移除 | 4729 |
| 用户账户删除 | 4726 |

通过 Windows Security 日志和 Wazuh Dashboard 分别验证事件。

## 6. 安全事件调查

项目包含以下调查报告：

1. Failed Login Investigation：分析登录失败事件。
2. Account Lockout Investigation：分析账户锁定事件。
3. AD Account Change Investigation：分析域账户和安全组变更。

调查内容包括：

- 事件背景。
- 事件编号。
- 事件来源。
- 日志证据。
- Wazuh 检索结果。
- 分析结论。
- 处置及改进建议。

## 7. 项目成果

- Active Directory 域环境及用户管理。
- GPO 密码和账户锁定策略。
- Windows 域成员客户端接入。
- Ubuntu 服务器网络和防火墙配置。
- Wazuh SIEM 部署及多主机 Agent 接入。
- Sysmon 进程活动监控。
- Windows Security 安全事件审计。
- Linux SSH 认证日志监控。
- 安全事件分析报告。
- 项目实施截图及网络拓扑图。

## 8. 项目目录

```text
Enterprise-IT-Security-Lab/
├── README.md
├── 01-Project-Overview/
├── 02-Network-Topology/
├── 03-Active-Directory/
├── 04-GPO-Security/
├── 05-Linux-Server/
├── 06-Wazuh-SIEM/
├── 07-Incident-Reports/
└── 08-Screenshots/
```

## 9. 说明

本项目为个人搭建的模拟企业实验环境，所有账户操作和安全事件均在授权的本地虚拟实验环境中完成。

项目中的实验账户和域名仅用于测试，不代表真实企业生产环境。

本项目重点展示企业 IT 基础设施管理、身份与访问管理、主机日志采集、SIEM 监控及基础安全事件调查能力。