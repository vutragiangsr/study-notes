# StudyBoard Editor

Trình soạn ghi chú bài giảng: dán ảnh chụp màn hình (Ctrl+V), viết giải thích có công thức toán,
Gemini đặt tiêu đề và kiểm tra bạn hiểu bài chưa.

Repo này **chỉ chứa trình soạn**, không chứa ghi chú của ai. Ghi chú nằm trong thư mục trên máy bạn
(repo ghi chú riêng); API key Gemini chỉ lưu trong trình duyệt.

## Mở bằng link (không cần Terminal)

1. **Settings → Pages → Source: GitHub Actions**.
2. Tab **Actions** → workflow **Deploy editor to GitHub Pages** → **Run workflow**.
3. Mở `https://<tên-bạn>.github.io/studyboard-editor/` bằng Chrome hoặc Edge → bấm **Cài đặt app** ở cuối thanh địa chỉ.
4. Trong app: **📁 Open notes folder** → chọn **thư mục repo ghi chú** của bạn (thư mục có `src/`).

## File được lưu thế nào

- `src/<khoá>/<bài>.yaml`: file gốc của app.
- `src/<khoá>/<bài>.md`: bản Markdown, app tự ghi lại mỗi lần lưu. Đừng sửa file này.
- `src/<khoá>/img/`: ảnh.
- Sách PDF: để chung một thư mục ở đâu cũng được, bấm **Books → Choose folder**. App chỉ đọc, không chép vào repo ghi chú.

## Chọn model Gemini

**⚙️ Gemini** tải danh sách model trực tiếp từ Google theo API key của bạn và báo khi có model mới.
Mặc định là `gemini-flash-latest`, tự trỏ sang bản Flash mới nhất.
Khi model đang chọn quá tải hoặc hết hạn mức, app tự dùng tạm bản `flash-lite` cho lần đó và báo ở thanh trên cùng.

## Chạy offline

Bấm đúp `start.command` (Mac) hoặc `start.bat` (Windows). Cần Python 3.

## Phím tắt

| | |
|---|---|
| Ctrl+V ảnh ở bất kỳ đâu | Note mới có ảnh |
| Ctrl+Enter | Note chữ |
| `\` | Gợi ý ký hiệu toán |
| Ctrl+M | Khung công thức + bàn phím toán |
| Esc | Xong note |
| Ctrl+S | Lưu (tự lưu sau mỗi note và mỗi 20 giây) |
