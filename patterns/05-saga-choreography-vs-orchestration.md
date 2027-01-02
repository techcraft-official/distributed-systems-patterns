# 05 — Saga Pattern: Choreography vs Orchestration

## 1. Giải quyết bài toán giao dịch trải qua nhiều service

Khi đơn hàng đi qua 3 service có Database riêng (`Order → Payment → Inventory`), bạn không còn dùng được một `BEGIN ... COMMIT` duy nhất. **Saga** chia giao dịch lớn thành chuỗi các **local transaction** nối tiếp; nếu bước `K` thất bại, hệ thống chạy các **compensating transaction** (*bù trừ nghiệp vụ*, ví dụ `RefundPayment`, `ReleaseStock`) cho các bước trước đó.

```mermaid
flowchart LR
    O["1. Create Order<br/>(pending)"] --> P["2. Charge Payment"]
    P --> I["3. Reserve Stock"]
    I -->|"Hết hàng!"| CP["Compensate: Refund Payment"]
    CP --> CO["Compensate: Cancel Order"]
```

## 2. So sánh Choreography vs Orchestration

| Tiêu chí | Choreography (Sự kiện) | Orchestration (Bộ điều phối) |
|---|---|---|
| Điều khiển luồng | Service tự nghe & phát event dây chuyền | **1 Orchestrator** giữ state machine & ra lệnh từng bước |
| Dễ theo dõi tổng thể | Khó dần khi `>= 4` bước (dễ "rối nhện") | **Rất rõ ràng** tại một nơi duy nhất |
| Rủi ro coupling | Thấp về API nhưng ẩn logic luồng | Orchestrator biết danh sách bước nhưng giữ service con thuần nghiệp vụ |
| Phù hợp cho | `2–3` bước đơn giản, ít nhánh lỗi | **`>= 4` bước, nghiệp vụ tiền/đơn hàng cần audit & timeout rõ** |

## 3. Ba sự thật khó chịu cần biết trước khi chọn Saga

1. **Không có Isolation tự nhiên giữa các bước:** khách hoặc job khác có thể nhìn thấy đơn đang ở trạng thái tạm (`pending` / `reserved`) → cần mô hình hóa trạng thái trung gian tường minh (**Semantic Lock**).
2. **Compensating action cũng có thể fail:** bước `RefundPayment` có thể timeout → bắt buộc thiết kế **Idempotent + Retry bền bỉ + Alert manual review** khi vượt ngưỡng.
3. **Đừng vội dùng Saga nếu hệ thống vẫn chạy chung được 1 Database:** một local ACID transaction trong Modular Monolith luôn đơn giản và đáng tin hơn Saga rất nhiều.

---

> **Thử trên TechCraft Hub** · [Đối soát khi mất webhook](https://techcraft-official.github.io/cases/payment-pending/vi/?utm_source=github&utm_medium=referral&utm_campaign=github-docs&utm_content=pattern_05) · **EN** [Reconcile a lost webhook](https://techcraft-official.github.io/cases/payment-pending/en/?utm_source=github&utm_medium=referral&utm_campaign=github-docs&utm_content=pattern_05)
>
> **Đi sâu hơn từ chủ đề này (TechCraft):** Bảng trên so sánh hai cách điều phối Saga ở mức khung; series chuyên sâu đào sâu compensating transaction, state machine bền vững và xử lý sự kiện đến trễ.
> - **Đọc chuyên sâu:** [Event Sourcing & CQRS (Dev Insider · trọn bộ P1–P30)](https://www.patreon.com/collection/2388709)
> - **Xem giáo trình và học phí:** [Payment System (Udemy)](https://dub.sh/payment-udemy) · [Backend Engineering chuẩn Production (Udemy)](https://dub.sh/backend-udemy)
> - **Tài liệu liên quan trên GitHub:** [`system-design-visualized/08-modular-monolith-vs-microservices.md`](https://github.com/techcraft-official/system-design-visualized/blob/main/diagrams/08-modular-monolith-vs-microservices.md)
