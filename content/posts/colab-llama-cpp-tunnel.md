---
title: "用 Google Colab 免费 GPU 跑 llama.cpp：Cloudflare 隧道接入本地 Agent 实战"
date: 2026-12-07T10:00:00+08:00
lastmod: 2026-12-07T10:00:00+08:00
draft: false
tags: ["AI", "llama.cpp", "Colab", "Cloudflare", "内网穿透", "Agent"]
categories: ["AI"]
author: "百里"
comment: false
toc: true
reward: true
---

> 没有本地显卡，也能拥有属于自己的大模型推理服务。本文记录如何用 Google Colab 的免费 Tesla T4 GPU 跑起 llama.cpp，再用 Cloudflare Tunnel 把服务安全地暴露到公网，让本地 Agent 直接调用。

---

## 1.1. 整体思路

Colab 提供免费的 GPU（通常是 Tesla T4），但容器生命周期短暂、没有公网 IP。解决思路分三步：

1. 在 Colab 里用 `llama-server` 起一个 OpenAI 兼容的 HTTP 服务；
2. 用 `cloudflared` 把 `127.0.0.1:9931` 映射成一个公网 HTTPS 地址；
3. 本地 Agent（Claude Code / Cline / 自研程序）把这个地址当成 OpenAI Base URL 调用。

```
本地 Agent  ──HTTPS──▶  Cloudflare 边缘节点  ──隧道──▶  Colab:9931(llama-server)
```

用到的地址：

- Colab：<https://colab.research.google.com/>
- 网盘：<https://drive.google.com/drive/my-drive>

---

## 1.2. 创建笔记本并连接 GPU

1. 打开 Colab，点击「文件 → 新建笔记本」；
2. 点击右上角「连接 → 更改运行时类型」，硬件加速器选择 **T4 GPU**；
3. 连接后会分配一台 Linux 虚拟机，下面所有命令都在 Colab 的代码单元格或终端里执行。

Colab 单元格里用 `!` 前缀执行 Shell 命令，用 `%` 执行魔法命令（如 `%cd`、`%env`）。

---

## 1.3. 检查环境

先确认显卡、内存、磁盘和系统信息：

```sh
!nvidia-smi && free -mh && df -h && cat /etc/os-release && uname -a && curl -s cip.cc
```

输出要点：

| 项目 | 说明 |
| --- | --- |
| `nvidia-smi` | 确认 T4 已被识别、CUDA 版本、显存占用 |
| `free -mh` | Colab 通常给 12~13 GB 内存 |
| `df -h` | 注意 Colab 磁盘约 100 GB，模型别下太大 |
| `cip.cc` | 查看出口 IP 与归属地，验证网络可用 |

> **Tesla T4**：2018 年发布的数据中心入门级显卡，性能大致相当于 RTX 2070，带宽约 320 GB/s，功耗仅 70 W。跑 4B 量化模型绰绰有余。

---

## 1.4. 安装 llama.cpp

官方一键安装脚本：

```sh
curl -LsSf https://llama.app/install.sh | FORCE_UPDATE=1 sh && echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bash_profile && source ~/.bash_profile
```

验证：

```sh
llama --help
llama serve --help
```

> Colab 每个单元格是独立 Shell，`source` 只对当前单元格生效。新单元格若找不到命令，可重新执行一次 `source ~/.bash_profile`，或直接用绝对路径 `~/.local/bin/llama`。

---

## 1.5. 下载并运行模型

- <https://huggingface.co>

### 1.5.1. 可选模型

- <https://huggingface.co/unsloth/Qwen3-0.6B-GGUF>
- <https://huggingface.co/ornith-ai/Ornith-1.5-9B-GGUF>

也可以直接把模型文件放在 Google 网盘，挂载到 Colab 后用 `-m` 指定路径加载。

网盘的路径：`/content/drive/MyDrive`

### 1.5.2. 启动服务

`llama serve -hf` 支持直接从 Hugging Face 拉取指定量化版本，无需手动下载：

0.6b

```sh
llama cli -hf unsloth/Qwen3-0.6B-GGUF:UD-Q4_K_XL
```

```bash
nohup llama serve -hf unsloth/Qwen3-0.6B-GGUF:UD-Q4_K_XL --alias tuned --port 9931 >> llama.log 2>&1 &
```

4b
```bash
llama cli -hf ornith-ai/Ornith-1.5-9B-GGUF:Q4_K_M -ngl 999
```

```bash
nohup llama serve -hf ornith-ai/Ornith-1.5-9B-GGUF:Q4_K_M -ngl 999 --alias tuned --port 9931 >> llama.log 2>&1 &
```

- `-hf 仓库:量化` : 在线拉取 GGUF 文件并缓存
- `--alias tuned` : 给模型一个简短别名，调用时 `model` 字段填 `tuned`
- `--port 9931` : 监听端口，与后面的隧道对应

首次运行会下载模型，耐心等日志出现 `server is listening on http://127.0.0.1:9931`。

### 1.5.3. 常用运维命令

```sh
# 查看日志
tail -f llama.log

# 杀掉 llama 进程
ps -ef | grep 'llama' | grep -v grep | awk '{print $2}' | xargs kill
```

---

## 1.6. 安装 Cloudflared

- 在终端里执行

```sh
# Add cloudflare gpg key
sudo mkdir -p --mode=0755 /usr/share/keyrings
curl -fsSL https://pkg.cloudflare.com/cloudflare-main.gpg | sudo tee /usr/share/keyrings/cloudflare-main.gpg >/dev/null

# Add this repo to your apt repositories
echo 'deb [signed-by=/usr/share/keyrings/cloudflare-main.gpg] https://pkg.cloudflare.com/cloudflared any main' | sudo tee /etc/apt/sources.list.d/cloudflared.list

# install cloudflared
sudo apt-get update && sudo apt-get install cloudflared
```

验证：`cloudflared --version`

---

## 1.7. 方案 A：临时快速隧道（Quick Tunnel）

最简单，无需登录，直接获得一个随机 `*.trycloudflare.com` 域名：

```sh
cloudflared tunnel --url http://127.0.0.1:9931
```

```sh
nohup cloudflared tunnel --url http://127.0.0.1:9931 >> cf.log 2>&1 &
```

输出类似：

```
https://xxxx-xxxx-xxxx.trycloudflare.com
```

这个地址重启后就会变化，适合临时测试。

### 1.7.1. 常见报错

```
quick tunnel provisioning failed with status 429: [10000] Tunnelstore request failed
```

含义：申请匿名快速隧道时，Cloudflare 的隧道资源分配接口返回了 **429 限流**。常见原因：

- 同一出口 IP 短时间内创建过多隧道（Colab 共享出口 IP，很容易触发）；
- 网络代理导致请求被识别为异常。

处理方式：

1. 等几分钟再试，或换个 Colab 运行时；
2. 改用下面的「命名隧道（Named Tunnel）」，稳定性更好。

如果本地服务本身是 HTTPS 自签证书，需要加 `--no-tls-verify`：

```sh
cloudflared tunnel --url https://127.0.0.1:9931 --no-tls-verify
```

---

## 1.8. 方案 B：命名隧道（永久驻留）

在 Cloudflare Dashboard 创建隧道：<https://dash.cloudflare.com/256539e557569f5abd9a664a926da892/tunnels>

创建后复制 Token，在 Colab 里安装为系统服务：

```sh
sudo cloudflared service install <你的隧道Token>
```

> 上面命令里的 Token 请替换成你自己 Dashboard 生成的字符串。**不要把真实 Token 提交到公开仓库**——它等于你隧道的控制凭证。

Token 是一串 base64，包含账户 ID、隧道 ID 和密钥，格式类似：

```
eyJhIjoi...base64...daCJ9
```

管理命令：

```sh
# 查看 / 停止 cloudflared 进程
ps -ef | grep 'cloudflared' | grep -v grep

ps -ef | grep 'cloudflared' | grep -v grep | awk '{print $2}' | xargs kill
```

---

## 1.9. 连接本地 Agent

拿到公网地址后，把本地 Agent 的 OpenAI Base URL 指向它：

```txt
Base URL : https://llm.example.com/v1
API Key  : 任意非空字符串（llama-server 默认不校验）
Model    : tuned
```

验证：

```sh
curl https://llm.example.com/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"tuned","messages":[{"role":"user","content":"你好"}]}'
```

能返回 JSON 即表示链路打通。之后 Claude Code、Cline、Continue 等支持自定义 Base URL 的 Agent 都可以直接用。

> 提示：Colab 免费版有空闲回收机制，长时间不用会断开。需要 7×24 在线建议换付费 GPU 或自己的机器。

---

## 1.10. 模型能力小测

服务搭好后，用三个问题快速验证模型的逻辑、创作和代码能力。

### 1.10.1. 逻辑题：三盏灯

**问题**：一个房间里有 3 盏灯，房间外有 3 个开关，每个开关控制一盏灯。你只能进入房间一次，不能从门外看到灯的状态。如何确定每个开关分别控制哪盏灯？

**步骤**：

1. 打开开关 1，等待 10 分钟；
2. 关掉开关 1，打开开关 2；
3. 立即进入房间。

**判定**：

| 灯的状态 | 对应开关 |
| --- | --- |
| 亮着 | 开关 2 |
| 灭着但摸起来烫 | 开关 1 |
| 灭着且是凉的 | 开关 3 |

**原理**：灯泡通电会发热。利用「亮 / 灭」和「热 / 冷」两个独立维度，一次观察就能组合出 3 种可区分状态，恰好对应 3 盏灯。这是典型的信息编码思路——把时间维度（加热时长）转换成空间维度（温度）来携带信息。

### 1.10.2. 100 字反转小说

> 他守着旧书店四十年，只为等一本书还回来。那天，书终于回来了，扉页写着："借者：未来的你。"他翻开夹在书中的纸条："别找了，书从未借出。你等的，是当年弄丢它的自己。"他笑了，把书放回原位——现在，轮到未来的他去等了。

### 1.10.3. HTML 小游戏

- 实现一个贪吃蛇游戏

## 1.11. 安装软件

- <https://github.com/yezihack/zipic>

```sh
wget https://github.com/yezihack/zipic/releases/download/v0.1.2/zipic-v0.1.2-linux-amd64.tar.gz
tar -zxvf zipic-v0.1.2-linux-amd64.tar.gz
cd zipic-v0.1.2-linux-amd64
nohup ./zipic -p 8002 >> zipic.log 2>&1 &
```

```sh
cloudflared tunnel --url http://127.0.0.1:8002
```

```sh
nohup cloudflared tunnel --url http://127.0.0.1:8002 >> cf.log 2>&1 &
```

---

## 1.12. 小结

| 方案 | 优点 | 缺点 |
| --- | --- | --- |
| Quick Tunnel | 一条命令、无需配置 | 域名随机、易触发 429、重启失效 |
| Named Tunnel | 固定域名、可常驻 | 需要 Dashboard 配置、Token 需保管 |

整套方案的核心价值在于：**把免费的云端 GPU 变成一个有固定公网入口的 OpenAI 兼容 API**，本地 Agent 无需关心模型跑在哪里。

---

## 1.13. 参考

- Colab：<https://colab.research.google.com/>
- llama.cpp 安装：<https://llama.app/>
- Cloudflare Tunnels：<https://dash.cloudflare.com/>
- 本地部署版 llama.cpp 指南：[/posts/llama-cpp/](/posts/llama-cpp/)
