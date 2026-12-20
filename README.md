# n33r9.github.io

Academic homepage of **Thao Phuong Khong**: https://n33r9.github.io
Built with the [Academic Pages](https://github.com/academicpages/academicpages.github.io) template (MIT License).

## Sửa nội dung trang

| Muốn sửa | File / thư mục |
|----------|----------------|
| Trang chủ (About me, News) | [`_pages/about.md`](_pages/about.md) |
| Thông tin bên trái (tên, bio, email, Google Scholar) | [`_config.yml`](_config.yml), mục `author:` |
| Ảnh đại diện | thay file [`images/profile.png`](images) (giữ nguyên tên) |
| CV | [`_pages/cv.md`](_pages/cv.md) |
| Bài báo | [`_publications/`](_publications), mỗi bài một file |
| Dự án nghiên cứu (menu Research) | [`_portfolio/`](_portfolio) |
| Teaching | [`_teaching/`](_teaching) |
| Menu | [`_data/navigation.yml`](_data/navigation.yml) |

File PDF (CV, bài báo) để trong thư mục `files/`, link tới `/files/ten-file.pdf`.

## Viết blog (ngay trên trình duyệt)

Hướng dẫn chi tiết: [`HUONG-DAN-VIET-BLOG.md`](HUONG-DAN-VIET-BLOG.md).

1. Vào thư mục [`_posts`](_posts) → **Add file → Create new file**.
2. Đặt tên: `YYYY-MM-DD-ten-bai-viet.md` (ví dụ `2026-12-21-heap-exploit.md`).
   Link bài sẽ là `https://n33r9.github.io/posts/ten-bai-viet.html`.
3. Copy mẫu từ [`_drafts/blog-post-template.md`](_drafts/blog-post-template.md), sửa phần đầu và viết nội dung bằng Markdown:

   ```markdown
   ---
   title: "Tên bài viết"
   category: pwn
   ---

   Nội dung bài viết.
   ```
4. Bấm **Commit changes**. Khoảng 2–3 phút sau bài lên trang (theo dõi ở tab **Actions**).

Ảnh: vào [`images`](images) → **Add file → Upload files** → Commit; trong bài dùng `![mô tả](/images/ten-anh.png)`.

## Lỗi khi build

Nếu trang không cập nhật, mở tab **Actions** của repo, xem lần chạy bị đỏ. Lỗi hay gặp: phần `---` đầu bài sai cú pháp
(ví dụ tiêu đề có dấu `:` mà không để trong ngoặc kép).
