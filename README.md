## System Map

| Repo | Visibility | Status | Domain / Output | Vai trò chính |
| :--- | :--- | :--- | :--- | :--- |
| `caoanhhung.github.io` | Public | ACTIVE | `caoanhhung.com` | Core Hub, portfolio & workbench |
| `finsmart-yield` | Public | ACTIVE | `yield.caoanhhung.com` | So sánh lãi suất / vay & auto-update tỷ lệ |
| `suckhoe-web` | Public | ACTIVE | `suckhoe.caoanhhung.com` | Giao diện web sức khỏe (public) |
| `suc-khoe-giay-to` | Private | ACTIVE | Internal only | Kho hồ sơ sức khỏe & báo cáo Telegram hằng ngày |
| `multi-niche-studio` | Private | ACTIVE | Multi-channel | Content & video engine chung cho 3 kênh |
| `ecom-growth-engine` | Private | PLANNED | Internal only | Phân tích dữ liệu, funnel & quảng cáo Shopee |
| `healing-video-auto` | Private | ARCHIVED | — | Đã thay thế bởi `multi-niche-studio` |
| `healing-github-studio` | Private | ARCHIVED | — | Đã gộp vào `multi-niche-studio` |

### Lưu ý vận hành
- **Nguyên tắc dữ liệu:** Các repo chứa dữ liệu cá nhân, giấy tờ hoặc đơn hàng (`suc-khoe-giay-to`, `ecom-growth-engine`) luôn giữ ở chế độ `Private`.
- **Cảnh báo lỗi (Observability):** Các workflow tự động dùng bot cảnh báo riêng (`OPS_TELEGRAM_BOT_TOKEN`, `OPS_TELEGRAM_CHAT_ID`) để báo về Telegram khi fail.
