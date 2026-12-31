# Wazuh SIEM Deployment and Monitoring

## 1. 概述

本项目使用 Wazuh 5.0.0 搭建集中式安全监控平台，对 Windows 和 Linux 主机的系统活动及安全日志进行集中采集和检索。

Wazuh 部署在 WAZUH01 上，采用 All-in-one 架构，包含：

- Wazuh Manager
- Wazuh Indexer
- Wazuh Dashboard

## 2. WAZUH01 基础信息

| 配置项 | 值 |
|---|---|
| Hostname | wazuh01 |
| Operating System | Ubuntu Server 24.04.5 LTS |
| IP Address | 192.168.229.30 |
| Gateway | 192.168.229.2 |
| DNS | 192.168.229.10 |
| Wazuh Version | 5.0.0 |

Dashboard 访问地址：

```text
https://192.168.229.30
```

## 3. Wazuh 部署

在 WAZUH01 上使用 Wazuh Installation Assistant 部署 All-in-one 环境。

安装过程完成后，检查相关服务：

```bash
sudo systemctl status wazuh-manager
```

```bash
sudo systemctl status wazuh-indexer
```

```bash
sudo systemctl status wazuh-dashboard
```

检查服务运行状态，确认平台各组件正常启动。

### 服务截图

![Wazuh Services 1](../08-Screenshots/16-WAZUH01-Services-1.png)

![Wazuh Services 2](../08-Screenshots/16-WAZUH01-Services-2.png)

### Dashboard 截图

![Wazuh Dashboard](../08-Screenshots/17-WAZUH-Dashboard.png)

## 4. Agent 接入

本项目接入三台被监控主机。

| 主机 | Agent ID | 操作系统 |
|---|---:|---|
| UBUNTU01 | 001 | Ubuntu Server |
| CLIENT01 | 002 | Windows 11 Pro |
| DC01 | 003 | Windows Server 2022 |

通过 Wazuh Dashboard 检查 Agent 状态。

Agent 接入过程中使用 Wazuh 5.0.0 对应的注册和通信配置，不应直接套用旧版本的端口或命令。

### Agent 状态截图

![UBUNTU01 Agent](../08-Screenshots/18-WAZUH-UBUNTU01-Active.png)

![CLIENT01 Agent](../08-Screenshots/20-WAZUH-CLIENTO1-Active.png)

![DC01 Agent](../08-Screenshots/21.22-WAZUH-DC01-Active.png)

## 5. Linux 日志监控

UBUNTU01 通过 Wazuh Agent 上报 Linux 系统活动和认证日志。

重点监控：

- SSH 登录失败。
- SSH 登录成功。
- sudo 操作。

通过 Wazuh Dashboard 的 Threat Hunting 页面检索相关事件。

### Linux 日志检索截图

![SSH Failed Events](../08-Screenshots/19-WAZUH-Ubuntu-SSH-Failed-1.png)

![SSH Success Events](../08-Screenshots/19-WAZUH-Ubuntu-SSH-Success-2.png)

## 6. Windows Sysmon 日志采集

### 6.1 Sysmon 部署

在 DC01 和 CLIENT01 上部署 Sysmon，用于补充 Windows 进程活动日志。

Sysmon 事件日志通道：

```text
Microsoft-Windows-Sysmon/Operational
```

### 6.2 Wazuh Agent 配置

在 Windows Agent 的 `ossec.conf` 中加入以下配置：

```xml
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

保存配置后重启 Wazuh Agent：

```powershell
Restart-Service WazuhSvc
```

检查服务状态：

```powershell
Get-Service WazuhSvc
```

### 6.3 Sysmon 事件验证

重点关注：

| Event ID | 事件 |
|---|---|
| 1 | Process Create |
| 5 | Process Terminated |

在 Wazuh Threat Hunting 中检索 Sysmon 事件，验证 Windows 进程活动是否成功采集。

### Sysmon 截图

![CLIENT01 Sysmon Events](../08-Screenshots/23-CLIENT01-Sysmon- Events.png)

![DC01 Sysmon Events 1](../08-Screenshots/25-WAZUH-DC01-Sysmon-Events-1.png)

![DC01 Sysmon Events 2](../08-Screenshots/25-WAZUH-DC01-Sysmon-Events-2.png)

![DC01 Process Terminated](../08-Screenshots/26-WAZUH-DC01-Sysmon-Process-Terminated.png)

## 7. Windows Security 日志采集

### 7.1 配置 Windows Security 日志通道

在 DC01 的 Wazuh Agent 配置文件中加入：

```xml
<localfile>
  <location>Security</location>
  <log_format>eventchannel</log_format>
</localfile>
```

保存配置后重启 Agent：

```powershell
Restart-Service WazuhSvc
```

检查服务：

```powershell
Get-Service WazuhSvc
```

检查 Wazuh Agent 日志，确认正在分析 Security 事件日志通道。

### 7.2 重点审计事件

| Event ID | 事件 | 说明 |
|---|---|---|
| 4625 | Failed Logon | 登录失败 |
| 4720 | User Created | 用户账户创建 |
| 4726 | User Deleted | 用户账户删除 |
| 4728 | Group Member Added | 全局安全组成员添加 |
| 4729 | Group Member Removed | 全局安全组成员移除 |
| 4740 | Account Lockout | 账户锁定 |

以上事件用于验证身份认证、账户生命周期和安全组变更的日志采集能力。

### 7.3 Wazuh 检索结果

在 Wazuh Dashboard 的 Threat Hunting 页面检索对应事件。

本项目已完成以下事件的 Wazuh 检索截图：

![Wazuh Failed Logon 4625](../08-Screenshots/34-WAZUH-DC01-Failed-Logon-4625.png)

![Wazuh Account Lockout 4740](../08-Screenshots/35-WAZUH-DC01-Account-Lockout-4740.png)

![Wazuh User Created 4720](../08-Screenshots/36-WAZUH-DC01-User-Created-4720.png)

![Wazuh Group Changes 4728](../08-Screenshots/37-WAZUH-DC01-Group-Changes-4728.png)

![Wazuh Group Changes 4729](../08-Screenshots/38-WAZUH-DC01-Group-Changes-4729.png)

![Wazuh User Deleted 4726](../08-Screenshots/39-WAZUH-DC01-User-Deleted-4726.png)

## 8. CLIENT01 Windows Security 日志

CLIENT01 已接入 Wazuh Agent，并完成 Windows Security 日志相关事件检索。

相关截图：

![CLIENT01 Security Events 1](../08-Screenshots/24-WAZUH-CLIENT01-Security-Events-1.png)

![CLIENT01 Security Events 2](../08-Screenshots/24-WAZUH-CLIENT01-Security-Events-2.png)

![CLIENT01 Security Events 3](../08-Screenshots/24-WAZUH-CLIENT01-Security-Events-3.png)

## 9. 日志检索与分析

在 Wazuh Dashboard 的 Threat Hunting 页面，可以根据数据源和事件字段筛选日志。

检索时可关注：

- `agent.name`
- `event.code`
- `event.dataset`
- `event.category`
- `event.action`
- `@timestamp`

示例：检索 Windows 登录失败事件时，可根据对应事件编号 `4625` 进行筛选。

实际查询字段应以 Wazuh 当前版本索引中存在的字段为准。

## 10. 总结

本阶段完成 Wazuh 5.0.0 All-in-one 部署，并接入 DC01、CLIENT01 和 UBUNTU01。

通过 Windows Security、Sysmon 和 Linux 认证日志的采集与检索，验证了多操作系统主机的集中日志监控能力。

Wazuh 为后续安全事件调查提供了统一的日志检索入口。
