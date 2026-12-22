# Database (bản nháp, chưa chốt)

| Bảng | Cột chính |
|---|---|
| `users` | id, phone (duy nhất), password_hash, pin_hash, role, created_at |
| `wallets` | id, user_id (duy nhất), balance (BIGINT, >= 0) |
| `transactions` | id, type, from_wallet_id, to_wallet_id, amount (> 0), status, idempotency_key, note, created_at |
| `ledger_entries` | id, transaction_id, wallet_id, amount (+/-), balance_after |

- Một người dùng có một ví.
- Mỗi lần chuyển tiền tạo một `transaction` và hai `ledger_entries` có tổng bằng 0.
- `(from_wallet_id, idempotency_key)` là duy nhất.
