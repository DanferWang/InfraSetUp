# 远程 VPN + AI 平台部署路线图

## 目标

构建一个位于荷兰的轻量服务器平台，实现：

- 中国远程办公与开发
- VPN 接入
- 私有 AI 服务
- NAS 存储
- 未来扩展到约 50 名用户

---

# 第一阶段：实验验证（当前）

## 目标

验证技术可行性。

### 硬件

- 现有 MacBook, Windows host

### 软件

- Docker Desktop
- WireGuard
- wg-easy
- Ollama
- Open WebUI

### 架构

```text
Phone (5G) or Mac or Windows
       │
 WireGuard
       │
 MacBook
    ├── Ollama
    ├── Open WebUI
    └── SSH
```

### 验证内容

- VPN 连接成功
- Open WebUI 可访问
- SSH 可访问
- IntelliJ Remote Development 可用
- VS Code Remote SSH 可用

### 成本

```text
0 €
```

预计时间：

```text
1~2 天
```

---

# 第二阶段：个人长期使用（1~5人）

## 目标

实现长期稳定运行。

### 推荐硬件

#### 方案A

```text
GMKtec EVO-X5 PRO AI Max 495 
```

#### 方案B

```text
NVIDIA DGX Spark
```

### 建议最低配置

```text
AMD Ryzen AI HX370
64GB RAM
4TB NVMe SSD
2.5GbE
```

### 操作系统

```text
Ubuntu Server 24.04 LTS
Windows Pro
Unix like / Linux distribution 
```

### 服务部署

```text
Docker
├── wg-easy
├── Ollama
├── Open WebUI
├── Nginx Proxy Manager
├── Portainer
└── Watchtower
```

### 架构

```text
中国电脑
      │
 WireGuard
      │
荷兰 Mini PC
      │
 ├── 开发环境
 ├── AI服务
 ├── 文件存储
 └── 互联网出口
```

### 预算

```text
5000~7000 €
```

---

# 第三阶段：小规模团队（5~20人）

## 目标

开始支持多人接入。

### VPN升级

从：

```text
wg-easy
```

迁移到：

```text
Headscale
```

Headscale = 自建版 Tailscale。

### 优势

- 用户管理
- ACL 权限控制
- 设备管理
- 用户隔离
- 自动注册

### 架构

```text
Headscale

├── User A
├── User B
├── User C
└── User D
```

### 网络规划

#### VPN专用网段(仿真示例)

```text
10.10.0.0/24
```

#### AI服务网段

```text
10.20.0.0/24
```

#### NAS网段

```text
10.30.0.0/24
```

---

# 第四阶段：正式平台（20~50人）

## 总体架构

```text
                用户

                  │
             Headscale

                  │

           VPN Gateway

                  │

        ┌─────────┼─────────┐

        │         │         │

     AI节点    开发节点    存储节点
```

---

# Server 1：VPN Gateway

## 职责

- VPN接入
- 用户认证
- 流量控制
- 监控

### 配置最低建议

```text
12 Core CPU
32GB RAM
1TB SSD
```

### 服务

```text
Headscale
Traefik
Prometheus
Grafana
CrowdSec
```

---

# Server 2：AI 服务器

## 职责

- AI推理
- Open WebUI
- API服务

### 推荐最低配置

```text
AMD 9950X or AI Max

200GB RAM

RTX 5090 or Blackwell architecture GPU
```

### 软件

```text
vLLM
Open WebUI
Qwen3
DeepSeek
```

### 不推荐

```text
50人共享 Ollama
```

### 推荐

```text
50人共享 vLLM
```

并发能力更强。

---

# Server 3：存储节点

### 方案

可整合至Server 1

### 职责

```text
NAS
Git 仓库
AI模型缓存
备份
媒体存储
```

---

# 网络要求

## 推荐运营商

### 荷兰

```text
KPN Fiber
```

或

```text
Odido Fiber
```

## 最低建议

```text
1 Gbps Down
1 Gbps Up
```

### 推荐

```text
2.5 Gbps Fiber
```

如可获得。

---

# AI 服务路线

## 当前

```text
Ollama
+
Open WebUI
+
Qwen 3 8B
```

## 后期

```text
vLLM
+
Open WebUI
+
Qwen 32B
+
DeepSeek
```

---

# 安全方案

## VPN

每个用户：

```text
独立 WireGuard Key
```

禁止：

```text
共享配置文件
```

---

## 服务器

安装：

```text
UFW
Fail2Ban
CrowdSec
```

---

## HTTPS

统一使用：

```text
Let's Encrypt
```

---

## 身份认证

推荐：

```text
Authelia
```

实现：

- MFA
- SSO
- 统一登录

---

# 数据备份

## 本地备份

```text
每天
```

## 异地备份

```text
Backblaze
```

或

```text
Azure Storage
```

## 保留策略

```text
7天
30天
90天
```

---

# 实施顺序

## 第1周

```text
MacBook
 ├── Docker
 ├── WireGuard
 ├── Ollama
 └── Open WebUI
```

---

## 第1个月

购买：

```text
Mini PC
64GB RAM
4TB SSD
```

迁移：

```text
Ubuntu Server
wg-easy
Open WebUI
Ollama
```

---

## 用户达到10+

升级：

```text
Headscale
```

---

## 用户达到20+

新增：

```text
NAS
```

---

## 用户达到30~50+

新增：

```text
GPU Server
RTX 5090
vLLM
```

---

# 最终推荐配置

```text
Server A
─────────────
Mini PC
VPN
Headscale

Server B
─────────────
AI Max
200GB RAM
RTX 5090 or Blackwell architecture GPU
AI Models

Server C
─────────────
备份
存储
```

预计总投入：

```text
初期：1,500 €

阶段二：5,000~7,000 €

50人规模：
6,000~10,000 €
```

该路线可从个人使用平滑扩展到约 50 人规模，无需推倒重建。