---
project: Retail RM CRM
slug: retail-rm-crm
phase: 04-solution-proposal
artifact: 04-solution-proposal.md
version: 1.3
status: approved
date: 2026-12-21
doc_language: vi
output_format: md
pipeline_mode: enterprise
drive_folder_id: 1-HBTnEv5UjUlJG8G4h63-vResTl9U3zZ
recommended_option: "Phương án B — Custom Mobile App 0đ (Flutter + Supabase RLS + Mock Adapter API)"
ssot_refs:
  - 01-intake.md (v2.7, approved)
  - 01c-glossary.md (v1.4, approved — 30 terms / 90 banned)
  - 01c-regulations.md (v1.4, approved — 13/13 Active Verified)
  - 02-research-report.md (v1.1, approved — Q-01:A, Q-02:A, Q-03:A)
  - 03-problem-definition.md (v1.2, approved — PP-01..06, ASM-01..05, SC-01..07)
  - ivb-cobalt-diagram-theme.md (IVB Cobalt Liquid Glass)
---

# Đề xuất Giải pháp (Solution Proposal): Retail RM CRM

- **Dự án:** Retail RM CRM (`retail-rm-crm`) | **Chế độ:** Mode 2 — Enterprise / Banking (BABOK v3)
- **Đơn vị mô phỏng:** Khối Khách hàng Cá nhân (Retail Banking — Ngân hàng TNHH Indovina / IVB) | **Ngân sách:** 0đ (Dự án cá nhân học tập)
- **Cơ sở SSOT tham chiếu:** `01-intake.md` v2.7, `01c-glossary.md` v1.4 (30 thuật ngữ chuẩn / 90 từ cấm), `01c-regulations.md` v1.4 (13/13 quy định Active `[Verified]`), `02-research-report.md` v1.1 (`Q-01: A`, `Q-02: A`, `Q-03: A`) và `03-problem-definition.md` v1.2 (`PP-01`–`PP-06`, `ASM-01`–`ASM-05`, `SC-01`–`SC-07`)
- **Ngày lập:** 2026-12-20 *(Cập nhật đồng bộ v1.3 ngày 2026-12-21)* | **Trạng thái:** `[APPROVED]` *(Phê duyệt tại Gate 1B ngày 2026-12-20)*

## Tóm tắt Điều hành (Executive Summary)

Qua pha Định nghĩa Vấn đề (`03-problem-definition.md`), nguyên nhân gốc của 6 điểm đau `PP-01`–`PP-06` được xác định là sự thiếu vắng một kiến trúc Mobile CRM tinh gọn theo **Hành trình khách hàng 3 giai đoạn** (`Lead` → `CIF` → Khoản vay IVB) tích hợp sẵn lớp giả lập chuẩn Adapter API, động cơ cảnh báo tự động `08:00` và cơ chế bảo mật *Privacy-by-Design*. Tài liệu này đánh giá khách quan 4 phương án giải pháp (Quick Win bán thủ công, Custom Mobile App 0đ, Tự xây đa kênh Full-stack, và Mua ngoài SaaS Enterprise) theo chuẩn BABOK v3.

Kết quả chấm điểm đa tiêu chí và phân tích Chi phí – Lợi ích chỉ ra **Phương án B — Custom Mobile App 0đ (Flutter + Supabase Free-tier RLS + FCM + Mock Adapter API)** là lựa chọn tối ưu nhất (**37/40 điểm**). Phương án B đáp ứng 100% 8 nhóm tính năng cốt lõi Phase 1 trong khung **4–6 tuần** với ngân sách **0đ**, hiện thực hóa trọn vẹn giao diện **IVB Cobalt Liquid Glass**, tuân thủ **13/13 quy định `REG-xx`/`REG-INT-xx`** và thiết kế sẵn tầng REST API chuẩn OpenAPI 3.0 dùng chung cho Phase 2 Web Portal.

---

## 1. Tổng quan 4 Phương án Giải pháp (Solution Options Overview)

### Phương án A — Quick Win / Tối thiểu (Công cụ Bán thủ công 0đ)

- **Mô tả ngắn:** Tận dụng các công cụ miễn phí sẵn có như **Google Sheets**, **AppSheet Free** hoặc **Notion** kết hợp Google Calendar / nhắc lịch điện thoại để tập trung danh sách `Lead`, `KHCN`, ngày đến hạn trả nợ và mốc gia hạn **Giấy biên nhận thế chấp (Giấy đi đường)**, **Bảo hiểm vật chất ô tô thế chấp**.
- **Cách giải quyết nguyên nhân gốc:** Chỉ giải quyết bề mặt bài toán tập trung hóa danh sách thay cho sổ tay rời rạc (`PP-01`, `PP-05` ở mức sơ khai), nhưng không xử lý được đứt gãy dữ liệu 3 giai đoạn (`PP-03`), không có cơ chế bắt sự kiện quay lại sau cuộc gọi (`PP-02`), không sinh được **Mẫu tin nhắn Zalo cá nhân** 1 chạm có `ReminderLog` (`PP-04`) và không đáp ứng yêu cầu bảo mật di động ngân hàng (`PP-06`).
- **Tính năng / Năng lực chính:** Biểu mẫu nhập tay `Lead`/`KHCN` dạng bảng; bộ lọc thủ công ngày đến hạn `T-3` và mốc `T-30`/`T-7`; liên kết gọi `tel:` cơ bản; chia sẻ file bảng tính cho **Quản lý nhóm QHKH (`Team Lead`)** xem tổng hợp.
- **Cách tiếp cận triển khai mức cao:** Thiết lập cấu trúc bảng tính và giao diện AppSheet/Notion trong 1–2 tuần, không viết mã nguồn Backend/Mobile chuyên biệt.
- **Ưu điểm & Hạn chế:** Chi phí 0đ và triển khai cực nhanh, nhưng vi phạm nghiêm trọng **13/13 khung tuân thủ** (thiếu **Phân quyền dữ liệu theo RM (`RM Data Isolation`)** cấp dòng CSDL, thiếu **Ẩn dữ liệu theo màn hình & Che số liệu tài chính (`REG-INT-03`)**, thiếu **Khóa ứng dụng (PIN / Sinh trắc học)**, thiếu **Audit Log** truy xuất hồ sơ theo `REG-01`–`REG-04`) và không có khả năng mở rộng chuẩn OpenAPI 3.0 sang Phase 2 Web.

### Phương án B — Khuyến nghị / Cân bằng (Custom Mobile App 0đ — Flutter + Supabase RLS + Mock Adapter API)

- **Mô tả ngắn:** Xây dựng ứng dụng di động đa nền tảng (iOS & Android) bằng **Flutter (Dart)** áp dụng nguyên bản bộ token **IVB Cobalt Liquid Glass**, kết nối tầng Backend REST API (OpenAPI 3.0) chạy trên **Supabase Free-tier (PostgreSQL + Row Level Security)**, hệ thống thông báo **FCM HTTP v1 + Cron 08:00**, cặp **`Mock Core Banking Adapter API` & `Mock LOS Adapter API`**, cùng luồng gọi `tel:` và **Popup xác nhận 1 chạm Zalo** (khóa đúng 3 quyết định `Q-01: A`, `Q-02: A`, `Q-03: A`).
- **Cách giải quyết nguyên nhân gốc:** Giải quyết trực diện và đồng bộ toàn bộ 6 điểm đau `PP-01`–`PP-06`:
  1. Hợp nhất **Hành trình khách hàng 3 giai đoạn** (`STAGE_1_LEAD` → `STAGE_2_CIF_CORE` → `STAGE_3_IVB_LOAN_LOS`) trên một thực thể `Customer` duy nhất không trùng lặp (`REG-INT-05`).
  2. Tích hợp **Ghi chú giọng nói (`Voice-to-Text Note`)** native (≤ 60 giây, chỉ lưu văn bản, không lưu tệp âm thanh) giúp tạo `Lead` < 30 giây (`SC-03`).
  3. Tách biệt hệ thống lõi bằng **`Mock Core Banking Adapter API`** và **`Mock LOS Adapter API`** (chế độ `Read-only`) kết hợp nhập/import Excel thử nghiệm.
  4. Tự động hóa **Nhắc nợ tự động T-3** và **Cảnh báo mốc TSĐB ô tô (T-30 & T-7)** lúc `08:00` qua FCM, kèm **Mẫu tin nhắn Zalo cá nhân** 1 chạm và popup xác nhận `ReminderLog` (`Q-03: A`).
  5. Thực thi *Privacy-by-Design* 100%: **Kiến trúc trực tuyến ưu tiên (`Online-first`)**, **Secure Storage (`Keychain`/`Keystore`)**, **Khóa ứng dụng (PIN / Sinh trắc học)** 5 phút, **Audit Log**, **RM Data Isolation** bằng PostgreSQL RLS và **Ẩn dữ liệu theo màn hình & Che số liệu tài chính (`REG-INT-03`)**.
- **Tính năng / Năng lực chính:** Bao phủ trọn vẹn 8/8 nhóm tính năng cốt lõi trong `01-intake.md` v2.4 cho 2 vai trò **Chuyên viên QHKH cá nhân (`RM`)** và **Quản lý nhóm QHKH (`Team Lead`)**.
- **Cách tiếp cận triển khai mức cao:** Phát triển theo lộ trình Agile 4–6 tuần cho Phase 1 Mobile App MVP (sau khi hoàn tất bộ Pre-Dev đạt chuẩn DoR Gate 4), dùng chung Backend API OpenAPI 3.0 để triển khai tiếp Phase 2 Web Portal mà không phải viết lại logic nghiệp vụ.

### Phương án C — Chiến lược / Toàn diện (Nền tảng CRM Tự xây Đa kênh Full-stack)

- **Mô tả ngắn:** Tự xây dựng đồng thời toàn bộ hệ sinh thái gồm Mobile App (iOS/Android), Web Portal cho `RM`/`Team Lead`, máy chủ trung gian (ESB/API Gateway) kết nối trực tiếp hạ tầng Core Banking và hệ thống khởi tạo khoản vay nội bộ của ngân hàng, tích hợp dịch vụ nhắn tin ZNS doanh nghiệp hai chiều và hệ thống tổng đài IP ghi nhận tự động cuộc gọi.
- **Cách giải quyết nguyên nhân gốc:** Giải quyết triệt để mọi điểm đau ở quy mô toàn ngân hàng thực tế, loại bỏ hoàn toàn bước dán tin nhắn thủ công trên Zalo cá nhân và đồng bộ dữ liệu thời gian thực từ hệ thống sản xuất.
- **Tính năng / Năng lực chính:** Toàn bộ 8 nhóm tính năng Phase 1 + Web Portal Phase 2 + đồng bộ hai chiều với hạ tầng ngân hàng + gửi tin nhắn tự động qua cổng doanh nghiệp + báo cáo BI cấp chi nhánh/hội sở.
- **Cách tiếp cận triển khai mức cao:** Cần đội ngũ chuyên trách 6–10 nhân sự (BA, UI/UX, Mobile, Web, Backend, DevOps, Security, QA), thời gian triển khai 6–12 tháng và hạ tầng máy chủ nội bộ đặt tại trung tâm dữ liệu ngân hàng.
- **Ưu điểm & Hạn chế:** Kiến trúc toàn diện ở tầm doanh nghiệp, nhưng **vượt hoàn toàn ràng buộc dự án** (ngân sách đầu tư nhiều tỷ đồng so với giới hạn 0đ, thời gian vượt xa khung 4–6 tuần, và không khả thi trong bối cảnh dự án cá nhân học tập chưa có quyền truy cập hạ tầng nội bộ IVB).

### Phương án D — Mua ngoài / SaaS Enterprise (Build vs. Buy: Salesforce FSC / Creatio / Base CRM)

- **Mô tả ngắn:** Mua bản quyền và tùy biến một nền tảng CRM thương mại trên thị trường: nhóm quốc tế chuyên ngành ngân hàng (**Salesforce Financial Services Cloud**, **Creatio Financial Services**) hoặc nhóm SaaS nội địa Việt Nam (**Base CRM**).
- **Cách giải quyết nguyên nhân gốc:** Giải quyết tốt bài toán quản lý `Lead`, lưu lịch sử tương tác và báo cáo quản trị cho `Team Lead` (`PP-01`, `PP-02`), nhưng các nền tảng ngoại không có sẵn nghiệp vụ đặc thù Việt Nam như chu kỳ 6 tháng của **Giấy biên nhận thế chấp (Giấy đi đường)** (`REG-05`, `REG-INT-04`), phân loại **Nợ quá hạn & Nhóm nợ (1–5)** theo `REG-07`, hay quy tắc UI **Ẩn dữ liệu theo màn hình & Che số liệu tài chính (`REG-INT-03`)** — đòi hỏi chi phí tùy biến (customization) rất lớn.
- **Tính năng / Năng lực chính:** Hồ sơ khách hàng 360°, quản lý phễu bán hàng, nhắc việc định kỳ, ứng dụng di động chuẩn của hãng và bộ API tích hợp sẵn.
- **Cách tiếp cận triển khai mức cao:** Ký hợp đồng bản quyền SaaS theo số lượng người dùng (per-user/month), thuê đối tác triển khai cấu hình quy trình (2–6 tháng) và xây lớp middleware kết nối dữ liệu.
- **Phân tích Build vs. Buy:** Trong bối cảnh ngân hàng lớn có ngân sách hàng năm cao, hướng *Buy* giúp chuẩn hóa nhanh khung CRM tổng quát. Tuy nhiên với **Retail RM CRM** (dự án cá nhân học tập ngân sách 0đ, tập trung sâu vào 8 tính năng ngách cho `RM` bán lẻ Việt Nam và rèn luyện trọn bộ năng lực BA/Builder Pre-Dev), hướng *Buy* không khả thi về chi phí bản quyền, bị khóa cứng vào giao diện hãng (không áp dụng được **IVB Cobalt Liquid Glass**) và không đạt mục tiêu học tập thiết kế kiến trúc end-to-end.

---

## 2. Ma trận So sánh & Chấm điểm Phương án (Solution Comparison Matrix)

Mỗi phương án được chấm điểm minh bạch theo **8 tiêu chí chuẩn BABOK v3** trên thang điểm **1–5** (*1 = Rất kém / Không đạt ràng buộc; 5 = Rất tốt / Phù hợp tối đa*; tổng điểm tối đa **40 điểm**):

| Tiêu chí đánh giá (BABOK v3) | Phương án A (Quick Win) | Phương án B (Khuyến nghị) | Phương án C (Full-stack) | Phương án D (SaaS Buy) | Cơ sở chấm điểm chính |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **1. Giải quyết Nguyên nhân gốc** | 2 | **5** | 5 | 3 | Phương án B & C xử lý trọn 6 điểm đau `PP-01`–`PP-06`; Phương án A thiếu bảo mật/tự động hóa; Phương án D thiếu nghiệp vụ ngách VN. |
| **2. Chi phí (càng thấp điểm càng cao)** | 5 | **5** | 1 | 1 | Phương án A & B đạt đúng ngân sách **0đ**; Phương án C & D đòi hỏi chi phí nhân sự/bản quyền hàng trăm triệu đến hàng tỷ đồng. |
| **3. Thời gian mang lại Giá trị (Time to Value)** | 5 | **4** | 1 | 3 | Phương án A xong trong 1–2 tuần; Phương án B khớp khung **4–6 tuần**; Phương án D cần 2–6 tháng tùy biến; Phương án C cần 6–12 tháng. |
| **4. Mức độ Rủi ro (càng thấp điểm càng cao)** | 2 | **4** | 2 | 3 | Phương án A rủi ro pháp lý cao (`REG-01`–`REG-04`); Phương án B kiểm soát tốt rủi ro qua kiến trúc mô-đun; Phương án C rủi ro tiến độ & tích hợp rất cao. |
| **5. Khả năng Mở rộng (Scalability)** | 2 | **5** | 5 | 4 | Phương án B có REST API OpenAPI 3.0 + Adapter Pattern sẵn sàng cho Phase 2 Web và thay thế nguồn dữ liệu; Phương án A bị giới hạn dòng/quyền của bảng tính. |
| **6. Mức độ Phù hợp Mục tiêu & Tuân thủ (`13/13 REG`)** | 2 | **5** | 3 | 2 | Phương án B đáp ứng 100% `SC-01`–`SC-07`, `13/13 REG` và mục tiêu dự án học tập; Phương án C & D lệch hoàn toàn ràng buộc dự án cá nhân 0đ. |
| **7. Mức độ Chấp nhận của Các bên liên quan** | 3 | **5** | 4 | 3 | Phương án B tối ưu tốc độ cho `RM` (< 30 giây, giao diện **IVB Cobalt Liquid Glass**), đủ góc nhìn cho `Team Lead` và đúng ý đồ PO/BA. |
| **8. Tính Khả thi Kỹ thuật (với 1 BA/Builder)** | 5 | **4** | 1 | 3 | Phương án B hoàn toàn khả thi với Flutter + Supabase Free-tier + FCM; Phương án C bất khả thi với nguồn lực 1 cá nhân. |
| **Tổng điểm (Tối đa 40)** | **26** | **37** | **22** | **22** | **Xếp hạng: #1 Phương án B (37) > #2 Phương án A (26) > #3 Phương án C & D (22)** |

---

## 3. Phân tích Chi phí – Lợi ích (Cost-Benefit Analysis)

Do **Retail RM CRM** là dự án cá nhân học tập ngân sách 0đ mô phỏng Khối KHCN IVB, bảng phân tích dưới đây tách bạch rõ **Chi phí tài chính thực tế** (bằng tiền mặt) và **Lợi ích nghiệp vụ giả lập** (quy đổi trên kịch bản mô phỏng 1 nhóm bán lẻ gồm **1 `Team Lead` + 10 `RM`**, quản lý **2.000 `KHCN`** và **300 `Khoản vay mua ô tô`**, bám sát `SC-03`–`SC-05`):

| Hạng mục so sánh | Phương án A (Quick Win) | Phương án B (Khuyến nghị) | Phương án C (Full-stack) | Phương án D (SaaS Buy) |
| :--- | :--- | :--- | :--- | :--- |
| **Chi phí triển khai (Tiền mặt)** | **0 VNĐ** *(công sức cá nhân ~20–30 giờ)* | **0 VNĐ** *(công sức cá nhân ~120–160 giờ trong 4–6 tuần)* | **3,5 – 6,0 tỷ VNĐ** *(đội ngũ 6–10 nhân sự trong 6–12 tháng + hạ tầng)* | **1,2 – 3,0 tỷ VNĐ** *(phí tư vấn cấu hình, tùy biến nghiệp vụ VN & tích hợp)* |
| **Chi phí vận hành hằng năm** | **0 VNĐ/năm** *(giới hạn Free-tier Google/Notion)* | **0 VNĐ/năm** *(Supabase Free-tier 500 MB + FCM HTTP v1 + GitHub Actions)* | **800 triệu – 1,5 tỷ VNĐ/năm** *(máy chủ, bảo trì, phí ZNS/SMS doanh nghiệp)* | **600 triệu – 1,8 tỷ VNĐ/năm** *(bản quyền SaaS theo user + phí gia hạn/hỗ trợ)* |
| **Lợi ích kỳ vọng hằng năm (Giả lập nhóm 10 `RM`)** | Thấp (~15–20% thời gian ghi chép); **không giảm rủi ro tuân thủ** (`REG-01`–`REG-04`), vẫn dễ sót hạn `T-3` và TSĐB ô tô. | **Cao (đạt 100% `SC-03`–`SC-07`):**<br>- Tiết kiệm **≥ 50% thời gian nhắc nợ `T-3`** (~650 giờ/năm cho 10 `RM`).<br>- **100% cảnh báo đúng hạn** `Giấy đi đường` & `Bảo hiểm ô tô` (`T-30`/`T-7`).<br>- Giảm rủi ro chuyển nhóm nợ (`REG-07`) & rủi ro lộ dữ liệu (`REG-01`–`REG-04`).<br>- **Giá trị học tập:** Hoàn thiện trọn bộ hồ sơ BA chuẩn DoR + sản phẩm Mobile App thực tế. | Rất cao ở quy mô toàn ngân hàng (hàng trăm `RM`), nhưng **lãng phí quá mức** ở quy mô nhóm mô phỏng hoặc dự án cá nhân. | Trung bình – Cao về chuẩn hóa quy trình CRM chung, nhưng vẫn phải tốn chi phí tùy biến mới xử lý được đặc thù vay ô tô & Zalo cá nhân. |
| **Điểm hòa vốn (Break-even Point)** | **Ngay lập tức** *(chi phí tiền mặt 0đ, nhưng nợ rủi ro tuân thủ dài hạn)* | **Ngay khi Go-live Phase 1 (Tuần 6)** *(chi phí tiền mặt 0đ; hoàn vốn công sức học tập ngay tại Gate 4 & Demo MVP)* | **24 – 36 tháng** *(chỉ khả thi ở quy mô toàn hệ thống ngân hàng)* | **18 – 30 tháng** *(phụ thuộc tỷ lệ thu hồi nợ & bán chéo thực tế)* |
| **ROI 3 năm (Ước lượng)** | **Thấp / Âm nếu tính rủi ro vi phạm bảo mật** | **Rất cao (Vô cực về dòng tiền mặt do chi phí = 0đ; đạt 100% KPI học tập & nghiệp vụ giả lập)** | **20% – 45%** *(chỉ khi triển khai quy mô toàn hàng > 200 `RM`)* | **15% – 35%** *(biên lợi ích bị bào mòn bởi phí bản quyền định kỳ)* |

---

## 4. Phân tích Rủi ro cho Top 2 Phương án (Risk Analysis)

Dựa trên bảng xếp hạng tại Mục 2, hai phương án có tổng điểm cao nhất là **Phương án B (37/40)** và **Phương án A (26/40)**. Toàn bộ 4 rủi ro sớm `RSK-01`–`RSK-04` từ `02-research-report.md` được kế thừa và mở rộng đánh giá chi tiết như sau:

### 4.1 Phân tích Rủi ro — Phương án B (Khuyến nghị — 37/40 điểm)

| Mã | Mô tả Rủi ro | Xác suất | Tác động | Biện pháp Giảm thiểu (Mitigation) |
| :-: | :--- | :---: | :---: | :--- |
| **RSK-01** | **`RM` bỏ qua bước xác nhận "Đã gửi Zalo"** sau khi chuyển sang ứng dụng Zalo cá nhân, làm sai lệch báo cáo tỷ lệ hoàn thành nhắc nợ của `Team Lead`. | Trung bình | Cao | Áp dụng quyết định đã chốt **`Q-03: A`**: bắt sự kiện `AppLifecycleState.resumed` khi `RM` quay lại App từ Zalo để tự động bật hộp thoại xác nhận 1 chạm (*"Đã gửi / Chưa gửi"*) và ghi ngay vào `ReminderLog` (`REG-INT-02`). |
| **RSK-02** | **Supabase Free-tier tự tạm dừng (auto-pause)** sau 7 ngày không có lưu lượng truy cập trong quá trình phát triển hoặc demo cá nhân. | Trung bình | Trung bình | Thiết lập tác vụ định kỳ nhẹ (GitHub Actions health-check lúc `07:55 ICT` hằng ngày, ngay trước Cron `08:00`) để giữ CSDL luôn thức; đồng thời lưu sẵn script Docker PostgreSQL cục bộ dự phòng (`ASM-05`). |
| **RSK-03** | **Nhận dạng `Ghi chú giọng nói` tiếng Việt bị sai** thuật ngữ ngân hàng (`CIF`, `LOS`, `TSĐB`) hoặc giảm độ chính xác khi `RM` đứng ở môi trường ồn ngoài showroom. | Cao | Thấp – Trung bình | Giới hạn mỗi lượt ghi ≤ 60 giây, hiển thị văn bản nhận dạng theo thời gian thực để `RM` chỉnh sửa nhanh trước khi lưu, kết hợp bộ thẻ chọn nhanh (Quick Tags) cho trạng thái tư vấn và kết quả cuộc gọi (`REG-INT-05`). |
| **RSK-04** | **Rò rỉ dữ liệu khách hàng tồn dư trong Clipboard** sau khi `RM` bấm 1 chạm Copy **Mẫu tin nhắn Zalo cá nhân**. | Thấp – Trung bình | Cao | Khóa chặt cấu trúc mẫu tin theo `REG-INT-02` (tuyệt đối không chèn CCCD, full số tài khoản, mức lương hay tổng dư nợ), chỉ chứa Họ tên, Ngày đến hạn và Số tiền kỳ; hỗ trợ xóa/cảnh báo Clipboard sau khi xác nhận đã gửi. |
| **RSK-05** | **Áp lực tiến độ 4–6 tuần cho 1 cá nhân (BA/Builder)** (tăng ~25–35% khối lượng Phase 1B khi gộp `01d` + `01e` + `01f`, gồm `Mobile-first Calendar` & đa sản phẩm) và rủi ro vướng chính sách kiểm duyệt quyền truy cập của Apple App Store / Google Play. | Trung bình – Cao | Cao | Phân tầng chặt chẽ MoSCoW: giữ `01d` mở rộng (**đáo hạn Tiền gửi/Tiết kiệm `T-7`/`T-3`** & **kích hoạt `Thẻ tín dụng`/`Cross-sell Tag`**) ở mức **`Should Have` (cuối Phase 1B / Phase 1.5)**; khóa Defer `CR-07`/`01f` sang Phase 2; không xin quyền đọc Call Log hệ thống hay ghi âm nền; ưu tiên phát hành thử nghiệm qua TestFlight / APK nội bộ. |

### 4.2 Phân tích Rủi ro — Phương án A (Quick Win / Tối thiểu — 26/40 điểm)

| Mã | Mô tả Rủi ro | Xác suất | Tác động | Biện pháp Giảm thiểu (Nếu buộc phải dùng tạm) |
| :-: | :--- | :---: | :---: | :--- |
| **RSK-A1** | **Vi phạm nghiêm trọng bảo mật dữ liệu ngân hàng (`REG-01`–`REG-04`, `REG-INT-03`):** Không có `RM Data Isolation` cấp dòng CSDL, không ẩn được `CIF`/SĐT theo từng màn hình, không che mặc định Lương/Dư nợ và không có **Audit Log** truy xuất. | Rất cao | Rất cao | Chỉ dùng dữ liệu giả lập tối giản, tách file riêng từng `RM` (gây vỡ khả năng tổng hợp cho `Team Lead`) — không thể khắc phục triệt để trên công cụ bảng tính. |
| **RSK-A2** | **Đứt gãy dữ liệu 3 giai đoạn & trùng lặp bản ghi:** Không thể đồng bộ chuẩn hóa từ `Mock Core Banking Adapter API` và `Mock LOS Adapter API`, dẫn đến nhập tay trùng giữa `Lead` và `KHCN` có `CIF`. | Cao | Cao | Thiết lập quy tắc kiểm tra trùng SĐT thủ công bằng công thức bảng tính, nhưng vẫn không giải quyết được góc nhìn 360° tự động. |
| **RSK-A3** | **Trễ nhắc nợ `T-3` và sót hạn TSĐB ô tô (`T-30`/`T-7`):** Thiếu Push Notification tự động `08:00` chuẩn FCM và thiếu popup ghi chú sau cuộc gọi / xác nhận gửi Zalo. | Cao | Cao | Tạo script gửi email nhắc việc mỗi sáng, nhưng `RM` đi thị trường ít kiểm tra email kịp thời bằng Push Notification di động. |
| **RSK-A4** | **Tắc nghẽn mở rộng sang Phase 2 Web & giới hạn kỹ thuật:** Cấu trúc dữ liệu bảng tính không có hợp đồng REST API OpenAPI 3.0, buộc phải xây lại toàn bộ từ đầu khi mở rộng. | Rất cao | Trung bình | Chỉ coi Phương án A là công cụ ghi chép tạm thời, không dùng làm nền tảng sản phẩm dài hạn. |

---

## 5. Khuyến nghị Chính thức (Recommendation)

**Khuyến nghị chính thức:** Chọn **Phương án B — Custom Mobile App 0đ (Flutter + Supabase Free-tier RLS + FCM + Mock Adapter API)** — đây là phương án duy nhất đạt cân bằng tối ưu giữa ngân sách **0đ**, tiến độ **4–6 tuần**, giải quyết trọn vẹn 6 điểm đau `PP-01`–`PP-06`, đáp ứng **13/13 quy định `REG-xx`/`REG-INT-xx`** và sẵn sàng mở rộng sang Phase 2 Web Portal.

### 5.1 Lý do Chọn Phương án B (Rationale)

1. **Giải quyết triệt để Nguyên nhân gốc & 8/8 nhóm tính năng:** Hợp nhất hoàn chỉnh **Hành trình khách hàng 3 giai đoạn** (`Lead` + **Ghi chú giọng nói** → `CIF` + `Mock Core Banking Adapter API` → Khoản vay IVB + `Mock LOS Adapter API`) trên một thực thể `Customer` duy nhất, không đứt gãy lịch sử chăm sóc (`SC-02`, `SC-06`).
2. **Tuân thủ 100% Khung Pháp lý & Bảo mật (*Compliance-by-Design*):** Thực thi trọn vẹn `13/13` quy định Active từ `01c-regulations.md` v1.3 ngay từ thiết kế kiến trúc — đặc biệt là PostgreSQL RLS cho **RM Data Isolation**, cơ chế **Ẩn dữ liệu theo màn hình & Che số liệu tài chính (`REG-INT-03`)**, **Online-first** và **App Lock** (`SC-07`).
3. **Tối ưu ngân sách 0đ & hiện thực hóa 1:1 Design System:** Công cụ mã nguồn mở/miễn phí (**Flutter Impeller + Supabase Free-tier + FCM HTTP v1**) cho phép tái hiện chính xác hiệu ứng kính mờ **IVB Cobalt Liquid Glass** trên cả iOS & Android với chi phí tiền mặt bằng 0 (`Q-01: A`, `Q-02: A`).
4. **Khắc phục triệt để rào cản Mobile OS & Zalo cá nhân:** Giải quyết gọn giới hạn iOS chặn đọc Call Log bằng luồng `tel:` + `AppLifecycleState.resumed`, đồng thời tối ưu quy trình **Nhắc nợ tự động T-3** bằng 1 chạm Copy & mở `zalo.me/{sdt}` kèm popup xác nhận 1 chạm ghi `ReminderLog` (`Q-03: A`, `SC-04`).
5. **Kiến trúc mở sẵn sàng cho Phase 2 & Tương lai:** Thiết kế REST API chuẩn OpenAPI 3.0 dùng chung cho Phase 2 Web Portal và tách biệt lớp Adapter (`Mock Core Banking Adapter API`, `Mock LOS Adapter API`) giúp thay thế nguồn dữ liệu sau này mà không phải sửa giao diện ứng dụng.

### 5.2 Điều kiện & Giả định Ràng buộc (Conditions & Assumptions)

Khuyến nghị Phương án B giữ nguyên hiệu lực khi 5 giả định khung từ `03-problem-definition.md` (`ASM-01`–`ASM-05`) được duy trì:

- **`ASM-01` (Thiết bị & Mạng):** `RM` và `Team Lead` sử dụng điện thoại iOS/Android có kết nối Internet ổn định (phục vụ **Kiến trúc trực tuyến ưu tiên (`Online-first`)**) và đã cài sẵn ứng dụng Zalo cá nhân.
- **`ASM-02` (Dữ liệu mô phỏng sạch):** Toàn bộ dữ liệu từ `Mock Core Banking Adapter API`, `Mock LOS Adapter API` và tệp Import Excel đều là dữ liệu giả lập đã ẩn danh (`[Sanitized Mock Data]`), phản ánh đúng cấu trúc nghiệp vụ Khối KHCN IVB nhưng tuyệt đối không chứa PII khách hàng thật.
- **`ASM-03` (Khung quy tắc nội bộ giả lập):** 5 quy tắc `REG-INT-01`–`REG-INT-05` đóng vai trò quy chế nội bộ chuẩn trong suốt dự án học tập.
- **`ASM-04` (Cơ chế ghi nhận Zalo):** Do Zalo cá nhân không cung cấp Webhook báo trạng thái gửi, độ chính xác của `ReminderLog` phụ thuộc vào thao tác xác nhận 1 chạm của `RM` trên popup khi quay lại App (`Q-03: A`).
- **`ASM-05` (Hạn mức hạ tầng 0đ):** Quy mô dữ liệu thử nghiệm nằm trong giới hạn Supabase Free-tier (500 MB) và FCM HTTP v1; tác vụ health-check lúc `07:55 ICT` hoạt động đều đặn để ngăn CSDL tự tạm dừng (`RSK-02`).

### 5.3 Bảng Ánh xạ 13/13 Quy định Tuân thủ vào Kiến trúc Phương án B

| Mã REG | Văn bản / Khung quy định gốc | Thành phần Kiến trúc Phương án B đảm bảo Tuân thủ |
| :-: | :--- | :--- |
| **`REG-01`** | Luật Các tổ chức tín dụng `32/2024/QH15` (Điều 13) | PostgreSQL RLS (**RM Data Isolation**), UI ẩn `CIF`/SĐT ở Dashboard/Danh sách, component `MaskedField` che Lương/Dư nợ và bảng `AuditLog` ghi mọi lượt xem/bỏ che/sao chép. |
| **`REG-02`** | Luật Bảo vệ dữ liệu cá nhân `91/2025/QH15` & NĐ `356/2025/NĐ-CP` | **Online-first** (chỉ giữ dữ liệu KH trên RAM trong phiên), mã hóa truyền tải **TLS 1.3**, **Ghi chú giọng nói** chỉ lưu văn bản (không lưu tệp âm thanh), tối thiểu hóa PII trong tin Zalo và trường cờ `Opt-out` cho cả `Lead` & `KHCN`. |
| **`REG-03`** | Thông tư `09/2020/TT-NHNN` | **Khóa ứng dụng (PIN / Sinh trắc học)** qua `local_auth`, tự động khóa sau **5 phút nhàn rỗi**, API hỗ trợ thu hồi phiên từ xa (`Remote Session Revoke`) và lưu **Audit Log** truy xuất hồ sơ. |
| **`REG-04`** | Thông tư `50/2024/TT-NHNN` *(SĐBS `77/2025/TT-NHNN`)* | Lưu JWT/hash PIN trong **Secure Storage (`Keychain`/`Keystore`)** qua `flutter_secure_storage`, xác thực JWT + RBAC trên toàn bộ REST API, cấm cache dữ liệu KH tại public/CDN. |
| **`REG-05`** | Luật Trật tự, an toàn giao thông đường bộ `36/2024/QH15` (Điều 56) & NĐ `21/2021/NĐ-CP` | Bảng quản lý TSĐB của **Khoản vay mua ô tô** lưu bắt buộc `Ngày cấp`, `Chu kỳ` và `Ngày hết hạn` **Giấy biên nhận thế chấp (Giấy đi đường)**, nối Cron `08:00` phát cảnh báo `T-30` & `T-7`. |
| **`REG-06`** | Luật Các tổ chức tín dụng `32/2024/QH15` (Điều 15 khoản 5) & NĐ `21/2021/NĐ-CP` | Trường **Công ty bảo hiểm** cho phép nhập tự do hoặc chọn nhiều nhà cung cấp (không khóa cứng 1 đối tác); kiểm duyệt mẫu tin nhắc tái tục **Bảo hiểm vật chất ô tô thế chấp** không chứa ngôn từ ép mua. |
| **`REG-07`** | Thông tư `31/2024/TT-NHNN` | Đồng bộ và hiển thị nổi bật **Nợ quá hạn & Nhóm nợ (1–5)** cùng **Số ngày quá hạn (DPD)** trên màn hình Khoản vay và **Lịch trả nợ**; ưu tiên sắp xếp danh sách **Nhắc nợ tự động T-3** theo mức độ rủi ro chuyển nhóm. |
| **`REG-08`** | Thông tư `39/2016/TT-NHNN` *(SĐBS `06/2023`, `12/2024/TT-NHNN`)* | Lớp **`Mock LOS Adapter API`** đồng bộ chế độ chỉ đọc (`Read-only`) toàn bộ **Hồ sơ năng lực tài chính & pháp lý (LOS)** gồm Mức lương/thu nhập, Tình trạng pháp lý, Tình trạng tài chính, Dư nợ và **Lịch trả nợ** tại IVB. |
| **`REG-INT-01`** | Khung quy tắc nhắc nợ `T-3`, TSĐB ô tô (`T-30` & `T-7`) & đáo hạn tiết kiệm (`T-7` & `T-3`) *(Giả lập)* | Cron Job chạy hằng ngày lúc **`08:00 ICT`** quét lịch trả nợ, hạn TSĐB, đáo hạn tiết kiệm (*Should Have*), tự đóng cảnh báo khi khoản vay `Closed / Settled`, bắn Push Notification **FCM HTTP v1**, hiển thị trên **Lịch công việc chuẩn Mobile** và màn hình tổng hợp `Team Lead`. |
| **`REG-INT-02`** | Khung quy chuẩn nội dung **Mẫu tin nhắn Zalo cá nhân** & Freshness Check *(Giả lập)* | Bộ Template cố định chỉ chứa biến động (`{{ten_kh}}`, `{{ngay_den_han}}`, `{{so_tien_ky}}`), chặn chèn PII/LOS nhạy cảm; gọi **`Pre-Send Freshness Check`** trước khi mở Zalo, hỗ trợ **Fallback gọi điện (`tel:`)** khi không có Zalo; popup 1 chạm (`Q-03: A`) ghi nhận vào `ReminderLog`. |
| **`REG-INT-03`** | Khung Ẩn dữ liệu theo màn hình, Che 5 trường nhạy cảm + `1-Tap Unmask`, Chặn Export RM, Khóa App & RBAC *(Giả lập)* | Dashboard & Danh sách KH ẩn hoàn toàn `CIF`/`SĐT` và gắn cặp **icon Gọi + icon Zalo**; Chi tiết KH **che mặc định 5 trường nhạy cảm (`SĐT`, `CIF`, `Mức lương/Thu nhập`, `Dư nợ`, `Số tiền kỳ trả nợ`) kèm `1-Tap Unmask`**, **Audit Log bất biến** và tự che lại sau **30 giây**; **chặn Export (Excel/CSV) cho `RM`**; **App Lock** 5 phút, **App Switcher `Privacy Blur`**, **`Context-Preserving Re-Auth`**; RBAC 2 vai trò (`01c` v1.4, chốt `CHG-06`). |
| **`REG-INT-04`** | Khung quy định chu kỳ cấp **Giấy biên nhận thế chấp (Giấy đi đường)** *(Giả lập)* | Trường `chu_ky_giay_di_duong_thang` mặc định **`6`** (cho phép điều chỉnh `1–12`), tự động tính `ngay_het_han = ngay_cap + chu_ky` và lưu bảng lịch sử từng lần gia hạn. |
| **`REG-INT-05`** | Khung quản trị **Hành trình 3 giai đoạn**, Duplicate Check & **Ghi chú giọng nói** *(Giả lập)* | Thực thể `Customer` nâng cấp liên tục `STAGE_1_LEAD` (`Converted` không xóa) → `STAGE_2_CIF_CORE` → `STAGE_3_IVB_LOAN_LOS` giữ nguyên lịch sử ghi chú & cuộc gọi; **kiểm tra trùng SĐT cách ly `rm_id`**; Speech-to-Text native chỉ lưu văn bản thuần (nháp RAM tự hủy sau 5 phút Timeout); dữ liệu Core/LOS `Read-only` kèm `Last Synced At`. |

### 5.4 Lộ trình Phân kỳ Triển khai (Proposed Phasing)

| Giai đoạn | Phạm vi chính | Khung thời gian | Giá trị mang lại (Value Delivered) |
| :--- | :--- | :---: | :--- |
| **Giai đoạn Chuẩn bị (Pre-Dev BA)** | Hoàn thiện `05-needs-analysis.md` → `07-brd.md` → `08-Product Backlog` (`.xlsx`) → `09-functional-spec.md` → `10-ui-spec.md` → `10b` Prototype HTML từng Module → `11-api-spec.md` → DoR Gate 4 (`13-dev-handoff-manifest.md`). | Trước khi code *(theo tiến độ BA Pipeline)* | Khóa chặt 100% nghiệp vụ, truy vết `13/13 REG`, có sẵn Prototype HTML từng Module để kiểm chứng trực quan trước khi lập trình. |
| **Phase 1A — Nền tảng & GĐ1 `Lead` (MVP Core)** | Thiết lập Supabase PostgreSQL (RLS), Auth + **App Lock**, bộ UI **IVB Cobalt Liquid Glass**, luồng tạo `Lead` (< 30 giây) + **Ghi chú giọng nói**, và **Lịch sử cuộc gọi & Ghi chú sau gọi** (`tel:` + popup). | Tuần 1 – Tuần 2 | Giải quyết ngay `PP-01`, `PP-02` và nền tảng bảo mật `PP-06`; `RM` bắt đầu quản lý tập trung `Lead` ngoài hiện trường. |
| **Phase 1B — Đồng bộ GĐ2/GĐ3, Nhắc hạn & Đa sản phẩm tinh gọn** | Hoàn thiện **`Mock Core Banking Adapter API`**, **`Mock LOS Adapter API`** (kèm `Last Synced At`), Import Excel test, màn hình 360° (`Pin Note`/`Starred`/`Stage Aging`, **5 trường nhạy cảm + `1-Tap Unmask`** 30s + Audit Log), **Quick Tags & `Promise-to-Pay`**, **Lịch hẹn gọi lại (`Next Follow-up Date`) & `Stale Lead`**, phân hệ **Khoản vay mua ô tô** (`T-30`/`T-7`, tự đóng khi tất toán), Cron `08:00` + FCM + **Lịch công việc chuẩn Mobile**, `Pre-Send Freshness Check`, **Mẫu tin nhắn Zalo cá nhân** + Fallback `tel:` và góc nhìn `Team Lead` *(tỷ lệ `Đã gửi nhắc / Chưa nhắc`)*. ***Should Have (cuối Phase 1B / Phase 1.5):*** **Cảnh báo đáo hạn Tiền gửi/Tiết kiệm (`T-7`/`T-3`)** & **kích hoạt `Thẻ tín dụng` / `Cross-sell Tag`**. | Tuần 3 – Tuần 6 | Giải quyết trọn vẹn `PP-03`, `PP-04`, `PP-05`, `PP-06`; đạt 100% phạm vi `01-intake.md` v2.7 và 7 tiêu chí `SC-01`–`SC-07` với chi phí **0đ**. |
| **Phase 2 — Web Portal (Mở rộng)** | Xây dựng ứng dụng Web Portal (dùng chung 100% Backend REST API OpenAPI 3.0 và Supabase RLS của Phase 1) tối ưu màn hình rộng cho `Team Lead` xuất báo cáo, giám sát tiến độ nhóm và hỗ trợ `RM` nhập/import dữ liệu hàng loạt tại chi nhánh. | Sau Phase 1 *(4–6 tuần tiếp theo)* | Mở rộng đa kênh Mobile + Web đồng bộ mà không phải viết lại tầng dữ liệu hay quy tắc bảo mật. |
| **Phase 3 — Sẵn sàng Doanh nghiệp (Tùy chọn tương lai)** | Nếu triển khai thực tế tại ngân hàng: thay thế lớp `Mock Core Banking Adapter API` & `Mock LOS Adapter API` bằng tích hợp hệ thống lõi nội bộ và nâng cấp hạ tầng máy chủ theo chuẩn nội bộ. | Tùy chọn tương lai | Không phải đập đi xây lại ứng dụng Mobile/Web nhờ kiến trúc Adapter Pattern đã chuẩn hóa từ Phase 1. |

---

## 6. Thiết kế Giải pháp Mức cao (High-Level Solution Design)

### 6.1 Sơ đồ Ngữ cảnh & Kiến trúc Hệ thống (Mermaid — IVB Cobalt Liquid Glass Theme)

```mermaid
%%{init: {
  'theme': 'base',
  'flowchart': {
    'htmlLabels': true,
    'curve': 'basis',
    'nodeSpacing': 28,
    'rankSpacing': 40,
    'padding': 22
  },
  'themeVariables': {
    'background': '#f8fbff',
    'primaryColor': '#eef7ff',
    'primaryTextColor': '#073a5f',
    'primaryBorderColor': '#0e70b8',
    'secondaryColor': '#dbeeff',
    'secondaryTextColor': '#0f172a',
    'secondaryBorderColor': '#38bdf8',
    'tertiaryColor': '#fefce8',
    'tertiaryBorderColor': '#facc15',
    'clusterBkg': '#f0f7ff',
    'clusterBorder': '#93c5fd',
    'lineColor': '#334155',
    'textColor': '#0f172a',
    'fontFamily': 'Consolas, Courier New, monospace',
    'fontSize': '12px'
  }
}}%%
flowchart TB
  subgraph USERS["Người dùng"]
    RM["Chuyên viên RM<br/>Tác nghiệp di động"]
    TL["Quản lý Team Lead<br/>Giám sát cả nhóm"]
  end

  subgraph APP["Mobile App Flutter"]
    UI["IVB Cobalt Glass<br/>Ẩn CIF, SĐT<br/>Che Lương, Dư nợ"]
    SEC["App Lock 5 phút<br/>PIN & Sinh trắc<br/>Keychain/Keystore"]
    NAT["Tiện ích Native<br/>Voice-to-Text<br/>Gọi tel: & Zalo"]
  end

  KH(["KHCN & Lead<br/>Nhận gọi & Zalo"])

  subgraph CORE["Backend & DB 0đ"]
    API["REST API OpenAPI<br/>JWT, RBAC, Audit<br/>Dùng chung Web P2"]
    DB[("Supabase Postgres<br/>RM Isolation RLS<br/>Hồ sơ 3 giai đoạn")]
    CRON["Cron 08:00 & FCM<br/>Đẩy Push về App<br/>T-3, T-30 & T-7"]
  end

  subgraph ADAPTER["Lớp Giả lập Lõi"]
    MCORE["Mock Core API<br/>CIF & 4 nhóm SP<br/>Hồ sơ sau tạo CIF"]
    MLOS["Mock LOS API<br/>Lương, Pháp lý<br/>Dư nợ & Xe ô tô"]
    IMP["Nhập tay & Excel<br/>Tạo Lead mới<br/>Dữ liệu test"]
  end

  RM --> UI
  TL --> UI
  UI --> SEC
  UI --> NAT
  NAT --> KH
  UI --> API
  API --> DB
  DB --> CRON
  API --> MCORE
  API --> MLOS
  API --> IMP

  style USERS fill:#f0f7ff,stroke:#93c5fd,stroke-width:1.5px,color:#073a5f
  style APP fill:#eef7ff,stroke:#0e70b8,stroke-width:1.5px,color:#073a5f
  style CORE fill:#f8fafc,stroke:#94a3b8,stroke-width:1.5px,color:#073a5f
  style ADAPTER fill:#fefce8,stroke:#facc15,stroke-width:1.5px,color:#713f12
  style RM fill:#ffffff,stroke:#0e70b8,stroke-width:1.5px,color:#0f172a
  style TL fill:#ffffff,stroke:#0e70b8,stroke-width:1.5px,color:#0f172a
  style KH fill:#ecfdf5,stroke:#047857,stroke-width:1.5px,color:#064e3b
  style UI fill:#ffffff,stroke:#0e70b8,stroke-width:1.5px,color:#0f172a
  style SEC fill:#fef9c3,stroke:#b45309,stroke-width:1.5px,color:#78350f
  style NAT fill:#ffffff,stroke:#38bdf8,stroke-width:1.5px,color:#0f172a
  style API fill:#eef7ff,stroke:#0e70b8,stroke-width:2px,color:#073a5f
  style DB fill:#dbeeff,stroke:#0e70b8,stroke-width:1.5px,color:#073a5f
  style CRON fill:#fff1f2,stroke:#e11d48,stroke-width:1.5px,color:#881337
  style MCORE fill:#ffffff,stroke:#b45309,stroke-width:1.5px,color:#0f172a
  style MLOS fill:#ffffff,stroke:#b45309,stroke-width:1.5px,color:#0f172a
  style IMP fill:#ffffff,stroke:#64748b,stroke-width:1.5px,color:#0f172a
```

### 6.2 Mô tả Các Thành phần Kiến trúc & Điểm Tích hợp Chính

| Thành phần Kiến trúc | Công nghệ / Chuẩn áp dụng | Trách nhiệm chính & Ràng buộc Tuân thủ |
| :--- | :--- | :--- |
| **1. Mobile App Client (Phase 1)** | **Flutter (Dart)** + **IVB Cobalt Liquid Glass** (`ivb-cobalt-glass-tokens.json`/`.css`) | Hiển thị đồng nhất trên iOS & Android bằng Impeller; thực thi **Online-first** (nháp RAM tự hủy sau 5 phút Timeout), **chặn Export cho `RM`**, ẩn `CIF`/`SĐT` tại Dashboard/Danh sách, **trong Chi tiết KH che mặc định 5 trường nhạy cảm (`SĐT`, `CIF`, `Mức lương/Thu nhập`, `Dư nợ`, `Số tiền kỳ trả nợ`) kèm `1-Tap Unmask`** tự che lại sau 30 giây, và **App Switcher `Privacy Blur`** (`REG-INT-03` v1.4). |
| **2. Lớp Bảo mật Thiết bị & Tiện ích Native** | `local_auth`, `flutter_secure_storage`, `speech_to_text`, `url_launcher`, `share_plus` | Quản lý **App Lock** (PIN 6 số / FaceID / TouchID, timeout 5 phút), lưu JWT/hash PIN trên `Keychain`/`Keystore` (`REG-04`); thực hiện **Ghi chú giọng nói** (≤ 60 giây, chỉ lưu văn bản), gọi `tel:` kèm `AppLifecycleState.resumed` bật popup ghi chú, và 1 chạm Copy & mở `zalo.me/{sdt}` kèm popup xác nhận `ReminderLog` (`Q-03: A`). |
| **3. Tầng Backend REST API** | **OpenAPI 3.0** (Supabase Edge Functions / REST Gateway — 0đ) | Cổng giao tiếp thống nhất dùng chung cho Phase 1 Mobile App và Phase 2 Web Portal; xác thực **JWT + RBAC** 2 vai trò (`RM`, `Team Lead`), hỗ trợ **Remote Session Revoke** (`REG-03`), và tự động ghi **Audit Log** cho mọi lượt xem chi tiết KH, bỏ che số liệu LOS và sao chép mẫu tin Zalo (`REG-01`, `REG-04`). |
| **4. Cơ sở Dữ liệu & Phân quyền** | **Supabase Free-tier (PostgreSQL + RLS)** | Lưu trữ tập trung thực thể `Customer` (3 giai đoạn), `LeadNote`, `CallLog`, `ReminderLog`, `CollateralVehicle`, `AuditLog`; thực thi **Phân quyền dữ liệu theo RM (`RM Data Isolation`)** trực tiếp ở tầng CSDL bằng Row Level Security (`rm_id = auth.uid()` hoặc `team_id` cho `Team Lead`). |
| **5. Động cơ Quét Lịch & Thông báo** | **Cron Job `08:00 ICT` + Firebase Cloud Messaging (FCM HTTP v1)** | Chạy ping health-check lúc `07:55 ICT` (`RSK-02`), sau đó quét lúc `08:00 ICT` để tạo cảnh báo **Nhắc nợ tự động T-3** (kèm phân loại **Nhóm nợ (1–5)** theo `REG-07`) và **Cảnh báo mốc TSĐB ô tô (T-30 & T-7)** cho `RM` và tổng hợp nhóm cho `Team Lead` (`REG-INT-01`). |
| **6. Lớp Giả lập Hệ thống Lõi & Import** | **`Mock Core Banking Adapter API`**, **`Mock LOS Adapter API`** & **Import Excel/CSV** | Cung cấp dữ liệu chuẩn hóa chế độ chỉ đọc (`Read-only`) cho GĐ2 (`CIF`, **Danh mục 4 nhóm sản phẩm**, **Hồ sơ sau tạo CIF**) và GĐ3 (**Hồ sơ năng lực tài chính & pháp lý (LOS)**, **Lịch trả nợ**, TSĐB ô tô theo `REG-08`), kết hợp nhập tay `Lead` và import dữ liệu kiểm thử ẩn danh (`ASM-02`). |

### 6.3 Cơ chế Luồng Dữ liệu Xuyên suốt 3 Giai đoạn (`Lead` → `CIF` → `LOS`)

1. **Giai đoạn 1 (`STAGE_1_LEAD`):** `RM` tạo mới bản ghi `Customer` với khóa nội bộ `customer_id` (chưa có `CIF`), lưu Tên, SĐT, Sản phẩm quan tâm, Trạng thái tư vấn, cờ `Opt-out` (`REG-02`) và các bản ghi `LeadNote` (từ gõ tay hoặc **Ghi chú giọng nói** dạng văn bản thuần).
2. **Giai đoạn 2 (`STAGE_2_CIF_CORE`):** Khi khách hàng mở mã `CIF`, hệ thống gắn `cif_number` trực tiếp vào đúng bản ghi `customer_id` hiện có (bảo toàn 100% `LeadNote` và `CallLog` trước đó theo `REG-INT-05`), đồng thời đồng bộ chỉ đọc (`Read-only`) **Danh mục 4 nhóm sản phẩm** và **Hồ sơ sau tạo CIF** từ **`Mock Core Banking Adapter API`**.
3. **Giai đoạn 3 (`STAGE_3_IVB_LOAN_LOS`):** Khi phát sinh khoản vay tại IVB, hệ thống đồng bộ chỉ đọc từ **`Mock LOS Adapter API`** theo `cif_number` để bổ sung **Hồ sơ năng lực tài chính & pháp lý (LOS)** (Mức lương/thu nhập, Tình trạng pháp lý, Tình trạng tài chính, Dư nợ, **Nhóm nợ (1–5)**, **DPD**), **Lịch trả nợ** từng kỳ và thông tin **Khoản vay mua ô tô** (tự động tính `ngay_het_han = ngay_cap + chu_ky` cho **Giấy đi đường** theo `REG-INT-04` và theo dõi **Bảo hiểm vật chất ô tô thế chấp** theo `REG-06`).

---

## 7. Bước tiếp theo (Next Steps)

- [x] Trình duyệt **`04-solution-proposal.md`** tại **Gate 1B** (`[APPROVED]` ngày 2026-12-20) để Chủ dự án (BA) xác nhận lựa chọn **Phương án B**.
- [ ] Sau khi được phê duyệt (`[APPROVED]`), cập nhật trạng thái vào `approvals.md` và chuyển sang mốc tiếp theo trong **Mode 2 (BABOK v3)**: **`05-needs-analysis.md`** (`ba-needs-analysis` — phân rã Nhu cầu Nghiệp vụ, Nhu cầu Các bên liên quan, Nhu cầu Người dùng và ưu tiên hóa MoSCoW).

---
*Tạo bởi `ba-solution-proposal` trong `ba-pipeline` v2.8 ngày 2026-12-20; cập nhật đồng bộ v1.3 ngày 2026-12-21 — Tuân thủ SSOT `01c-glossary.md` v1.4 & `01c-regulations.md` v1.4.*
