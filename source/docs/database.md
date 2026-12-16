# Cơ sở dữ liệu

PostgreSQL 17. Schema do Flyway quản lý (`source/server/src/main/resources/db/migration`), Hibernate chỉ `validate`.

| Migration | Nội dung |
|---|---|
| `V1__init.sql` | Bảng `users`, `matches`, `match_moves` và các index |
| `V2__match_rules.sql` | Thêm cột `matches.block_two_ends` (luật chặn hai đầu, rules.md mục 9) |
| `V3__agreed_draw.sql` | Thêm `AGREED` vào ràng buộc `end_reason` (cầu hòa, rules.md mục 14) |

Ảnh ERD dùng cho báo cáo: [statics/erd.png](../../statics/erd.png) (nguồn [statics/erd.html](../../statics/erd.html)).

## Sơ đồ thực thể – liên kết

```mermaid
erDiagram
    users ||--o{ matches : "player_x_id"
    users ||--o{ matches : "player_o_id"
    users |o--o{ matches : "winner_id"
    matches ||--o{ match_moves : "match_id (CASCADE)"
    users ||--o{ match_moves : "player_id"

    users {
        BIGINT id PK
        VARCHAR username UK "20 ký tự"
        VARCHAR password_hash "BCrypt"
        VARCHAR display_name "30 ký tự"
        VARCHAR role "PLAYER | ADMIN"
        VARCHAR status "ACTIVE | LOCKED"
        INT rating "mặc định 1000"
        TIMESTAMPTZ created_at
    }
    matches {
        UUID id PK "id trận trong RAM"
        VARCHAR room_id
        BIGINT player_x_id FK
        BIGINT player_o_id FK
        BIGINT winner_id FK "NULL khi hòa/hủy"
        VARCHAR result "X_WIN | O_WIN | DRAW | ABORTED"
        VARCHAR end_reason
        INT rating_change_x
        INT rating_change_o
        INT total_moves
        BOOLEAN block_two_ends "V2"
        TIMESTAMPTZ started_at
        TIMESTAMPTZ ended_at
    }
    match_moves {
        UUID match_id PK, FK
        INT move_no PK
        BIGINT player_id FK
        INT x "cột 0-14"
        INT y "hàng 0-14"
        TIMESTAMPTZ played_at
    }
```

## Ghi chú

- `end_reason` ∈ `FIVE_IN_ROW`, `BOARD_FULL`, `RESIGN`, `TIMEOUT`, `DISCONNECT`, `BOTH_DISCONNECTED`, `AGREED`.
- Khóa chính của `matches` là id trận trong RAM, nên một trận không thể bị ghi hai lần.
  `match_moves` dùng khóa chính ghép `(match_id, move_no)` và bị xóa theo khi xóa trận (`ON DELETE CASCADE`).
- Index `(player_x_id, ended_at)`, `(player_o_id, ended_at)`, `(ended_at)` phục vụ lịch sử đấu và thống kê.
- Không lưu vào DB: phòng, hàng chờ, lời mời, danh sách online (chỉ nằm trong RAM), cũng như các trận đấu với bot
  (không lưu, không tính Elo).
