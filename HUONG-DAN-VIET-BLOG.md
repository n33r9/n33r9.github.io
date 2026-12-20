# Hướng dẫn viết và đăng bài blog lên n33r9.github.io

Trang blog: https://n33r9.github.io/blog/
Repo: https://github.com/n33r9/n33r9.github.io
Template bài viết: [`_drafts/blog-post-template.md`](_drafts/blog-post-template.md)

## 1. Chuẩn bị ảnh (nếu có)

Mỗi bài nên có một thư mục ảnh riêng để dễ quản lý:

```
images/posts/ten-bai-viet/cover.png
images/posts/ten-bai-viet/checksec.png
```

Cách upload trên web:

1. Mở https://github.com/n33r9/n33r9.github.io/tree/main/images
2. Bấm **Add file → Upload files**.
3. Kéo ảnh vào. Để tạo thư mục mới, kéo cả thư mục `posts/ten-bai-viet` từ máy vào, GitHub giữ nguyên cấu trúc thư mục.
4. Bấm **Commit changes**.

Lưu ý:

- Tên file ảnh viết thường, không dấu, không khoảng trắng. Ví dụ `heap-layout.png`, không dùng `Ảnh 1.PNG`.
- GitHub phân biệt chữ hoa và chữ thường: `Cover.png` khác `cover.png`.
- Ảnh nên dưới 1 MB. Ảnh chụp màn hình nên lưu dạng `.png`, ảnh chụp thường lưu dạng `.jpg`.

Trong bài, chèn ảnh bằng:

```markdown
![mô tả ngắn](/images/posts/ten-bai-viet/checksec.png)
```

## 2. Tạo bài viết

1. Mở https://github.com/n33r9/n33r9.github.io/tree/main/_posts
2. Bấm **Add file → Create new file**.
3. Đặt tên file theo dạng `YYYY-MM-DD-ten-bai-viet.md`, ví dụ `2027-01-15-csaw-2026-pwn-heap.md`.
   - Ngày trong tên file là ngày đăng hiển thị trên trang.
   - Phần `ten-bai-viet` thành đường link: `https://n33r9.github.io/posts/ten-bai-viet.html`.
   - Chỉ dùng chữ thường, số và dấu gạch ngang.
4. Mở [`_drafts/blog-post-template.md`](_drafts/blog-post-template.md), bấm nút **Copy raw file**, dán vào ô nội dung.
5. Sửa phần giữa hai dòng `---` ở đầu file: `title`, `category`, `excerpt`, ảnh bìa.
6. Viết nội dung bằng Markdown bên dưới.
7. Bấm **Commit changes**, rồi **Commit changes** lần nữa trong hộp thoại.

## 3. Kiểm tra bài đã lên chưa

1. Mở tab **Actions**: https://github.com/n33r9/n33r9.github.io/actions
2. Lần chạy mới nhất có dấu vàng là đang build, dấu xanh là xong, dấu đỏ là lỗi.
3. Khi có dấu xanh (thường sau 1 đến 2 phút), mở https://n33r9.github.io/blog/ và nhấn **Ctrl + F5** để tải lại.

## 4. Sửa hoặc xoá bài

- **Sửa:** mở file trong `_posts`, bấm biểu tượng bút chì, sửa xong bấm **Commit changes**.
- **Xoá:** mở file, bấm nút ba chấm ở góc phải, chọn **Delete file**, rồi **Commit changes**.
- **Lưu nháp chưa đăng:** để file trong thư mục `_drafts` thay vì `_posts`. File trong `_drafts` không hiện trên trang.

## 5. Viết bằng máy tính (không bắt buộc)

Nếu thích viết bằng VS Code hoặc Typora rồi đẩy lên bằng git:

```bash
git clone https://github.com/n33r9/n33r9.github.io.git
cd n33r9.github.io
# tạo _posts/2027-01-15-ten-bai-viet.md và chép ảnh vào images/posts/ten-bai-viet/
git add _posts images
git commit -m "Add post: ten bai viet"
git push
```

Lần sau chỉ cần `git pull` trước khi viết bài mới.

## 6. Cú pháp Markdown hay dùng

| Muốn có | Viết |
|---------|------|
| Tiêu đề mục | `## Tiêu đề` |
| Tiêu đề mục con | `### Tiêu đề con` |
| In đậm | `**chữ**` |
| In nghiêng | `*chữ*` |
| Code ngắn | `` `code` `` |
| Link | `[chữ hiển thị](https://example.com)` |
| Ảnh | `![mô tả](/images/posts/ten-bai/anh.png)` |
| Gạch đầu dòng | `- nội dung` |
| Danh sách số | `1. nội dung` |
| Ghi chú | `> nội dung` |
| Công thức toán | `$$ x^2 + y^2 $$` |

Khối code có tô màu: mở bằng ba dấu backtick kèm tên ngôn ngữ (`python`, `bash`, `c`, `asm`), đóng bằng ba dấu backtick.

## 7. Lỗi thường gặp

| Hiện tượng | Cách sửa |
|------------|----------|
| Actions báo đỏ, bài không lên | Phần `---` đầu bài sai cú pháp. Kiểm tra tiêu đề có dấu `:` thì phải để trong ngoặc kép, ví dụ `title: "Lab 1: Buffer Overflow"`. Thụt lề trong khối `header:` phải là 2 dấu cách. |
| Code có `{{` hoặc `{%` bị mất hoặc build lỗi | Bọc khối code đó giữa `{% raw %}` và `{% endraw %}`, như trong template. |
| Ảnh không hiện | Sai đường dẫn hoặc sai chữ hoa, chữ thường. Đường dẫn phải bắt đầu bằng `/images/`. |
| Bài không có trên trang Blog | Tên file sai dạng `YYYY-MM-DD-ten.md`, hoặc file đang nằm trong `_drafts`. |
| Trang chưa đổi dù Actions đã xanh | Trình duyệt còn giữ bản cũ, nhấn **Ctrl + F5**. |
