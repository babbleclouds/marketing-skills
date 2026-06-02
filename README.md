# Babble Clouds Marketing Skills

Bộ **AI agent skills** cho marketing, được tinh chỉnh và tối ưu cho clients trong các ngành **Dược phẩm (Pharma)**, **Healthcare**, **Supplements / Thực phẩm bảo vệ sức khỏe (TPBS)**, và **Baby Care** tại thị trường Việt Nam.

Skills hoạt động với mọi AI coding agent hỗ trợ [Agent Skills spec](https://agentskills.io) — Claude Code, OpenAI Codex, Cursor, Windsurf, v.v. — giúp agent áp dụng đúng framework cho từng tác vụ marketing: conversion optimization, copywriting, SEO, analytics, paid ads, và growth.

> **Credit & License**
> Dự án này được **fork** từ [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) của [Corey Haines](https://corey.co). Toàn bộ skill foundation, kiến trúc, và framework gốc thuộc về Corey Haines. Babble Clouds adapt và bản địa hóa cho thị trường Việt Nam, giữ nguyên giấy phép **[MIT](LICENSE)**.

---

## Tổng quan

Skills là các file markdown cung cấp cho AI agent kiến thức chuyên môn và workflow cho từng tác vụ cụ thể. Khi thêm vào project, agent của bạn nhận diện được khi nào bạn đang làm một tác vụ marketing và áp dụng đúng framework, best practices.

Phiên bản Babble Clouds bổ sung:

- **Bản địa hóa Việt Nam**: tone, ví dụ, và quy chuẩn phù hợp người dùng Việt.
- **Tối ưu theo ngành**: lưu ý compliance và đặc thù của Dược, Healthcare, Supplements/TPBS, Baby Care.
- **Multi-client workflow**: một codebase phục vụ nhiều client, mỗi client có context riêng (xem [Architecture](#architecture)).

> Danh sách skills đã adapt cụ thể sẽ được cập nhật trong mục [Available Skills](#available-skills) sau khi hoàn tất bản địa hóa.

---

## Architecture

Babble Clouds dùng mô hình **multi-client, client-only context** — codebase và skills dùng chung, nhưng context marketing thì tách riêng cho từng client.

```
.agents/
├── active-client.txt                          # Tên client đang active (1 dòng duy nhất)
├── clients/
│   ├── <client-a>/
│   │   └── product-marketing.md               # Context riêng của client A
│   ├── <client-b>/
│   │   └── product-marketing.md               # Context riêng của client B
│   └── <active-client>/
│       └── product-marketing.md               # Skills đọc file này đầu tiên
└── skills/                                     # Skills dùng chung cho mọi client
```

**Nguyên tắc:**

- Mọi skill kiểm tra `product-marketing` context **trước tiên** để hiểu sản phẩm, audience, và positioning của client đang active.
- Đường dẫn context resolve theo client đang active: `.agents/clients/<active-client>/product-marketing.md`.
- `<active-client>` được xác định bởi nội dung file `.agents/active-client.txt`.
- Skills là **shared** — không nhân bản theo client. Chỉ có context là client-specific.

### Quan hệ giữa các skills

`product-marketing` là nền tảng — mọi skill khác đọc nó trước khi làm bất cứ việc gì.

```
                    ┌─────────────────────────────────────────┐
                    │   .agents/clients/<active-client>/       │
                    │           product-marketing.md           │
                    │       (mọi skill đọc file này trước)     │
                    └───────────────────┬─────────────────────┘
                                        │
        ┌──────────┬──────────┬─────────┼─────────┬──────────┬──────────┐
        ▼          ▼          ▼         ▼         ▼          ▼          ▼
      SEO &      CRO      Content &   Paid &    Growth &   Sales &   Strategy
     Content              Copy      Measurement Retention    GTM
```

Xem mục **Related Skills** trong từng skill để biết dependency map đầy đủ.

---

## Multi-client workflow

Team chuyển đổi client đang active bằng cách edit **một file duy nhất**:

```bash
# Xem client đang active
cat .agents/active-client.txt

# Chuyển sang client khác (ví dụ: pharma-client-x)
echo "pharma-client-x" > .agents/active-client.txt
```

Sau khi đổi, mọi skill tự động đọc context từ `.agents/clients/pharma-client-x/product-marketing.md`.

**Thêm client mới:**

```bash
mkdir -p .agents/clients/<client-moi>
# Tạo context file cho client, dùng skill product-marketing để khởi tạo
# Sau đó set active:
echo "<client-moi>" > .agents/active-client.txt
```

Workflow này đảm bảo:

- Không lẫn context giữa các client (tránh nhầm thông tin sản phẩm Dược sang Baby Care).
- Một thay đổi nhỏ (`active-client.txt`) là đủ để toàn bộ team và agent chuyển ngữ cảnh.
- Skills dùng chung được cải tiến một lần, áp dụng cho mọi client.

---

## Cài đặt

### Cách 1: Clone và copy

```bash
git clone https://github.com/coreyhaines31/marketingskills.git
cp -r marketingskills/skills/* .agents/skills/
```

### Cách 2: CLI install

Dùng [npx skills](https://github.com/vercel-labs/skills):

```bash
# Cài tất cả skills
npx skills add coreyhaines31/marketingskills

# Cài skill cụ thể
npx skills add coreyhaines31/marketingskills --skill cro copywriting

# Liệt kê skills
npx skills add coreyhaines31/marketingskills --list
```

Lệnh này tự cài vào `.agents/skills/` (và symlink vào `.claude/skills/` cho Claude Code).

### Cách 3: Claude Code Plugin

```bash
/plugin marketplace add coreyhaines31/marketingskills
/plugin install marketing-skills
```

### Khởi tạo multi-client context

Sau khi cài skills, thiết lập cấu trúc client:

```bash
mkdir -p .agents/clients
echo "<client-dau-tien>" > .agents/active-client.txt
mkdir -p .agents/clients/<client-dau-tien>
# Dùng skill product-marketing để tạo product-marketing.md cho client
```

---

## Available Skills

> **Đang cập nhật.** Skills đang được adapt và bản địa hóa cho các ngành Dược, Healthcare, Supplements/TPBS, Baby Care. Danh sách chi tiết sẽ được liệt kê tại đây sau khi hoàn tất.

Trong thời gian chờ, tham khảo danh sách skills gốc (chưa bản địa hóa) tại [README.original.md](README.original.md).

---

## Đóng góp

Tìm được cách cải thiện một skill? Muốn thêm skill mới cho ngành Việt Nam? PRs và issues đều được hoan nghênh.

Xem [CONTRIBUTING.md](CONTRIBUTING.md) để biết hướng dẫn thêm hoặc cải tiến skills.

Khi adapt skill cho client, **không sửa skill foundation** một cách phá vỡ tính tương thích cross-agent — ưu tiên bổ sung lưu ý ngành vào context client hoặc tạo override cục bộ.

---

## License

[MIT](LICENSE) — dùng tự do.

- Foundation © 2025 Corey Haines ([coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills))
- Vietnamese adaptation © 2026 Babble Clouds
