# Distributed Systems Patterns (Tiếng Việt)

> Tập hợp `6` pattern thiết kế hệ thống phân tán chuẩn Production — luôn nêu rõ **khi nào nên dùng**, **khi nào KHÔNG nên dùng**, **sơ đồ cơ chế (Mermaid)** và **checklist triển khai thực tế**.

**Ví dụ thực tế** · Đơn đã được ghi nhưng tiến trình dừng trước khi gửi sự kiện. Ghi đơn và bản ghi Outbox trong cùng giao dịch. Nếu bên phát gửi lại, bên nhận lưu mã sự kiện cùng thay đổi nghiệp vụ trong một giao dịch để tránh xử lý trùng.

**Example** · The process stops after saving an order but before publishing its event. Commit the order and outbox row together. A relay can resend an event, so the consumer should commit its event ID and business change together to deduplicate delivery.

[Phân tích sự cố](https://techcraft-official.github.io/cases/payment-pending/vi/?utm_source=github&utm_medium=referral&utm_campaign=production-cases&utm_content=distributed-systems-patterns) · [Explore the case](https://techcraft-official.github.io/cases/payment-pending/en/?utm_source=github&utm_medium=referral&utm_campaign=production-cases&utm_content=distributed-systems-patterns)

[Mô phỏng · Chống trùng](https://techcraft-official.github.io/playgrounds/idempotency/vi/?utm_source=github&utm_medium=referral&utm_campaign=engineering-lessons&utm_content=distributed-systems-patterns) · [Simulation · Deduplication](https://techcraft-official.github.io/playgrounds/idempotency/en/?utm_source=github&utm_medium=referral&utm_campaign=engineering-lessons&utm_content=distributed-systems-patterns)

Triết lý của **TechCraft**: Trong hệ thống phân tán, mạng luôn có thể timeout, message luôn có thể giao trùng, và đồng hồ luôn có thể lệch. Thiết kế tốt là thiết kế sống sót bình tĩnh khi những điều đó xảy ra.

---

> **Nếu ghi database thành công nhưng gửi message thất bại thì sao?**
> [Đọc ví dụ miễn phí](./patterns/02-transactional-outbox-cdc.md)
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

## Tự kiểm chứng · Reproduce the result

Payment · Gửi lại cùng giao dịch, số đơn vị bị trừ giảm từ 200 xuống 100 khi bật chống trùng.

Payment · Debited units after a replay, 200 → 100.

[Chạy 6 lab bằng Python](https://github.com/techcraft-official/production-incident-handbook/tree/main/production-failure-labs) · [Run the six labs](https://github.com/techcraft-official/production-incident-handbook/blob/main/production-failure-labs/README.en.md)

Trong thư mục `production-failure-labs` · From the lab directory

```sh
python -X utf8 labs.py payment --lang vi
python -X utf8 labs.py payment --lang en
```

Kết quả mô phỏng · Simulated results, not production benchmarks.

## Học tiếp · Further study

Theo dõi điều gì xảy ra khi một sự kiện được gửi hai lần. *Follow what happens when the same event is delivered twice.*

- [Dev Insider · Event Sourcing & CQRS (VI)](https://www.patreon.com/collection/2388709)
- [Udemy · Payment System (VI)](https://dub.sh/payment-udemy) · [Payment System (EN)](https://dub.sh/payment-udemy-en)

<details>
<summary>Khám phá tài liệu khác · More resources</summary>

- [Dev Insider · Đọc miễn phí bài đầu](https://www.patreon.com/posts/155821288?collection=2114789)
- [Dev Insider · Backend Internals](https://www.patreon.com/collection/2114789)
- [Dev Insider · Data Architecture (P1–P20)](https://www.patreon.com/collection/2451327)
- [Udemy · Backend Engineering chuẩn Production](https://dub.sh/backend-udemy)

</details>

- **Tài liệu liên quan trên GitHub:** [`system-design-visualized`](https://github.com/techcraft-official/system-design-visualized) · [`production-incident-handbook`](https://github.com/techcraft-official/production-incident-handbook) · [`backend-engineering-roadmap`](https://github.com/techcraft-official/backend-engineering-roadmap)

Giấy phép: [MIT](./LICENSE)
