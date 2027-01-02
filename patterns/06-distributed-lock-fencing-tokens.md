# 06 — Distributed Lock & Fencing Tokens

## Giá đã giảm còn 90.000 đồng. Vì sao lại quay về 120.000 đồng?

Worker B đã ghi giá 90.000 đồng với token 34. Khi worker A gửi lệnh ghi 120.000 đồng mang token 33, nơi lưu giá phải kiểm tra số thứ tự **ngay trong thao tác cập nhật**.

Ví dụ dưới đây giả định mỗi lượt cấp khóa cho một sản phẩm chỉ cho phép một lần ghi, số thứ tự tăng dần và `last_fence_token` khởi tạo bằng 0.

```sql
UPDATE products
SET price = $1,
    last_fence_token = $2
WHERE id = $3
  AND last_fence_token < $2
RETURNING id, price,
          last_fence_token;
```

Nếu sản phẩm đã có token 34, cả token 33 và lần gửi lại token 34 đều bị từ chối. Ứng dụng cần kiểm tra kết quả trước khi báo thành công. Nếu cùng một lượt giữ khóa được phép ghi nhiều lần, cần thêm quy tắc sắp thứ tự cho các lần ghi đó.

[Nguồn về fencing tokens / Fencing reference](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html)

## 1. Lỗ hổng kinh điển của Lock có TTL (Redis `SET NX PX`)

Giả sử hai worker cùng cập nhật giá và chỉ dựa vào một khóa Redis có TTL 10 giây.
1. **Worker A** lấy được lock kèm TTL `10s` và chuẩn bị ghi file/DB.
2. Đúng lúc đó **Worker A bị GC pause / mạng lag `15s`**.
3. Redis thấy hết `10s` liền tự giải phóng lock → **Worker B** lấy được lock và ghi dữ liệu hợp lệ.
4. **Worker A** tỉnh dậy, vẫn tưởng mình đang giữ lock và **ghi đè làm hỏng dữ liệu của Worker B!**

Khi nơi lưu giá kiểm tra token, bước cuối thay đổi như sau.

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

## 2. Fencing token chặn lệnh ghi cũ như thế nào?

- Lệnh `SET NX PX` chỉ cấp khóa có thời hạn. Để dùng fencing, dịch vụ cấp khóa phải gắn mỗi lượt cấp thành công với một **số tăng dần đơn điệu** cho cùng tài nguyên (*monotonically increasing token*, ví dụ `33`, `34`, `35`).
- **Tầng lưu trữ đích (DB / Storage)** phải kiểm tra và **từ chối** mọi lệnh ghi mang token nhỏ hơn token cao nhất đã từng chấp nhận đối với cùng tài nguyên. Trong ví dụ mỗi token chỉ dùng một lần, điều kiện `last_fence_token < $2` cũng loại token bằng giá trị đã lưu.
- Mọi đường ghi phải áp dụng cùng điều kiện. Nếu A đến trước khi nơi lưu giá nhận token mới hơn, chỉ so sánh token sẽ chưa phát hiện được khóa đã hết hạn.

## 3. Khi nào chỉ cần Lock đơn giản vs cần Fencing?

- **Chỉ để tối ưu hiệu năng (*efficiency*):** tránh 2 worker chạy trùng 1 job báo cáo (nếu chạy trùng không hỏng dữ liệu) → Redis `SET key val NX PX 10000` là đủ dùng và nhẹ nhàng.
- **Bảo vệ tính đúng đắn (*correctness*, tiền/số dư/trạng thái duy nhất):** ưu tiên **Database `UNIQUE` constraint, Conditional `UPDATE`, hoặc `SELECT ... FOR UPDATE`** kèm Fencing Token / `version` column.

---

<details>
<summary>Thử trên máy · Ghi theo thứ tự 34 → 33 → 34 / Run locally · Replay writes in order 34 → 33 → 34</summary>

Python 3.13.3 · SQLite 3.49.1 · 2027-01-02 · Dữ liệu giả lập / Synthetic data

```python
import sqlite3
db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE prices(id INTEGER PRIMARY KEY, price INT, fence INT NOT NULL)")
db.execute("INSERT INTO prices VALUES(1, 120000, 0)")
def save(price, token):
    sql = '''UPDATE prices SET price=?, fence=?
             WHERE id=1 AND fence < ?'''
    return db.execute(sql, (price, token, token)).rowcount
rows = [save(90000, 34), save(120000, 33), save(90000, 34)]
assert rows == [1, 0, 0]
price, fence = db.execute("SELECT price, fence FROM prices").fetchone()
assert (price, fence) == (90000, 34)
print(rows, price, fence)
```

Kết quả / Output

```text
[1, 0, 0] 90000 34
```

Giá giữ ở 90.000 đồng. Mô hình chỉ thử điều kiện ghi, chưa mô phỏng dịch vụ cấp token. Một đường ghi bỏ qua điều kiện sẽ phá vỡ bảo đảm này.

The price stays at 90,000. This checks the write condition only. Token issuance is outside the model. A writer bypassing the check breaks the guarantee.

</details>

> **Thử trên TechCraft Hub** · [Thử ghi giá bằng token cũ](https://techcraft-official.github.io/playgrounds/fencing/vi/?utm_source=github&utm_medium=referral&utm_campaign=github-docs&utm_content=pattern_06) · **EN** [Replay a stale write](https://techcraft-official.github.io/playgrounds/fencing/en/?utm_source=github&utm_medium=referral&utm_campaign=github-docs&utm_content=pattern_06)
>
> **Đi sâu hơn từ chủ đề này (TechCraft):** Sơ đồ trên minh họa rủi ro split-brain do GC pause; bản chuyên sâu phân tích lease expiration, ranh giới authority ở tầng lưu trữ và các bẫy phổ biến với lock phân tán.
> - **Đọc chuyên sâu:** [Backend Internals (Dev Insider)](https://www.patreon.com/collection/2114789)
> - **Xem giáo trình và học phí:** [Backend Engineering chuẩn Production (Udemy)](https://dub.sh/backend-udemy)
> - **Tài liệu liên quan trên GitHub:** [`database-internals/04-isolation-levels-and-locks`](https://github.com/techcraft-official/database-internals/blob/main/04-isolation-levels-and-locks/README.md)
