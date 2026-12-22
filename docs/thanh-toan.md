# Thanh toán

## Chuyển tiền

1. App gửi người nhận, số tiền, mã PIN và một khóa chống trùng (idempotency key).
2. Server kiểm tra PIN, hạn mức và số dư.
3. Trong **một transaction**: khóa hai ví theo thứ tự id tăng dần (tránh deadlock), trừ người gửi, cộng người nhận, ghi giao dịch.
4. Lỗi ở bước nào thì hủy toàn bộ.

## Quy tắc bắt buộc

- Số tiền lưu bằng số nguyên (đồng), không dùng số thực.
- Số dư không bao giờ âm.
- Gửi lại cùng khóa chống trùng thì chỉ trừ tiền một lần.
- Giao dịch đã ghi thì không sửa, không xóa.

## Test cần có

- Hai lệnh chuyển chạy cùng lúc từ một ví.
- A chuyển B và B chuyển A cùng lúc.
- Gửi một lệnh hai lần.

## Nạp tiền (làm sau)

Dùng sandbox. Server xác minh chữ ký của thông báo từ cổng thanh toán rồi mới cộng tiền, không tin kết quả do app gửi. Khóa sandbox để trong `.env`, không đưa lên git.
