# n33r9.github.io

Blog **InfoSec Intern**: https://n33r9.github.io

## Viết bài mới (ngay trên trình duyệt)

1. Vào thư mục [`_posts`](_posts) → **Add file → Create new file**.
2. Đặt tên: `YYYY-MM-DD-ten-bai-viet.md` (ví dụ `2026-12-21-heap-exploit.md`).
   Phần `ten-bai-viet` sẽ thành link: `https://n33r9.github.io/posts/ten-bai-viet.html`.
3. Copy mẫu từ [`_drafts/mau-bai-viet.md`](_drafts/mau-bai-viet.md), sửa phần đầu và viết nội dung bằng Markdown:

   ```markdown
   ---
   title: "Tên bài viết"
   category: pwn
   ---

   Nội dung...
   ```
4. Bấm **Commit changes**. Khoảng 1 phút sau bài lên trang; trang chủ và trang Blog tự cập nhật.

### Ảnh

Vào [`assets/img`](assets/img) → **Add file → Upload files** → kéo ảnh vào → Commit.
Trong bài dùng: `![mô tả](/assets/img/ten-anh.png)`.

### Tuỳ chọn ở phần đầu bài

| Dòng | Ý nghĩa |
|------|---------|
| `title:` | Tiêu đề (bắt buộc) |
| `category:` | Chuyên mục, hiện ở nút lọc trang Blog |
| `cover:` | Ảnh bìa trên danh sách bài |
| `summary:` | Đoạn tóm tắt (mặc định lấy đầu bài) |
| `featured: true` | Đưa lên ô FEATURED POST ở trang chủ |

### Sửa / xoá bài

Mở file trong `_posts` → biểu tượng bút chì để sửa, hoặc menu `...` → **Delete file**.

### Lỗi khi build

Nếu bài không lên trang, xem tab **Actions** của repo: lỗi thường do phần `---` đầu bài sai cú pháp
(ví dụ tiêu đề có dấu `:` mà không để trong ngoặc kép).
