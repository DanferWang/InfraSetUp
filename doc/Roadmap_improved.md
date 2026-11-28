# 远程 VPN + AI 平台部署路线图

## 1. 项目目标

构建一个部署在荷兰的轻量级远程服务平台，实现：

- 从中国远程办公与开发
- 安全访问荷兰家庭网络和开发环境
- 为授权用户提供 VPN 接入
- 提供私有 AI 推理服务
- 提供 Git、文件存储和 NAS 服务
- 支持监控、日志、备份和身份认证
- 从个人实验平滑扩展至约 50 名用户

> 本方案应优先用于访问自有开发环境、私有 AI 和内部资源。  
> 在向中国大陆用户提供跨境互联网出口前，需要单独完成法律、运营商和平台条款评估。

---

# 2. 设计原则

## 2.1 VPN 与 AI 服务分离

VPN 服务和 AI 推理服务的负载特征不同：

- VPN 更依赖网络带宽和稳定性
- AI 更依赖 GPU、显存、内存和散热
- AI 服务故障不应影响 VPN 接入
- VPN 升级或重启不应中断 AI 推理任务

在用户规模扩大后，应将 VPN Gateway 和 AI Server 部署在不同设备上。

## 2.2 每名用户使用独立身份

每名用户必须拥有：

- 独立账号
- 独立设备注册
- 独立 WireGuard 密钥
- 独立 AI 服务账号
- 独立资源配额
- 可撤销的访问权限

禁止多人共享同一个 VPN 配置文件、管理员账号或 API Key。

## 2.3 默认最小权限

用户默认只能访问：

- 获准的开发环境
- Open WebUI
- Git 服务
- 指定文件存储
- 指定内部应用

是否允许通过荷兰节点访问公共互联网，应由独立的访问策略控制。

## 2.4 分阶段扩展

平台按照以下路线演进：

```text
MacBook / Windows 实验
        ↓
独立 Mini PC
        ↓
Headscale 多用户接入
        ↓
VPN、AI、存储服务分离
        ↓
独立 GPU 推理服务器
        ↓
约 50 人规模平台
```

---

# 3. 最终目标架构

```text
                 授权用户设备

      Windows / macOS / Linux / Mobile
                         │
                         │ WireGuard
                         ▼
              Headscale 控制平面
                         │
                         ▼
                   VPN Gateway
                         │
          ┌──────────────┼──────────────┐
          │              │              │
          ▼              ▼              ▼
       AI 网络         开发网络        存储网络
          │              │              │
     Open WebUI       Gitea/GitLab      NAS
     vLLM             SSH               Backup
     AI Models        Code Server       Model Cache
          │              │              │
          └──────────────┼──────────────┘
                         │
                         ▼
                 监控与日志平台

       Prometheus / Grafana / Loki / Alerting
```

---

# 4. 第一阶段：实验验证

## 4.1 目标

使用现有设备验证：

- VPN 连接
- 远程访问
- AI 服务
- 开发工具
- 网络转发
- Docker 服务编排

## 4.2 实验硬件

可以使用以下任一设备作为临时服务器：

- 现有 MacBook
- Windows Pro 主机
- Linux 主机
- 一台额外的测试电脑

建议使用手机 5G 网络或另一条外部网络模拟中国远程连接环境。

## 4.3 实验软件

- Docker Desktop
- WireGuard
- wg-easy
- Ollama
- Open WebUI
- SSH Server
- VS Code Remote SSH
- IntelliJ Remote Development

## 4.4 实验架构

```text
Phone 5G / Mac / Windows Client
                 │
                 │ WireGuard
                 ▼
       MacBook / Windows Host
                 │
       ┌─────────┼─────────┐
       │         │         │
       ▼         ▼         ▼
     Ollama   Open WebUI   SSH
```

## 4.5 验证内容

### VPN 验证

- 客户端可以连接 WireGuard
- 每台设备使用独立密钥
- 客户端可以访问服务器 VPN 地址
- 客户端可以访问指定内部服务
- VPN 断开后内部服务不可访问
- DNS 解析符合预期
- 没有不必要的 DNS 或 IPv6 泄漏

### AI 验证

- Open WebUI 可以访问
- Open WebUI 可以调用 Ollama
- Qwen 8B 等小型模型可以正常推理
- 多个测试账号可以独立登录
- AI 服务不直接暴露到公网

### 开发验证

- SSH 可以通过 VPN 访问
- VS Code Remote SSH 可以连接
- IntelliJ Remote Development 可以连接
- Git Clone、Pull 和 Push 可以使用
- Docker 容器可以在远程主机运行

## 4.6 预计成本

```text
硬件成本：0 €
软件成本：0 €
```

## 4.7 预计时间

```text
1 至 3 天
```

---

# 5. 第二阶段：个人长期使用

## 5.1 目标

支持 1 至 5 名用户，实现：

- 24×7 稳定运行
- VPN 接入
- 私有 AI
- 远程开发
- 基础文件存储
- 自动备份
- 基础监控

## 5.2 硬件路线选择

AI Max 共享内存路线与 NVIDIA 独立 GPU 路线应根据目标模型和并发量选择，不建议为了堆配置而同时购买两套重叠设备。

### 路线 A：低功耗一体化设备

可考虑：

```text
AMD Ryzen AI Max+ 平台
128GB 统一内存
4TB NVMe SSD
2.5GbE 或更高速网络
```

适合：

- 家庭部署
- 低噪声环境
- 1 至 10 名轻度用户
- 小型和中型量化模型
- 实验和开发
- 对并发要求不高的 AI 服务

优点：

- 功耗较低
- 设备体积小
- 内存容量较大
- 部署和维护简单
- 无需独立显卡主机

限制：

- AI 软件兼容性需要提前验证
- 并发性能通常不如高端 NVIDIA GPU
- 不适合作为 50 人高并发平台的唯一 AI 节点

### 路线 B：NVIDIA 独立 GPU

可考虑：

```text
12 至 16 核 CPU
128GB 至 192GB RAM
RTX 5090 或后续兼容 GPU
4TB NVMe SSD
2.5GbE 或 10GbE
```

适合：

- CUDA 生态
- vLLM
- 高吞吐推理
- 20 至 50 名用户
- 更高并发要求
- 未来增加第二台 GPU 节点

优点：

- AI 软件生态成熟
- vLLM 支持更好
- 吞吐量和并发扩展能力更强
- 更适合作为正式 AI 推理节点

限制：

- 功耗和散热要求较高
- 噪声可能较大
- 家庭部署需要检查供电和通风
- 单卡显存仍会限制可加载的模型

### 路线 C：DGX Spark 类设备

可作为：

- AI 开发节点
- 模型评估节点
- 原型验证节点
- 特定 NVIDIA AI 工作流节点

采购前需要确认：

- 实际交付价格
- 软件兼容性
- 模型推理吞吐量
- 内存和带宽限制
- 是否适合长期多用户并发
- 是否可使用 vLLM 或目标推理框架

不应仅根据产品定位直接认定其可以承载 50 名用户。

## 5.3 最低建议配置

```text
CPU：AMD Ryzen AI HX 370 或同级
RAM：64GB
Storage：4TB NVMe SSD
Network：2.5GbE
Power：支持断电恢复
UPS：建议配置
```

如果预算允许，长期使用建议直接选择：

```text
RAM：128GB
Storage：4TB 至 8TB NVMe SSD
Network：2.5GbE 或 10GbE
```

## 5.4 操作系统

### 推荐

```text
Ubuntu Server 24.04 LTS
```

适合：

- Docker
- Headscale
- vLLM
- NVIDIA Container Toolkit
- 自动化运维
- 无界面服务器

### 可选

```text
Windows 11 Pro
```

适合：

- Windows 开发工具
- Windows Remote Desktop
- 特定 Windows 应用
- 临时实验环境

### 不建议的表述

不应将操作系统笼统写成：

```text
Unix-like / Linux distribution
```

正式部署应固定一个主平台，以减少维护差异。建议以 Ubuntu Server LTS 作为生产基线。

## 5.5 服务部署

```text
Docker Compose
├── Headscale
├── Headscale UI
├── Open WebUI
├── Ollama
├── Gitea
├── Code Server
├── Reverse Proxy
├── Prometheus
├── Grafana
├── Loki
└── Backup Service
```

## 5.6 关于自动更新

不建议让 Watchtower 无条件自动更新所有生产容器。

更安全的方式是：

```text
测试环境
    ↓
验证新版本
    ↓
备份配置和数据库
    ↓
手动或按维护窗口升级
    ↓
健康检查
    ↓
必要时回滚
```

可以使用自动化工具检查新版本，但正式环境应保留人工审批和版本锁定。

## 5.7 架构

```text
中国远程设备
       │
       │ WireGuard
       ▼
荷兰 Mini PC
       │
       ├── Headscale
       ├── 开发环境
       ├── Open WebUI
       ├── Ollama
       ├── Git 服务
       ├── 文件存储
       └── 受控互联网出口
```

## 5.8 预算建议

预算取决于选择的硬件路线。

```text
普通 Mini PC：
1,000 至 2,000 €

高内存 AI Max 平台：
2,000 至 4,000 €

NVIDIA GPU 工作站：
4,000 至 7,000 €
```

实际采购前应单独确认内存、SSD、GPU、税费和保修成本。

---

# 6. 第三阶段：小规模团队

## 6.1 目标

支持 5 至 20 名用户，实现：

- 用户和设备统一管理
- ACL 权限控制
- 网络隔离
- 多用户 AI 服务
- 统一身份认证
- 基础审计
- 故障告警

## 6.2 VPN 演进路线

### 实验阶段

```text
wg-easy
```

适合快速理解 WireGuard 和完成初始连接测试。

### 长期多人平台

```text
Headscale
```

Headscale 可以作为自托管的 Tailscale 控制服务器，并利用 WireGuard 建立设备之间的加密连接。

如果已经明确未来需要多人使用，可以在第二阶段提前引入 Headscale，避免后期重新分发大量纯 WireGuard 配置。

## 6.3 Headscale 能力

- 用户管理
- 设备管理
- ACL 权限控制
- 节点注册
- 密钥生命周期管理
- 设备撤销
- 子网路由
- Exit Node 管理
- MagicDNS 类名称解析

## 6.4 访问架构

```text
Headscale
│
├── Admin Group
│   ├── Admin Laptop
│   └── Admin Phone
│
├── Developer Group
│   ├── Developer A
│   ├── Developer B
│   └── Developer C
│
├── AI User Group
│   ├── User A
│   ├── User B
│   └── User C
│
└── Infrastructure
    ├── VPN Gateway
    ├── AI Server
    ├── Dev Server
    └── NAS
```

## 6.5 网络规划

以下网段仅作为仿真示例，正式部署前需要确认不与家庭网络、公司网络或客户端网络冲突。

### VPN 客户端网段

```text
10.10.0.0/24
```

### 管理网段

```text
10.20.0.0/24
```

仅管理员和基础设施服务可以访问。

### AI 服务网段

```text
10.30.0.0/24
```

部署：

- Open WebUI
- Ollama
- vLLM
- 模型 API
- GPU 监控

### 存储网段

```text
10.40.0.0/24
```

部署：

- NAS
- 备份服务
- Git 数据
- 模型缓存
- 对象存储

### 开发网段

```text
10.50.0.0/24
```

部署：

- SSH
- Code Server
- Gitea 或 GitLab
- Docker 开发环境
- CI Runner

## 6.6 ACL 示例原则

```text
Admin
├── 可以访问所有管理服务
├── 可以管理用户和设备
└── 可以查看监控和日志

Developer
├── 可以访问开发服务器
├── 可以访问 Git
├── 可以访问 AI 服务
└── 默认不可访问管理网段

AI User
├── 可以访问 Open WebUI
├── 可以访问指定 AI API
└── 不可访问 SSH、NAS 和管理服务

Storage User
├── 可以访问指定文件夹
└── 不可访问基础设施管理界面
```

---

# 7. 第四阶段：正式平台

## 7.1 目标

支持 20 至 50 名授权用户，并实现服务隔离和独立扩展。

## 7.2 总体架构

```text
                   用户设备
                       │
                       │ WireGuard
                       ▼
                Headscale Control
                       │
                       ▼
                  VPN Gateway
                       │
        ┌──────────────┼──────────────┐
        │              │              │
        ▼              ▼              ▼
     AI Server      Dev Server      Storage Server
        │              │              │
     Open WebUI      Git Service       NAS
     vLLM            SSH               Backup
     Models          Code Server       Model Cache
        │              │              │
        └──────────────┼──────────────┘
                       │
                       ▼
             Monitoring and Logging
```

---

# 8. Server A：VPN Gateway 与控制节点

## 8.1 职责

- VPN 接入
- Headscale 控制平面
- 用户和设备管理
- ACL 权限控制
- 子网路由
- Exit Node
- DNS 管理
- 流量监控
- 安全告警

## 8.2 配置建议

对于 WireGuard 和 Headscale 本身，12 核 CPU 和 32GB RAM 通常不是最低要求，而是留有较大余量的建议配置。

```text
CPU：8 至 12 Core
RAM：16GB 至 32GB
Storage：500GB 至 1TB SSD
Network：2.5GbE
Operating System：Ubuntu Server 24.04 LTS
```

## 8.3 服务

```text
Headscale
Headscale UI
Reverse Proxy
Prometheus
Grafana
Loki
CrowdSec
Node Exporter
Network Exporter
Backup Agent
```

## 8.4 部署位置

正式服务可以考虑把 VPN Gateway 放在荷兰云服务器或数据中心，而不是完全依赖家庭宽带。

```text
用户
  │
  ▼
荷兰云端 VPN Gateway
  │
  ├── 荷兰家庭 AI Server
  ├── 荷兰家庭 Dev Server
  └── 荷兰家庭 NAS
```

优点：

- 固定公网 IP
- 更稳定的网络入口
- 家庭公网 IP 不直接暴露
- 家庭断网时控制面仍可用
- 更容易更换家庭 ISP
- 可以单独处理 DDoS 和异常流量

---

# 9. Server B：AI 推理服务器

## 9.1 职责

- AI 模型推理
- Open WebUI
- OpenAI-compatible API
- 模型管理
- 用户配额
- 并发控制
- GPU 监控

## 9.2 硬件路线一：AI Max 平台

```text
CPU/APU：AMD Ryzen AI Max+ 系列
Unified Memory：128GB 或更高
Storage：4TB 至 8TB NVMe SSD
Network：2.5GbE 或 10GbE
```

适合：

- 大内存量化模型
- 较低并发
- 家庭低功耗部署
- 研发和模型实验
- 作为第二 AI 节点

## 9.3 硬件路线二：NVIDIA GPU 工作站

```text
CPU：AMD Ryzen 9 9950X 或同级
RAM：128GB 至 192GB
GPU：RTX 5090 或后续受支持的 NVIDIA GPU
Storage：4TB 至 8TB NVMe SSD
Network：10GbE 推荐
Power Supply：根据 GPU 功耗预留
Cooling：高规格风冷或水冷
```

不建议将“200GB RAM”作为固定最低要求，因为常见平台通常使用标准化内存容量，例如：

```text
128GB
192GB
256GB
```

应根据：

- 模型大小
- GPU 显存
- KV Cache
- 并发数量
- 是否进行 CPU Offload
- 是否同时运行多个模型

来确定最终内存容量。

## 9.4 AI 软件

### 实验阶段

```text
Ollama
Open WebUI
Qwen 8B
```

### 小规模阶段

```text
Ollama
Open WebUI
多个用户账号
访问配额
基础监控
```

### 正式阶段

```text
Open WebUI
vLLM
Qwen 系列模型
DeepSeek 系列模型
Prometheus GPU Metrics
API Gateway
Rate Limiting
```

## 9.5 不推荐的正式方案

```text
50 名用户
      │
      ▼
单一 Ollama 实例
      │
      ▼
单一模型
```

问题包括：

- 并发能力有限
- 请求容易排队
- 缺少完善的调度能力
- 单点故障
- 难以进行用户配额管理
- 大模型加载会影响其他用户

## 9.6 推荐的正式方案

```text
Open WebUI
      │
      ▼
API Gateway
      │
      ▼
vLLM Inference Server
      │
      ├── Qwen Model
      ├── DeepSeek Model
      └── Embedding Model
```

用户规模继续增长后：

```text
Open WebUI
      │
      ▼
Load Balancer
      │
      ├── vLLM Node 1
      ├── vLLM Node 2
      └── vLLM Node 3
```

## 9.7 用户容量说明

“50 名注册用户”不等于“50 名同时推理用户”。

硬件规划应根据以下指标进行：

```text
注册用户数
每日活跃用户数
峰值并发请求数
平均输入 Token 数
平均输出 Token 数
目标响应速度
使用模型大小
上下文长度
```

部署前应先以 5 至 10 名用户进行真实负载测试，再决定是否增加 GPU 节点。

---

# 10. Server C：存储与备份节点

## 10.1 职责

```text
NAS
Git 数据
AI 模型缓存
用户文件
数据库备份
配置备份
监控数据
媒体存储
快照
异地备份缓存
```

## 10.2 独立部署

推荐在正式平台中独立部署：

```text
TrueNAS
Synology NAS
Linux + ZFS
```

## 10.3 与 Server A 整合

实验和小规模阶段可以暂时整合至 Server A，但需要满足：

- 系统盘和数据盘分离
- 使用 RAID 或 ZFS 镜像
- 有独立异地备份
- VPN 配置与用户数据定期备份
- 存储故障不能阻止 VPN Gateway 启动

## 10.4 存储建议

```text
System SSD：
1TB NVMe

Application SSD：
2TB 至 4TB NVMe

Model Storage：
4TB 至 8TB NVMe

Backup Storage：
大容量 HDD 阵列
```

---

# 11. 公网入口与域名

## 11.1 VPN 服务

VPN 服务应使用：

- 固定公网 IP，或
- 动态 DNS，或
- 云端 VPN Gateway

家庭服务器需要检查：

- 是否具有公网 IPv4
- 是否处于 CGNAT 后面
- 路由器是否支持端口转发
- ISP 是否允许公开服务器
- 家庭 IP 是否会定期变化

## 11.2 Web 管理界面

对于以下管理服务：

- Headscale UI
- Grafana
- Portainer
- NAS 管理界面
- 服务器管理界面

默认只允许从 VPN 和管理网段访问，不应直接暴露到公共互联网。

## 11.3 Reverse Proxy

可以选择：

```text
Traefik
```

或：

```text
Nginx Proxy Manager
```

生产环境建议固定一种，避免维护两套反向代理。

## 11.4 Cloudflare Tunnel

Cloudflare Tunnel 可以用于特定 Web 应用入口，但不应该替代整个 VPN 架构。

适合：

- 对外发布特定 HTTPS 应用
- 隐藏家庭公网 IP
- 增加身份认证层
- 避免开放 Web 管理端口

不适合：

- 替代 WireGuard
- 直接暴露所有内部服务
- 无限制提供完整互联网出口
- 绕过必要的访问控制

---

# 12. 监控与日志

## 12.1 监控组件

```text
Prometheus
Grafana
Node Exporter
GPU Exporter
Blackbox Exporter
Network Metrics
```

## 12.2 日志组件

```text
Loki
Promtail 或兼容日志代理
Container Logs
System Logs
Authentication Logs
```

## 12.3 关键监控指标

### VPN

- 在线设备数
- 每名用户流量
- VPN 握手状态
- 网络延迟
- 丢包率
- Exit Node 带宽
- 异常登录次数

### AI

- GPU 使用率
- GPU 显存
- GPU 温度
- 每秒 Token 数
- 请求排队时间
- 请求错误率
- 活跃用户数
- 模型加载状态

### 系统

- CPU 使用率
- RAM 使用率
- SSD 健康状态
- 磁盘容量
- 网络吞吐
- 容器状态
- UPS 状态
- 系统温度

## 12.4 告警方式

可以配置：

- Email
- Microsoft Teams Webhook
- Telegram Bot
- 手机 Push
- Grafana Alerting

关键告警包括：

```text
VPN Gateway 离线
AI Server 离线
GPU 温度过高
磁盘剩余空间不足
备份失败
异常登录
公网 IP 变化
家庭网络中断
UPS 切换到电池
```

---

# 13. 身份认证

## 13.1 推荐方案

小规模阶段可以使用：

```text
Authelia
```

更复杂的身份管理可以考虑：

```text
Authentik
```

## 13.2 目标能力

- MFA
- SSO
- 统一登录
- 用户组
- 应用权限
- 登录日志
- 账号禁用
- 密码策略
- 会话过期

## 13.3 管理员要求

管理员账号必须：

- 启用 MFA
- 不与普通用户账号共用
- 不允许密码登录 SSH
- 使用硬件安全密钥或身份验证器
- 使用独立恢复代码
- 定期审查管理员权限

---

# 14. 安全方案

## 14.1 VPN 安全

每名用户必须使用：

```text
独立账号
独立设备
独立 WireGuard Key
独立访问策略
```

禁止：

```text
共享配置文件
共享管理员账号
共享 API Key
匿名用户接入
公开发布注册链接
```

## 14.2 服务器安全

可以使用：

```text
UFW 或 nftables
Fail2Ban
CrowdSec
SSH Key Authentication
Automatic Security Updates
Disk Encryption
Secure Boot
```

不应同时重复配置多套相互冲突的防火墙规则。正式部署时需要选择统一的规则管理方式。

## 14.3 SSH 安全

```text
禁用 root 远程登录
禁用密码登录
仅允许 SSH Key
仅允许 VPN 网段访问
记录管理员操作
配置空闲连接超时
```

## 14.4 网络隔离

家庭个人设备与平台服务器应通过 VLAN 或独立网段隔离。

```text
VLAN 10：家庭设备
VLAN 20：服务器管理
VLAN 30：AI 服务
VLAN 40：存储
VLAN 50：访客网络
```

## 14.5 HTTPS

内部 Web 服务统一使用：

```text
HTTPS
Let's Encrypt
Internal CA
```

只允许 VPN 内访问的服务也建议启用 HTTPS，以避免内部网络中的明文凭据传输。

---

# 15. 数据备份

## 15.1 备份对象

必须备份：

- Headscale 数据库
- 用户和设备信息
- ACL 配置
- Docker Compose 文件
- 环境变量模板
- Reverse Proxy 配置
- Open WebUI 数据
- Git 仓库
- AI 服务配置
- Grafana Dashboard
- Prometheus 配置
- 身份认证系统数据库
- NAS 关键文件

无需反复异地备份可重新下载的模型文件，但应保留：

- 模型名称
- 模型版本
- 下载来源
- 校验值
- 量化版本
- 启动参数

## 15.2 本地备份

```text
每日增量备份
每周完整备份
关键配置变更前备份
数据库定期导出
```

## 15.3 异地备份

可以使用：

```text
Backblaze B2
Azure Storage
另一处物理位置的 NAS
加密移动硬盘
```

## 15.4 保留策略

示例：

```text
每日备份：保留 7 天
每周备份：保留 4 周
每月备份：保留 12 个月
关键配置：保留多个历史版本
```

## 15.5 备份验证

备份成功不等于可以恢复。

至少每季度执行一次：

```text
恢复 Headscale 数据库
恢复 Open WebUI
恢复 Git 仓库
恢复 ACL 配置
重建一个测试服务器
验证用户可以重新连接
```

---

# 16. 网络要求

## 16.1 荷兰家庭网络

优先选择：

- 对称光纤
- 稳定上传带宽
- 低丢包
- 可获得公网 IP
- 允许服务器使用
- 支持自有路由器或端口转发

## 16.2 带宽建议

### 实验阶段

```text
最低上传：100Mbps
```

### 1 至 10 名用户

```text
建议上传：500Mbps
```

### 20 至 50 名用户

```text
建议：
1Gbps Down
1Gbps Up
```

### 未来扩展

```text
2.5Gbps Fiber
```

是否真正需要 2.5Gbps，应根据并发流量监控结果决定。

## 16.3 内部网络

AI Server、Storage Server 和开发节点之间建议使用：

```text
最低：2.5GbE
推荐：10GbE
```

特别是以下场景：

- 大模型文件传输
- NAS 备份
- 多节点模型部署
- 大型 Git 仓库
- 虚拟机镜像
- AI 数据集传输

---

# 17. 高可用与电力

## 17.1 UPS

正式运行时建议配置 UPS，覆盖：

- VPN Gateway
- Router
- Fiber ONT
- Network Switch
- AI Server
- NAS

至少应保证断电后：

- VPN Gateway 可以安全关机
- NAS 可以安全关机
- 数据库不会损坏
- 路由器和光纤终端短时间继续运行

## 17.2 自动恢复

BIOS 应启用：

```text
Restore on AC Power Loss
```

系统应配置：

```text
Docker 自动启动
健康检查
容器自动重启
服务启动顺序
```

## 17.3 云端备用入口

正式平台可以保留一台低成本荷兰 VPS 作为：

- Headscale 控制节点
- VPN Gateway
- 紧急管理入口
- 状态监控节点
- 家庭服务器离线告警节点

---

# 18. 实施路线

## 第 1 周：实验环境

```text
MacBook 或 Windows Host
├── Docker
├── wg-easy
├── Ollama
├── Open WebUI
├── SSH
└── Remote Development
```

完成：

- 外部网络连接测试
- 手机 5G 测试
- AI 访问测试
- SSH 测试
- DNS 测试
- 基础网络转发测试

## 第 2 至 4 周：长期主机

购买并部署：

```text
Mini PC 或 AI Max 平台
64GB 至 128GB RAM
4TB SSD
Ubuntu Server 24.04 LTS
```

迁移服务：

```text
Headscale
Open WebUI
Ollama
Gitea
Code Server
Prometheus
Grafana
Backup
```

## 用户达到 5 人

增加：

```text
统一账号管理
MFA
ACL
日志
限速
用户使用政策
备份恢复测试
```

## 用户达到 10 人

完成：

```text
Headscale 正式化
管理网段隔离
AI 网段隔离
存储网段隔离
监控告警
云端备用入口
```

## 用户达到 20 人

新增：

```text
独立 NAS
独立 VPN Gateway
统一身份认证
集中日志
API 限流
AI 用户配额
```

## 用户达到 30 至 50 人

新增：

```text
独立 NVIDIA GPU Server
vLLM
独立 AI API Gateway
请求队列
限流策略
GPU 监控
负载测试
第二 AI 节点扩展能力
```

---

# 19. 最终推荐配置

## Server A：VPN 与控制节点

```text
类型：Mini PC 或小型服务器
CPU：8 至 12 Core
RAM：32GB
Storage：1TB SSD
Network：2.5GbE
OS：Ubuntu Server 24.04 LTS

Services：
- Headscale
- Reverse Proxy
- Authentication
- Prometheus
- Grafana
- Loki
- CrowdSec
```

## Server B：AI 推理节点

### 推荐正式路线

```text
CPU：AMD Ryzen 9 9950X 或同级
RAM：192GB
GPU：RTX 5090 或后续兼容 GPU
Storage：4TB 至 8TB NVMe
Network：10GbE
OS：Ubuntu Server 24.04 LTS

Services：
- vLLM
- Open WebUI
- AI API Gateway
- Qwen Models
- DeepSeek Models
- Embedding Models
- GPU Monitoring
```

### 低功耗替代路线

```text
AMD Ryzen AI Max+ Platform
128GB Unified Memory
4TB 至 8TB NVMe
2.5GbE 或 10GbE

Services：
- Ollama
- Open WebUI
- Development Models
- Low-Concurrency Inference
```

## Server C：存储节点

```text
类型：TrueNAS / Synology / Linux ZFS
Storage：根据数据量规划
Network：10GbE 推荐

Services：
- NAS
- Git Data
- Backup
- Model Cache
- Snapshots
- Offsite Backup Staging
```

---

# 20. 预算估算

## 实验阶段

```text
0 至 300 €
```

主要使用现有设备。

## 个人长期使用

```text
1,500 至 4,000 €
```

取决于 Mini PC、AI Max 平台、内存和 SSD 配置。

## 独立 NVIDIA AI 工作站

```text
4,000 至 7,000 €
```

取决于 GPU、内存、存储、机箱、电源和散热。

## 约 50 人正式平台

```text
6,000 至 12,000 €+
```

通常包括：

- VPN Gateway
- GPU Server
- NAS
- 网络交换机
- UPS
- 存储硬盘
- 云端备用节点
- 备份服务
- 域名和监控服务

预算不包含：

- 商业网络线路
- 合规咨询
- 运维人工成本
- 硬件保修扩展
- 第二 GPU 节点
- 电费和云服务长期费用

---

# 21. 部署前检查清单

## 网络

- [ ] 确认家庭宽带上传速度
- [ ] 确认是否具有公网 IPv4
- [ ] 确认是否存在 CGNAT
- [ ] 确认 ISP 是否允许服务器使用
- [ ] 配置固定内网 IP
- [ ] 配置 VLAN 和防火墙
- [ ] 准备动态 DNS 或固定公网 IP

## VPN

- [ ] 每名用户独立账号
- [ ] 每台设备独立密钥
- [ ] 配置 ACL
- [ ] 配置设备撤销流程
- [ ] 配置管理员 MFA
- [ ] 验证 DNS 和 IPv6 行为
- [ ] 验证客户端丢失后的处理流程

## AI

- [ ] 完成模型兼容性测试
- [ ] 完成 5 至 10 人并发测试
- [ ] 配置用户配额
- [ ] 配置 API 限速
- [ ] 配置 GPU 监控
- [ ] 配置模型版本记录
- [ ] 禁止公开访问推理 API

## 安全

- [ ] 禁用 SSH 密码登录
- [ ] 禁用 root 远程登录
- [ ] 管理界面仅允许 VPN 访问
- [ ] 配置 HTTPS
- [ ] 配置日志和告警
- [ ] 配置操作系统安全更新
- [ ] 配置磁盘加密
- [ ] 配置 UPS 和自动关机

## 备份

- [ ] 配置每日备份
- [ ] 配置异地备份
- [ ] 加密备份数据
- [ ] 测试数据库恢复
- [ ] 测试 Git 仓库恢复
- [ ] 测试 Headscale 恢复
- [ ] 记录灾难恢复步骤

## 合规与运营

- [ ] 明确平台是个人、内部还是商业用途
- [ ] 检查荷兰 ISP 使用条款
- [ ] 检查第三方 AI 平台条款
- [ ] 准备隐私声明
- [ ] 定义日志保留时间
- [ ] 定义用户可接受使用政策
- [ ] 评估中国跨境网络接入要求
- [ ] 商业运营前获得专业法律意见

---

# 22. 最终实施建议

推荐按照以下顺序推进：

```text
第一步
使用 MacBook 或 Windows 主机完成 WireGuard 实验

第二步
部署独立 Mini PC 和 Ubuntu Server

第三步
从 wg-easy 迁移到 Headscale

第四步
部署 Open WebUI、Ollama、Git 和监控服务

第五步
把管理、AI、开发和存储网络分区

第六步
增加统一身份认证、MFA、ACL 和日志系统

第七步
用户达到 20 人前拆分 VPN、AI 和存储节点

第八步
部署独立 NVIDIA GPU Server 和 vLLM

第九步
完成并发测试、备份恢复测试和故障演练

第十步
完成合规评估后再扩展到约 50 名用户
```

该路线支持从个人实验平滑扩展到约 50 名用户，并通过服务拆分、身份管理、网络隔离和可观测性建设，降低后期推倒重建的风险。