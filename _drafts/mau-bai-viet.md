---
title: "Tên bài viết của bạn"
category: pwn
cover: /assets/img/ten-anh-bia.png
---

<!--
BÀI MẪU — file trong thư mục _drafts KHÔNG được đăng lên trang.
Muốn đăng: copy nội dung này sang file mới trong thư mục _posts,
đặt tên dạng 2026-12-21-ten-bai-viet.md

- category: pwn, re, network, Tips&Tricks, research, Malware Analysis... (hoặc tên mới)
- cover: ảnh bìa hiện trên danh sách bài (không bắt buộc, xoá dòng đó nếu không cần)
- summary: "..." đoạn tóm tắt (không bắt buộc, mặc định lấy đầu bài)
- featured: true  → đưa bài lên ô FEATURED POST ở trang chủ
-->

Đoạn mở đầu. **In đậm**, *in nghiêng*, `code ngắn`, [link](https://github.com/n33r9).

## Tiêu đề lớn

### Tiêu đề nhỏ

- Gạch đầu dòng
- Gạch đầu dòng khác

1. Danh sách đánh số
2. Bước tiếp theo

> Trích dẫn / ghi chú

Chèn ảnh (upload ảnh vào thư mục assets/img trước):

![mô tả ảnh](/assets/img/ten-anh.png)

Code có tô màu:

```python
from pwn import *

p = remote("chall.ctf.com", 1337)
p.sendline(b"A" * 40 + p64(0xdeadbeef))
p.interactive()
```

```bash
checksec --file=./vuln
```

| Cột 1 | Cột 2 |
|-------|-------|
| a     | b     |
