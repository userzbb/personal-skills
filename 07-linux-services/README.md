# Linux 服务运维

## 这个主题解决什么问题

Linux 服务运维关注的是“把一台服务器上的基础服务安全、可验证地跑起来”，包括安装、配置、认证、权限、systemd、防火墙、日志和故障排查。它和 Kubernetes 平台运维不同：这里直接面对主机、协议和系统服务。

## 文档列表与推荐顺序

1. [Samba 文件共享](01-samba.md)：SMB/CIFS、`smbd`/`nmbd`、认证共享、Linux 权限、445/139、常见故障。

## 前置知识

- Linux 用户、组、`chmod`/`chown`、setgid
- systemd 的 `enable`/`start`/`status`/`journalctl`
- TCP 端口、防火墙、内网/公网边界
- 基础故障排查：`ss`、`testparm`、日志

## 与其他主题的边界

| 主题 | 边界 |
|---|---|
| [Kubernetes 交付](../02-kubernetes-delivery/README.md) | 这里管主机服务，不涉及 Pod/Deployment |
| [Secrets 管理](../01-cicd-gitops/04-secrets-management.md) | 这里只讲服务自身的认证配置，不展开 Vault/云密钥 |
| [可观测性](../04-observability/README.md) | 这里只讲服务日志和连通性，不展开 Prometheus/Grafana 体系 |
| [SRE 与事故响应](../05-sre-incident/README.md) | 这里讲单机服务排障，不展开 SLO/On-call 流程 |

## 最小学习路径

1. 先读 [Samba 文件共享](01-samba.md) 的“核心概念”和“标准工作流”。
2. 在一台测试机完成“动手练习”：认证共享、只读共享、拒绝匿名。
3. 用 `testparm`、`smbclient`、`smbstatus`、`journalctl` 各验证一次。
4. 把 `hosts allow`、防火墙、专用用户、备份写入自己的检查清单。
5. 再把同样的方法迁移到 NFS、FTP、rsync 等其他主机服务。
