# Kiểm thử sự cố thanh toán

[English](./payment-failures.en.md)

Sao chép phiếu cho mỗi lần thử. Ghi phiên bản, môi trường, ngày và người kiểm tra. Chỉ đánh dấu sau khi lưu bằng chứng.

- [ ] Dùng sandbox với đơn giả. Ghi ID đơn, ID lần thử, khóa idempotency và mã tham chiếu của cổng thanh toán.
- [ ] Gửi hai lần đồng thời với cùng khóa và nội dung. Xác nhận chỉ có một tác động tài chính cho thao tác đó.
- [ ] Thử dùng lại khóa với số tiền khác. Kiểm tra hệ thống báo xung đột và không thay đổi giao dịch cũ.
- [ ] Mô phỏng mất phản hồi sau khi cổng đã ghi nhận. Giữ trạng thái chưa xác định và tra cứu theo tham chiếu trước khi thử thu tiền lại.
- [ ] Phát lại webhook trùng và sai thứ tự. Đối chiếu trạng thái đơn, sổ cái, hoàn tiền và bảng kê của cổng.
- [ ] Thử lại sau khi khóa hết hạn. Ghi quy trình chuyển trường hợp chưa đối soát được cho người xử lý.

## Kết quả

- Bằng chứng ___
- Rủi ro còn lại ___
- Việc tiếp theo ___ · Người phụ trách ___ · Hạn ___
