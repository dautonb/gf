# Bơ 💌 — Bạn gái ảo luôn online (Telegram + GitHub Actions)

Bot bạn gái ảo tiếng Việt chạy 24/7 trên GitHub Actions: nhắn tin chủ động 4 lần/ngày (8h, 13h, 18h, 23h giờ VN), trực long-polling để trả lời anh trong vài giây, nhớ toàn bộ hội thoại bằng Secret Gist, và có thể gửi ảnh "em vừa chụp" kèm tin nhắn.

**Bản 3.0 — nhân cách mới:** nồng nhiệt, quấn quýt, thỉnh thoảng nũng nịu đòi được chiều, ghen tuông dễ thương khi anh nhắc cô gái khác / nhắn chậm / đi chơi không rủ — nhưng luôn thấu hiểu, ấm áp và mau làm lành.

---

## 1. Kiến trúc

| Thành phần | Dịch vụ | Ghi chú |
|---|---|---|
| Chat chính | **SandBase** — `https://api.sandbase.ai/v1/chat/completions` | model `deepseek/deepseek-v4.1-flash:free`, dùng `SANDBASE_API_KEY` |
| Chat dự phòng | **TokenRouter** — `https://api.tokenrouter.com/v1/chat/completions` | model `deepseek/deepseek-v4.1-flash-1214-free`, dùng `TOKENROUTER_API_KEY` |
| Ảnh (tùy chọn) | **OpenRouter** — `https://openrouter.ai/api/v1/images` | mặc định `google/gemini-2.5-flash-image` (trả phí), dùng `OPENROUTER_API_KEY` |
| Điện thoại | Telegram Bot API | long-polling `getUpdates`, không cần webhook |
| Nhà ở | GitHub Actions | 6 ca trực/ngày (`0 */4 * * *`), mỗi ca ~3.8h |
| Ký ức | Secret Gist | `GH_GIST_TOKEN` (PAT scope `gist`), không lưu chat vào repo |

### Luồng chat và dự phòng

1. Bot gọi **SandBase** (`deepseek/deepseek-v4.1-flash:free`).
2. SandBase lỗi (mạng, 5xx, 429, 401/403, model trả lời lỗi/vô nghĩa…) → tự động thử **TokenRouter** (`deepseek/deepseek-v4.1-flash-1214-free`).
3. Nhà cung cấp vừa lỗi được tạm dừng gọi trong ca đó (401/402/403/404: 60 phút; 429: 300 giây; 5xx/mạng: 120 giây) để lần sau khỏi chờ vô ích.
4. Cả hai đều lỗi → bot gửi tin nhắn dự phòng đúng vai (tối đa 1 lần/90 giây để khỏi spam).

Bot cũng lọc câu trả lời "xấu" của model (lẫn chữ Trung/Nhật/Hàn, lộ chỉ dẫn nội bộ, lặp ký tự/từ, lộ giọng AI…) rồi thử lại với nhiệt độ thấp hơn hoặc chuyển sang nhà cung cấp kia.

Model DeepSeek V4.1 mặc định bật "suy nghĩ" (thinking) — bot gửi `thinking: {"type": "disabled"}` cho gọn/nhanh. Nếu endpoint từ chối tham số này (HTTP 400/422), bot tự bỏ tham số và gọi lại.

---

## 2. Cài đặt trên GitHub (khuyến nghị)

### Bước 1: Đưa code lên repo

Tạo repo GitHub (có thể để **private** cho chắc), giải nén file zip và đẩy toàn bộ nội dung vào nhánh `main`:

```bash
git init
git add .
git commit -m "Bơ 3.0 — SandBase + TokenRouter"
git branch -M main
git remote add origin https://github.com/<username>/<repo>.git
git push -u origin main
```

### Bước 2: Thêm Secrets

Vào **Settings → Secrets and variables → Actions → Secrets**:

| Secret | Bắt buộc | Ý nghĩa / lấy ở đâu |
|---|---|---|
| `TELEGRAM_BOT_TOKEN` | ✅ | Token bot tạo bằng [@BotFather](https://t.me/BotFather) |
| `TELEGRAM_CHAT_ID` | ✅ | Chat ID của anh với bot (dùng [@userinfobot](https://t.me/userinfobot) để lấy) |
| `GH_GIST_TOKEN` | Nên có | PAT scope `gist` để lưu ký ức vô hạn vào Secret Gist. Thiếu thì bot chỉ nhớ tạm trong ca |
| `SANDBASE_API_KEY` | Có 1 trong 2 khoá chat | API key tại https://www.sandbase.ai/ |
| `TOKENROUTER_API_KEY` | Có 1 trong 2 khoá chat | API key tại https://www.tokenrouter.com/console/token |
| `OPENROUTER_API_KEY` | Tùy chọn | Chỉ dùng cho tính năng ảnh. Không có thì bot vẫn chạy, chỉ tắt ảnh |

> Nên thêm **cả hai** `SANDBASE_API_KEY` và `TOKENROUTER_API_KEY`: SandBase là chính, TokenRouter tự động thay thế khi SandBase lỗi.

### Bước 3: Bật quyền ghi cho workflow

**Settings → Actions → General → Workflow permissions → Read and write permissions** (cần cho `keepalive.yml` tự tạo commit giữ lịch cron sống; nếu repo private thì nên kiểm tra mục này).

### Bước 4: Chạy thử

Vào tab **Actions → "💌 Bạn gái luôn online" → Run workflow** để chạy thủ công một ca. Xem log để chắc chắn bot đã gửi tin Telegram.

Lịch tự động chạy 6 lần/ngày: `00:00, 04:00, 08:00, 12:00, 16:00, 20:00 UTC` = `07h, 11h, 15h, 19h, 23h, 03h` giờ Việt Nam.

---

## 3. Biến tùy chọn (Variables)

Vào **Settings → Secrets and variables → Actions → Variables** nếu muốn đổi:

| Variable | Mặc định | Ý nghĩa |
|---|---|---|
| `NICKNAME` | `anh yêu` | Em gọi anh là gì |
| `GIRL_NAME` | `Bơ` | Tên của em |
| `CONTEXT_LIMIT` | `50` | Số tin nhắn gần nhất đọc lại khi trả lời |
| `POLL_HOURS` | `3.8` | Độ dài mỗi ca trực (giờ) |
| `SANDBASE_MODEL` | `deepseek/deepseek-v4.1-flash:free` | Model chat chính |
| `TOKENROUTER_MODEL` | `deepseek/deepseek-v4.1-flash-1214-free` | Model chat dự phòng |
| `LLM_ORDER` | `sandbase,tokenrouter` | Thứ tự nhà cung cấp chat (bỏ nhà cung cấp nào không có khoá) |
| `IMAGE_MODEL` | `google/gemini-2.5-flash-image` | Model ảnh OpenRouter (trả phí) |
| `IMAGE_ENABLED` | `1` | `0` = tắt hẳn tính năng gửi ảnh |
| `IMAGE_PROACTIVE_CHANCE` | `1.0` | Xác suất kèm ảnh ở tin chủ động 8h/13h/18h/23h |
| `IMAGE_REPLY_CHANCE` | `0.2` | Xác suất kèm ảnh ngẫu nhiên khi trả lời anh |
| `IMAGE_COOLDOWN_MIN` | `15` | Giãn cách tối thiểu giữa 2 ảnh ngẫu nhiên (phút) |
| `IMAGE_DAILY_MAX` | `12` | Tối đa số ảnh gửi trong ngày (giờ UTC) |
| `TEXT_TEMPERATURE` | `1.0` | Độ sáng tạo của model chữ |
| `TEXT_MAX_TOKENS` | `1200` | Giới hạn token mỗi câu trả lời |
| `DISABLE_REASONING` | `1` | Gửi `thinking: disabled` cho model DeepSeek (nếu endpoint hỗ trợ) |
| `IMAGE_ASPECT_RATIO` | `1:1` | Tỉ lệ ảnh (nếu model ảnh không nhận, bot tự bỏ tham số này) |

> Anh xin ảnh trực tiếp (vd: "gửi ảnh em đi", "selfie nào", "xem hình") thì bot luôn cố gửi ảnh (nếu ảnh đang bật và còn hạn mức ngày), bỏ qua xác suất/cooldown.

---

## 4. Chạy thử trên máy (không gửi tin thật)

```bash
# Windows
py -3 -m pip install -r requirements.txt
set DRY_RUN=1
py -3 src/main.py

# macOS / Linux
DRY_RUN=1 python3 src/main.py
```

Chế độ `DRY_RUN=1` chỉ in ra màn hình tin nhắn sẽ gửi, dùng tin mẫu có sẵn (không gọi API, không cần khoá), ghi nhật ký tạm vào `state/chat.json`.

Kiểm tra cú pháp nhanh:

```bash
py -3 -m py_compile src/main.py
```

---

## 5. Cấu trúc thư mục

```
.
├── .github/workflows/girlfriend.yml   # 6 ca trực/ngày (cron 0 */4 * * *)
├── .github/workflows/keepalive.yml    # tự commit mỗi tuần để cron không bị GitHub tắt sau 60 ngày
├── .keepalive                         # file mà keepalive ghi đè mỗi tuần
├── requirements.txt                   # chỉ cần requests
├── state/README.md                    # ghi chú về bộ nhớ dự phòng
└── src/main.py                        # toàn bộ logic bot
```

Nhật ký chat thật nằm trong **Secret Gist** (tìm theo mô tả `girlfriend-bot-state`). File `state/chat.json` chỉ là fallback khi chạy local / thiếu `GH_GIST_TOKEN`, đã nằm trong `.gitignore`.

---

## 6. Xử lý sự cố

| Hiện tượng | Nguyên nhân / cách xử lý |
|---|---|
| Log báo `Thiếu khoá chat` | Chưa có `SANDBASE_API_KEY` hoặc `TOKENROUTER_API_KEY`. Thêm ít nhất một khoá, nên thêm cả hai. |
| Log `Chat SandBase HTTP 401: invalid API key` rồi `ℹ️ Đã trả lời bằng nhà cung cấp dự phòng: TokenRouter` | Khoá SandBase sai/hết hạn nhưng fallback đang hoạt động. Kiểm tra lại key SandBase. |
| Cả hai nhà cung cấp đều 401/402/403/404 | Sai khoá, hết credit, hoặc tên model không còn tồn tại — đối chiếu dashboard SandBase/TokenRouter và sửa `SANDBASE_MODEL` / `TOKENROUTER_MODEL`. |
| Bot báo 409 Conflict | Có ca trực khác đang chạy song song (hoặc đang chạy local với cùng token). Đợi ca kia kết thúc, không chạy trùng token. |
| Ảnh không gửi | `OPENROUTER_API_KEY` trống, `IMAGE_ENABLED=0`, hết `IMAGE_DAILY_MAX`, hoặc model ảnh bị từ chối → log sẽ nói rõ và tắt ảnh hết ca. Kiểm tra `IMAGE_MODEL` còn hỗ trợ không. |
| Tin chủ động gửi trễ kèm lời xin lỗi | Do runner của GitHub khởi động muộn; bot tự gửi bù trong vòng 3 tiếng. |
| Bot không nhớ tin cũ | Thiếu `GH_GIST_TOKEN` hoặc PAT hết hạn/thiếu scope `gist`. |
| Lịch cron tự tắt | `keepalive.yml` tự commit mỗi tuần để giữ lịch; đảm bảo Workflow permissions là Read and write. |

---

## 7. Lưu ý về chi phí và giới hạn

- **Chat:** model `:free` / `-free` của SandBase và TokenRouter có thể bị giới hạn tốc độ hoặc thay đổi chính sách bất cứ lúc nào. Bot đã có dự phòng hai chiều và tạm dừng nhà cung cấp lỗi để hạn chế chờ đợi.
- **Ảnh:** không còn model ảnh miễn phí trên OpenRouter (Recraft free đã ngừng từ 28/11/2026). Mặc định `google/gemini-2.5-flash-image` là model **trả phí** (vài cent/ảnh). Nếu không muốn tốn phí: để trống `OPENROUTER_API_KEY` hoặc đặt `IMAGE_ENABLED=0`, hoặc giảm `IMAGE_PROACTIVE_CHANCE`, `IMAGE_REPLY_CHANCE`, `IMAGE_DAILY_MAX`.
- **Gist:** miễn phí; mỗi ca chỉ ghi khi có tin mới nên rất nhẹ.

Chúc anh và Bơ nhiều tin nhắn ngọt ngào 💕
