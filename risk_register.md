# Risk Register — ShopBot AI
[Version: 1.0 | 07/05/2026 | Hà Huy Hoàng, Founder]

---

## Burn rate reference

| Metric | Giá trị |
|---|---|
| Monthly burn | 203,000,000 VND/tháng |
| Total runway (seed) | 2,500,000,000 VND (~12.3 tháng) |
| 1 tháng runway = | 203,000,000 VND |

**Quy đổi nhanh:**
- 200M VND mất = ~1 tháng runway
- 600M VND mất = ~3 tháng runway
- 1.2B VND mất = ~6 tháng runway

---

## Risk 1 — Anthropic Rate Limit / Pricing Shock

**Type:** Vendor

**If–Then–Leading to:**
> **If** Anthropic cut rate limit Claude Haiku 5x (từ 4,000 tokens/min → 800 tokens/min) hoặc tăng giá API 5x (từ $0.001 → $0.005/conversation) vào Q3 2026 — đúng lúc ShopBot đang scale từ 200 → 500 shops,
>
> **Then** COGS/shop tăng từ 205,000 VND → ~525,000 VND/tháng; gross margin từ 70% → dưới 24%; hoặc auto-reply timeout trong peak hours 19:00–23:00 (200+ conv/giờ vượt rate limit) → shops nhận complaint từ khách vì AI "không trả lời",
>
> **Leading to** 30% shops churn ngay trong 30 ngày (60 shops × 690K VND = 41M VND MRR/tháng mất) + COGS tăng thêm 64M VND/tháng → net burn tăng 105M VND/tháng → cạn runway sớm hơn kế hoạch **~3 tháng**.

| Dimension | Score | Reasoning |
|---|---|---|
| **Likelihood** | 3/5 | Anthropic pricing stable nhưng OpenAI có precedent rate limit crisis tháng 3/2024. Haiku là model phổ biến nhất — áp lực rate limit tăng dần khi Anthropic thêm user. |
| **Impact** | 3/5 | 3 tháng runway mất (theo bảng Impact score) |
| **Score** | **9** | Watch zone — đưa vào roadmap, fix trước khi scale qua 200 shops |

**Mitigation (founder-implementable trong 1 tuần):**
1. Build `LLMProvider` abstraction layer — tất cả API calls qua 1 interface, switch Gemini Flash 2.0 (free tier 1M tokens/day) trong <2 giờ nếu Anthropic xảy ra sự cố
2. Redis caching layer cho 70% repetitive queries (top 20 products/shop) — giảm 70% API calls, COGS từ 205K → ~62K VND/shop/tháng
3. Set Anthropic budget alert $100/tháng + auto-stop deployment mới nếu COGS/conv tăng >50% so với baseline

---

## Risk 2 — AI Hallucinate Giá/Tồn Kho → Viral Facebook Group ⚠️ KILL ZONE

**Type:** Customer-facing AI

**If–Then–Leading to:**
> **If** shop owner Nguyễn Thị Mai bận 4 ngày không re-upload catalog (sale item hết hàng nhưng AI vẫn thấy "còn hàng" trong catalog cũ), AI tự động trả lời "còn hàng, 350,000 VND" cho 5–8 khách trong giờ cao điểm 21:00, sau đó khách đặt đơn nhưng shop không có hàng để giao — 1 khách tức giận đăng post "Cẩn thận shop dùng bot lừa đảo" vào Facebook Group "Review Shop Online" (2M+ members),
>
> **Then** Post đạt 300+ shares trong 48 giờ, 200+ shop owners trong group xem và liên hệ hỏi ShopBot AI "có phải bot đó không?" — panic churn: 80% shops (160/200 shops) tạm disable ShopBot trong 72 giờ để "chờ xem", 40% (80 shops) churn hoàn toàn trong 2 tuần; cộng thêm khả năng shop owner bị khách kiện về hàng đã đặt nhưng không giao (vi phạm Luật Bảo vệ Người tiêu dùng 2023) → shop owner đòi ShopBot bồi thường,
>
> **Leading to** 80 shops churn × 690K = 55M VND/month MRR mất × 6 tháng recovery + legal defense cost ~100M VND = ~430M VND = **~2.1 tháng runway** mất; đồng thời reputation damage với pipeline mới: CAC tăng 3x vì shops ngại dùng = thêm ~200M VND chi phí re-acquisition = tổng **~3–4 tháng runway** mất.

| Dimension | Score | Reasoning |
|---|---|---|
| **Likelihood** | 4/5 | 82% shops update catalog ≥1 lần/tuần (Pancake data). Mỗi lần update = window of risk 12–24h. Với 200 shops active: xác suất có ít nhất 1 shop bị stale catalog trong bất kỳ tuần nào là rất cao. Layer 0 tag "🤖 Auto-reply" giảm nhưng không eliminate risk. |
| **Impact** | 4/5 | 3–6 tháng runway mất (theo bảng Impact score) |
| **Score** | **16** | ⚠️ **KILL ZONE** — Mitigate ngay tuần này. Founder block 4–5h/tuần. |

**Mitigation (founder-implementable trong 1 tuần):**
1. **Catalog freshness check tự động:** Nếu shop không re-upload catalog trong 48h → AI tự động switch sang "Xin chờ, shop owner sẽ xác nhận ngay" cho TẤT CẢ inventory questions — không hallucinate. Deploy ngay tuần này.
2. **Stale inventory disclaimer:** Khi trả lời inventory question, AI append thêm "*(Thông tin tồn kho tính đến [timestamp] — shop sẽ xác nhận khi chốt đơn)*" — giảm expectation mismatch với khách hàng.
3. **Pre-order confirmation gate:** Với đơn hàng >500K VND, AI KHÔNG confirm automatically — bắt buộc route sang shop owner confirm trực tiếp. Trade-off: tăng manual work nhưng bảo vệ trust tuyệt đối với high-value orders.

---

## Risk 3 — Founder Single Point of Failure

**Type:** Founder-bandwidth

**If–Then–Leading to:**
> **If** Hoàng (sole engineer tại giai đoạn bootstrap, đang kiêm product + engineering + customer success) bị ốm 5 ngày vào đúng tuần Anthropic tung rate limit warning (error rate tăng từ 0% → 15% conversations) hoặc bug nghiêm trọng xuất hiện sau khi onboard 50 shops mới — không có backup engineer nào có đủ context để handle,
>
> **Then** Bug không được fix trong 72 giờ; shops affected gửi support ticket không có ai trả lời; error rate 15% = 15 trong mỗi 100 conversations bị broken → shops thấy AI "bị lỗi" mà không có update gì từ team,
>
> **Leading to** 20% shops (40/200) churn vì không được support + tự disable AI → 40 × 690K = 27.6M VND/month MRR mất; freelancer emergency cost 10–15M VND; 2–3 tuần trễ roadmap = delayed onboarding 100 shops next batch → 70M VND MRR delay = tổng ~100M VND = **~0.5 tháng runway** mất ngay + **~1 tháng runway** nếu không có backup plan.

| Dimension | Score | Reasoning |
|---|---|---|
| **Likelihood** | 3/5 | Founder có thể bị ốm, có việc gia đình đột xuất, hoặc simply burned out từ vừa code vừa làm sales vừa on-call 19:00–23:00 VN time. Đây là blindspot phổ biến nhất của solo founder. |
| **Impact** | 2/5 | 1–2 tháng runway mất (theo bảng Impact score) |
| **Score** | **6** | Watch zone — đưa vào roadmap, tạo runbook trước khi scale qua 100 shops |

**Mitigation (founder-implementable trong 1 tuần):**
1. **Runbook 1-trang:** Viết doc "Nếu Hoàng không available" — gồm: cách đọc Helicone log, cách enable soft-kill (flip 1 env var), cách DM urgent shop owners. Store ở `docs/emergency-runbook.md` trong repo. Ai cũng có thể đọc và làm theo trong 30 phút.
2. **Soft-kill fallback sẵn:** Code rule-based fallback chatbot (template responses FAQ + "Shop owner sẽ trả lời sớm") — deploy khi cần bằng 1 env var flip. Build trong tuần 2 sau launch.
3. **On-call buddy:** Identify 1 người có thể handle Level 1 support (không cần code) — hỏi "Nếu Hoàng không available 3 ngày, em làm được không?" ngay tuần này.

---

## Risk Matrix (2x2 KILL ZONE)

```
              Likelihood
          Low (1–2)    High (3–5)
        ┌─────────────┬──────────────┐
   High │   Watch     │  KILL ZONE   │
  (>3mo)│             │ Risk 2: 4×4  │
        │             │  Score = 16  │
   Imp. ├─────────────┼──────────────┤
   Low  │  Accept     │  Watch       │
  (<3mo)│             │ Risk 1: 3×3=9│
        │             │ Risk 3: 3×2=6│
        └─────────────┴──────────────┘
```

| Risk | Type | Likelihood | Impact | Score | Action |
|---|---|---|---|---|---|
| Risk 2 — AI hallucinate giá/tồn kho viral | Customer-facing | 4 | 4 | **16** | ⚠️ Mitigate tuần này |
| Risk 1 — Anthropic rate limit/pricing | Vendor | 3 | 3 | 9 | Roadmap trước 200 shops |
| Risk 3 — Founder sole engineer | Founder-bandwidth | 3 | 2 | 6 | Runbook tuần này |

**Priority action tuần này:** Risk 2 — Catalog freshness check 48h + stale disclaimer. Đây là KILL ZONE, phải xử lý trước khi onboard thêm bất kỳ shop nào.

---

*"Đo risk theo tháng runway — không theo $ hay Twitter mentions."*
