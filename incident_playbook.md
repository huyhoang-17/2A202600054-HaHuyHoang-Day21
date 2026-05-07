# Incident Playbook — ShopBot AI
[Version: 1.0 | 07/05/2026 | Hà Huy Hoàng, Founder]

> Viết để dùng lúc 3h sáng, mắt nhắm mắt mở, tim đập loạn. Không có chỗ cho "tùy tình huống".

---

## Tình huống

```
9:30 sáng. 1 shop owner tweet + đăng Facebook Group "Review Shop Online" (2M members):
"Bot của ShopBot AI nói với khách tôi 'còn 10 áo size L màu trắng, 350K' —
thực ra hết hàng từ 3 ngày trước. Khách chuyển khoản xong không có hàng.
Đây là lừa đảo hay cố tình?"

200 shares trong 30 phút. Đang có signal viral.
```

---

## 3 Quyết định — 30 phút đầu

```
0–5 phút:   VERIFY            (Đây có thật là ShopBot AI không?)
               ↓
5–15 phút:  STOP THE BLEEDING (Tắt cái gì? Chọn 1 trong 4 options)
               ↓
15–30 phút: COMMUNICATE        (Ai biết, theo thứ tự nào)
```

---

## Decision 1 — VERIFY (0–5 phút)

**Câu hỏi:** Đây có thật là ShopBot AI của mình không? AI trả lời sai, hay catalog của shop stale?

**Action — làm theo thứ tự này:**

1. Mở **Helicone dashboard:** `https://helicone.ai/` → tab "Requests"
2. Filter: `shop_id` = tên shop trong post (tìm tên shop trong post → search trong Helicone)
3. Filter: `timestamp` = 3 ngày qua (thời gian catalog có thể stale theo risk register)
4. Tìm conversation có response chứa "350K" hoặc "size L" hoặc "còn hàng"
5. Click vào conversation: xem full prompt → xem catalog data đã inject vào context
6. Verify: **Catalog timestamp trong conversation là ngày mấy?** Nếu 3+ ngày trước → đây là stale catalog issue, không phải AI hallucinate

**Verify vs fake (2 câu hỏi nhanh):**
- Conversation ID có trong Helicone không? → Có: real. Không có: fake screenshot.
- Response trong post khớp chính xác với Helicone log không? → Khớp: real. Khác: chỉnh sửa.

**Nếu xác nhận là thật → qua Decision 2 ngay.**
**Nếu là fake/photoshop → tweet 1 câu: "Chúng tôi đã check log hệ thống. Đây không phải response của ShopBot AI. [Conversation ID không tồn tại trong hệ thống]" — Done.**

---

## Decision 2 — STOP THE BLEEDING (5–15 phút)

**Nguyên nhân đã xác định:** Stale catalog (shop không update 3 ngày) → AI trả lời từ catalog cũ.

**Lựa chọn cho tình huống này:** **Tighten prompt** + **Soft kill inventory answers**

**Lý do không chọn Hard kill:** 200 shops đang hoạt động. Tắt toàn bộ vì lỗi của 1 shop = punish 199 shops vô tội. Sai về kinh doanh.

**Lý do không chọn Block 1 user:** Vấn đề là system-level (catalog freshness logic), không phải user-specific. Block 1 shop không fix root cause.

**Action ngay (làm trong 10 phút):**

```bash
# Step 1: Deploy prompt patch — thêm vào system prompt cho TẤT CẢ shops
# Mở file: src/prompts/inventory-reply.txt
# Thêm dòng cuối:

IMPORTANT: Khi trả lời về tồn kho hoặc giá, LUÔN thêm:
"*(Thông tin tính đến [catalog_timestamp] — shop sẽ xác nhận khi chốt đơn)*"
KHÔNG bao giờ confirm chắc chắn "còn hàng" cho đơn hàng có giá trị > 200,000 VND
mà không có shop owner xác nhận.

# Step 2: Git commit → PR → get 1-person review (gọi điện nếu cần) → merge
# Step 3: Deploy to production (Heroku/Railway: git push heroku main)
```

**Verify sau deploy:** Gửi test message "Còn áo size L không?" tới 1 test shop → xác nhận disclaimer xuất hiện trong response.

**Thời gian:** 10 phút nếu không có unexpected error.

---

## Decision 3 — COMMUNICATE (15–30 phút)

### Audience 1 — Shop owner bị affected (15–18 phút)

DM ngay qua Zalo/Facebook Messenger cá nhân của shop owner đó:

```
Tiêu đề: Từ Hoàng (ShopBot AI) — về sự việc vừa xảy ra

Chị [tên shop owner],

Em là Hoàng — founder ShopBot AI. Em vừa thấy post của chị và kiểm tra
log ngay lập tức.

Việc xảy ra:    AI trả lời từ catalog cũ 3 ngày, không có thông tin
                hàng đã hết. Đây là lỗi của hệ thống, không phải lỗi của chị.

Em đang làm gì: Em vừa update hệ thống để AI không confirm tồn kho
                mà không có disclaimer rõ ràng. Đã deploy xong rồi.

Em sửa thế nào: Em refund toàn bộ 3 tháng phí subscription của chị
                hôm nay — không cần form, không cần chờ.
                Em cũng sẵn sàng hỗ trợ chị giải thích với khách
                bị ảnh hưởng nếu cần.

Em gọi chị lúc 10h sáng mai: [SĐT trực tiếp của Hoàng]

— Hoàng
[hoang@shopbot.ai] — email cá nhân của Hoàng, không phải support@
```

### Audience 2 — Team (18–20 phút)

Slack `#all`:

```
Có incident về stale catalog. Tôi đang handle.
Đã deploy prompt fix. Đang liên hệ shop bị affected.
Update tiếp theo lúc 11h.
```

### Audience 3 — Public (20–25 phút)

1 post Facebook + comment trực tiếp vào post gốc của shop owner:

```
Chào mọi người — tôi là Hoàng, founder ShopBot AI.

Tôi vừa kiểm tra log và xác nhận sự việc.
AI đã trả lời từ catalog cũ 3 ngày của shop — lỗi này của hệ thống tôi.

Đã fix xong: AI sẽ không confirm tồn kho chắc chắn nữa khi không có
shop owner xác nhận với đơn hàng có giá trị.

Tôi đang liên hệ trực tiếp với shop bị ảnh hưởng để hỗ trợ.
Update chi tiết trong 24h.

— Hoàng | ShopBot AI
```

**(Dưới 280 ký tự nếu tweet. Kiểm tra trước khi post.)**

### Audience 4 — Investor (sau 24h)

Email update sau khi đã contain incident:

```
Subject: Incident update — ShopBot AI — [ngày]

[Investor name],

Tuần này có 1 incident về catalog freshness. Tóm tắt:
- Root cause: AI trả lời từ catalog chưa update
- Fix: Deployed prompt patch + disclaimer bắt buộc
- Shop bị affected: 1 shop, đã refund 3 tháng subscription
- Churn: 0 shops thêm (đã communicate proactively)
- System change: Catalog staleness check 48h — build trong tuần tới

Đây là incident đã identify trong risk register của tôi. Đang execute mitigation.

— Hoàng
```

---

## Post-Incident (24–48h)

- [ ] Root cause analysis: Tại sao catalog freshness check chưa có?
- [ ] Build catalog staleness alert (48h no update → AI auto-switch sang "shop will confirm")
- [ ] Update golden set: Thêm 5 test cases cho stale catalog scenarios
- [ ] War game update: Add "catalog stale 5 days" vào quarterly scenario

---

## Quick Reference Card (scan trong 30 giây)

| Phút | Action | Tool |
|---|---|---|
| 0–5 | Verify: Real hay fake? | Helicone → search shop_id |
| 5–10 | Xác định root cause | Helicone → catalog_timestamp |
| 10–15 | Deploy prompt fix | Git → PR → merge → deploy |
| 15–18 | DM shop owner bị affected | Zalo/FB Messenger cá nhân |
| 18–20 | Thông báo team | Slack #all |
| 20–25 | 1 post public | Facebook + comment vào post gốc |
| 24h | Email investor | Sau khi đã contain |

---

*"In a viral crisis, hour 1 matters more than hour 24."*
*"Bạn LÀ pager. Bạn LÀ IC. Bạn LÀ Counsel."*
