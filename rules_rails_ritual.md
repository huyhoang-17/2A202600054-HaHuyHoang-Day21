# AI Safety Rules, Rails & Ritual — ShopBot AI
[Last updated: 07/05/2026 by Hà Huy Hoàng, Founder]

---

## Rủi ro lớn nhất được address

**Engineer/founder paste conversation data thật của shop owners (chat log khách hàng, catalog giá/tồn kho) vào public LLM (ChatGPT.com, Claude.ai free tier) để debug production issue → vi phạm Nghị định 13/2023/NĐ-CP về bảo vệ dữ liệu cá nhân → mất trust với shop owners → churn.**

Lý do chọn risk này: ShopBot AI cam kết với shop owners rằng "dữ liệu shop và khách hàng KHÔNG rời khỏi hệ thống". Nếu engineer vô tình paste vào public LLM để debug một lần — và shop owner phát hiện — toàn bộ lời hứa đó sụp đổ. Đây là risk giết trust, không phải kill startup ngay, nhưng sẽ kill chậm.

---

## R1 — RULES

### ❌ KHÔNG được làm

- Paste chat log khách hàng (tên, SĐT, địa chỉ giao hàng, nội dung hỏi mua) vào ChatGPT.com, Claude.ai (free), Gemini.com, hoặc bất kỳ public LLM nào
- Paste catalog của shop owners (giá, tồn kho, SKU) vào public LLM để test prompt
- Paste Anthropic API key, VNPay/MoMo credentials, database connection string vào bất kỳ đâu ngoài file `.env` (đã git-ignore)
- Deploy prompt update mới lên production mà chưa có 2-person review
- Share link Notion page hoặc Airtable base chứa shop/customer data với bất kỳ người ngoài team

### ✅ Được làm (alternatives có sẵn)

- Dùng **Anthropic API key riêng của team** (đã có trong `.env`, data NOT used for training theo Enterprise policy)
  → Setup: `docs/api-setup.md` trong repo
- Dùng **mock catalog** khi test prompt — folder `tests/fixtures/` đã có fake_catalog.json với data giả
  → Nếu cần test case phức tạp hơn: tạo thêm mock trong cùng folder đó
- Cần debug edge case với real conversation: Slack DM Hoàng trực tiếp → Hoàng review và delete data sau 24h, không paste vào đâu

### ⚠️ Hậu quả vi phạm

- **Lần 1:** Hoàng talk 1-1, ghi vào Notion incident log với ngày tháng
- **Lần 2:** Let go

### 📞 Câu hỏi?

- Slack `#ai-safety` hoặc DM trực tiếp cho Hoàng — phản hồi trong 24h

---

## R2 — RAILS

> *Don't trust humans to remember rules. Build cheap rails.*

Stack tự động — **tổng $0–50/tháng**, setup trong 1 ngày, không cần thuê compliance officer.

| Tool | Mục đích | Cost | Priority |
|---|---|---|---|
| `git-secrets` OSS (AWS Labs) | Chặn API keys, credentials, PII patterns bị commit vào git | $0 | Week 1 |
| Helicone free tier | Log 100% Anthropic API calls: timestamp, user\_id, full prompt/response | $0 | Week 1 |
| GitHub branch protection | Require 1 reviewer trước mọi merge vào `main` — không bypass | $0 | Active ngay |
| Anthropic API budget alert | Alert khi spend > $100/tháng — early warning rate limit/pricing | $0 | Week 1 |
| Notion access log | Team member log AI tool sử dụng bên ngoài IDE (tool + purpose) | $0 | Week 2 |

**Tổng: $0–50/tháng.** Không cần Symantec DLP, Zscaler, hay enterprise tool gì cả.

### Vì sao RAILS quan trọng nhất khi crisis

Khi shop owner báo "AI nói sai giá với khách của tôi ngày hôm qua":

- **Verify trong 5 phút:** Mở Helicone → filter `shop_id` → xem exact conversation + timestamp
- **Xác định nguyên nhân:** Catalog stale hay model hallucinate? (So sánh conversation với catalog snapshot)
- **Fix và deploy:** Revert prompt qua Git → merge sau 2-person review → deploy trong 10 phút

Không có Helicone log = không verify được trong crisis = mất 30 phút "tìm log" thay vì "fix problem".

---

## R3 — RITUAL

### Ritual 1 — Friday 30' Risk Review (mỗi tuần)

- **Ai:** Hoàng (founder) + engineer (tech lead)
- **Khi:** Thứ 6, 17:00–17:30
- **Checklist cụ thể (không generic):**
  - Mở Helicone dashboard: Tuần này có conversation nào AI reply sai giá hoặc tồn kho không?
  - Mở support inbox: Shop nào gửi complaint về AI error?
  - Mở Anthropic dashboard: Spend trong tuần này so với budget alert $100/tháng?
  - Mở git log: Có prompt change nào merged nhưng chưa chạy golden set test?
- **Output:** 3-dòng note vào Notion `weekly-risk-log.md` — risk gì, action gì, ai làm

### Ritual 2 — Customer Friday (mỗi tuần)

- **Ai:** Hoàng gọi trực tiếp 1 shop owner/tuần
- **Khi:** Thứ 6, 11:00–11:20 (20 phút)
- **Câu hỏi cụ thể Hoàng hỏi:**
  > *"Tuần này AI có lần nào trả lời sai tồn kho hoặc giá cho khách của shop không? Nếu có, khách hỏi về sản phẩm nào?"*
  > *"Shop có cập nhật catalog tuần này không? AI có tự update đúng chưa?"*
  > *"Có lần nào AI nhận ra mình không chắc và chuyển cho bạn trả lời không? Bạn thấy trigger đó hợp lý không?"*
- **Output:** Ghi 3 dòng vào Notion `customer-friday-log.md` (ngày, shop, insight chính)

### Ritual 3 — Pre-launch Prompt Review (mỗi prompt update)

- **Ai:** 2 người (Hoàng + engineer viết prompt)
- **Thời gian:** 30 phút
- **Checklist:**
  - Test 20 conversations từ golden set (15 correct cases + 5 edge cases từ pilot)
  - Precision so với tuần trước: nếu giảm >5% → hold, không deploy, investigate
  - Test với mock catalog stale 3 ngày: AI có hallucinate "còn hàng" khi catalog chưa update không?
  - Verify Layer 0 tag "🤖 Auto-reply — Shop owner sẽ xác nhận đơn hàng" vẫn hiển thị đúng trên Zalo và Facebook

---

**Self-check trước khi submit:**
- [x] Tổng RAILS cost: $0/tháng — dưới $500
- [x] RITUAL implement được trong tuần đầu tiên — không cần hire thêm người
- [x] Founder (Hoàng) tự viết, tự implement — không cần Legal team

---

*"Rules là giấy. Rails là code. Ritual là behavior — thay đổi văn hóa."*
