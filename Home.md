# Corduit

[English guide](https://github.com/blueokanna/Corduit/wiki/Home-en) · [配置导入与 WebDAV](https://github.com/blueokanna/Corduit/wiki/Profile-Workflows-zh-CN) · [WASM and WebDAV](https://github.com/blueokanna/Corduit/wiki/Profile-Workflows)

Corduit 是同步 Rust 网络引擎。宿主进程通过类型化 API 或 C ABI 管理代理、规则、DNS 和用户态 TCP/IP 协议栈。网页控制台可以按需启动本地 RPC 服务。转发流量无需经过独立的控制进程。

## 运行与接入

在源码目录使用 Rust 1.95 或更高版本和目标平台的 C 工具链运行以下命令。

```sh
cargo run --locked --example rpc_server
```

[本地 RPC 自检](https://github.com/blueokanna/Corduit/blob/main/examples/rpc_server.rs)在 `127.0.0.1:17895` 启动服务，依次验证 `/health`、带令牌的 `POST /rpc` 和进程内 `get_version` 调用，随后关闭监听器。可用 `CORDUIT_RPC_PORT` 指定其他空闲端口。

| 宿主 | 接入方式 | 文档 |
| --- | --- | --- |
| Rust 应用 | 调用 `api` 或直接管理引擎实例 | [Rust API](https://github.com/blueokanna/Corduit/wiki/Rust-API) |
| 原生应用 | 通过 `corduit_call` 或 `corduit_call_binary` 调用 C ABI | [FFI API](https://github.com/blueokanna/Corduit/wiki/FFI-API) |
| 网页与外部客户端 | 在回环地址使用 HTTP 或 WebSocket | [RPC API](https://github.com/blueokanna/Corduit/wiki/RPC-API) |
| Apple 网络扩展 | 双栈 Packet Tunnel、macOS 应用签名规则、iOS 和 iPadOS 受管应用映射 | [集成与签名](https://github.com/blueokanna/Corduit/wiki/Apple-Packet-Tunnel-zh-CN) |

## 选择传输与规则

[协议与转发](https://github.com/blueokanna/Corduit/wiki/Transports-zh-CN)列出各出站的数据报格式、入站认证、链式代理顺序和 tailnet 服务配置。

| 需求 | 配置与限制 |
| --- | --- |
| SOCKS5 | 入站与出站均支持 CONNECT 和 UDP ASSOCIATE。上游 UDP 默认启用。服务器的 UDP 中继地址须与控制连接对端一致，分片报文不转发。 |
| 订阅处理 | [WASM 配置策略](https://github.com/blueokanna/Corduit/wiki/Profile-Workflows-zh-CN)可重建节点组、DNS 和规则。WebDAV 用强 ETag 保护覆盖写入。 |
| 多跳 TCP | `relay` 按顺序连接 2 至 8 个不同的静态节点。首跳和后续各跳的协议与地址约束见[协议与转发](https://github.com/blueokanna/Corduit/wiki/Transports-zh-CN#故障切换与多跳代理)。 |
| MASQUE UDP | HTTP/2 和 HTTP/1.1 使用 Capsule。HTTP/3 需要 `quic`，优先使用双方协商的 QUIC DATAGRAM。RecurseX 的 MASQUE DNS 上游单独使用 HTTP/1.1。 |
| MASQUE IP | `connect-ip` 通过 HTTP/2 或 HTTP/1.1 协商地址和路由，IPv4 与 IPv6 分别建立进程内 TCP、UDP 隧道。需启用 `ip-tunnel`。 |
| QUIC 代理 | `tuic`、`hysteria` 和 `hysteria2` 均为可选特性，启用时同时启用 `quic`。通过 `Config::endpoint_capabilities()` 检查当前构建的版本和 UDP 回包方式。 |
| 按规则分流 | 支持有序规则、结构化 `route`、`direct`、`reject` 动作、MRS 和 SRS。受限 WebAssembly 条件仅访问当前连接元数据。 |
| 地址与域名分类 | `GEOIP`、`GEOSITE` 使用外部数据库。`LAN` 和 `PRIVATE` 由本地地址规则判定。 |

## 文档索引

| 页面 | 内容 |
| --- | --- |
| [快速开始](https://github.com/blueokanna/Corduit/wiki/Getting-Started) | 安装、启动和接口验证 |
| [集成验收](https://github.com/blueokanna/Corduit/wiki/Verification-zh-CN) | 客户端导入、规则互通、实例隔离与设备验证 |
| [架构](https://github.com/blueokanna/Corduit/wiki/Architecture) | 线程调度、路由、QUIC 换钥和出站生命周期 |
| [配置](https://github.com/blueokanna/Corduit/wiki/Configuration) | 节点、协议参数、解析器和 TUN |
| [规则](https://github.com/blueokanna/Corduit/wiki/Rules) | 匹配顺序、规则集格式与策略组 |
| [方法参考](https://github.com/blueokanna/Corduit/wiki/Methods-Reference) | 调用参数及返回值 |
| [性能](https://github.com/blueokanna/Corduit/wiki/Performance) | 测量环境、复测方法和原始数据 |
| [安全](https://github.com/blueokanna/Corduit/wiki/Security) | 信任边界与运行限制 |
| [故障排查](https://github.com/blueokanna/Corduit/wiki/Troubleshooting) | 构建、解析、连接与接口错误 |
