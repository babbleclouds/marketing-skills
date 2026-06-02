# Client Context — Babble Clouds

Folder này chứa **context riêng của từng client** (product marketing, brand voice, compliance). Mỗi client một folder con.

> ⚠️ **Bảo mật:** Mọi folder client (trừ `_template/`) đều bị **gitignore** — chứa thông tin nhạy cảm của client, **không bao giờ** được commit lên repo public. Chỉ `_template/`, `README.md` này, và `.gitkeep` được track.

---

## Cấu trúc

```
.agents/clients/
├── README.md          # File này (tracked)
├── .gitkeep           # Giữ folder tồn tại khi push (tracked)
├── _template/         # Template gốc (tracked) — clone để tạo client mới
│   ├── product-marketing.md
│   ├── brand-voice.md
│   └── compliance.md
└── <ten-client>/      # Mỗi client (GITIGNORED — chỉ tồn tại trên máy team)
    ├── product-marketing.md
    ├── brand-voice.md
    └── compliance.md
```

## Onboard client mới

1. Copy folder template, đổi tên thành tên client (kebab-case):

   ```bash
   cp -r .agents/clients/_template .agents/clients/<ten-client>
   ```

2. Điền data vào 3 file trong folder vừa tạo (thay mọi `[FILL ME]`).

3. **Nguồn data client gốc:** Google Drive nội bộ Babble Clouds — [GOOGLE_DRIVE_URL]
   *(Nghia sẽ điền URL thật sau.)*

4. Set client active (xem dưới).

## Chuyển active client

Toàn bộ skill đọc context theo client đang active. Đổi active client bằng cách ghi tên client vào `.agents/active-client.txt`:

```bash
# Xem client đang active
cat .agents/active-client.txt

# Chuyển active client
echo "<ten-client>" > .agents/active-client.txt
```

Sau khi đổi, skills tự đọc context từ `.agents/clients/<ten-client>/product-marketing.md`.

> `active-client.txt` cũng **gitignored** — mỗi máy team tự set, không commit (tránh xung đột khi nhiều người làm khác client).

---

## Lưu ý

- **Không** đặt secret/credential trong các file context — chỉ context marketing.
- Folder `_template/` là nguồn chuẩn: cập nhật template ở đây sẽ áp dụng cho client tạo mới sau đó.
- Tên folder client = giá trị ghi trong `active-client.txt` (phải khớp chính xác).
