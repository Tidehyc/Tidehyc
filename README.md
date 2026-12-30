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

<!-- OSS:START -->

> 已向 **15 个**上游开源项目合入 **26 个** Bug 修复与回归测试 —— 下表展示精选 **5 项**代表修复，完整列表见下方按仓库分组归档。

| 项目 | 核心修复与测试 | PR |
| :--- | :--- | :--- |
| **[openclaw/openclaw](https://github.com/openclaw/openclaw)**<br><a href="https://github.com/openclaw/openclaw/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/openclaw/openclaw?style=flat-square&label=&color=1F2937&logo=github"></a> | 修复 Claude Code 聊天刷新后浏览器登录卡消失导致 Agent 干等 15 分钟的问题：新增 WeakMap 缓存的 `hasBrowserToolHistory` 检测 `mcp__openclaw__browser` 历史以触发 Gateway 恢复，并补双侧回归测试 | [#232745](https://github.com/openclaw/openclaw/pull/232745) |
| **[modelcontextprotocol/go-sdk](https://github.com/modelcontextprotocol/go-sdk)**<br><a href="https://github.com/modelcontextprotocol/go-sdk/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/modelcontextprotocol/go-sdk?style=flat-square&label=&color=1F2937&logo=github"></a> | 修复 `ServerSession.Close` 与迟到 `subscriptions/listen` 的竞态挂死，并补充确定性回归测试 | [#1572](https://github.com/modelcontextprotocol/go-sdk/pull/1572) |
| **[gofr-dev/gofr](https://github.com/gofr-dev/gofr)**<br><a href="https://github.com/gofr-dev/gofr/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/gofr-dev/gofr?style=flat-square&label=&color=1F2937&logo=github"></a> | 限制 WebSocket 升级中间件仅作用于标记路由，杜绝普通 GET 劫持与 FD 耗尽，并补回归测试 | [#4662](https://github.com/gofr-dev/gofr/pull/4662) |
| **[nats-io/nats.go](https://github.com/nats-io/nats.go)**<br><a href="https://github.com/nats-io/nats.go/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/nats-io/nats.go?style=flat-square&label=&color=1F2937&logo=github"></a> | 将阻塞 `net.Conn.Read` 移出对象锁，解除 JetStream Object Store `Close()` 死锁并补集成回归测试 | [#2278](https://github.com/nats-io/nats.go/pull/2278) |
| **[redis/go-redis](https://github.com/redis/go-redis)**<br><a href="https://github.com/redis/go-redis/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/redis/go-redis?style=flat-square&label=&color=1F2937&logo=github"></a> | 修复连接池触及 `MaxActiveConns` 上限时的空闲连接复查逻辑，消除重认证后误报池耗尽 | [#4333](https://github.com/redis/go-redis/pull/4333) |

<details>
<summary><b>查看全部 26 个已合并 PR（按仓库分组 · 共 15 个项目）</b> —— 点击展开</summary>

<br>

- **[pulumi/pulumi](https://github.com/pulumi/pulumi)**（`26.1k★` · 1 PR）
  - [#26353](https://github.com/pulumi/pulumi/pull/26353) `2026-12-30` — 修复 `joinStore.Values()` 迭代器复用失效与并发迭代 data race，避免并发 map 写崩溃
- **[modelcontextprotocol/rust-sdk](https://github.com/modelcontextprotocol/rust-sdk)**（`4.3k★` · 1 PR）
  - [#1714](https://github.com/modelcontextprotocol/rust-sdk/pull/1714) `2026-12-29` — 修复服务端取消订阅且通知缓冲区已满时误报 Abrupt 错误并回发多余取消通知的问题，改为以 Cancelled 干净结束
- **[openclaw/openclaw](https://github.com/openclaw/openclaw)**（`396k★` · 5 PRs）
  - [#231959](https://github.com/openclaw/openclaw/pull/231959) `2026-12-28` — 修复手机版 Usage 查询建议在已完成搜索词加空格后仍出现、点选会替换掉已完成词的问题
  - [#232745](https://github.com/openclaw/openclaw/pull/232745) `2026-12-25` — 修复 Claude Code 聊天中浏览器登录卡刷新页面后消失、agent 干等的问题 `精选`
  - [#232052](https://github.com/openclaw/openclaw/pull/232052) `2026-12-25` — 修复 `openclaw update --json` 更新成功后 `confirmedAtMs` 恒为 null 且 stderr 无进度的问题
  - [#231015](https://github.com/openclaw/openclaw/pull/231015) `2026-12-23` — 修复个人助手快速上手在已 onboard 安装上跑不通的问题（`channels login` 缺 `--channel`、minimal config 被整块替换）
  - [#229242](https://github.com/openclaw/openclaw/pull/229242) `2026-12-22` — 修复 Antigravity 启动错误向聊天用户发送无法执行的桌面设置指令，改为简短提示并保留完整诊断
- **[Tencent/WeKnora](https://github.com/Tencent/WeKnora)**（`40.1k★` · 2 PRs）
  - [#7306](https://github.com/Tencent/WeKnora/pull/7306) `2026-12-28` — 修复批量删除会话全选时走 delete-all 接口的问题，改为只提交当前来源已加载的选中会话 ID，未加载的会话不再被误删
  - [#7281](https://github.com/Tencent/WeKnora/pull/7281) `2026-12-28` — 修复原文预览只高亮首个分块的问题，read_document 加载的每个分块都会在 Markdown 正文实际高亮
- **[Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT)**（`188k★` · 2 PRs）
  - [#17902](https://github.com/Significant-Gravitas/AutoGPT/pull/17902) `2026-12-25` — 修复运行输入含超出 64 位范围整数时返回 500 的问题，改为带输入名的 400 校验错误
  - [#18147](https://github.com/Significant-Gravitas/AutoGPT/pull/18147) `2026-12-24` — 修复 GitHub tree 链接未对标签/分支名做 percent-encode 导致特殊字符拼坏 URL 的问题
- **[go-gitea/gitea](https://github.com/go-gitea/gitea)**（`59.8k★` · 1 PR）
  - [#41089](https://github.com/go-gitea/gitea/pull/41089) `2026-12-24` — 修复 API 接受纯空格标题创建 issue、PR 与里程碑的问题，编辑时空标题保持原值不变
- **[mostlygeek/llama-swap](https://github.com/mostlygeek/llama-swap)**（`6.6k★` · 1 PR）
  - [#1548](https://github.com/mostlygeek/llama-swap/pull/1548) `2026-12-23` — 修复 `Accept-Encoding` 过滤后为空仍保留空头的问题，改为空时删除该头
- **[kata-containers/kata-containers](https://github.com/kata-containers/kata-containers)**（`9.4k★` · 1 PR）
  - [#14737](https://github.com/kata-containers/kata-containers/pull/14737) `2026-12-22` — 修复 OCI `initdata` 注解指定未知或空 digest 算法时 Go runtime 空指针 panic，改为返回错误
- **[nats-io/nats.go](https://github.com/nats-io/nats.go)**（`6.8k★` · 3 PRs）
  - [#2313](https://github.com/nats-io/nats.go/pull/2313) `2026-12-16` — 修复 `OrderedConsumer` 在 `Consume`/`Messages`/`Fetch` 启动失败后永久锁死的问题
  - [#2282](https://github.com/nats-io/nats.go/pull/2282) `2026-12-03` — 修复首连前带 header 请求失败的 v1.56.0 回归
  - [#2278](https://github.com/nats-io/nats.go/pull/2278) `2026-12-02` — 修复 JetStream Object Store 读取持锁阻塞导致的 `Close()` 死锁 `精选`
- **[dolthub/dolt](https://github.com/dolthub/dolt)**（`25k★` · 2 PRs）
  - [#4220](https://github.com/dolthub/go-mysql-server/pull/4220) `2026-12-10` — 未选库时无 `WHERE` 的 `DELETE FROM db.tbl` 不再误报 database not found
  - [#4207](https://github.com/dolthub/go-mysql-server/pull/4207) `2026-11-24` — `ST_GeomFromGeoJSON` 遇 `NULL` SRID 改为返回 `NULL` 不再 panic
- **[modelcontextprotocol/go-sdk](https://github.com/modelcontextprotocol/go-sdk)**（`5.4k★` · 1 PR）
  - [#1572](https://github.com/modelcontextprotocol/go-sdk/pull/1572) `2026-12-07` — 修复迟到 `subscriptions/listen` 导致 `ServerSession.Close` 永久挂死的竞态 `精选`
- **[gofr-dev/gofr](https://github.com/gofr-dev/gofr)**（`20.8k★` · 1 PR）
  - [#4662](https://github.com/gofr-dev/gofr/pull/4662) `2026-12-03` — 修复 WebSocket 升级中间件劫持普通 GET 路由并泄漏文件描述符 `精选`
- **[redis/go-redis](https://github.com/redis/go-redis)**（`22.3k★` · 1 PR）
  - [#4333](https://github.com/redis/go-redis/pull/4333) `2026-11-18` — 修复连接重新认证完成瞬间的误报池耗尽 `精选`
- **[go-task/task](https://github.com/go-task/task)**（`16.4k★` · 1 PR）
  - [#3081](https://github.com/go-task/task/pull/3081) `2026-11-06` — 离线模式下跳过未缓存的 optional 远端 include，同时不吞掉嵌套必填错误
- **[uber/kraken](https://github.com/uber/kraken)**（`6.8k★` · 3 PRs）
  - [#729](https://github.com/uber/kraken/pull/729) `2026-10-27` — 修复并重新启用 4 个自 2019 年起被跳过的 TLS 客户端测试
  - [#720](https://github.com/uber/kraken/pull/720) `2026-10-21` — 修复后端配置解析原始错误被丢弃的问题，改为包装保留错误链
  - [#713](https://github.com/uber/kraken/pull/713) `2026-10-14` — 修复 `registrybackend` 配置解析报错缺失后端名称归因的问题

</details>

<!-- OSS:END -->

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
