# sns-discord-bot

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)
![uv](https://img.shields.io/badge/Qu%E1%BA%A3n%20l%C3%BD%20g%C3%B3i-uv-DE5FE9?logo=astral&logoColor=white)
![Ruff](https://img.shields.io/badge/Ki%E1%BB%83m%20tra%20m%C3%A3-Ruff-D7FF64?logo=ruff&logoColor=black)
![SQLite](https://img.shields.io/badge/L%C6%B0u%20tr%E1%BB%AF-SQLite%20WAL-003B57?logo=sqlite&logoColor=white)

Bot Python tự động theo dõi bài đăng mới từ nhiều nền tảng mạng xã hội (**FANS**, **YouTube**, **X**, **Instagram**) và chuyển tiếp tới các kênh hoặc thread Discord thông qua **Discord Webhook**.

---

## Mục lục

- [Tính năng chính](#tính-năng-chính)
- [Yêu cầu hệ thống](#yêu-cầu-hệ-thống)
- [Cài đặt](#cài-đặt)
- [Cấu hình](#cấu-hình)
- [Hướng dẫn sử dụng](#hướng-dẫn-sử-dụng)
- [Triển khai lên VPS](#triển-khai-lên-vps)
- [Cấu trúc dự án](#cấu-trúc-dự-án)
- [Kiểm thử & Phát triển](#kiểm-thử--phát-triển)
- [Đóng góp](#đóng-góp)

---

## Tính năng chính

- **Hỗ trợ đa nguồn nội dung:**
  - **FANS:** Theo dõi bài đăng nghệ sĩ qua GraphQL API, tự động làm mới phiên (`accessToken` / `refreshToken`) an toàn trong SQLite và gắn nhãn `[Premium]` với bài viết trả phí.
  - **YouTube:** Nhận thông báo video và livestream theo thời gian thực qua WebSub (`ytnoti`), tự động theo dõi các buổi phát ở trạng thái sắp chiếu (`upcoming`) và chỉ gửi thông báo khi bắt đầu phát trực tiếp hoặc công chiếu.
  - **X (Twitter):** Theo dõi bài đăng từ danh sách X List qua `tweety-ns`, hỗ trợ khoảng trễ ngẫu nhiên (jitter) và bộ lọc bỏ bài đăng lại hoặc trả lời.
  - **Instagram:** Theo dõi bài đăng trên bảng tin (không bao gồm Reels và Stories) qua `instagrapi`, hỗ trợ giới hạn tuổi bài viết để tránh gửi lại bài ghim cũ.
- **Gửi tin nhắn chuẩn Discord Webhook:**
  - Định dạng nội dung gọn gàng kèm nút liên kết trực tiếp tới bài gốc (*Xem trên FANS*, *Xem trên YouTube*, *Xem trên X*, *Xem trên Instagram*).
  - Tự động tải tạm và đính kèm ảnh, video, âm thanh theo giới hạn của Discord (tối đa 10 tệp và khoảng 8.5 MB mỗi lượt gửi); tự động chuyển sang ảnh thu nhỏ hoặc liên kết gốc nếu tệp vượt quá giới hạn cấu hình.
  - Hỗ trợ nhắc vai trò (ping role) theo từng nền tảng và hiển thị thẻ vai trò tương ứng với từng thành viên FANS.
- **Dịch thuật AI tùy chọn (Google Gemini):**
  - Tự động dịch nội dung bài đăng sang ngôn ngữ mục tiêu (mặc định `vi`) qua Gemini REST API, giữ nguyên emoji và định dạng xuống dòng; tự động quay về văn bản gốc nếu không cần dịch hoặc API gặp sự cố.
- **Vận hành bền bỉ 24/7:**
  - Khởi tạo mốc dữ liệu ban đầu ở lần chạy đầu để không gửi lặp lại các bài đăng cũ.
  - Lưu trữ trạng thái bằng **SQLite (chế độ WAL)** giúp chống trùng lặp và tự động xếp hàng thử lại (`retry_queue`) với thời gian chờ tăng dần khi gửi thất bại.
  - Hỗ trợ khung giờ tạm nghỉ (mặc định `01:00–08:00` theo múi giờ `Asia/Seoul`) để tạm dừng kiểm tra bài mới.
  - Tự động ẩn các thông tin nhạy cảm (Webhook URL, API key, token, secret) trong nhật ký hệ thống.

---

## Yêu cầu hệ thống

- **Python** `>= 3.11`
- [**uv**](https://docs.astral.sh/uv/) để quản lý môi trường và các gói phụ thuộc
- **Discord Webhook URL** cho các kênh hoặc thread đích muốn nhận thông báo
- *(Tùy chọn)* Tên miền HTTPS (ví dụ DuckDNS + Caddy) nếu bật YouTube WebSub theo thời gian thực trên VPS
- *(Tùy chọn)* `GEMINI_API_KEY` nếu muốn bật tính năng dịch thuật tự động

---

## Cài đặt

```bash
git clone https://github.com/vnmixx/sns-discord-bot.git
cd sns-discord-bot
uv sync
cp .env.example .env
```

Sau khi tạo `.env`, điền các thông số cấu hình cần thiết trước khi khởi chạy.

---

## Cấu hình

Toàn bộ cấu hình được nạp từ tệp `.env` (tham khảo đầy đủ tại [`.env.example`](.env.example)).

### 1. Discord Webhook & Kênh đích

| Biến môi trường | Mô tả |
| :--- | :--- |
| `FANS_TARGET_CHANNELS` | *(Bắt buộc)* Liên kết kênh/thread Discord hoặc ID phân tách bằng dấu phẩy cho nguồn FANS |
| `FANS_WEBHOOK_URL` | Discord Webhook URL dùng để gửi bài từ FANS |
| `YOUTUBE_TARGET_CHANNELS` | Danh sách kênh/thread Discord đích cho nguồn YouTube |
| `YOUTUBE_WEBHOOK_URL` | Discord Webhook URL cho YouTube |
| `X_TARGET_CHANNELS` | Danh sách kênh/thread Discord đích cho nguồn X |
| `X_WEBHOOK_URL` | Discord Webhook URL cho X |
| `IG_TARGET_CHANNELS` | Danh sách kênh/thread Discord đích cho nguồn Instagram |
| `IG_WEBHOOK_URL` | Discord Webhook URL cho Instagram |

### 2. Nguồn dữ liệu

- **FANS:** `FANS_GROUP_ID`, `FANS_GROUP_CODE`, `FANS_CATEGORY`, `FANS_PING_ROLE_ID`, `FANS_MEMBER_ROLE_IDS` (dạng `ten_nghe_si:role_id`), `FANS_CLIENT_VERSION`, `FANS_LANGUAGE`, `FANS_REFRESH_THRESHOLD_SECONDS`.
- **YouTube (`ytnoti` WebSub):** `YOUTUBE_CHANNEL_IDS`, `YOUTUBE_CALLBACK_URL`, `YOUTUBE_WEBHOOK_HOST`, `YOUTUBE_WEBHOOK_PORT`, `YOUTUBE_WEBHOOK_SECRET`, `YOUTUBE_PING_ROLE_ID`, `YOUTUBE_UPCOMING_CHECK_SECONDS`.
- **X (Twitter):** `X_LIST_ID` (liên kết hoặc ID của X List), `X_AUTH_TOKEN`, `X_SESSION_PATH`, `X_PING_ROLE_ID`, `X_INCLUDE_RETWEETS`, `X_INCLUDE_REPLIES`, `X_POLL_INTERVAL_SECONDS`, `X_POLL_JITTER_SECONDS`.
- **Instagram:** `IG_USERNAMES`, `IG_SESSION_PATH`, `IG_SESSION_ID`, `IG_PING_ROLE_ID`, `IG_POLL_INTERVAL_SECONDS`, `IG_POLL_JITTER_SECONDS`, `IG_MAX_POST_AGE_HOURS`.

### 3. Dịch thuật AI, Giờ tạm nghỉ & Lưu trữ

| Biến môi trường | Mặc định | Mô tả |
| :--- | :--- | :--- |
| `GEMINI_API_KEY` | *(trống)* | API key của Google Gemini (để trống nếu không dùng dịch thuật) |
| `GEMINI_MODEL` | `gemini-3.1-flash-lite` | Mô hình Gemini sử dụng để dịch bài viết |
| `TRANSLATE_TARGET_LANG` | `vi` | Ngôn ngữ đích khi dịch |
| `QUIET_HOURS_TIMEZONE` | `Asia/Seoul` | Múi giờ áp dụng khung giờ tạm nghỉ |
| `QUIET_HOURS_START` / `END` | `1` / `8` | Giờ bắt đầu và kết thúc tạm dừng kiểm tra bài mới |
| `DB_PATH` | `data/bot.db` | Đường dẫn cơ sở dữ liệu SQLite |
| `LOG_DIR` / `LOG_LEVEL` | `data/logs` / `INFO` | Thư mục lưu nhật ký xoay vòng và mức ghi nhật ký |

---

## Hướng dẫn sử dụng

### 1. Nạp phiên FANS lần đầu (hoặc khi phiên `EXPIRED`)

```bash
uv run sns-bot bootstrap-fans --file data/fans-bootstrap.json
```

*(Hoặc truyền trực tiếp qua tham số `--access-token`, `--refresh-token`, `--client-uuid`.)*

> **Lưu ý:** Chỉ để một máy (ví dụ VPS) giữ và tự động làm mới phiên FANS. Tránh đăng nhập hoặc làm mới song song cùng phiên trên trình duyệt để không gây xung đột xoay vòng token.

### 2. Kiểm tra trạng thái & kết nối

```bash
# Xem trạng thái phiên FANS, mốc dữ liệu và hàng đợi thử lại của các nguồn
uv run sns-bot status

# Gửi tin nhắn kiểm tra tới Discord Webhook (mặc định kiểm tra nguồn FANS)
uv run sns-bot test-discord

# Kiểm tra phân tích và gửi thử một video YouTube (thêm --dry-run để không gửi thật)
uv run sns-bot test-youtube <VIDEO_ID> --dry-run
```

### 3. Chạy bot

```bash
# Chạy liên tục toàn bộ bộ lập lịch (FANS, X, IG + trình lắng nghe YouTube WebSub)
uv run sns-bot start

# Tùy chỉnh chu kỳ kiểm tra FANS (giây) hoặc chạy thử không gửi thật
uv run sns-bot start --interval 300 --dry-run

# Chạy thủ công 1 vòng kiểm tra (có thể chọn all | fans | x | ig)
uv run sns-bot run --source all --dry-run

# Chỉ khởi chạy máy chủ độc lập cho YouTube ytnoti WebSub
uv run sns-bot youtube-serve
```

---

## Triển khai lên VPS

Để chạy nền 24/7 trên Linux VPS (Ubuntu/Debian) bằng `systemd`:

```bash
bash deploy/setup.sh
```

Tệp lệnh sẽ tự động thiết lập quyền bảo mật cho `.env` (`600`) và `data/` (`700`), đồng thời cài đặt và khởi chạy dịch vụ `sns-bot.service`.

Xem hướng dẫn chi tiết từng bước (cấu hình **DuckDNS + Caddy HTTPS + `systemd`** cho YouTube WebSub và FANS) tại [`docs/vps-deploy.md`](docs/vps-deploy.md).

---

## Cấu trúc dự án

```text
sns-discord-bot/
├── deploy/                 # Cấu hình Caddyfile, dịch vụ systemd và tệp cài đặt VPS
├── docs/                   # Tài liệu hướng dẫn triển khai VPS
├── src/sns_bot/
│   ├── discord/            # Giao tiếp Discord Webhook, định dạng tin nhắn và nút liên kết
│   ├── sources/            # Bộ kết nối cho từng nền tảng (fans, youtube, x, ig)
│   ├── storage/            # Lớp lưu trữ SQLite (WAL, phiên đăng nhập, bài đã gửi, hàng đợi thử lại)
│   ├── config.py           # Quản lý cấu hình từ biến môi trường / .env
│   ├── main.py             # Điểm vào CLI (`sns-bot`) và bộ lập lịch
│   ├── media.py            # Kiểm tra dung lượng và tải tạm tệp phương tiện
│   ├── models.py           # Mô hình dữ liệu chuẩn hóa (Post, MediaItem)
│   ├── runner.py           # Điều phối luồng kiểm tra, chống trùng lặp, dịch thuật, gửi và thử lại
│   └── translator.py       # Tích hợp dịch thuật AI qua Gemini REST API
├── tests/                  # Bộ kiểm thử đơn vị và tích hợp (pytest, respx)
├── .env.example            # Mẫu cấu hình biến môi trường
└── pyproject.toml          # Khai báo thông tin dự án, gói phụ thuộc và cấu hình Ruff/Pytest
```

---

## Kiểm thử & Phát triển

```bash
# Chạy toàn bộ bộ kiểm thử
uv run pytest

# Kiểm tra lỗi tĩnh và quy chuẩn mã nguồn bằng Ruff
uv run ruff check .
```

---

## Đóng góp

Mọi đóng góp (báo lỗi, đề xuất tính năng, Pull Request) đều được hoan nghênh. Trước khi gửi PR, vui lòng đảm bảo `uv run pytest` và `uv run ruff check .` chạy qua không có lỗi.
