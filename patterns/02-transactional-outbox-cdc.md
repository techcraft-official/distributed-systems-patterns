# 02 — Transactional Outbox & CDC Pattern

## 1. Cạm bẫy Dual Write

Một lỗi rất phổ biến là **vừa ghi Database vừa bắn Kafka/RabbitMQ** trong cùng hàm xử lý API:
- Nếu ghi DB xong rồi bắn Kafka thất bại (mạng đứt / pod crash) → **mất event mãi mãi** (đơn đã tạo nhưng không gửi email/trừ kho).
- Nếu bắn Kafka xong rồi DB rollback → **event ma** (downstream xử lý một đơn không hề tồn tại).

```mermaid
flowchart LR
    API["Order Service"] -->|"1 Transaction duy nhất"| DB["PostgreSQL<br/>(orders + outbox_events)"]
    DB -->|"Relay Polling / CDC (Debezium)"| MQ["Kafka / RabbitMQ"]
    MQ --> C["Consumer (Idempotent!)"]
```

## 2. Cơ chế hoạt động

1. Trong **cùng một local DB transaction**, ghi cả dữ liệu nghiệp vụ (`orders`) lẫn bản ghi sự kiện (`outbox_events` có `event_id`, `topic`, `payload`, `created_at`).
2. Một tiến trình nền (**Relay Worker** dùng `SELECT ... FOR UPDATE SKIP LOCKED` hoặc **CDC** như Debezium đọc WAL) đọc các sự kiện chưa gửi và publish sang Broker.
3. Sau khi Broker xác nhận ACK, đánh dấu `published_at` (hoặc dựa vào WAL LSN đối với CDC).

## 3. Lưu ý quan trọng: Outbox cho bảo đảm *At-Least-Once*, KHÔNG phải *Exactly-Once*

- Nếu Relay publish xong sang Kafka nhưng pod crash **trước khi** cập nhật `published_at` trong DB, nhịp sau nó sẽ **gửi lại** event đó.
- Vì vậy **mọi Consumer bắt buộc phải Idempotent** (dedup theo `event_id` hoặc kiểm tra version/state transition).

## 4. Khi nào nên dùng & KHÔNG nên dùng

- **Nên dùng:** khi tính nhất quán giữa state DB và event phát ra ảnh hưởng trực tiếp tới tiền, tồn kho, fulfillment, webhook đối tác.
- **Không cần dùng:** log phân tích tạm thời hay thông báo best-effort không trọng yếu (tránh thêm bảng & relay worker thừa).

---

**Tách hai rủi ro.** [Idempotency](01-idempotency-key.md) xử lý lệnh gửi lại. Outbox ghi sự kiện cùng thay đổi đơn trong một giao dịch. Nếu relay phát hai lần, bên nhận vẫn cần chống trùng. [Đơn Pending · Thử webhook](https://techcraft-official.github.io/cases/payment-pending/vi/?utm_source=github&utm_medium=referral&utm_campaign=production-cases) · [Replay a payment webhook](https://techcraft-official.github.io/cases/payment-pending/en/?utm_source=github&utm_medium=referral&utm_campaign=production-cases)

> **Đi sâu hơn từ chủ đề này (TechCraft):** Sơ đồ trên nêu khung xử lý dual write cốt lõi; series chuyên sâu đào kỹ outbox lag, đảm bảo thứ tự sự kiện, thiết kế event contract và đối soát giữa DB với stream.
> - **Đọc chuyên sâu:** [Event Sourcing & CQRS (Dev Insider · trọn bộ P1–P30)](https://www.patreon.com/collection/2388709)
> - **Xem giáo trình và học phí:** [Payment System (Udemy)](https://dub.sh/payment-udemy) · [Backend Engineering chuẩn Production (Udemy)](https://dub.sh/backend-udemy)
> - **Tài liệu liên quan trên GitHub:** [`system-design-visualized/05-async-messaging-kafka-vs-rabbitmq.md`](https://github.com/techcraft-official/system-design-visualized/blob/main/diagrams/05-async-messaging-kafka-vs-rabbitmq.md)
