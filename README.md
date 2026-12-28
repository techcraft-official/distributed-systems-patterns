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

> *6 pattern này là khung thiết kế chịu lỗi cốt lõi. Để đào sâu các kịch bản phức tạp thực tế (duplicate delivery, outbox lag, split-brain, reconciliation và bài lab phân tích sự cố):*

- **TechCraft Dev Insider (Patreon):** [Backend Internals (mở miễn phí P01–P05)](https://www.patreon.com/collection/2114789?view=expanded&source=github) · [Event Sourcing & CQRS (P1–P30)](https://www.patreon.com/collection/2388709?view=expanded&source=github) · [Data Architecture (P1–P20)](https://www.patreon.com/collection/2451327?view=expanded&source=github)
- **Khóa học video trên Udemy:** [Backend Engineering chuẩn Production](https://www.udemy.com/course/backend-engineering-hieu-sau-server-api-chuan-production/?couponCode=TECHCRAFT_BE_DEC13)
- **Tài liệu liên quan trên GitHub:** [`system-design-visualized`](https://github.com/techcraft-official/system-design-visualized) · [`production-incident-handbook`](https://github.com/techcraft-official/production-incident-handbook) · [`backend-engineering-roadmap`](https://github.com/techcraft-official/backend-engineering-roadmap)

Giấy phép: [MIT](./LICENSE)
