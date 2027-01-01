# Cao Anh Hùng — Digital Marketing, Data & Automation Hub

Core portfolio, live web tools, and operational map for the `caoanhhung` ecosystem.

## System Map

| Repo | Visibility | Status | Domain / Output | Vai trò chính |
| :--- | :--- | :--- | :--- | :--- |
| `caoanhhung.github.io` | Public | ACTIVE | `caoanhhung.com` | Core Hub, portfolio & workbench |
| `finsmart-yield` | Public | ACTIVE | `yield.caoanhhung.com` | So sánh lãi suất / vay & auto-update tỷ lệ |
| `suckhoe-web` | Public | ACTIVE | `suckhoe.caoanhhung.com` | Giao diện web sức khỏe (public) |
| `suc-khoe-giay-to` | Private | ACTIVE | Internal only | Kho hồ sơ sức khỏe & báo cáo Telegram hằng ngày |
| `multi-niche-studio` | Private | ACTIVE | Multi-channel | Content & video engine chung cho 3 kênh |
| `ecom-growth-engine` | Private | ACTIVE | Internal only | Phân tích dữ liệu, funnel & quảng cáo Shopee |
| `healing-video-auto` | Private | ARCHIVED | — | Đã thay thế bởi `multi-niche-studio` |
| `healing-github-studio` | Private | ARCHIVED | — | Đã gộp vào `multi-niche-studio` |

## Nguyên tắc vận hành & bảo mật

- **Tách bạch dữ liệu:** Các repo chứa dữ liệu cá nhân, giấy tờ hoặc vận hành bán hàng (`suc-khoe-giay-to`, `multi-niche-studio`, `ecom-growth-engine`) luôn giữ ở chế độ `Private`. Không commit `.env`, credentials hoặc dữ liệu thô (`.csv`, `.xlsx`) lên Git.
- **Giám sát lỗi (Observability):** Các GitHub Actions workflow (`finsmart-yield`, `multi-niche-studio`, `suc-khoe-giay-to`) sử dụng cặp secret riêng (`OPS_TELEGRAM_BOT_TOKEN`, `OPS_TELEGRAM_CHAT_ID`) để bắn cảnh báo về nhóm Telegram khi có lỗi.
- **Đo lường truy cập:** Lưu lượng truy cập các domain public (`caoanhhung.com`, `yield.caoanhhung.com`, `suckhoe.caoanhhung.com`) được theo dõi tập trung qua GoatCounter.
