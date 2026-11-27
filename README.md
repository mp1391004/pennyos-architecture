# PennyOS — Kiến trúc (bản share)

Hệ điều hành cá nhân để giữ bối cảnh công việc. Claude, GPT, Gemini cùng đọc và ghi vào một bộ nhớ chung, nên đổi AI hay mở chat mới vẫn không phải kể lại từ đầu.

**Xem trang:** https://mp1391004.github.io/pennyos-architecture/

Nội dung:

- **Hệ thống** — 5 lớp: nơi làm việc (chat AI) → cổng kết nối AI (MCP + REST) → bộ xử lý trên VPS Hostinger → bộ nhớ GitHub → màn hình PWA
- **Hạ tầng VPS** — HTTPS → reverse proxy → container → lớp tài khoản → GitHub; CI/CD qua GitHub Actions
- **Cách lưu trữ** — 4 tầng: Không gian › Mảng công việc › Project › Việc
- **Luồng làm việc** — nói bằng lời, AI tự lấy và đẩy bối cảnh
- **Một ngày với PennyOS** — lịch nhắc đẩy về điện thoại
- **Bảo mật** — mỗi AI một chìa khoá, bí mật không nằm trong code, quyền tối thiểu, mọi thay đổi có dấu vết

Toàn bộ trang nằm trong một file [`index.html`](index.html), mở thẳng bằng trình duyệt là xem được.

Xây và vận hành bởi Penny (Phương) · [pennydinh.click](https://pennydinh.click)
