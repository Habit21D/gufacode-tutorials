# 后端面试题精选（含答案·2026 版）

> 收藏本页，后端面试查漏补缺。系统学习 → [古法编程 · Go 后端](https://www.gufacode.com/service/index.html) · [系统设计](https://www.gufacode.com/system-design/index.html) · [Kubernetes](https://www.gufacode.com/kubernetes/index.html)

精选高频后端面试题，覆盖数据库、网络、并发、缓存、系统设计、微服务。每题附简明答案。

---

## 一、数据库

**1. 索引的原理？为什么能加速查询？**
索引通常用 B+ 树实现，将无序数据变为有序结构，查询时间从 O(n) 降为 O(log n)。B+ 树叶子节点连成链表，适合范围查询。

**2. 什么情况下索引会失效？**
对索引列使用函数/运算、`LIKE '%xx'` 前置通配、类型隐式转换、`OR` 连接非索引列、违反最左前缀原则（联合索引）。

**3. 事务的 ACID 是什么？**
原子性（Atomicity）、一致性（Consistency）、隔离性（Isolation）、持久性（Durability）。

**4. 事务隔离级别有哪些？分别解决什么问题？**
- 读未提交：会脏读。
- 读已提交：解决脏读，仍有不可重复读。
- 可重复读（MySQL 默认）：解决不可重复读。
- 串行化：完全隔离，性能最低。

**5. 数据库分库分表的常见策略？**
垂直拆分（按业务）、水平拆分（按 range/hash 取模）。需处理跨库 join、分布式事务、全局 ID（雪花算法）等问题。

## 二、网络

**6. TCP 三次握手、四次挥手？为什么？**
三次握手确认双方收发能力，防止历史连接。四次挥手因 TCP 全双工，双方需各自关闭方向，故比握手多一次。

**7. HTTP 和 HTTPS 的区别？**
HTTPS = HTTP + TLS/SSL。加密传输、身份认证（证书）、完整性校验。默认端口 443（HTTP 为 80）。

**8. GET 和 POST 的区别？**
GET 参数在 URL、可缓存、幂等、有长度限制；POST 参数在 body、不缓存、非幂等、无明显长度限制。语义上 GET 用于获取，POST 用于提交。

## 三、并发与缓存

**9. 进程、线程、协程的区别？**
进程是资源分配单位、开销大；线程是调度单位、共享进程内存；协程是用户态轻量线程，由程序自己调度（如 Go 的 goroutine），开销极小。

**10. 如何防止缓存击穿、穿透、雪崩？**
- 穿透（查不存在数据）：布隆过滤器、缓存空值。
- 击穿（热点 key 过期）：互斥锁、逻辑过期。
- 雪崩（大量 key 同时过期）：过期时间加随机值、多级缓存。

**11. Redis 为什么快？**
纯内存操作、单线程避免锁竞争、I/O 多路复用（epoll）、高效数据结构、RESP 协议简单。

## 四、系统设计与微服务

**12. 如何设计一个短链接系统？**
核心：将长 URL 映射为短码（自增 ID + Base62 / hash）。要点：唯一 ID 生成、302 重定向、缓存热点、防刷限流、过期清理。

**13. 什么是 CAP 理论？**
分布式系统无法同时满足一致性（C）、可用性（A）、分区容错（P）。P 必选，故只能在 CP 与 AP 间权衡。

**14. 微服务如何做服务发现与限流？**
服务发现：注册中心（Consul/Nacos/etcd）。限流：令牌桶、漏桶、滑动窗口，网关层统一实现（如 Sentinel）。

**15. 幂等性如何保证？**
唯一请求 ID + 去重表、数据库唯一约束、乐观锁（版本号）、状态机流转。防止重复提交、重复扣款等问题。

---

📖 **想系统构建后端知识体系、理解分布式与高并发？** 别只背题，看完整教程：

👉 [Go 后端服务](https://www.gufacode.com/service/index.html) · [系统设计](https://www.gufacode.com/system-design/index.html) · [Kubernetes 云原生](https://www.gufacode.com/kubernetes/index.html) · [Redis 实战](https://www.gufacode.com/redis/index.html)

更多免费中文编程教程 → [www.gufacode.com](https://www.gufacode.com)
