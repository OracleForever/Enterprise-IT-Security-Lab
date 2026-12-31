# Active Directory Configuration

## 1. 概述

本项目使用 Windows Server 2022 搭建 Active Directory 域环境，实现集中式身份管理、组织单位管理和安全组管理。

域控制器名称：`DC01`

域名：`corp.example.com`

NetBIOS 名称：`CORP`

域控制器 IP：`192.168.229.10`

## 2. 域控制器配置

| 配置项 | 值 |
|---|---|
| Hostname | DC01 |
| Operating System | Windows Server 2022 |
| Domain | corp.example.com |
| Domain NetBIOS | CORP |
| IPv4 | 192.168.229.10 |
| DNS | DC01 / 192.168.229.10 |
| Role | AD DS、DNS |

DC01 安装 Active Directory Domain Services 和 DNS，并完成域控制器提升。

## 3. 组织单位（OU）结构

本项目使用 OU 对不同部门的用户进行逻辑分类。

```text
corp.example.com
│
├── Departments
│   ├── IT
│   ├── HR
│   └── Finance
│
└── Groups
```

主要用途：

- Departments：存放部门用户。
- IT：IT 部门用户。
- HR：人力资源部门用户。
- Finance：财务部门用户。
- Groups：存放部门安全组。

## 4. 域用户

| 姓名 | 登录账户 | 所属 OU |
|---|---|---|
| Alex Chen | alex.chen | IT |
| Emily Wang | emily.wang | HR |
| David Li | david.li | Finance |

上述账户用于模拟企业不同部门的员工身份。

## 5. 安全组管理

创建以下全局安全组：

| 安全组 | 用途 |
|---|---|
| GG_IT_Users | IT 部门用户 |
| GG_HR_Users | HR 部门用户 |
| GG_Finance_Users | Finance 部门用户 |

通过安全组管理部门用户，减少逐个用户分配权限的管理成本。

本项目重点展示用户与组的组织管理，没有将安全组成员关系等同于实际文件服务器 ACL 权限配置。

## 6. 域成员客户端

客户端名称：`CLIENT01`

操作系统：Windows 11 Pro

加入域：`corp.example.com`

域用户登录示例：

```text
CORP\alex.chen
```

客户端加入域后，可以在 Active Directory Users and Computers 中查看计算机对象，并通过组策略接收域策略。

### 验证命令

在 CLIENT01 的 PowerShell 中执行：

```powershell
whoami
```

检查当前登录身份。

```powershell
systeminfo | findstr /B /C:"Domain"
```

检查计算机所属域。

```powershell
gpresult /r
```

检查组策略应用情况。

## 7. 域信息验证

在 DC01 的管理员 PowerShell 中执行：

```powershell
Get-ADDomain
```

检查域信息。

```powershell
Get-ADOrganizationalUnit -Filter *
```

检查 OU。

```powershell
Get-ADUser -Filter * -SearchBase "DC=corp,DC=example,DC=com"
```

检查域用户。

```powershell
Get-ADGroup -Filter *
```

检查安全组。

```powershell
Get-ADComputer -Identity CLIENT01
```

检查客户端计算机对象。

## 8. Advanced Audit Policy

为了记录域环境中的重要身份认证和账户管理行为，在 DC01 配置 Windows Advanced Audit Policy。

主要审计项目：

| Audit Subcategory | 配置 |
|---|---|
| Logon | Success and Failure |
| Credential Validation | Success and Failure |
| User Account Management | Success and Failure |
| Security Group Management | Success and Failure |
| Account Lockout | Success |

通过以下命令检查当前审计策略：

```powershell
auditpol /get /category:*
```

审计策略用于记录相关安全活动，后续通过 Windows Security 日志和 Wazuh Dashboard 验证。

### 配置验证截图

![DC01 Advanced Audit Policy](../08-Screenshots/27-DC01-Advanced-Audit-Policy.png)

## 9. Windows Security 事件验证

本项目在实验域环境中模拟账户管理及身份认证行为，验证 Windows Security 日志是否产生对应事件。

| 操作 | Event ID | 说明 |
|---|---:|---|
| 用户创建 | 4720 | A user account was created |
| 登录失败 | 4625 | An account failed to log on |
| 账户锁定 | 4740 | A user account was locked out |
| 全局安全组成员添加 | 4728 | A member was added to a security-enabled global group |
| 全局安全组成员移除 | 4729 | A member was removed from a security-enabled global group |
| 用户删除 | 4726 | A user account was deleted |

本项目使用测试账户 `lab.audit` 进行账户生命周期相关操作，避免对正式实验用户造成不必要影响。

### 本地事件日志截图

![User Created Event 4720](../08-Screenshots/28-DC01-User-Created-4720.png)

![Failed Logon Event 4625](../08-Screenshots/29-DC01-Failed-Logon-4625.png)

![Account Lockout Event 4740](../08-Screenshots/30-DC01-Account-Lockout-4740.png)

![Group Member Added Event 4728](../08-Screenshots/31-DC01-Group-Member-Added-4728.png)

![Group Member Removed Event 4729](../08-Screenshots/32-DC01-Group-Member-Removed-4729.png)

![User Deleted Event 4726](../08-Screenshots/33-DC01-User-Deleted-4726.png)

## 10. 总结

通过本阶段实施，完成了 Windows 域环境搭建、OU 组织管理、域用户和安全组配置、域客户端接入以及 Windows 安全审计策略配置。

本阶段为后续集中日志监控和安全事件调查提供了身份管理基础。
