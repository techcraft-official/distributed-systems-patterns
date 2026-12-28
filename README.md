# Distributed Systems Patterns (Tiếng Việt)

> Tập hợp `6` pattern thiết kế hệ thống phân tán chuẩn Production — luôn nêu rõ **khi nào nên dùng**, **khi nào KHÔNG nên dùng**, **sơ đồ cơ chế (Mermaid)** và **checklist triển khai thực tế**.

Triết lý của **TechCraft**: Trong hệ thống phân tán, mạng luôn có thể timeout, message luôn có thể giao trùng, và đồng hồ luôn có thể lệch. Thiết kế tốt là thiết kế sống sót bình tĩnh khi những điều đó xảy ra.

---

## Danh mục `6` Pattern cốt lõi

| # | Pattern | Bài toán Production giải quyết |
|---:|---|---|
| **01** | [Idempotency Key](./patterns/01-idempotency-key.md) | Ngăn trừ tiền đôi / tạo đơn trùng khi client hoặc webhook retry |
| **02** | [Transactional Outbox & CDC](./patterns/02-transactional-outbox-cdc.md) | Xử lý Dual Write giữa Database và Message Broker (Kafka/RabbitMQ) |
| **03** | [Retry, Exponential Backoff & Full Jitter](./patterns/03-retry-backoff-full-jitter.md) | Retry an toàn mà không tự tạo DDoS (*Retry Storm*) đánh sập backend |
| **04** | [Circuit Breaker, Bulkhead & Timeout](./patterns/04-circuit-breaker-bulkhead-timeout.md) | Cô lập 1 dependency chậm để không kéo sập toàn bộ service |
| **05** | [Saga: Choreography vs Orchestration](./patterns/05-saga-choreography-vs-orchestration.md) | Quản lý giao dịch nhiều service & rollback bù trừ (*compensating action*) |
| **06** | [Distributed Lock & Fencing Tokens](./patterns/06-distributed-lock-fencing-tokens.md) | Vì sao Redis lock thuần vẫn bị split-brain khi GC pause / network partition |

---

## Liên kết hệ sinh thái TechCraft

- **Sơ đồ kiến trúc:** [`system-design-visualized`](https://github.com/techcraft-official/system-design-visualized)
- **Xử lý sự cố:** [`production-incident-handbook`](https://github.com/techcraft-official/production-incident-handbook)
- **Lộ trình Backend:** [`backend-engineering-roadmap`](https://github.com/techcraft-official/backend-engineering-roadmap)
- **TechCraft Dev Insider (5 phần mở miễn phí):** [patreon.com/cw/techcraft_official](https://www.patreon.com/cw/techcraft_official?source=github)

Giấy phép: [MIT](./LICENSE)
