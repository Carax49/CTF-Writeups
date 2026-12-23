# Iron Monolith rock band

**Author**: carax49<br>
**Date**: 2026-12-19

## Overview

- Category: Web Exploitation
- Flag format: AJCCBC{...}

## Summary

Challenge đưa một instance **Monsta FTP 1.8.8** có anonymous FTP share bị lộ file backup mật khẩu. Dùng được credential studio để vào Master Archive, tải PDF liner notes chứa dữ liệu ẩn, decode metadata để biết phải lọc các stem index là **evil numbers** (số có số bit `1` chẵn) rồi ghép các byte ẩn thành flag.

## Solution

### Bước 1: Vào anonymous share và lấy credential studio

Truy cập `http://3.1.224.56:10070/`, đăng nhập bằng:

- Username: `anonymous`
- Password: `anonymous`

Trong anonymous share có các thư mục `elena_vance`, `julian_vane`, `marcus_reed`, `studio_ops`. Các file đáng chú ý:

- `elena_vance/backup_passwords.txt`: danh sách mật khẩu.
- `studio_ops/studio_directory.txt`: xác định `elena_vance` là **Master Archive Custodian**.
- `studio_ops/nas_migration_notice.txt`: cho biết archive thật nằm ở **Studio Master Archive** và cần đăng nhập bằng tài khoản studio.

Thử credential `elena_vance` với các mật khẩu trong `backup_passwords.txt` sẽ ra:

```text
Username: elena_vance
Password: V0ltRuptur3!2026
```

### Bước 2: Phân tích PDF liner notes

Đăng nhập bằng tài khoản trên, tải file:

```text
Parity_Breaker_Vinyl_Master_LinerNotes.pdf
```

PDF được tạo bằng ReportLab, các content stream dùng `ASCII85Decode` + `FlateDecode`. Sau khi giải nén stream sẽ thấy metadata ẩn:

```text
// SYS_CODE: 12-21-18-18-21-}-26-14-11-11-|-15-18-20-{-19
```

Decode Caesar/ASCII shift từ chuỗi này thu được thông điệp:

```text
FOLLOW THE EVIL NUM
```

Trang 2 của PDF chứa danh sách **107 stem** được đánh số từ `0` đến `106`. Mỗi stem có một byte hex ẩn trong ngoặc, ví dụ:

```text
(41) 0. Cipher Chaos
(4e) 1. Echo Overload
(37) 2. Overload Breaker
...
```

Trích toàn bộ 107 byte theo đúng thứ tự stem index:

```text
41 4e 37 4a 49 43 43 54 78 42 43 4b 7b 4c 55 64 6b 33 73 58 74 30 76 72 6f 79 4f 79 59 5f 33 78 36 76 31 74 6c 7a 53 5f 63 6e 57 30 51 72 70 33 5f 36 78 77 67 31 74 42 30 68 5f 4f 70 7a 35 34 65 72 31 47 74 53 51 79 5f 77 34 7a 7a 6a 47 7a 30 5a 56 4c 5a 72 4a 74 51 53 35 62 50 31 77 64 33 4d 68 32 44 6a 49 70 39 38 7d
```

### Bước 3: Lọc theo evil numbers

Evil number là số không âm có số bit `1` trong biểu diễn nhị phân là **chẵn**. Với các stem index từ `0` đến `106`, giữ lại byte tại các index `i` thỏa:

```python
bin(i).count("1") % 2 == 0
```

Ghép các byte này lại sẽ ra flag hoàn chỉnh.

### Script solve

```python
#!/usr/bin/env python3
import re
import zlib
import base64
import sys

PDF_PATH = "Parity_Breaker_Vinyl_Master_LinerNotes.pdf"


def extract_codes(pdf_path: str) -> bytes:
    data = open(pdf_path, "rb").read()
    codes = []

    for m in re.finditer(rb"stream\r?\n(.*?)endstream", data, re.S):
        raw = m.group(1).strip()
        try:
            dec = zlib.decompress(base64.a85decode(raw, adobe=True)).decode("latin1")
        except Exception:
            continue

        for tm in re.finditer(r"BT 1 0 0 1 [-\d.]+ [-\d.]+ Tm \((.*?)\) Tj", dec):
            text = tm.group(1).replace(r"\(", "(").replace(r"\)", ")")
            mm = re.match(r"\(([0-9a-fA-F]{2})\)\s+(\d+)\.\s+", text)
            if mm:
                idx = int(mm.group(2))
                codes.append((idx, int(mm.group(1), 16)))

    codes.sort()
    assert [i for i, _ in codes] == list(range(107))
    return bytes(b for _, b in codes)


def main():
    pdf_path = sys.argv[1] if len(sys.argv) > 1 else PDF_PATH
    stems = extract_codes(pdf_path)

    flag = "".join(
        chr(b)
        for i, b in enumerate(stems)
        if bin(i).count("1") % 2 == 0
    )
    print(flag)


if __name__ == "__main__":
    main()
```

Output:

```text
AJCCBC{d3stroy_3v1l_c0rp_w1th_p4r1ty_zjG0LrJS5Pd32jI8}
```

## Flag

```text
AJCCBC{d3stroy_3v1l_c0rp_w1th_p4r1ty_zjG0LrJS5Pd32jI8}
```
