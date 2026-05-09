# 🪽 Lark Skills cho Claude Code

Bộ **19 skills** dành cho [Claude Code](https://claude.ai/claude-code) giúp tự động hóa và tương tác với **Lark / Feishu** — bao gồm tin nhắn, email, lịch, tài liệu, bảng dữ liệu và nhiều hơn nữa.

---

## 📦 Danh sách Skills

| Skill | Chức năng |
|---|---|
| `lark-shared` | Xác thực, đăng nhập, quản lý quyền — **bắt buộc đọc trước** |
| `lark-im` | Gửi/đọc tin nhắn, tìm kiếm group, quản lý chat |
| `lark-mail` | Đọc/soạn/gửi email, tìm kiếm hộp thư |
| `lark-base` | Đọc/ghi dữ liệu Lark Base (đa năng bảng), truy vấn, tạo workflow |
| `lark-calendar` | Xem/tạo/cập nhật lịch và sự kiện |
| `lark-doc` | Tạo và chỉnh sửa tài liệu Lark Docs |
| `lark-drive` | Upload/download file, quản lý thư mục cloud |
| `lark-sheets` | Đọc/ghi dữ liệu Google Sheets kiểu Lark |
| `lark-task` | Tạo và quản lý task, danh sách công việc |
| `lark-wiki` | Quản lý không gian kiến thức (Wiki) |
| `lark-contact` | Tìm kiếm nhân viên, xem thông tin tổ chức |
| `lark-vc` | Xem lịch sử và biên bản cuộc họp video |
| `lark-minutes` | Lấy nội dung ghi chú cuộc họp (Lark Minutes) |
| `lark-event` | Lắng nghe sự kiện Lark realtime qua WebSocket |
| `lark-whiteboard` | Vẽ sơ đồ, biểu đồ trên Lark Whiteboard |
| `lark-openapi-explorer` | Khám phá Lark OpenAPI chưa được đóng gói |
| `lark-skill-maker` | Tạo skill mới từ Lark API |
| `lark-workflow-meeting-summary` | Tổng hợp biên bản cuộc họp theo khoảng thời gian |
| `lark-workflow-standup-report` | Báo cáo standup: lịch hôm nay + task chưa xong |

---

## 🚀 Hướng dẫn cài đặt

### Yêu cầu
- **Node.js** >= 18
- **Claude Code CLI** (`@anthropic-ai/claude-code`)
- **Lark Developer App** (có App ID + App Secret)

---

### Bước 1 — Cài Node.js (nếu chưa có)

```bash
# macOS
brew install node

# Kiểm tra
node -v
```

---

### Bước 2 — Cài Lark CLI

```bash
npm install -g @larksuite/cli

# Kiểm tra
lark-cli --version
```

---

### Bước 3 — Clone repo này về máy

```bash
git clone https://github.com/vanhiepfptu/lark-skills ~/.agents/skills
```

Sau đó tạo symlink vào thư mục skills của Claude Code:

```bash
mkdir -p ~/.claude/skills
for skill in ~/.agents/skills/lark-*; do
  ln -s "$skill" ~/.claude/skills/$(basename "$skill")
done
```

---

### Bước 4 — Cấu hình Lark App

Truy cập [Lark Developer Console](https://open.larksuite.com/app) để lấy **App ID** và **App Secret** của ứng dụng bạn đã tạo (hoặc nhờ admin tạo).

```bash
lark-cli config init
```

Lệnh này sẽ hỏi:
- `App ID` — lấy từ Developer Console
- `App Secret` — lấy từ Developer Console

> ⚠️ **Lưu ý bảo mật:** Không commit App ID / App Secret lên GitHub.

---

### Bước 5 — Đăng nhập tài khoản Lark (User Identity)

Một số thao tác (đọc mail, xem lịch, truy cập Base...) cần quyền của người dùng. Đăng nhập theo từng domain:

```bash
lark-cli auth login --domain im        # Tin nhắn
lark-cli auth login --domain mail      # Email
lark-cli auth login --domain base      # Lark Base
lark-cli auth login --domain calendar  # Lịch
lark-cli auth login --domain drive     # Cloud Drive
```

Mỗi lệnh sẽ hiện link → mở trình duyệt → đăng nhập tài khoản Lark của bạn.

---

### Bước 6 — Cài Claude Code và chạy

```bash
npm install -g @anthropic-ai/claude-code

# Chạy Claude Code (cần Anthropic API Key)
claude
```

Skills sẽ tự động được load từ `~/.claude/skills/`.

---

## 🔐 Quyền cần cấp (Scopes)

### Bot Identity (cấu hình trong Developer Console)

| Scope | Mục đích |
|---|---|
| `im:chat:read` | Đọc thông tin group chat |
| `im:chat:create` | Tạo group chat |
| `im:message` | Gửi tin nhắn |
| `im:message:readonly` | Đọc tin nhắn |
| `im:chat.members:read` | Xem danh sách thành viên |
| `im:resource` | Upload/download ảnh, file trong chat |

### User Identity (đăng nhập qua `auth login`)

| Scope | Mục đích |
|---|---|
| `mail:user_mailbox:readonly` | Xem thông tin hộp thư |
| `mail:user_mailbox.message:readonly` | Đọc/tìm kiếm email |
| `mail:user_mailbox.message:send` | Gửi email |
| `mail:user_mailbox.message:modify` | Soạn thảo, lưu nháp |
| `calendar:calendar:readonly` | Xem lịch và sự kiện |
| `calendar:calendar` | Tạo/chỉnh sửa sự kiện |
| `drive:drive:readonly` | Đọc file trên cloud |
| `drive:drive` | Upload/tạo file |
| `contact:user.base:readonly` | Tìm kiếm nhân viên |

---

## 💡 Ví dụ sử dụng

Sau khi cài xong, mở Claude Code và thử:

```
Đọc tin nhắn trong group "Data & IT" trong 1 tháng gần đây
```

```
Tổng hợp email liên quan đến team building
```

```
Tạo sự kiện họp vào thứ 6 tuần này lúc 2 giờ chiều
```

```
Xem doanh thu tuần này trong Base Sales Showroom
```

---

## 📁 Cấu trúc thư mục

```
lark-skills/
├── lark-shared/          # Xác thực dùng chung
│   └── SKILL.md
├── lark-im/
│   ├── SKILL.md
│   └── references/       # Tài liệu chi tiết từng lệnh
├── lark-mail/
│   ├── SKILL.md
│   └── references/
├── lark-base/
│   ├── SKILL.md
│   └── references/
... (và các skill khác)
```

---

## 🆘 Xử lý lỗi thường gặp

| Lỗi | Nguyên nhân | Giải pháp |
|---|---|---|
| `need_user_authorization` | Chưa đăng nhập user | Chạy `lark-cli auth login --domain <tên>` |
| `The app is pending approval` | App chưa được admin duyệt | Liên hệ admin Lark phê duyệt app |
| `Permission denied` | Thiếu scope | Bật scope trong Developer Console |
| `param baseToken is invalid` | Dùng sai token | Kiểm tra lại link Base, đảm bảo lấy đúng token |

---

## 📞 Liên hệ

- GitHub: [@vanhiepfptu](https://github.com/vanhiepfptu)
- Email: n.vanhiep404@gmail.com
