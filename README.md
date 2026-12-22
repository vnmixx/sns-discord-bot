# sns-discord-bot

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)
![uv](https://img.shields.io/badge/Package%20Manager-uv-DE5FE9?logo=astral&logoColor=white)
![Ruff](https://img.shields.io/badge/Linter-Ruff-D7FF64?logo=ruff&logoColor=black)
![SQLite](https://img.shields.io/badge/Storage-SQLite%20WAL-003B57?logo=sqlite&logoColor=white)

Bot Python tự động theo dõi bài đăng mới từ nhiều nền tảng mạng xã hội (**FANS**, **YouTube**, **X/Twitter**, **Instagram**) và chuyển tiếp tới các kênh/thread Discord thông qua **Discord Webhook**.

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
  - **FANS:** Theo dõi bài đăng nghệ sĩ qua GraphQL API, tự động làm mới token (`accessToken` / `refreshToken`) an toàn trong SQLite và gắn nhãn `[Premium]` với bài viết trả phí.
  - **YouTube:** Nhận thông báo video/livestream theo thời gian thực qua WebSub (`ytnoti`), tự động theo dõi các buổi phát trạng thái `upcoming` và chỉ gửi thông báo khi bắt đầu phát trực tiếp hoặc công chiếu.
  - **X (Twitter):** Theo dõi bài đăng từ X List qua `tweety-ns`, hỗ trợ khoảng trễ ngẫu nhiên (jitter) và bộ lọc bỏ retweet/reply.
  - **Instagram:** Theo dõi bài đăng feed (không bao gồm Reels/Stories) qua `instagrapi`, hỗ trợ giới hạn tuổi bài viết để tránh gửi lại bài ghim cũ.
- **Gửi tin nhắn chuẩn Discord Webhook:**
  - Định dạng nội dung gọn gàng kèm nút liên kết trực tiếp tới bài gốc (*Xem trên FANS*, *Xem trên YouTube*, *Xem trên X*, *Xem trên Instagram*).
  - Tự động tải tạm và đính kèm ảnh, video, audio theo giới hạn của Discord (tối đa 10 tệp và ~8.5 MB mỗi lượt gửi); tự động chuyển sang thumbnail hoặc link gốc nếu tệp vượt quá giới hạn cấu hình.
  - Hỗ trợ ping role theo từng nền tảng và gắn tag role tương ứng với từng thành viên FANS.
- **Dịch thuật AI tùy chọn (Google Gemini):**
  - Tự động dịch nội dung bài đăng sang ngôn ngữ mục tiêu (mặc định `vi`) qua Gemini REST API, giữ nguyên emoji và định dạng xuống dòng; tự động quay về văn bản gốc nếu không cần dịch hoặc API gặp sự cố.
- **Vận hành bền bỉ 24/7:**
  - Khởi tạo **baseline** ở lần chạy đầu để không spam các bài đăng cũ.
  - Lưu trữ trạng thái bằng **SQLite (WAL mode)** giúp chống trùng lặp và tự động xếp hàng thử lại (`retry_queue`) với thời gian chờ tăng dần khi gửi lỗi.
  - Hỗ trợ khung giờ nghỉ (**Quiet Hours**, mặc định `01:00–08:00` theo múi giờ `Asia/Seoul`) để tạm dừng polling.
  - Tự động ẩn các thông tin nhạy cảm (webhook URL, API key, token, secret) trong hệ thống log.

---

## Yêu cầu hệ thống

- **Python** `>= 3.11`
- [**uv**](https://docs.astral.sh/uv/) để quản lý môi trường và dependencies
- **Discord Webhook URL** cho các kênh/thread đích muốn nhận thông báo
- *(Tùy chọn)* Tên miền HTTPS (ví dụ DuckDNS + Caddy) nếu kích hoạt YouTube WebSub real-time trên VPS
- *(Tùy chọn)* `GEMINI_API_KEY` nếu muốn bật tính năng dịch thuật tự động

---

## Cài đặt

```bash
git clone https://github.com/mixxpiu/sns-discord-bot.git
cd sns-discord-bot
uv sync
cp .env.example .env
```

Sau khi tạo `.env`, điền các thông số cấu hình cần thiết trước khi khởi chạy.

---

## Cấu hình

Toàn bộ cấu hình được nạp từ tệp `.env` (tham khảo đầy đủ tại [`.env.example`](.env.example)).

### 1. Discord Webhooks & Mục tiêu

| Biến môi trường | Mô tả |
| :--- | :--- |
| `FANS_TARGET_CHANNELS` | *(Bắt buộc)* Link kênh/thread Discord hoặc ID phân tách bằng dấu phẩy cho nguồn FANS |
| `FANS_WEBHOOK_URL` | Discord Webhook URL dùng để gửi bài từ FANS |
| `YOUTUBE_TARGET_CHANNELS` | Danh sách kênh/thread Discord đích cho nguồn YouTube |
| `YOUTUBE_WEBHOOK_URL` | Discord Webhook URL cho YouTube |
| `X_TARGET_CHANNELS` | Danh sách kênh/thread Discord đích cho nguồn X |
| `X_WEBHOOK_URL` | Discord Webhook URL cho X |
| `IG_TARGET_CHANNELS` | Danh sách kênh/thread Discord đích cho nguồn Instagram |
| `IG_WEBHOOK_URL` | Discord Webhook URL cho Instagram |

### 2. Nguồn dữ liệu

- **FANS:** `FANS_GROUP_ID`, `FANS_GROUP_CODE`, `FANS_CATEGORY`, `FANS_PING_ROLE_ID`, `FANS_MEMBER_ROLE_IDS` (dạng `artist:role_id`), `FANS_CLIENT_VERSION`, `FANS_LANGUAGE`, `FANS_REFRESH_THRESHOLD_SECONDS`.
- **YouTube (`ytnoti` WebSub):** `YOUTUBE_CHANNEL_IDS`, `YOUTUBE_CALLBACK_URL`, `YOUTUBE_WEBHOOK_HOST`, `YOUTUBE_WEBHOOK_PORT`, `YOUTUBE_WEBHOOK_SECRET`, `YOUTUBE_PING_ROLE_ID`, `YOUTUBE_UPCOMING_CHECK_SECONDS`.
- **X (Twitter):** `X_LIST_ID` (URL hoặc ID của X List), `X_AUTH_TOKEN`, `X_SESSION_PATH`, `X_PING_ROLE_ID`, `X_INCLUDE_RETWEETS`, `X_INCLUDE_REPLIES`, `X_POLL_INTERVAL_SECONDS`, `X_POLL_JITTER_SECONDS`.
- **Instagram:** `IG_USERNAMES`, `IG_SESSION_PATH`, `IG_SESSION_ID`, `IG_PING_ROLE_ID`, `IG_POLL_INTERVAL_SECONDS`, `IG_POLL_JITTER_SECONDS`, `IG_MAX_POST_AGE_HOURS`.

### 3. Dịch thuật AI, Giờ nghỉ & Lưu trữ

| Biến môi trường | Mặc định | Mô tả |
| :--- | :--- | :--- |
| `GEMINI_API_KEY` | *(trống)* | API key của Google Gemini (để trống nếu không dùng dịch thuật) |
| `GEMINI_MODEL` | `gemini-3.1-flash-lite` | Model Gemini sử dụng để dịch bài viết |
| `TRANSLATE_TARGET_LANG` | `vi` | Ngôn ngữ đích khi dịch |
| `QUIET_HOURS_TIMEZONE` | `Asia/Seoul` | Múi giờ áp dụng khung giờ nghỉ |
| `QUIET_HOURS_START` / `END` | `1` / `8` | Giờ bắt đầu và kết thúc tạm dừng polling |
| `DB_PATH` | `data/bot.db` | Đường dẫn cơ sở dữ liệu SQLite |
| `LOG_DIR` / `LOG_LEVEL` | `data/logs` / `INFO` | Thư mục lưu log xoay vòng và mức log |

---

## Hướng dẫn sử dụng

### 1. Nạp phiên FANS lần đầu (hoặc khi phiên `EXPIRED`)

```bash
uv run sns-bot bootstrap-fans --file data/fans-bootstrap.json
```

*(Hoặc truyền trực tiếp qua tham số `--access-token`, `--refresh-token`, `--client-uuid`.)*

> **Lưu ý:** Chỉ để một máy (ví dụ VPS) giữ và tự động refresh phiên FANS. Tránh đăng nhập/refresh song song cùng phiên trên trình duyệt để không gây xung đột rotate token.

### 2. Kiểm tra trạng thái & kết nối

```bash
# Xem trạng thái phiên FANS, baseline và hàng đợi retry của các nguồn
uv run sns-bot status

# Gửi tin nhắn kiểm tra tới Discord Webhook (mặc định kiểm tra nguồn FANS)
uv run sns-bot test-discord

# Kiểm tra phân tích và gửi thử một video YouTube (thêm --dry-run để không gửi thật)
uv run sns-bot test-youtube <VIDEO_ID> --dry-run
```

### 3. Chạy bot

```bash
# Chạy liên tục toàn bộ scheduler (FANS, X, IG polling + YouTube WebSub listener)
uv run sns-bot start

# Tùy chỉnh chu kỳ poll FANS (giây) hoặc chạy thử không gửi thật
uv run sns-bot start --interval 300 --dry-run

# Chạy thủ công 1 vòng polling (có thể chọn all | fans | x | ig)
uv run sns-bot run --source all --dry-run

# Chỉ khởi chạy standalone server cho YouTube ytnoti WebSub
uv run sns-bot youtube-serve
```

---

## Triển khai lên VPS

Để chạy nền 24/7 trên Linux VPS (Ubuntu/Debian) bằng `systemd`:

```bash
bash deploy/setup.sh
```

Script sẽ tự động thiết lập quyền bảo mật cho `.env` (`600`) và `data/` (`700`), đồng thời cài đặt và khởi chạy `sns-bot.service`.

Xem hướng dẫn chi tiết từng bước (cấu hình **DuckDNS + Caddy HTTPS + `systemd`** cho YouTube WebSub và FANS) tại [`docs/vps-deploy.md`](docs/vps-deploy.md).

---

## Cấu trúc dự án

```text
sns-discord-bot/
├── deploy/                 # Cấu hình Caddyfile, systemd service và script cài đặt VPS
├── docs/                   # Tài liệu hướng dẫn triển khai VPS
├── src/sns_bot/
│   ├── discord/            # Discord Webhook client và định dạng tin nhắn / link button
│   ├── sources/            # Adapter cho từng nền tảng (fans, youtube, x, ig)
│   ├── storage/            # Lớp lưu trữ SQLite (WAL, session, posted, retry queue)
│   ├── config.py           # Quản lý cấu hình từ biến môi trường / .env
│   ├── main.py             # CLI entrypoint (`sns-bot`) và bộ lập lịch
│   ├── media.py            # Kiểm tra dung lượng và tải tạm media
│   ├── models.py           # Mô hình dữ liệu chuẩn hóa (Post, MediaItem)
│   ├── runner.py           # Điều phối baseline, dedupe, dịch thuật, gửi và retry
│   └── translator.py       # Tích hợp dịch thuật AI qua Gemini REST API
├── tests/                  # Bộ unit test và integration test (pytest, respx)
├── .env.example            # Mẫu cấu hình biến môi trường
└── pyproject.toml          # Khai báo metadata, dependencies và cấu hình Ruff/Pytest
```

---

## Kiểm thử & Phát triển

```bash
# Chạy toàn bộ test suite
uv run pytest

# Kiểm tra lint và style code bằng Ruff
uv run ruff check .
```

---

## Đóng góp

Mọi đóng góp (báo lỗi, đề xuất tính năng, Pull Request) đều được hoan nghênh. Trước khi gửi PR, vui lòng đảm bảo `uv run pytest` và `uv run ruff check .` chạy qua không có lỗi.
