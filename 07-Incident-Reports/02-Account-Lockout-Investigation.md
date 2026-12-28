# Account Lockout Investigation

## 1. 事件概述

本报告记录模拟企业域环境中的账户锁定事件，并验证 Windows Security 日志及 Wazuh 集中检索能力。

事件发生主机：DC01

操作系统：Windows Server 2022

域名：`corp.example.com`

事件编号：4740

事件名称：A user account was locked out

## 2. 测试目的

通过实验账户模拟账户锁定场景，验证：

- 域账户锁定策略是否生效。
- Windows 是否生成账户锁定事件。
- Wazuh 是否能够采集该事件。
- Dashboard 是否能够检索相关记录。

## 3. 域账户锁定策略

本项目使用 GPO：

```text
GPO_Domain_Password_Lockout
```

配置如下：

| 策略 | 配置 |
|---|---:|
| Account lockout threshold | 5 |
| Account lockout duration | 15 minutes |
| Reset account lockout counter after | 15 minutes |

当账户达到配置的错误登录次数阈值时，Windows 将按照账户锁定策略处理该账户。

## 4. 事件模拟

使用实验测试账户进行登录失败测试，验证账户锁定策略。

实验使用的测试账户：

```text
lab.audit
```

测试完成后，检查账户状态和 Windows Security 日志。

预期关联事件：

```text
4625 - Failed Logon
4740 - Account Lockout
```

## 5. Windows 本地日志分析

在 DC01 的 Event Viewer 中打开：

```text
Windows Logs
  └── Security
```

筛选 Event ID：

```text
4740
```

重点检查：

- Time Created：事件发生时间。
- Target Account：被锁定的账户。
- Caller Computer Name：触发锁定的计算机名称（若事件提供）。

### 本地日志证据

![DC01 Account Lockout 4740](../08-Screenshots/30-DC01-Account-Lockout-4740.png)

## 6. Wazuh 集中检索

在 Wazuh Dashboard 的 Threat Hunting 页面检索：

```text
Event ID: 4740
Agent: DC01
```

重点核对：

- 事件是否由 DC01 上报。
- 事件编号是否为 4740。
- 事件时间是否与本地日志相符。
- 账户字段是否能够识别被锁定账户。

### Wazuh 检索证据

![Wazuh Account Lockout 4740](../08-Screenshots/35-WAZUH-DC01-Account-Lockout-4740.png)

## 7. 事件分析

Event ID 4740 表示 Windows 记录到用户账户被锁定。

账户锁定可能由以下情况引起：

- 用户连续输入错误密码。
- 旧密码仍被保存在某个设备或服务中。
- 其他设备持续使用过期凭据。
- 账户遭遇异常登录尝试。

不能仅凭账户锁定事件认定账户已经遭到入侵，需要进一步检查关联的 4625 事件、来源计算机和登录时间。

## 8. 处置建议

1. 核实被锁定账户的实际使用者。
2. 检查关联的登录失败事件。
3. 核实来源计算机和登录类型。
4. 检查是否存在旧凭据或异常自动登录。
5. 确认风险后，按照组织账户管理流程解除锁定。
6. 如怀疑凭据泄露，按安全流程重置密码并继续监控。

## 9. 结论

本次实验验证了域账户锁定策略以及 Windows Event ID 4740 的日志记录能力。

通过 Wazuh Dashboard 成功检索对应事件，展示了账户异常行为从 Windows 本地审计到 SIEM 集中监控的验证流程。