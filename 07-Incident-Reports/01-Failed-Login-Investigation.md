# Failed Login Investigation

## 1. 事件概述

本报告记录在模拟企业域环境中产生的 Windows 登录失败事件，并通过 Windows Security 日志和 Wazuh Dashboard 验证事件采集及检索情况。

事件发生主机：DC01

操作系统：Windows Server 2022

域名：`corp.example.com`

事件编号：4625

事件名称：An account failed to log on

## 2. 测试目的

模拟用户登录失败场景，验证：

- Windows 是否记录登录失败事件。
- Advanced Audit Policy 是否正常生效。
- Wazuh Agent 是否采集 Security 日志。
- Wazuh Dashboard 是否可以检索对应事件。

## 3. 事件模拟

在授权的本地实验环境中，使用测试账户进行登录失败测试。

预期产生 Windows Security Event ID：

```text
4625
```

该事件用于记录账户登录失败行为。

## 4. Windows 本地日志分析

在 DC01 的 Event Viewer 中查看：

```text
Windows Logs
  └── Security
```

筛选 Event ID：

```text
4625
```

重点检查：

- Time Created：事件发生时间。
- Account Name：相关账户。
- Logon Type：登录类型。
- Failure Reason：失败原因。
- Source Network Address：来源地址（若事件记录提供）。

### 本地日志证据

![DC01 Failed Logon 4625](../08-Screenshots/29-DC01-Failed-Logon-4625.png)

## 5. Wazuh 集中检索

在 Wazuh Dashboard 的 Threat Hunting 页面检索 DC01 的 Windows Security 事件。

重点检查：

- Agent：DC01。
- Event Code：4625。
- Event Timestamp：事件时间。
- Account：相关账户。
- Logon Failure Details：登录失败相关信息（以实际事件字段为准）。

### Wazuh 检索证据

![Wazuh Failed Logon 4625](../08-Screenshots/34-WAZUH-DC01-Failed-Logon-4625.png)

## 6. 事件分析

Event ID 4625 表示 Windows 记录到一次账户登录失败。

可能原因包括：

- 用户输入错误密码。
- 使用了错误的账户名称。
- 账户状态或登录权限不满足要求。
- 其他身份验证失败情况。

单条 4625 事件不能直接证明攻击行为。需要结合账户、来源地址、时间分布、登录类型和其他事件综合判断。

## 7. 处置建议

针对登录失败事件，可以采取以下措施：

1. 核实登录账户是否为合法用户。
2. 检查失败原因及来源地址。
3. 关注同一账户短时间内连续失败的情况。
4. 检查是否伴随账户锁定事件。
5. 对可疑来源进行进一步调查。
6. 根据企业安全策略采取账户保护措施。

## 8. 结论

本次实验验证了 DC01 能够记录 Windows 登录失败事件，并通过 Wazuh Dashboard 检索对应日志。

该实验展示了从事件产生、本地日志记录到集中监控检索的基本流程。

实际事件的严重程度仍需结合账户、来源和其他上下文信息判断。