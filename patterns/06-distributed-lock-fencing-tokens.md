# 06 — Distributed Lock & Fencing Tokens

## 1. Lỗ hổng kinh điển của Lock có TTL (Redis `SET NX PX`)

Giả sử bạn dùng Redis lock TTL `10s` để đảm bảo tại một thời điểm chỉ có 1 worker ghi vào Database:
1. **Worker A** lấy được lock kèm TTL `10s` và chuẩn bị ghi file/DB.
2. Đúng lúc đó **Worker A bị GC pause / mạng lag `15s`**.
3. Redis thấy hết `10s` liền tự giải phóng lock → **Worker B** lấy được lock và ghi dữ liệu hợp lệ.
4. **Worker A** tỉnh dậy, vẫn tưởng mình đang giữ lock và **ghi đè làm hỏng dữ liệu của Worker B!**

```mermaid
sequenceDiagram
    participant A as Worker A (token=33)
    participant L as Lock Service
    participant B as Worker B (token=34)
    participant S as Storage / DB
    A->>L: Acquire lock → token=33 (TTL 10s)
    Note over A: Worker A bị GC pause 15s!
    Note over L: TTL hết hạn → cấp lock cho B
    B->>L: Acquire lock → token=34
    B->>S: Write (token=34) → OK (max_token=34)
    A->>S: Write (token=33) → TỪ CHỐI (33 < 34)!
```

## 2. Giải pháp đúng bản chất: **Fencing Token**

- Mỗi lần cấp lock, Lock Service trả về một **số tăng dần đơn điệu** (*monotonically increasing token*, ví dụ `33`, `34`, `35`).
- **Tầng lưu trữ đích (DB / Storage)** phải kiểm tra và **từ chối** mọi lệnh ghi mang token nhỏ hơn token cao nhất đã từng chấp nhận (`WHERE last_fence_token < $token`).
- Nói cách khác: **lock một mình không bảo vệ correctness** — đích ghi mới là nơi chặn thực sự!

## 3. Khi nào chỉ cần Lock đơn giản vs cần Fencing?

- **Chỉ để tối ưu hiệu năng (*efficiency*):** tránh 2 worker chạy trùng 1 job báo cáo (nếu chạy trùng không hỏng dữ liệu) → Redis `SET key val NX PX` là đủ dùng và nhẹ nhàng.
- **Bảo vệ tính đúng đắn (*correctness*, tiền/số dư/trạng thái duy nhất):** ưu tiên **Database `UNIQUE` constraint, Conditional `UPDATE`, hoặc `SELECT ... FOR UPDATE`** kèm Fencing Token / `version` column.

---

> **Đi sâu hơn từ chủ đề này (TechCraft):** Sơ đồ trên minh họa rủi ro split-brain do GC pause; bản chuyên sâu phân tích lease expiration, ranh giới authority ở tầng lưu trữ và các bẫy phổ biến với lock phân tán.
> - **Đọc chuyên sâu:** [Backend Internals (Dev Insider · mở miễn phí P01–P05)](https://www.patreon.com/collection/2114789?view=expanded&source=github)
> - **Học qua lộ trình video thực chiến:** [Backend Engineering chuẩn Production (Udemy)](https://www.udemy.com/course/backend-engineering-hieu-sau-server-api-chuan-production/?couponCode=TECHCRAFT_BE_DEC13)
> - **Tài liệu liên quan trên GitHub:** [`database-internals/04-isolation-levels-and-locks`](https://github.com/techcraft-official/database-internals/blob/main/04-isolation-levels-and-locks/README.md)
