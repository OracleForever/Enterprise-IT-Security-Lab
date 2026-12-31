# Group Policy Security Configuration

## 1. 概述

本项目使用 Group Policy Object（GPO）统一管理域用户的密码和账户锁定策略。

域控制器：`DC01`

域名：`corp.example.com`

GPO 名称：`GPO_Domain_Password_Lockout`

GPO 链接位置：域根目录。

## 2. GPO 配置

在 Group Policy Management 中创建：

```text
GPO_Domain_Password_Lockout
```

配置路径：

```text
Computer Configuration
  └── Policies
      └── Windows Settings
          └── Security Settings
              └── Account Policies
```

其中包含：

- Password Policy
- Account Lockout Policy

## 3. Password Policy

本项目设置以下域密码策略：

| 策略 | 配置值 |
|---|---:|
| Enforce password history | 10 passwords |
| Maximum password age | 90 days |
| Minimum password age | 1 day |
| Minimum password length | 12 characters |
| Password must meet complexity requirements | Enabled |

配置目的：

- 提高密码长度要求。
- 防止短期内重复使用近期密码。
- 限制密码长期不变。
- 启用密码复杂性要求。

### 配置截图

![Password Policy](../08-Screenshots/01-Password-Policy.png)

## 4. Account Lockout Policy

本项目设置以下账户锁定策略：

| 策略 | 配置值 |
|---|---:|
| Account lockout threshold | 5 invalid attempts |
| Account lockout duration | 15 minutes |
| Reset account lockout counter after | 15 minutes |

配置目的：

- 在连续错误登录达到阈值后锁定账户。
- 限制短时间内持续尝试密码。
- 在指定时间后自动解除锁定。
- 降低密码猜测行为带来的风险。

### 配置截图

![Account Lockout Policy](../08-Screenshots/02-Account-Lockout-Policy.png)

注意：上面的图片路径按照现有截图清单中的文件名 `-Account-Lockout-Policy.png` 编写。如果文件资源管理器显示的实际文件名不同，只修改这一处路径，使其与实际文件名一致。

## 5. GPO 链接顺序

`GPO_Domain_Password_Lockout` 链接到域根目录：

```text
corp.example.com
```

本项目中该 GPO 的 Link Order 为 1。

Link Order 表示同一容器中 GPO 的处理优先级顺序。需要结合继承关系、强制选项和具体策略类型理解最终生效结果，不能仅凭 Link Order 数字判断所有策略的最终结果。

### GPO 链接截图

![GPO Link Order](../08-Screenshots/04-GPO-Link-Order.png)

## 6. 策略验证

### 6.1 在 DC01 上检查域密码策略

使用管理员 PowerShell：

```powershell
Get-ADDefaultDomainPasswordPolicy
```

重点检查：

- MinPasswordLength
- PasswordHistoryCount
- MaxPasswordAge
- MinPasswordAge
- ComplexityEnabled
- LockoutThreshold
- LockoutDuration
- LockoutObservationWindow

### 6.2 在客户端检查 GPO

在 CLIENT01 上执行：

```powershell
gpupdate /force
```

刷新组策略。

然后执行：

```powershell
gpresult /r
```

检查已应用的组策略。

也可以生成详细报告：

```powershell
gpresult /h C:\gpresult.html
```

打开生成的 HTML 文件查看策略结果。

### 策略验证截图

![Domain Policy Verification](../08-Screenshots/03-Domain-Policy-Verification.png)

## 7. 安全审计策略

域密码策略和 Windows Advanced Audit Policy 属于不同的安全配置。

- GPO_Domain_Password_Lockout：管理域密码和账户锁定策略。
- Advanced Audit Policy：控制 Windows 对相关安全活动的审计记录。

本项目在 DC01 配置以下审计项目：

| 审计项目 | 配置 |
|---|---|
| Logon | Success and Failure |
| Credential Validation | Success and Failure |
| User Account Management | Success and Failure |
| Security Group Management | Success and Failure |
| Account Lockout | Success |

使用以下命令验证：

```powershell
auditpol /get /category:*
```

### 审计策略截图

![Advanced Audit Policy](../08-Screenshots/27-DC01-Advanced-Audit-Policy.png)

## 8. Windows 安全事件验证

通过测试账户操作验证相关安全事件：

| 事件 | Event ID |
|---|---:|
| 用户创建 | 4720 |
| 登录失败 | 4625 |
| 账户锁定 | 4740 |
| 安全组成员添加 | 4728 |
| 安全组成员移除 | 4729 |
| 用户删除 | 4726 |

具体事件记录及集中检索结果见：

- `03-Active-Directory/AD-Configuration.md`
- `06-Wazuh-SIEM/Wazuh-Deployment-and-Monitoring.md`
- `07-Incident-Reports/`

## 9. 总结

通过本阶段配置，实现了域密码策略、账户锁定策略和 Windows 安全审计策略的集中管理。

该配置能够为企业域环境提供基础账户安全控制，并为后续安全事件监控和调查提供日志依据。
