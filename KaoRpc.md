# KaoRpc
KaoRpc是Kao家族自研的RPC框架，提供分布式环境下的高性能、高可靠的远程调用解决方案。具有面服务自动注册和发现、智能容错和负载均衡等能力。

![KaoRpc](https://raw.githubusercontent.com/wiki/zhaoweinan0205/KaoCloud/kaoRpc.png)

KaoRpc主要由以下几部分构成：
## KaoSerialization
提供跨语言跨平台的序列化解决方案，主要负责调用方和服务方之间数据序列化工作。
## KaoProtocol
提供远程调用传输协议与数据协议解决方案。传输协议用于调用方和服务方之间数据传输工作，数据协议用于调用方和服务方之间请求和响应的数据内容。
