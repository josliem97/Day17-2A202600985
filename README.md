# 📚 AI Literature Review Assistant — Báo Cáo Lab 17

> **Mã sinh viên:** Phạm Đức Liêm-2A202600985  
> **Ngày:** 19/06/2026  
> **Dự án:** AI Literature Review Assistant — Hệ thống tổng quan tài liệu học thuật tự động bằng AI

---

## Bước 1 — Core Hypothesis (Giả Thuyết Sinh Tử)

Trong tất cả các giả thuyết cần chứng minh để dự án thành công, **giả thuyết mang tính "sống còn"** được xác định là:

> 💡 **"Người dùng (nhà nghiên cứu, sinh viên) tin tưởng và sẵn sàng trả tiền cho một trợ lý AI tự động phân nhóm phương pháp, phát hiện khoảng trống nghiên cứu (research gaps) và trích dẫn chính xác 100%, thay vì tự đọc và tổng hợp thủ công."**

### Lý do đây là giả thuyết cốt lõi

| Yếu tố | Phân tích |
|--------|-----------|
| **Tính cấp bách** | Nếu người dùng không tin tưởng AI đủ để từ bỏ quy trình thủ công, toàn bộ hệ thống kỹ thuật trở nên vô nghĩa |
| **Willingness-to-pay** | Sẵn sàng trả tiền = tín hiệu thị trường thực sự; không kiểm chứng trước sẽ lãng phí toàn bộ nguồn lực phát triển |
| **Rủi ro cao nhất** | Đây là rào cản hành vi (behavioral barrier), không phải rào cản kỹ thuật — khó giải quyết hơn bằng code |
| **Tính đo lường được** | Có thể kiểm chứng sớm qua form đăng ký, phỏng vấn, hoặc pre-sell trước khi viết dòng code nào |

---

## Bước 2 — Mô Hình MVP / Product Đầy Đủ (Cách truyền thống)

Nếu phát triển theo cách thông thường, team cần xây dựng một hệ thống phức tạp gồm 3 tầng:

### 🔵 Backend (Python 3.13)
- **Data Pipeline:** Kết nối API chính thức với các nguồn học thuật lớn: **Semantic Scholar, PubMed, arXiv, Google Scholar** để thu thập dữ liệu bài báo tự động.
- **AI Core:** Kiến trúc **RAG (Retrieval-Augmented Generation)** kết hợp LLM mạnh (Claude 3.5/3.7 Sonnet) để đọc hiểu, phân nhóm theo tiếp cận / phương pháp / kết quả.
- **Knowledge Graph:** Thuật toán trích xuất thực thể để vẽ bản đồ tri thức, phát hiện mâu thuẫn và khoảng trống nghiên cứu.
- **Tech stack:** FastAPI + UV, LangGraph Workflow (7 Nodes), Hybrid Retrieval (Vector + Keyword), Postgres + pgvector.

### 🟣 Frontend (Next.js 16)
- **Web Dashboard:** Giao diện trực quan cho phép người dùng gõ từ khóa và nhận kết quả.
- **Tính năng:** Hiển thị sơ đồ mạng lưới (Knowledge Graph) kết nối các bài báo; xuất file Word/PDF có trích dẫn chuẩn APA/IEEE.
- **Tech stack:** React 19 + SWR, Tailwind v4 + shadcn/ui, App Router Structure, custom matrix/graph visualizer.

### 🟢 DevOps & Hệ Thống
- **Deployment:** Coolify + Docker, GitHub Actions pipeline đẩy image lên GHCR.
- **Database:** 17 bảng quan hệ, background job state engine (7 loại trạng thái).
- **Citation Guardrail:** Hệ thống kiểm định chéo mã trích dẫn, tự động rollback khi phát hiện citation không tồn tại trong corpus.

### ⚠️ Đánh Giá Mô Hình Đầy Đủ

| Tiêu chí | Ước tính |
|----------|----------|
| **Thời gian phát triển** | 1–2 tháng |
| **Chi phí** | Cao (LLM API, Vector DB, Graph Database, server) |
| **Rủi ro** | **Rất cao** — nếu user không chấp nhận sản phẩm sau khi đã đầu tư toàn bộ nguồn lực |
| **Phù hợp khi** | Hypothesis đã được xác nhận qua prototype |

---

## Bước 3 — 3 Cách Prototype Rẻ Hơn Để Kiểm Tra Hypothesis

### 🔵 Cách 1: "Chiếc Hộp Đen Giả Lập" — Wizard of Oz Prototype
⏱️ **Thời gian:** ~1 ngày | 💰 **Chi phí:** Gần bằng 0

**Ý tưởng:** Chưa cần lập trình AI hay API. Team tự đóng vai "con AI" xử lý ngầm ở phía sau.

**Cách làm:**
1. Dựng một **Landing Page** hoặc **Google Form / Typeform** đơn giản với tiêu đề:  
   *"Nhập đề tài nghiên cứu của bạn — Nhận ngay bản tóm tắt phân nhóm, bản đồ tri thức và phát hiện khoảng trống nghiên cứu bằng AI sau 30 phút"*
2. Khi có người gửi đề tài, team dùng **Perplexity AI / Elicit / Consensus** (hoặc đọc thủ công) để tự làm bản tổng quan theo đúng định dạng cam kết.
3. Gửi kết quả về email cho người dùng như thể AI đã làm tự động.

**Mục tiêu kiểm chứng:**
- ✅ Người dùng có thực sự hào hứng gửi đề tài không?
- ✅ Họ có hài lòng với định dạng đầu ra (tóm tắt, khoảng trống nghiên cứu) không?
- ✅ Tỷ lệ phản hồi và mức độ engagement thực tế.

---

### 🟣 Cách 2: "Vibe Coding" — Bot Telegram/Discord + Free API
⏱️ **Thời gian:** ~2 ngày | 💰 **Chi phí:** Rất thấp (API miễn phí)

**Ý tưởng:** Thay thế Web Dashboard phức tạp bằng Chatbot văn bản thô sơ.

**Cách làm:**
1. Dùng **Python** + thư viện `python-telegram-bot`.
2. Kết nối **Semantic Scholar API** (miễn phí) để tìm bài báo liên quan.
3. Đẩy text vào **Google Gemini API** (gói miễn phí qua AI Studio) để tóm tắt và phân nhóm.

**Luồng chạy:**
```
User gõ: /review [tên đề tài]
    → Bot gọi Semantic Scholar API → tìm 5 bài báo liên quan nhất
    → Đẩy abstract vào Gemini → yêu cầu phân tích theo cấu trúc:
        [Hướng tiếp cận | Phương pháp | Kết quả | Khoảng trống]
    → Trả về tin nhắn Markdown có chia đề mục rõ ràng
```

**Mục tiêu kiểm chứng:**
- ✅ Người dùng có chấp nhận trải nghiệm UX dạng chat/lệnh không?
- ✅ Độ chính xác của AI khi xử lý tài liệu thô sơ đạt bao nhiêu %?
- ✅ Tốc độ phản hồi có đủ thỏa mãn không?

---

### 🟡 Cách 3: Figma Prototype + Khảo Sát Pre-sell
⏱️ **Thời gian:** ~2 ngày | 💰 **Chi phí:** Rất thấp (Figma free tier)

**Ý tưởng:** Tập trung kiểm tra tính năng trực quan hóa và **độ sẵn sàng chi trả** trước khi code bất kỳ dòng backend nào.

**Cách làm:**
1. Thiết kế bộ giao diện hoàn chỉnh bằng **Figma** với 2 tính năng mô phỏng:
   - **"Vẽ bản đồ tri thức":** Click → các bong bóng bài báo hiện ra, đường nối thể hiện quan hệ mâu thuẫn/kế thừa.
   - **"Phát hiện khoảng trống":** Click → highlight phần thị trường/lĩnh vực chưa ai nghiên cứu.
2. Mang Figma đi **phỏng vấn sâu (User Interview)** với **5–10 sinh viên đang làm luận văn hoặc nghiên cứu sinh**.
3. Cuối buổi đưa ra lời đề nghị:  
   *"Bọn mình sắp ra mắt bản Beta hạn chế cho 20 người với giá ưu đãi **199.000đ/tháng**, bạn có muốn xuống tiền đặt chỗ trước không?"*

**Mục tiêu kiểm chứng:**
- ✅ Tỷ lệ chuyển đổi (Conversion Rate) khi được xem UI thực tế.
- ✅ Độ sẵn sàng chi trả (Willingness to Pay) trước khi code backend.
- ✅ Thu thập phản hồi định tính về tính năng nào quan trọng nhất.

---

## So Sánh 3 Giải Pháp Prototype

| Tiêu chí | Cách 1: Wizard of Oz | Cách 2: Telegram Bot | Cách 3: Figma + Pre-sell |
|----------|---------------------|----------------------|--------------------------|
| **Thời gian** | ~1 ngày | ~2 ngày | ~2 ngày |
| **Chi phí** | ~0đ | ~0đ (API miễn phí) | ~0đ (Figma free) |
| **Code cần viết** | Không | Tối thiểu (~100 dòng) | Không |
| **Điều kiểm chứng** | Nhu cầu & chất lượng đầu ra | UX chat + độ chính xác AI | Willingness-to-pay & UI/UX |
| **Rủi ro** | Team bị overwhelm nếu nhiều request | API rate limit miễn phí | Người dùng không đồng ý trả tiền |

---

## Khuyến Nghị Lộ Trình Triển Khai Tinh Gọn

```
Tuần 1: Chạy song song Cách 1 + Cách 3
    ├── Cách 3 (Figma): Dùng để trình bày thuyết trình nhóm & khảo sát định tính
    └── Cách 1 (Wizard of Oz): Test trong mạng lưới bạn bè & nghiên cứu sinh nội bộ

Tuần 2: Phân tích kết quả
    ├── Nếu Conversion Rate > 20%  → Tiến hành Cách 2 (Bot) để test kỹ thuật
    └── Nếu Conversion Rate < 10%  → Pivot: thay đổi định dạng đầu ra hoặc định giá

Tuần 3+: Nếu validated → Bắt đầu xây dựng MVP thực sự
```

---

## Tổng Kết

Báo cáo này trình bày chiến lược kiểm chứng giả thuyết thị trường theo phương pháp **Lean Startup** cho dự án **AI Literature Review Assistant**:

1. **Core Hypothesis** đã được xác định rõ ràng: kiểm chứng niềm tin & willingness-to-pay trước tiên.
2. **Mô hình MVP đầy đủ** đã được thiết kế chi tiết (7-node LangGraph, 17-table DB, Next.js Dashboard) nhưng cần 1–2 tháng và chi phí cao.
3. **3 giải pháp prototype rẻ** (Wizard of Oz, Telegram Bot, Figma Pre-sell) giúp validate market fit trong **1–2 ngày với chi phí gần bằng 0** trước khi đầu tư toàn bộ nguồn lực.

> 🎯 **Nguyên tắc cốt lõi:** *Kiểm chứng trước, xây dựng sau. Đừng bao giờ build thứ mà thị trường chưa xác nhận muốn.*

---

