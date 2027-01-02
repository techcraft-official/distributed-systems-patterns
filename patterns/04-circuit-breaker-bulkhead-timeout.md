# 04 — Circuit Breaker, Bulkhead & Timeout

## 1. Vì sao 1 API phụ chậm `5s` đủ sức đánh sập toàn bộ App?

Khi dịch vụ gửi SMS / đề xuất sản phẩm chậm `5s`, mọi thread hoặc connection trong web server đều đứng chờ response của nó. Chỉ vài giây sau, các API quan trọng khác (Login, Checkout) cũng hết sạch tài nguyên và sập dây chuyền (*Cascading Failure*).

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: Tỷ lệ lỗi/timeout vượt ngưỡng
    Open --> HalfOpen: Hết thời gian cooldown (cho thử 1 vài req)
    HalfOpen --> Closed: Probe thành công liên tiếp
    HalfOpen --> Open: Probe vẫn lỗi/timeout
```

## 2. Ba lớp bảo vệ đi kèm nhau

| Cơ chế | Vai trò chính | Câu hỏi cần cấu hình |
|---|---|---|
| **Timeout** *(bắt buộc đầu tiên!)* | Chặn lời gọi treo vô hạn | Đặt theo `p99` bình thường + margin (`1–3s`), **không** để default vô hạn |
| **Bulkhead** (Cô lập pool) | Giới hạn tối đa số kết nối/thread cho mỗi dependency | Dịch vụ phụ tối đa chiếm `20%` capacity, chừa `80%` cho luồng lõi |
| **Circuit Breaker** | Ngắt nhanh (*fail-fast*) khi downstream đang chết | Khi `OPEN`, trả fallback an toàn ngay trong `1ms` thay vì chờ timeout |

## 3. Khi nào KHÔNG nên dùng Circuit Breaker cứng?

- Với lời gọi có tỷ lệ lỗi tự nhiên thấp hoặc traffic quá ít (chỉ vài req/phút): tỷ lệ phần trăm dễ báo giả (`1/2 = 50% lỗi`!). Luôn cấu hình **`minimum_volume_threshold`** trước khi tính tỷ lệ mở mạch.
- Với **đường thanh toán/nghiệp vụ lõi không có fallback hợp lý**: vẫn cần Timeout & Bulkhead, nhưng cẩn trọng khi quyết định ngắt tự động và đảm bảo cảnh báo rõ ràng cho On-Call.

## 4. Checklist Production

- [ ] Mọi HTTP/gRPC client đều có **connect timeout** + **read timeout** tường minh.
- [ ] Đã định nghĩa hành vi **Graceful Degradation / Fallback** (trả cache cũ, ẩn block gợi ý, đưa vào hàng đợi nền) khi mạch mở.
- [ ] Theo dõi metric trạng thái mạch (`closed=0`, `half_open=1`, `open=2`) trên dashboard cảnh báo.

---

> **Thử trên TechCraft Hub** · [Chia ngân sách timeout](https://techcraft-official.github.io/playgrounds/retry/vi/?utm_source=github&utm_medium=referral&utm_campaign=github-docs&utm_content=pattern_04) · **EN** [Budget a retry](https://techcraft-official.github.io/playgrounds/retry/en/?utm_source=github&utm_medium=referral&utm_campaign=github-docs&utm_content=pattern_04)
>
> **Đi sâu hơn từ chủ đề này (TechCraft):** Trang này phác thảo ba chốt bảo vệ độc lập; nội dung đầy đủ phân tích cách phối hợp timeout budget, thread/pool bulkhead và graceful degradation khi dependency suy yếu.
> - **Đọc chuyên sâu:** [Backend Internals (Dev Insider)](https://www.patreon.com/collection/2114789)
> - **Xem giáo trình và học phí:** [Backend Engineering chuẩn Production (Udemy)](https://dub.sh/backend-udemy)
> - **Tài liệu liên quan trên GitHub:** [`engineering-cheatsheets/http-status-and-timeouts.md`](https://github.com/techcraft-official/engineering-cheatsheets/blob/main/cheatsheets/http-status-and-timeouts.md)
