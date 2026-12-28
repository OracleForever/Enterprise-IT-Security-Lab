# Ubuntu Server Configuration

## 1. 概述

本项目使用 Ubuntu Server 24.04.5 LTS 搭建 Linux 服务器环境，完成静态 IP 配置、SSH 远程管理、防火墙配置和系统日志验证，并将服务器接入 Wazuh SIEM 平台。

实验中包含两台 Ubuntu Server：

- UBUNTU01：模拟企业 Linux 业务服务器。
- WAZUH01：部署集中式安全监控平台。

## 2. UBUNTU01 基础信息

| 配置项 | 值 |
|---|---|
| Hostname | ubuntu01 |
| Operating System | Ubuntu Server 24.04.5 LTS |
| IP Address | 192.168.229.20/24 |
| Gateway | 192.168.229.2 |
| DNS | 192.168.229.10 |
| User | labadmin |

## 3. 网络配置

使用 Netplan 配置静态 IP。

配置文件：

```text
/etc/netplan/50-cloud-init.yaml
```

本项目的网络配置内容：

```yaml
network:
  version: 2
  ethernets:
    ens33:
      dhcp4: false
      addresses:
        - 192.168.229.20/24
      routes:
        - to: default
          via: 192.168.229.2
      nameservers:
        addresses:
          - 192.168.229.10
```

应用配置：

```bash
sudo netplan apply
```

检查 IP：

```bash
ip addr
```

检查路由：

```bash
ip route
```

检查 DNS：

```bash
resolvectl status
```

### 网络配置截图

![UBUNTU01 Static IP](../08-Screenshots/12-UBUNTU01-Static-IP.png)

## 4. SSH 远程管理

启用 SSH 服务：

```bash
sudo systemctl enable --now ssh
```

检查服务状态：

```bash
sudo systemctl status ssh
```

从 Windows PowerShell 连接：

```powershell
ssh labadmin@192.168.229.20
```

SSH 用于远程管理 Linux 服务器。

## 5. UFW 防火墙

本项目使用 UFW 管理主机入站访问。

检查防火墙状态：

```bash
sudo ufw status verbose
```

本项目使用的基础策略：

- Default incoming：deny
- Default outgoing：allow
- SSH：允许

启用 SSH 访问规则：

```bash
sudo ufw allow OpenSSH
```

启用防火墙：

```bash
sudo ufw enable
```

再次检查：

```bash
sudo ufw status numbered
```

### 防火墙截图

![UBUNTU01 UFW Firewall](../08-Screenshots/14-UBUNTU01-UFW-Firewall.png)

## 6. 系统认证日志

Ubuntu 使用系统认证日志记录 SSH 登录及其他认证活动。

检查 SSH 登录失败和成功记录：

```bash
sudo grep -E 'Failed password|Accepted password' /var/log/auth.log
```

检查 sudo 相关日志：

```bash
sudo grep sudo /var/log/auth.log
```

通过日志验证：

- SSH 登录失败。
- SSH 登录成功。
- sudo 提权操作。

### 日志截图

![Authentication and Sudo Logs](../08-Screenshots/15-UBUNTU01-Authentication-and-Sudo-Logs.png)

## 7. 网络连通性验证

从 UBUNTU01 测试 DC01：

```bash
ping -c 4 192.168.229.10
```

检查 DNS 解析：

```bash
nslookup corp.example.com
```

检查默认路由：

```bash
ip route
```

### 网络验证截图

![UBUNTU01 DC01 Connectivity](../08-Screenshots/13-UBUNTU01-DC01-Connectivity.png)

## 8. Wazuh Agent 接入

UBUNTU01 已接入 Wazuh SIEM。

Agent ID：

```text
001
```

通过 Wazuh Dashboard 检查 Agent 状态，并检索 Linux 主机认证及系统活动日志。

重点验证：

- SSH 登录失败。
- SSH 登录成功。
- sudo 操作记录。

### Wazuh 监控截图

![UBUNTU01 Agent Active](../08-Screenshots/18-WAZUH-UBUNTU01-Active.png)

![SSH Failed Events](../08-Screenshots/19-WAZUH-Ubuntu-SSH-Failed-1.png)

![SSH Success Events](../08-Screenshots/19-WAZUH-Ubuntu-SSH-Success-2.png)

## 9. 总结

本阶段完成 Ubuntu Server 的静态 IP、SSH 远程管理、UFW 防火墙和系统认证日志验证。

同时完成 Wazuh Agent 接入，实现 Linux 主机日志的集中采集与检索，为后续 Linux 安全事件监控提供基础。