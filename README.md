# Distributed Systems Patterns (Tiếng Việt)

> Tập hợp `6` pattern thiết kế hệ thống phân tán chuẩn Production — luôn nêu rõ **khi nào nên dùng**, **khi nào KHÔNG nên dùng**, **sơ đồ cơ chế (Mermaid)** và **checklist triển khai thực tế**.

**Ví dụ thực tế** · Cổng thanh toán đã trừ tiền nhưng phản hồi bị mất. Khi thử lại, dùng cùng `idempotency key` cho cùng yêu cầu. Phía xử lý cần lưu kết quả để trả lại và ngăn hai lần thực thi đồng thời.

**Example** · A payment succeeds but its response is lost. Retry the same request with the same idempotency key. The handler must prevent concurrent execution and replay the stored result.

[Thử mô phỏng](https://techcraft-official.github.io/playgrounds/idempotency/vi/?utm_source=github&utm_medium=referral&utm_campaign=engineering-lessons&utm_content=distributed-systems-patterns) · [Try the simulation](https://techcraft-official.github.io/playgrounds/idempotency/en/?utm_source=github&utm_medium=referral&utm_campaign=engineering-lessons&utm_content=distributed-systems-patterns)

Triết lý của **TechCraft**: Trong hệ thống phân tán, mạng luôn có thể timeout, message luôn có thể giao trùng, và đồng hồ luôn có thể lệch. Thiết kế tốt là thiết kế sống sót bình tĩnh khi những điều đó xảy ra.

---

> **Nếu ghi database thành công nhưng gửi message thất bại thì sao?**
> [Đọc ví dụ miễn phí](./patterns/02-transactional-outbox-cdc.md) · [Học tiếp với Event Sourcing & CQRS trên Dev Insider](https://www.patreon.com/collection/2388709)
>
> [Bài tập trên TechCraft Hub · Xử lý thông báo đơn hàng đến hai lần](https://techcraft-official.github.io/awesome-engineering/repo/microservices-demo/vi/?utm_source=github&utm_medium=referral&utm_campaign=engineering-lessons)
>
> [English · Handle a duplicate order event](https://techcraft-official.github.io/awesome-engineering/repo/microservices-demo/en/?utm_source=github&utm_medium=referral&utm_campaign=engineering-lessons)

## Mẫu thực hành miễn phí · Free templates

- [Kiểm thử sự cố thanh toán](./templates/payment-failures.md) · [Payment failure checklist](./templates/payment-failures.en.md)

## Chuỗi 6 pattern bảo vệ tính tin cậy trên đường đi Request

```mermaid
flowchart LR
  REQ["Client / Webhook"] --> IDEM["01. Idempotency Key"]
  IDEM --> CB["04. Timeout & Circuit Breaker"]
  CB --> RET["03. Retry + Full Jitter"]
  RET --> OUT["02. Transactional Outbox"]
  OUT --> SAGA["05. Saga (Rollback bù trừ)"]
  SAGA --> LOCK["06. Fencing Token"]
```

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

- **TechCraft Dev Insider (Patreon):** [Đọc miễn phí bài đầu](https://www.patreon.com/posts/155821288?collection=2114789) · [Backend Internals](https://www.patreon.com/collection/2114789) · [Event Sourcing & CQRS (P1–P30)](https://www.patreon.com/collection/2388709) · [Data Architecture (P1–P20)](https://www.patreon.com/collection/2451327)
- **Khóa học video trên Udemy:** [Payment System · Thiết kế hệ thống thanh toán](https://dub.sh/payment-udemy) · [Backend Engineering chuẩn Production](https://dub.sh/backend-udemy)
- **Tài liệu liên quan trên GitHub:** [`system-design-visualized`](https://github.com/techcraft-official/system-design-visualized) · [`production-incident-handbook`](https://github.com/techcraft-official/production-incident-handbook) · [`backend-engineering-roadmap`](https://github.com/techcraft-official/backend-engineering-roadmap)

Giấy phép: [MIT](./LICENSE)
