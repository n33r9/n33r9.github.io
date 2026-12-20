---
title: "Tên bài viết của bạn"
category: pwn
tags:
  - ctf
  - heap
excerpt: "Một câu tóm tắt hiện trên trang Blog."
---

<!--
BÀI MẪU — file trong thư mục _drafts KHÔNG được đăng lên trang.
Muốn đăng: tạo file mới trong thư mục _posts, đặt tên dạng 2026-12-21-ten-bai-viet.md,
rồi copy nội dung này sang và sửa lại.

- category: pwn, re, network, Tips&Tricks, research, Malware Analysis... (hoặc tên mới)
- tags: không bắt buộc
- excerpt: không bắt buộc (mặc định lấy đoạn đầu tiên của bài)
-->

Đoạn mở đầu. **In đậm**, *in nghiêng*, `code ngắn`, [link](https://github.com/n33r9).

## Tiêu đề lớn

### Tiêu đề nhỏ

- Gạch đầu dòng
- Gạch đầu dòng khác

1. Danh sách đánh số
2. Bước tiếp theo

> Trích dẫn / ghi chú

Chèn ảnh (upload ảnh vào thư mục images trước):

![mô tả ảnh](/images/ten-anh.png)

Code có tô màu:

```python
from pwn import *

p = remote("chall.ctf.com", 1337)
p.sendline(b"A" * 40 + p64(0xdeadbeef))
p.interactive()
```

Công thức toán (MathJax): $$ \forall x.\ P(x) \Rightarrow Q(x) $$

| Cột 1 | Cột 2 |
|-------|-------|
| a     | b     |
