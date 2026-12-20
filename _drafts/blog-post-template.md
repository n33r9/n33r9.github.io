---
# ============================================================
# TEMPLATE BÀI BLOG
# Copy file này vào thư mục _posts và đổi tên theo dạng:
#   YYYY-MM-DD-ten-bai-viet.md   (ví dụ: 2027-01-15-csaw-2026-pwn-heap.md)
# Dòng bắt đầu bằng # trong phần này là ghi chú, có thể xoá.
# Hướng dẫn đầy đủ: HUONG-DAN-VIET-BLOG.md ở thư mục gốc của repo.
# ============================================================

title: "[CTF Name 2027 Writeup][pwn] Challenge Name"
# Tiêu đề có dấu : hoặc dấu # thì bắt buộc để trong ngoặc kép.

category: pwn
# Chọn một: pwn, re, network, research, Tips&Tricks, Malware Analysis
# Có thể dùng tên mới, nút lọc trên trang Blog sẽ tự thêm.

tags:
  - ctf
  - heap
# Không bắt buộc. Xoá cả khối tags nếu không dùng.

excerpt: "One or two sentences shown on the blog card."
# Câu tóm tắt hiện trên thẻ bài ở trang Blog. Nên viết 1 đến 2 câu trọn vẹn.

header:
  teaser: /images/posts/ten-bai-viet/cover.png
# Ảnh bìa của thẻ bài. Xoá khối header nếu không có ảnh bìa.
---

## Overview

Short introduction: what the challenge is about and what you will learn from this write-up.

| | |
|---|---|
| **Category** | pwn |
| **Points** | 500 |
| **Files** | `chall`, `libc.so.6` |
| **Remote** | `nc chall.example.com 1337` |

## Analysis

First, check the binary protections:

```bash
checksec --file=./chall
```

![checksec output](/images/posts/ten-bai-viet/checksec.png)

Explain the bug you found. Use `inline code` for function names such as `read()` or addresses such as `0x401136`.

> Note or tip for the reader.

## Exploitation

1. Step one of the exploit.
2. Step two.
3. Step three.

{% raw %}
```python
from pwn import *

elf = context.binary = ELF("./chall")
p = remote("chall.example.com", 1337)

payload = b"A" * 40 + p64(elf.sym.win)
p.sendline(payload)
p.interactive()
```
{% endraw %}

## Flag

```
flag{replace_me}
```

## References

- [Link title](https://example.com)
