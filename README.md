<div align="center">

# Tide

厦门大学 · Go 后端

*Xiamen University · Go backend*

<a href="mailto:tidehyc3234@163.com"><img alt="Email" src="https://img.shields.io/badge/tidehyc3234@163.com-1F2937?style=flat-square&logo=maildotru&logoColor=white"></a>
<img alt="Xiamen, China" src="https://img.shields.io/badge/Xiamen%2C_China-1F2937?style=flat-square&logo=googlemaps&logoColor=white">
<a href="https://github.com/Tidehyc"><img alt="GitHub" src="https://img.shields.io/badge/Tidehyc-1F2937?style=flat-square&logo=github&logoColor=white"></a>

<p>
<a href="https://tidehyc.github.io/"><img alt="Personal Site" src="https://img.shields.io/badge/tidehyc.github.io-EA580C?style=for-the-badge&logo=githubpages&logoColor=white"></a>
</p>

</div>

---

## 关于我 · About

在读学生，热爱 Go，正在通过项目探索后端开发的各个方向。

*A student who loves Go, exploring different directions in backend development through projects.*

---

## 技术栈 · Tech Stack

<p>
  <img alt="Go" src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white">
  <img alt="C++" src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="Gin" src="https://img.shields.io/badge/Gin-00ADD8?style=flat-square&logo=go&logoColor=white">
  <img alt="Prometheus" src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white">
<img alt="MySQL" src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white">
<img alt="Redis" src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white">
<img alt="RabbitMQ" src="https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white">
<img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white">
</p>

---

## 当前项目 · Current Work

| 项目 | 简介 | 技术栈 |
| :--- | :--- | :--- |
| [orangeagent](https://github.com/Tidehyc/orangeagent) | 纯 Rust、单二进制的编程 Agent 与 Harness：多供应商流式协议、原生 OS 沙箱、可恢复执行 | `Rust` |
| [gorangetask](https://github.com/Tidehyc/gorangetask) | 可嵌入 Go 服务的 MySQL 事务型持久化任务队列 | `Go` `MySQL` |
| [gorangefeed](https://github.com/Tidehyc/gorangefeed) | 短视频 Feed 流后端：发布→分发→消费→互动→通知全链路，垂直切片架构，单体 API + 独立 Worker | `Go` `Gin` `MySQL` `Redis` `RabbitMQ` |

---

## 开源贡献 · Open Source

[uber/kraken](https://github.com/uber/kraken) <a href="https://github.com/uber/kraken/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/uber/kraken?style=flat-square&labelColor=1F2937&color=1F2937&logo=github"></a>（Uber 的分布式 P2P Docker 镜像分发系统）贡献者：参与后端可观测性、稳定性与测试方面的优化。

*Contributor to [uber/kraken](https://github.com/uber/kraken), Uber's distributed P2P Docker registry: contributed to backend observability, stability, and testing improvements.*

[go-task/task](https://github.com/go-task/task) <a href="https://github.com/go-task/task/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/go-task/task?style=flat-square&labelColor=1F2937&color=1F2937&logo=github"></a>（Go 的任务运行器）贡献者：参与离线模式下远端 include 缓存处理与测试方面的优化。

*Contributor to [go-task/task](https://github.com/go-task/task), the Go task runner: contributed to offline-mode remote include cache handling and testing improvements.*

[redis/go-redis](https://github.com/redis/go-redis) <a href="https://github.com/redis/go-redis/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/redis/go-redis?style=flat-square&labelColor=1F2937&color=1F2937&logo=github"></a>（Go 的 Redis 客户端）贡献者：参与连接池重新认证时序处理与测试方面的优化。

*Contributor to [redis/go-redis](https://github.com/redis/go-redis), the Redis client for Go: contributed to connection pool re-authentication timing handling and testing improvements.*

[dolthub/dolt](https://github.com/dolthub/dolt) <a href="https://github.com/dolthub/dolt/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/dolthub/dolt?style=flat-square&labelColor=1F2937&color=1F2937&logo=github"></a>（版本化 SQL 数据库）贡献者：为其 SQL 引擎 go-mysql-server 修复 ST_GeomFromGeoJSON 在 SRID 为 NULL 时的崩溃（关闭 #12600），并补充回归测试。

*Contributor to [dolthub/dolt](https://github.com/dolthub/dolt), the version-controlled SQL database: fixed a panic in its SQL engine (go-mysql-server) — ST_GeomFromGeoJSON on a NULL SRID, closing #12600 — with regression tests.*

[nats-io/nats.go](https://github.com/nats-io/nats.go) <a href="https://github.com/nats-io/nats.go/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/nats-io/nats.go?style=flat-square&labelColor=1F2937&color=1F2937&logo=github"></a>（Go 的 NATS 消息客户端）贡献者：修复 JetStream Object Store 读取时持锁阻塞导致的 Close 死锁（关闭 #2273），并补充回归测试。

*Contributor to [nats-io/nats.go](https://github.com/nats-io/nats.go), the Go client for NATS: fixed a deadlock where Object Store reads held a lock across a blocking network read, blocking Close() — closing #2273 — with regression tests.*

---

## 早期项目 · Earlier Work

<details>
<summary><b>C++ 时期（2025 — 2026）</b> —— 点击展开</summary>

<br>

| 项目 | 简介 | 技术栈 |
| :--- | :--- | :--- |
| [fileagent-server](https://github.com/Tidehyc/fileagent-server) | AI 智能文件管理服务：本地大模型理解文件语义，MySQL 持久化 | `C++20` `Drogon` `epoll` `MySQL` `llama.cpp` |
| [cpp-connection-thread-pool](https://github.com/Tidehyc/cpp-connection-thread-pool) | MySQL 数据库连接池与通用线程池实现 | `C++` `MySQL` |
| [cpp-ai-chat-server](https://github.com/Tidehyc/cpp-ai-chat-server) | AI 聊天服务器：多轮 AI 对话、好友私聊与群聊房间，支持离线消息推送 | `C++17` `Boost.Asio` `WebSocket` `SQLite` |

</details>

---

## 联系 · Contact

- **Email** — tidehyc3234@163.com
- **GitHub** — [@Tidehyc](https://github.com/Tidehyc)
