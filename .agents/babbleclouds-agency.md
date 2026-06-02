# Babble Clouds — Agency Context

File này định nghĩa context cấp **agency** (Babble Clouds), áp dụng cho **mọi client**. Mỗi skill đọc file này để hiểu cách Babble Clouds làm việc, sau đó đọc context riêng của client active tại `.agents/clients/<active-client>/`.

> Resolve active client từ `.agents/active-client.txt`.

---

## Agency context

> **[FILL ME]** — Nghia điền sau.

- **Định vị (positioning):** [FILL ME] — Babble Clouds là agency gì, làm gì cho ai.
- **Ngành chuyên môn (industry focus):** [FILL ME] — VD: Dược (Pharma), Healthcare, Supplements/TPBS, Baby Care.
- **Thị trường (market):** [FILL ME] — VD: Việt Nam, phân khúc, kênh chính.
- **Năng lực cốt lõi (core capabilities):** [FILL ME] — VD: performance marketing, content, CRO, brand.
- **Điểm khác biệt của agency (agency USP):** [FILL ME].

---

## Output conventions

Cách **mọi skill** format output khi làm việc cho Babble Clouds:

- **Ngôn ngữ:** Tiếng Việt cho nội dung; giữ nguyên technical terms tiếng Anh (CRO, ICP, A/B test, hook…). Xem `.agents/glossary.md`.
- **Heading:** Dùng `##` cho section chính, `###` cho subsection. Heading ngắn gọn, mô tả rõ nội dung.
- **Length:** Ưu tiên súc tích — đoạn văn 2–4 câu. Hy sinh ngữ pháp đẹp để đổi lấy sự cô đọng khi cần.
- **Tone:** Trực tiếp, hướng dẫn được hành động (actionable), không lan man.
- **Định dạng:** Bold (`**text**`) cho key term; bảng cho dữ liệu so sánh; bullet/numbered list khi liệt kê; code block cho template/ví dụ.
- **Deliverable header:** Mỗi deliverable ghi rõ ở đầu: client (active), loại output, ngày, người phụ trách (nếu có).
- **Compliance check:** Trước khi xuất nội dung cho client ngành Dược/TPBS, đối chiếu `.agents/clients/<active-client>/compliance.md`.
- **Câu hỏi tồn đọng:** Liệt kê ở cuối output nếu còn điểm chưa rõ.

---

## Brand identity

Tone của **Babble Clouds khi nói về chính mình** (không phải tone của client):

- **Tính cách (personality):** [FILL ME] — VD: chuyên nghiệp, gần gũi, đáng tin, thực chiến.
- **Giọng điệu (voice):** [FILL ME] — VD: rõ ràng, tự tin nhưng không phóng đại.
- **Từ ngữ ưu tiên:** [FILL ME].
- **Từ ngữ tránh:** [FILL ME] — VD: tránh tuyên bố tuyệt đối, tránh thuật ngữ y khoa gây hiểu lầm.
- **Nguyên tắc:** Babble Clouds nói về giá trị mang lại cho client, không tự phóng đại; mọi tuyên bố có proof point.

---

## Deliverable patterns

Các loại output team Babble Clouds thường gửi client (mỗi loại có format chuẩn riêng — bổ sung dần):

| Deliverable | Mô tả ngắn | Skill liên quan |
|-------------|-----------|-----------------|
| Marketing plan | Kế hoạch marketing tổng thể (AARRR) cho client | `marketing-plan` |
| Landing page copy | Copy trang đích theo positioning client | `copywriting`, `cro` |
| Ad creative set | Bộ headline/primary text/description cho paid ads | `ad-creative`, `ads` |
| Email sequence | Chuỗi email lifecycle / nurture | `emails` |
| SEO audit | Báo cáo audit + đề xuất kỹ thuật/on-page | `seo-audit` |
| Content brief | Brief nội dung cho writer/designer | `content-strategy`, `copywriting` |
| Customer research | Tổng hợp voice-of-customer, ICP, persona | `customer-research`, `product-marketing` |
| Compliance review | Rà soát nội dung theo quy định ngành (Dược/TPBS) | (đối chiếu `compliance.md`) |

> **[FILL ME]** — Nghia bổ sung deliverable đặc thù của Babble Clouds và chuẩn format cho từng loại.
