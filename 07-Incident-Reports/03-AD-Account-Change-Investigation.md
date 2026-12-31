# Active Directory Account Change Investigation

## 1. 事件概述

本报告分析 Active Directory 中的用户账户生命周期和安全组成员变更事件。

通过在本地实验域环境中使用测试账户执行创建、组成员添加、组成员移除和删除操作，验证 Windows Security 日志及 Wazuh 集中检索能力。

事件发生主机：DC01

操作系统：Windows Server 2022

域名：`corp.example.com`

测试账户：`lab.audit`

## 2. 测试目的

验证以下操作是否产生对应的 Windows Security 审计事件：

- 用户账户创建。
- 安全组成员添加。
- 安全组成员移除。
- 用户账户删除。

同时检查 Wazuh 是否成功接收并检索相关事件。

## 3. 相关事件编号

| Event ID | 事件名称 | 说明 |
|---|---|---|
| 4720 | User Account Created | 用户账户创建 |
| 4728 | Member Added to Security-Enabled Global Group | 全局安全组成员添加 |
| 4729 | Member Removed from Security-Enabled Global Group | 全局安全组成员移除 |
| 4726 | User Account Deleted | 用户账户删除 |

注意：4728 和 4729 对应安全启用的全局组成员变更。本项目的部门安全组采用全局安全组类型。

## 4. 用户账户创建事件

使用测试账户：

```text
lab.audit
```

在 DC01 上创建账户后，检查 Windows Security 日志。

对应事件：

```text
4720
```

重点检查：

- 新建账户名称。
- 创建账户的主体。
- 事件发生时间。
- 目标账户的相关信息。

### 本地日志证据

![User Created 4720](../08-Screenshots/28-DC01-User-Created-4720.png)

### Wazuh 检索证据

![Wazuh User Created 4720](../08-Screenshots/36-WAZUH-DC01-User-Created-4720.png)

## 5. 安全组成员添加事件

将测试账户加入实验安全组后，检查 Windows Security 日志。

对应事件：

```text
4728
```

重点检查：

- 被修改的安全组。
- 被添加的成员。
- 执行操作的账户。
- 事件发生时间。

### 本地日志证据

![Group Member Added 4728](../08-Screenshots/31-DC01-Group-Member-Added-4728.png)

### Wazuh 检索证据

![Wazuh Group Member Added 4728](../08-Screenshots/37-WAZUH-DC01-Group-Changes-4728.png)

## 6. 安全组成员移除事件

将测试账户从实验安全组中移除后，检查 Windows Security 日志。

对应事件：

```text
4729
```

重点检查：

- 被修改的安全组。
- 被移除的成员。
- 执行操作的账户。
- 事件发生时间。

### 本地日志证据

![Group Member Removed 4729](../08-Screenshots/32-DC01-Group-Member-Removed-4729.png)

### Wazuh 检索证据

![Wazuh Group Member Removed 4729](../08-Screenshots/38-WAZUH-DC01-Group-Changes-4729.png)

## 7. 用户账户删除事件

实验结束后，删除测试账户，并检查 Windows Security 日志。

对应事件：

```text
4726
```

重点检查：

- 被删除的账户。
- 执行删除操作的账户。
- 事件发生时间。
- 相关账户信息。

### 本地日志证据

![User Deleted 4726](../08-Screenshots/33-DC01-User-Deleted-4726.png)

### Wazuh 检索证据

![Wazuh User Deleted 4726](../08-Screenshots/39-WAZUH-DC01-User-Deleted-4726.png)

## 8. Wazuh 集中监控分析

本项目在 DC01 的 Wazuh Agent 中配置 Windows Security 日志采集。

通过 Wazuh Dashboard 的 Threat Hunting 页面检索上述事件。

验证重点：

- Agent 是否为 DC01。
- Event Code 是否与本地事件编号一致。
- 事件时间是否能够对应。
- 账户和安全组字段是否存在。
- 日志内容是否能够支持对应操作的判断。

## 9. 安全分析

Active Directory 用户和安全组变更属于重要的身份与访问管理活动。

以下情况值得进一步调查：

- 未经授权创建用户。
- 将用户加入高权限安全组。
- 未经授权移除组成员。
- 非正常时间发生账户删除。
- 操作主体与预期管理员不一致。

单条账户变更事件不能直接证明恶意行为，应结合操作者、目标对象、变更时间、变更原因和其他相关事件综合判断。

## 10. 处置建议

1. 定期审查域用户账户。
2. 定期检查安全组成员。
3. 对高权限组成员变更进行重点监控。
4. 确认账户创建和删除是否经过授权。
5. 对异常变更核实操作人员及业务需求。
6. 根据组织权限管理制度及时纠正未授权变更。
7. 保留相关审计日志，便于后续追溯。

## 11. 结论

本次实验验证了 Active Directory 用户账户创建、全局安全组成员添加、成员移除和账户删除等操作对应的 Windows Security 审计事件。

通过 Wazuh Dashboard 检索相关日志，验证了域控制器安全事件从本地记录到集中监控平台的采集链路。

该实验展示了企业 IT 环境中身份管理审计和账户变更追踪的基本方法。
