<div align="center">

<a href="https://tidehyc.github.io/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg">
    <img alt="Tide · AI Agent &amp; Go/Rust Backend · Xiamen University" src="./assets/hero-light.svg" width="100%">
  </picture>
</a>

<p>
  <a href="https://tidehyc.github.io/"><img alt="Personal Site" src="https://img.shields.io/badge/tidehyc.github.io-EA580C?style=flat-square&logo=githubpages&logoColor=white"></a>
  <a href="mailto:tidehyc3234@163.com"><img alt="Email" src="https://img.shields.io/badge/tidehyc3234@163.com-1F2937?style=flat-square&logo=maildotru&logoColor=white"></a>
  <img alt="Xiamen, China" src="https://img.shields.io/badge/Xiamen%2C_China-1F2937?style=flat-square&logo=googlemaps&logoColor=white">
  <a href="https://github.com/Tidehyc"><img alt="GitHub" src="https://img.shields.io/badge/@Tidehyc-1F2937?style=flat-square&logo=github&logoColor=white"></a>
</p>

</div>

---

## 当前项目 · Featured Projects

| 项目 | 简介 | 技术栈 |
| :--- | :--- | :--- |
| **[orangeagent](https://github.com/Tidehyc/orangeagent)** | 纯 Rust、单二进制编程 Agent 与 Harness：多供应商流式协议、原生 OS 沙箱、可恢复执行 | `Rust` |
| **[learn-orangeagent](https://github.com/Tidehyc/learn-orangeagent)** | 交互式 Rust Coding Agent 源码教程站，基于 OrangeAgent 里程碑与 codex-rs 架构对比 | `TypeScript` |
| **[gorangetask](https://github.com/Tidehyc/gorangetask)** | 可嵌入 Go 服务的 MySQL 事务型持久化任务队列 | `Go` `MySQL` |
| **[gorangefeed](https://github.com/Tidehyc/gorangefeed)** | 短视频 Feed 流后端：发布→分发→消费→互动→通知全链路，垂直切片架构，单体 API + 独立 Worker | `Go` `Gin` `MySQL` `Redis` `RabbitMQ` |

---

## 开源贡献 · Open Source

| 项目 | 核心修复与测试 | PR |
| :--- | :--- | :--- |
| **[openclaw/openclaw](https://github.com/openclaw/openclaw)**<br><a href="https://github.com/openclaw/openclaw/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/openclaw/openclaw?style=flat-square&label=&color=1F2937&logo=github"></a> | 修复 Antigravity 启动错误向 Telegram 等聊天用户发送无法执行的桌面设置指令，改为简短提示并保留完整诊断；修复个人助手快速上手在已 onboard 安装上跑不通的问题（channels login 缺 --channel、minimal config 被整块替换冲掉）；修复 `openclaw update --json` 成功后 `confirmedAtMs` 恒为 null 且 stderr 无进度的问题；修复 Claude Code 聊天中浏览器登录卡刷新页面后消失、agent 干等的问题 | [#229242](https://github.com/openclaw/openclaw/pull/229242) · [#231015](https://github.com/openclaw/openclaw/pull/231015) · [#232052](https://github.com/openclaw/openclaw/pull/232052) · [#232745](https://github.com/openclaw/openclaw/pull/232745) |
| **[Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT)**<br><a href="https://github.com/Significant-Gravitas/AutoGPT/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/Significant-Gravitas/AutoGPT?style=flat-square&label=&color=1F2937&logo=github"></a> | 修复 GitHub tree 链接未对标签/分支名做 percent-encode、特殊字符拼坏 URL 的问题；修复 agent 运行输入含超出 64 位范围整数时返回 500 的问题，改为带输入名的 400 校验错误，均补回归测试 | [#18147](https://github.com/Significant-Gravitas/AutoGPT/pull/18147) · [#17902](https://github.com/Significant-Gravitas/AutoGPT/pull/17902) |
| **[go-gitea/gitea](https://github.com/go-gitea/gitea)**<br><a href="https://github.com/go-gitea/gitea/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/go-gitea/gitea?style=flat-square&label=&color=1F2937&logo=github"></a> | 修复 API 接受纯空格标题创建 issue、PR 与里程碑的问题，改为拒绝并补回归测试；编辑时空标题保持原值不变 | [#41089](https://github.com/go-gitea/gitea/pull/41089) |
| **[dolthub/dolt](https://github.com/dolthub/dolt)**<br><a href="https://github.com/dolthub/dolt/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/dolthub/dolt?style=flat-square&label=&color=1F2937&logo=github"></a> | 为 `go-mysql-server` 修复 `ST_GeomFromGeoJSON` 空 SRID 崩溃及未选库执行 `DELETE FROM db.tbl` 误报 | [#4207](https://github.com/dolthub/go-mysql-server/pull/4207) · [#4220](https://github.com/dolthub/go-mysql-server/pull/4220) |
| **[redis/go-redis](https://github.com/redis/go-redis)**<br><a href="https://github.com/redis/go-redis/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/redis/go-redis?style=flat-square&label=&color=1F2937&logo=github"></a> | 修复连接池触及 `MaxActiveConns` 上限时的空闲连接复查逻辑，并补充回归测试 | [#4333](https://github.com/redis/go-redis/pull/4333) |
| **[gofr-dev/gofr](https://github.com/gofr-dev/gofr)**<br><a href="https://github.com/gofr-dev/gofr/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/gofr-dev/gofr?style=flat-square&label=&color=1F2937&logo=github"></a> | 修复 WebSocket 升级中间件劫持任意 GET 路由导致耗尽文件描述符的问题，并补回归测试 | [#4662](https://github.com/gofr-dev/gofr/pull/4662) |
| **[go-task/task](https://github.com/go-task/task)**<br><a href="https://github.com/go-task/task/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/go-task/task?style=flat-square&label=&color=1F2937&logo=github"></a> | 修复离线模式下可选远端 `include` 缓存未命中时的处理逻辑，并补充回归测试 | [#3081](https://github.com/go-task/task/pull/3081) |
| **[kata-containers/kata-containers](https://github.com/kata-containers/kata-containers)**<br><a href="https://github.com/kata-containers/kata-containers/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/kata-containers/kata-containers?style=flat-square&label=&color=1F2937&logo=github"></a> | 修复 OCI `initdata` 注解指定未知或空 digest 算法时 Go runtime 空指针 panic，改为返回不支持算法错误并补回归测试 | [#14737](https://github.com/kata-containers/kata-containers/pull/14737) |
| **[nats-io/nats.go](https://github.com/nats-io/nats.go)**<br><a href="https://github.com/nats-io/nats.go/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/nats-io/nats.go?style=flat-square&label=&color=1F2937&logo=github"></a> | 修复 JetStream Object Store 读阻塞导致的 `Close` 死锁、首连前 header 请求误判失败，以及 OrderedConsumer 启动失败后永久锁死 | [#2278](https://github.com/nats-io/nats.go/pull/2278) · [#2282](https://github.com/nats-io/nats.go/pull/2282) · [#2313](https://github.com/nats-io/nats.go/pull/2313) |
| **[uber/kraken](https://github.com/uber/kraken)**<br><a href="https://github.com/uber/kraken/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/uber/kraken?style=flat-square&label=&color=1F2937&logo=github"></a> | 修复后端配置解析错误归因与原始错误丢失，重新启用自 2019 年被 skip 的 4 个 TLS 测试 | [#713](https://github.com/uber/kraken/pull/713) · [#720](https://github.com/uber/kraken/pull/720) · [#729](https://github.com/uber/kraken/pull/729) |
| **[mostlygeek/llama-swap](https://github.com/mostlygeek/llama-swap)**<br><a href="https://github.com/mostlygeek/llama-swap/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/mostlygeek/llama-swap?style=flat-square&label=&color=1F2937&logo=github"></a> | 修复 Accept-Encoding 过滤后为空仍保留空头的问题，改为空时删除该头，并补回归测试 | [#1548](https://github.com/mostlygeek/llama-swap/pull/1548) |
| **[modelcontextprotocol/go-sdk](https://github.com/modelcontextprotocol/go-sdk)**<br><a href="https://github.com/modelcontextprotocol/go-sdk/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/modelcontextprotocol/go-sdk?style=flat-square&label=&color=1F2937&logo=github"></a> | 修复 `ServerSession.Close` 与迟到 `subscriptions/listen` 的竞态挂死，并补充确定性回归测试 | [#1572](https://github.com/modelcontextprotocol/go-sdk/pull/1572) |

---

## 技术栈 · Tech Stack

**Languages**

<p>
  <img alt="Go" src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white">
  <img alt="Rust" src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white">
  <img alt="C++" src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white">
</p>

**Systems & Infrastructure**

<p>
  <img alt="Gin" src="https://img.shields.io/badge/Gin-00ADD8?style=flat-square&logo=go&logoColor=white">
  <img alt="MySQL" src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white">
  <img alt="Redis" src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white">
  <img alt="RabbitMQ" src="https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white">
  <img alt="Prometheus" src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white">
</p>

---

## 早期项目 · Earlier Work

<details>
<summary><b>C++ 时期（2025 — 2026）</b> —— 点击展开</summary>

<br>

| 项目 | 简介 | 技术栈 |
| :--- | :--- | :--- |
| **[fileagent-server](https://github.com/Tidehyc/fileagent-server)** | AI 智能文件管理服务：本地大模型理解文件语义，MySQL 持久化 | `C++20` `Drogon` `epoll` `MySQL` `llama.cpp` |
| **[cpp-connection-thread-pool](https://github.com/Tidehyc/cpp-connection-thread-pool)** | MySQL 数据库连接池与通用线程池实现 | `C++` `MySQL` |
| **[cpp-ai-chat-server](https://github.com/Tidehyc/cpp-ai-chat-server)** | AI 聊天服务器：多轮 AI 对话、好友私聊与群聊房间，支持离线消息推送 | `C++17` `Boost.Asio` `WebSocket` `SQLite` |

</details>
