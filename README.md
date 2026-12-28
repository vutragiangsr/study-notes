# Study Notes 🐻‍❄️

App ghi chú bài giảng: dán ảnh chụp màn hình, viết lại bằng lời của mình, rồi nhờ AI (Gemini) nhận xét bạn hiểu đúng chưa.

**Tải app:** https://vutragiangsr.github.io/study-notes/

- Cần **Chrome** hoặc **Edge** trên máy tính. Safari, Firefox và điện thoại không dùng được.
- Không cần tạo tài khoản. Ghi chú là file nằm **trên máy bạn**.
- Giao diện app bằng tiếng Anh, nên tên nút dưới đây giữ nguyên tiếng Anh.

## Bắt đầu trong 5 phút

### 1. Cài app

1. Mở link trên bằng Chrome hoặc Edge.
2. Bấm biểu tượng **cài đặt** ở cuối thanh địa chỉ, rồi bấm **Install** (Cài đặt).

Từ lần sau, mở **Study Notes** như một app bình thường. App tự cập nhật khi có bản mới.

### 2. Chọn thư mục ghi chú

![Màn hình đầu tiên](docs/start.png)

1. Tạo một thư mục trống trên máy, ví dụ `My Notes`.
2. Trong app, bấm **📁 Open notes folder** và chọn thư mục đó.
3. Trình duyệt hỏi quyền xem và sửa file thì đồng ý, để app lưu được ghi chú.

Lần sau app tự mở lại thư mục này, hoặc hiện nút **↩︎ Reopen** để bạn bấm. Muốn đổi thư mục, bấm tên thư mục ở đầu cột trái.

> Đã có ghi chú sẵn? Chọn thư mục **chứa tất cả các môn**, đừng chọn thư mục của một môn.

### 3. Tạo môn và bài đầu tiên

Bấm **＋** cạnh chữ **Courses**, gõ tên môn và tên bài, rồi bấm **Create**. Những bài sau thì bấm **＋ New**.

### 4. Viết note đầu tiên

1. Chụp một vùng màn hình bài giảng:
   - **Mac:** <kbd>⌘</kbd>+<kbd>Shift</kbd>+<kbd>4</kbd>. Cần chỉnh một lần trước khi dùng: nhấn <kbd>⌘</kbd>+<kbd>Shift</kbd>+<kbd>5</kbd> → **Options** → chọn **Clipboard**, để ảnh chụp xong là dán được ngay
   - **Windows:** <kbd>Win</kbd>+<kbd>Shift</kbd>+<kbd>S</kbd>
2. Quay lại app, dán bằng <kbd>⌘</kbd>+<kbd>V</kbd> (Mac) hoặc <kbd>Ctrl</kbd>+<kbd>V</kbd> (Windows). App tạo note mới có ảnh.
3. Viết lại ý chính bằng lời của bạn.
4. Nhấn <kbd>Esc</kbd> khi xong. App tự lưu.

![Một bài đang mở](docs/lecture.png)

Vậy là đủ để dùng hằng ngày. Các phần dưới đây xem khi cần.

## Bật AI nhận xét (không bắt buộc)

1. Vào https://aistudio.google.com/apikey, đăng nhập Google và tạo một API key.
2. Trong app, bấm **⚙️** ở góc trên cột trái, dán key vào rồi bấm **Save**.

| Nút | AI làm gì |
|---|---|
| **✨ Review** (trên một note) | Nhận xét note đó: hiểu đúng, đúng một phần hay chưa đúng |
| **✨ Review section** / **✨ Review lecture** | Nhận xét cả mục / các note chưa được nhận xét trong bài |
| **✨ Add titles** | Đặt tiêu đề Anh và Việt cho note còn thiếu; chia mục nếu bài chưa có mục |

- **Riêng tư:** khi bạn bấm các nút này, ảnh và nội dung note được gửi tới Google. Key chỉ lưu trong trình duyệt, không nằm trong thư mục ghi chú.
- **Chọn model:** chưa biết chọn gì thì để `gemini-flash-latest`. Khi Google quá tải hoặc hết lượt, app tự dùng tạm một bản nhẹ hơn.

## Các việc hay làm

![Trang chính](docs/home.png)

| Muốn… | Làm |
|---|---|
| Sửa note | Bấm vào phần chữ của note |
| Thêm note chỉ có chữ | **＋ Text note** ở cuối bài |
| Thêm ảnh vào note | Đang mở note thì dán ảnh, hoặc bấm **＋ Image** |
| Phóng to ảnh | Bấm vào ảnh |
| Chia bài thành mục | **§ New section** ở cuối bài, hoặc nút **§** trên note để bắt đầu mục từ note đó |
| Đổi thứ tự, xoá | Nút **↑ ↓ 🗑** trên note hoặc mục |
| Tìm trong mọi ghi chú | Ô **Search** ở cột trái |
| Đánh dấu bài hay xem | Bấm **☆** trên thẻ bài, xem lại ở **Favorites** |
| Xem tất cả ảnh | **Gallery** |
| Đổi màu môn | Bấm chấm tròn cạnh tên môn rồi chọn màu |
| Mở sách PDF | **Books → Choose folder**, chọn thư mục chứa sách. App chỉ đọc, không sửa hay chép sách |
| Gửi bài cho người khác đọc | Mở bài, bấm **📤 Export → Web page (.html)**. Một file duy nhất, có sẵn ảnh và công thức, mở được trên máy tính và điện thoại |
| In hoặc nộp bài | Mở bài, bấm **📤 Export → PDF**, rồi chọn **Save as PDF** |

## Phím tắt

Trên Mac dùng <kbd>⌘</kbd> thay cho <kbd>Ctrl</kbd>, trừ <kbd>Ctrl</kbd>+<kbd>M</kbd>.

| Phím | Việc |
|---|---|
| <kbd>Ctrl</kbd>+<kbd>V</kbd> | Dán ảnh thành note mới, hoặc vào note đang mở |
| <kbd>Ctrl</kbd>+<kbd>Enter</kbd> | Note mới chỉ có chữ |
| <kbd>Esc</kbd> | Xong note |
| <kbd>Ctrl</kbd>+<kbd>S</kbd> | Lưu ngay (app cũng tự lưu mỗi 20 giây khi có thay đổi) |
| <kbd>\\</kbd> | Chèn ký hiệu toán, ví dụ `\lam` → λ |
| <kbd>Ctrl</kbd>+<kbd>M</kbd> | Mở khung viết công thức |
| <kbd>Ctrl</kbd>+<kbd>\\</kbd> | Ẩn/hiện cột trái |
| `-`, `1.`, `[]`, `#` rồi dấu cách | Danh sách, đánh số, ô đánh dấu, tiêu đề |

## Ghi chú nằm ở đâu?

```
My Notes/
  src/
    harvard_stat_110/       ← một môn
      _course.yaml          ← tên môn
      lecture_1.yaml        ← file gốc của bài, app đọc file này
      lecture_1.md          ← bản để đọc trên GitHub, app tự tạo lại mỗi lần lưu
      img/                  ← ảnh
```

- Đừng sửa file `.md` cạnh file `.yaml` cùng tên: lần lưu sau sẽ ghi đè.
- **Sao lưu:** chép cả thư mục ghi chú sang nơi khác, hoặc đưa lên một repo GitHub **Private** bằng [GitHub Desktop](https://desktop.github.com).

## Gặp trục trặc

| Hiện tượng | Cách xử lý |
|---|---|
| "Please open this page in Chrome or Edge" | Mở lại link bằng Chrome hoặc Edge |
| "… is a single course" | Bạn chọn nhầm thư mục của một môn. Chọn thư mục bên ngoài nó |
| "… has no Study Notes files" | Thư mục có file khác nhưng chưa có ghi chú. Bấm **Cancel** để chọn lại, hoặc **OK** để bắt đầu ở đó |
| Không thấy ghi chú cũ | Bấm tên thư mục ở cột trái và chọn đúng thư mục |
| Mac dán không ra ảnh | Nhấn <kbd>⌘</kbd>+<kbd>Shift</kbd>+<kbd>5</kbd> → **Options** → chọn **Clipboard**, rồi chụp lại |
| App vẫn là bản cũ | Tắt hẳn app rồi mở lại. Có nút **App update available** thì bấm vào |
| AI báo lỗi | Kiểm tra key trong **⚙️**; nếu hết lượt thì đợi rồi thử lại, hoặc chọn model khác |
