# 01 — Idempotency Key Pattern

## 1. Vì sao `if (order.status === 'paid') return` vẫn bị trừ tiền đôi?

Hai request cùng bấm thanh toán (hoặc webhook retry song song) chạy vào server cách nhau `5ms`. Cả hai đều đọc `status = 'pending'`, đều vượt qua câu lệnh `if`, và đều gọi cổng thanh toán!

```mermaid
sequenceDiagram
    participant C as Client (Retry)
    participant API as Order API
    participant DB as PostgreSQL (UNIQUE key)
    C->>API: POST /orders/pay (Idempotency-Key: K1)
    API->>DB: INSERT idempotency_keys(K1, payload_hash, 'in_progress')
    DB-->>API: OK (khóa duy nhất thành công)
    API->>DB: Xử lý thanh toán & lưu response
    C->>API: Retry POST /orders/pay (Idempotency-Key: K1)
    API->>DB: INSERT (K1) → UNIQUE conflict!
    DB-->>API: Trả lại response đã lưu (không trừ tiền lần 2!)
```

## 2. Khi nào nên dùng & không cần dùng

- **Bắt buộc dùng:** tạo đơn hàng, thanh toán, hoàn tiền, cộng/trừ điểm, phát hành hóa đơn, xử lý webhook đối tác.
- **Không cần dùng:** endpoint đọc (`GET`), hoặc thao tác vốn đã idempotent tự nhiên (`PUT /users/me` ghi đè tuyệt đối cùng payload).

## 3. Checklist triển khai chuẩn Production

1. **Dùng `UNIQUE` constraint ở Database** — tuyệt đối không dựa vào `SELECT` kiểm tra trước rồi mới `INSERT` ở tầng code app (*check-then-act race*).
2. **Scope khóa theo `(tenant_id / user_id, endpoint, idempotency_key)`** để client A không đụng/đọc nhầm response của client B.
3. **So khớp `payload_hash`:** nếu cùng `Idempotency-Key` nhưng nội dung body khác → trả `409 Conflict` hoặc `422 Unprocessable Entity` thay vì trả kết quả cũ.
4. **Xử lý trạng thái `in_progress`:** nếu request thứ 2 tới khi request 1 chưa xong, trả `409 Conflict` kèm `Retry-After` ngắn.
5. **Đặt TTL dọn dẹp rõ ràng** (ví dụ `24–72h` tùy nghiệp vụ retry của đối tác).

---

> **Thử trên TechCraft Hub** · [Gửi lại yêu cầu thanh toán](https://techcraft-official.github.io/playgrounds/idempotency/vi/?utm_source=github&utm_medium=referral&utm_campaign=github-docs&utm_content=pattern_01) · **EN** [Retry a payment](https://techcraft-official.github.io/playgrounds/idempotency/en/?utm_source=github&utm_medium=referral&utm_campaign=github-docs&utm_content=pattern_01)
>
> **Đi sâu hơn từ chủ đề này (TechCraft):** Pattern này tóm gọn cấu trúc khóa chống lặp; phần chuyên sâu phân tích race condition khi gọi đồng thời, retention policy và xử lý trạng thái trung gian trên Production.
> - **Đọc chuyên sâu:** [Backend Internals (Dev Insider)](https://www.patreon.com/collection/2114789)
> - **Xem giáo trình và học phí:** [Payment System (Udemy)](https://dub.sh/payment-udemy) · [Backend Engineering chuẩn Production (Udemy)](https://dub.sh/backend-udemy)
> - **Tài liệu liên quan trên GitHub:** [`backend-engineering-roadmap/04-distributed-systems`](https://github.com/techcraft-official/backend-engineering-roadmap/blob/main/04-distributed-systems/README.md)
