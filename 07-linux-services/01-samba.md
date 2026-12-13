# Samba 文件共享

## 一句话定位

Samba 在 Linux/Unix 上实现 SMB/CIFS 协议，让 Windows、macOS、Linux 客户端像访问本地磁盘一样访问共享目录。适合内网文件共享、跨平台协作、备份落地和打印服务；不适合直接暴露到公网。

## 学习目标

- 能解释 SMB/CIFS、`smbd`、`nmbd` 和 445/139 端口的分工。
- 能在 Ubuntu 上安装并启用 Samba，配置认证共享。
- 能用 Linux 权限和 Samba 配置共同控制访问。
- 能定位 `LOGON_FAILURE`、`ACCESS_DENIED`、端口不通等常见故障。
- 能给出最小权限、防火墙和审计基线。

## 核心概念 / 心智模型

Samba 不是“把目录映射给 Windows”这么简单，它是**协议服务 + 认证 + Linux 文件权限**的组合。

```mermaid
flowchart LR
  C[Windows / macOS / Linux] -->|SMB 445| S[smbd]
  S --> A[认证: tdbsam / AD]
  S --> F[/srv/samba/share]
  S --> L[Linux 权限 + ACL]
  N[nmbd] -. NetBIOS 137/138 .-> C
```

| 组件 | 作用 |
|---|---|
| SMB | 现代文件共享协议，默认端口 445 |
| CIFS | SMB 的旧称，历史文档里仍会出现 |
| `smbd` | 文件/打印服务，监听 445，兼容 139 |
| `nmbd` | NetBIOS 名称解析，监听 137/138；现代网络通常不需要 |
| `winbind` | 对接 AD/LDAP 身份，独立文件服务器通常不需要 |
| `smb.conf` | 全局和 share 级配置 |
| `tdbsam` | 默认本地 Samba 用户数据库，由 `smbpasswd`/`pdbedit` 管理 |

### 认证和权限是两层

```text
客户端 → SMB 认证（Samba 用户/密码）
       → share 配置（valid users / read only / write list）
       → Linux 权限（owner / group / mode / ACL）
```

三层都通过才可访问。只改 `smb.conf` 不改 Linux 权限，或者只改 Linux 权限不配置 Samba 用户，都会失败。

### 路径约定

`/srv` 是 FHS 约定的“本机服务对外提供的数据目录”。`/srv/samba/share` 只是推荐路径，Samba 的 `path` 可以指向任何目录；真正起作用的是权限和配置。

共享已有目录不需要复制：把 `path` 指向目标目录即可，例如 `[root] path = /root`；改 `read only` 后 `testparm -s` 并重启 `smbd`。`/root` 含 `.ssh`、`.aws`，只读也不能防读取，生产环境不要这样共享。

## 标准工作流

1. **安装**：`samba` 提供服务，`smbclient` 用于验证。
2. **决定共享模型**：认证共享还是 guest；只读还是读写；独立用户还是组。
3. **准备目录**：建目录、建组、设置 setgid 和最小权限。
4. **准备身份**：系统用户必须存在，再用 `smbpasswd` 设置独立的 Samba 密码。
5. **写 share 配置**：`path`、`valid users`、`read only`、mask。
6. **校验配置**：`testparm -s`，不要直接重启一个语法错误的配置。
7. **启动/重启服务**：`smbd` 必须；`nmbd` 只在需要 NetBIOS 时启用。
8. **放行防火墙**：只允许内网网段，不要对公网开放 445。
9. **从客户端验证**：列共享、读、写、删除、拒绝路径。
10. **接日志和监控**：`journalctl`、`/var/log/samba/`、`smbstatus`。

## 关键命令与配置

### 安装和启动

```bash
sudo apt update
sudo apt install -y samba smbclient

sudo systemctl enable --now smbd
# 只有旧版 Windows 网络发现/NetBIOS 需要时才启用 nmbd
# sudo systemctl enable --now nmbd

systemctl is-active smbd
ss -tlnp | grep -E ':(139|445)\b'
```

Ubuntu 26.04 默认 `disable netbios = yes`，所以 `nmbd` 显示 inactive 是正常的，不是故障。

### 目录、组和 Linux 权限

```bash
sudo groupadd -f sambashare
sudo install -d -o root -g sambashare -m 2770 /srv/samba/share
sudo usermod -aG sambashare alice

ls -ld /srv/samba/share
# drwxrws--- root sambashare
```

`2770` 的 `2` 是 setgid：目录里新建的文件/子目录会继承 `sambashare` 组。

### Samba 用户

系统用户必须先存在：

```bash
id alice
sudo smbpasswd -a alice
sudo smbpasswd -e alice
sudo pdbedit -L
```

`smbpasswd` 设置的是 Samba 密码，不是 Linux 登录密码。禁用和删除：

```bash
sudo smbpasswd -d alice
sudo smbpasswd -x alice
```

### `smb.conf` 示例

```ini
[share]
   path = /srv/samba/share
   browseable = yes
   read only = no
   valid users = @sambashare
   force group = sambashare
   create mask = 0660
   directory mask = 2770
   guest ok = no
   hosts allow = 192.168.159.0/24
```

| 参数 | 作用 |
|---|---|
| `path` | 共享目录，必须是绝对路径 |
| `valid users` | 允许访问的用户或组，`@` 表示组 |
| `read only` | `no` 才允许写；仍受 Linux 权限限制 |
| `force group` | 新建文件统一归到该组 |
| `create mask` / `directory mask` | 新文件/目录权限 |
| `guest ok` | `no` 表示不允许匿名 |
| `hosts allow` | 来源网段限制，降低误暴露风险 |

### 校验、重启、验证

```bash
sudo testparm -s
sudo systemctl restart smbd

smbclient -L //127.0.0.1 -U alice
smbclient //127.0.0.1/share -U alice -c 'ls'
sudo smbstatus
```

写入测试：

```bash
printf 'samba test\n' > /tmp/samba-test.txt
smbclient //127.0.0.1/share -U alice \
  -c 'put /tmp/samba-test.txt samba-test.txt; ls; del samba-test.txt'
```

错误密码应返回 `NT_STATUS_LOGON_FAILURE`：`smbclient //127.0.0.1/share -U 'alice%wrong-password' -c 'ls'`。

### 客户端访问

| 客户端 | 地址 |
|---|---|
| Windows | `\\192.168.159.130\share` |
| macOS | `smb://192.168.159.130/share` |
| Linux | `smbclient //192.168.159.130/share -U alice` |

远端连不上：先 `ping -c 3 192.168.159.130`、`nc -vz 192.168.159.130 445`；Windows 先 `net use * /delete` 清旧凭据。

### 日志和防火墙

```bash
sudo journalctl -u smbd -n 50 --no-pager
sudo tail -f /var/log/samba/log.smbd

sudo ufw allow Samba
sudo ufw status
```

## 决策与取舍

| 选择 | 适用场景 | 代价 |
|---|---|---|
| 认证共享 | 绝大多数内网共享 | 需要维护 Samba 用户和密码 |
| Guest 共享 | 临时投放、公开只读 | 无法审计到人，容易误开放写权限 |
| 专用用户 | 生产文件共享 | 多一个账号要管理 |
| `root` 共享 | 临时实验 | 文件归 root，权限过大，不建议生产 |
| `/srv/samba/share` | 服务器统一管理 | 需要单独规划磁盘和备份 |
| `/home/<user>/share` | 个人目录共享 | 受 home 权限和配额影响 |
| 只启 `smbd` | 现代 Windows/macOS/Linux | 不支持旧版网络邻居发现 |
| 启 `smbd` + `nmbd` | 旧设备、NetBIOS 依赖 | 增加广播和解析面，现代网络通常不需要 |
| 独立文件服务器 | 小团队、内网 | 需要自己管认证、备份、权限 |
| Samba AD DC | 需要域认证、集中身份 | 复杂度和运维成本显著上升 |

SMB 和 NFS 的选择：跨 Windows/macOS 优先 SMB；纯 Linux 高性能共享通常 NFS 更简单。

## 常见坑 / 反模式

| 症状 | 常见原因 | 修复 |
|---|---|---|
| `NT_STATUS_LOGON_FAILURE` | 没有 `smbpasswd -a`、用户被禁用、用户名错误 | `pdbedit -L`、重新 `smbpasswd -a/-e` |
| `NT_STATUS_ACCESS_DENIED` | `valid users` 不含该用户、Linux mode 不允许、SELinux/AppArmor 拦截 | 同时检查 share 配置和 `ls -ld` |
| 能读不能写 | `read only = yes` 或目录没有组写权限 | 改 `read only = no`，补 `chmod 2770` |
| `nmbd` 起不来 | Ubuntu 默认 `disable netbios = yes` | 不需要旧网络发现就保持关闭 |
| 端口不通 | 防火墙、云安全组、监听地址 | `ss -tlnp`、`ufw status`、安全组 |
| 匿名能进 | `guest ok = yes` 或 `map to guest = bad user` | 设 `guest ok = no`，必要时 `map to guest = never` |
| 改 Linux 密码后 SMB 仍用旧密码 | Samba 密码独立 | 再执行 `smbpasswd alice` |
| 旧设备连不上 | SMB1 默认禁用 | 优先升级设备，不要轻易开 SMB1 |
| 文件属主混乱 | `force user` / `force group` 配置不一致 | 明确共享模型，统一 mask 和组 |
| 公网暴露 445 | 直接映射端口 | 只开内网，VPN/跳板机访问 |

反模式：为了省事直接用 `root` 共享、`guest ok = yes` + `read only = no`、把 445 暴露到公网、只改 `smb.conf` 不看 Linux 权限、配置后不跑 `testparm`。

## 动手练习

在测试机完成：

1. 创建系统用户 `smbuser1`、`smbuser2`，加入 `sambashare` 组。
2. 配置两个共享：
   - `[rw]` → `/srv/samba/rw`，组内可读写。
   - `[ro]` → `/srv/samba/ro`，只读。
3. 用 `smbuser1` 在 `rw` 上传、读取、删除文件。
4. 用 `smbuser2` 尝试写 `ro`，应失败。
5. 匿名访问两个共享，应失败。
6. 运行 `testparm -s`、`smbstatus`，查看一次 `journalctl -u smbd`（需要时加 `sudo`）。

验收标准：

- `smbclient -L` 能看到两个共享。
- `rw` 写入成功，`ro` 写入返回 `ACCESS_DENIED`。
- 匿名访问返回 `LOGON_FAILURE` 或 `ACCESS_DENIED`。
- `testparm -s` 无错误。
- 目录权限符合 `2770` 或你设计的最小权限。

## 自检清单

- [ ] `smbd` 已 enabled 且 active。
- [ ] 445 只在内网接口/网段可达。
- [ ] `testparm -s` 无错误。
- [ ] Samba 用户存在且已启用（`pdbedit -L`）。
- [ ] Linux 目录权限与 `smb.conf` 的读写策略一致。
- [ ] 没有不必要的 `guest ok = yes`。
- [ ] 没有生产 `root` 共享。
- [ ] `hosts allow` 或防火墙限制来源。
- [ ] 日志、连接数、磁盘空间有监控。
- [ ] 备份和恢复演练过，不只备份配置。

## 对应 skill 与延伸阅读

本文不对应已安装的 DevOps/SRE skill；内容来自 Samba 官方文档和 Ubuntu Server 文档。

- [smb.conf(5)](https://www.samba.org/samba/docs/current/man-html/smb.conf.5.html)
- [smbpasswd(8)](https://www.samba.org/samba/docs/current/man-html/smbpasswd.8.html)
- [testparm(1)](https://www.samba.org/samba/docs/current/man-html/testparm.1.html)
- [Ubuntu Server: Samba](https://documentation.ubuntu.com/server/how-to/samba/)
- [Samba: Setting up a standalone server](https://wiki.samba.org/index.php/Setting_up_Samba_as_a_Standalone_Server)
- 本机：`man smb.conf`、`man smbpasswd`、`man testparm`
