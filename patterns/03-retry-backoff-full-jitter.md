# 03 — Retry, Exponential Backoff & Full Jitter

## 1. Tại sao Retry mù quáng tự biến thành DDoS (*Retry Storm*)?

Khi Database hoặc một service phụ chớm chậm (`200ms → 3s`), nếu `3` tầng dịch vụ liên tiếp đều cấu hình retry cứng `3` lần:
- `1` request gốc ở Gateway × `3` × `3` × `3` = **`27` request** dồn xuống Database đang hấp hối!
- Nếu tất cả client cùng chờ đúng `1.000ms` rồi gọi lại đồng loạt, chúng tạo ra các **sóng va đập** không bao giờ cho downstream hồi phục.

```mermaid
flowchart LR
    C["Client (1 req)"] --> GW["Gateway (retry 3)"]
    GW --> S1["Service A (retry 3)"]
    S1 --> S2["Service B (retry 3)"]
    S2 --> DB["DB đang chậm → 27× traffic!"]
```

## 2. Công thức chuẩn: Exponential Backoff + Full Jitter

Thay vì chờ cố định `sleep = base * 2^attempt`, hãy ngẫu nhiên hóa trong khoảng `[0, cap]`:

```text
temp_delay = min(max_cap_ms, base_ms * (2 ^ attempt))
sleep_ms   = random(0, temp_delay)
```

Cách này rải đều lưu lượng retry trên trục thời gian, giúp backend đang hồi phục nhận tải mượt thay vì từng đợt sốc.

## 3. Checklist Retry an toàn trên Production

1. **Chỉ retry lỗi tạm thời (*transient*):** network reset, `429`, `502/503/504`, `40001`/`40P01`. **Tuyệt đối không retry** `400`, `401`, `403`, `404`, `422`.
2. **Chỉ retry thao tác an toàn / Idempotent:** với `POST` không có `Idempotency-Key`, retry tự động có thể trừ tiền đôi!
3. **Chỉ đặt retry ở MỘT tầng** (ưu tiên ở caller biên gần người dùng hoặc message queue worker) và giới hạn bằng **Retry Budget** (ví dụ tổng retry không vượt quá `10%` lưu lượng thành công hiện tại).
4. **Tôn trọng tổng Timeout Budget** của request gốc — đừng retry nếu deadline đã cạn.

---

> **Thử trên TechCraft Hub** · [Chia ngân sách timeout](https://techcraft-official.github.io/playgrounds/retry/vi/?utm_source=github&utm_medium=referral&utm_campaign=github-docs&utm_content=pattern_03) · **EN** [Budget a retry](https://techcraft-official.github.io/playgrounds/retry/en/?utm_source=github&utm_medium=referral&utm_campaign=github-docs&utm_content=pattern_03)
>
> **Đi sâu hơn từ chủ đề này (TechCraft):** Bài này giới thiệu nhanh chiến lược backoff kèm jitter; bản chuyên sâu đi vào ngân sách retry xuyên suốt nhiều hop, chống khuếch đại tải và tránh tự gây retry storm.
> - **Đọc chuyên sâu:** [Backend Internals (Dev Insider)](https://www.patreon.com/collection/2114789)
> - **Xem giáo trình và học phí:** [Payment System (Udemy)](https://dub.sh/payment-udemy) · [Backend Engineering chuẩn Production (Udemy)](https://dub.sh/backend-udemy)
> - **Tài liệu liên quan trên GitHub:** [Retry Storm & Poison Pill DLQ](https://github.com/techcraft-official/production-incident-handbook/blob/main/playbooks/05-retry-storm-poison-pill-dlq.md)
