---
project: Retail RM CRM
slug: retail-rm-crm
phase: 07-brd
artifact: 07-brd.md
document: Business Requirements Document
version: 1.0
date: 2026-12-22
status: approved
doc_language: vi
output_format: md
pipeline_mode: enterprise
tbd_count: 0
author: BA Team (Personal Learning Project)
approver: Chủ dự án (PO / BA / Builder)
drive_folder_id: 1-HBTnEv5UjUlJG8G4h63-vResTl9U3zZ
recommended_option: "Phương án B — Custom Mobile App 0đ (Flutter + Supabase RLS + Mock Adapter API)"
ssot_refs:
  - 01-intake.md (v2.7, approved)
  - 01c-glossary.md (v1.4, approved — 30 thuật ngữ / 90 từ cấm)
  - 01c-regulations.md (v1.4, approved — 13/13 Active Verified)
  - 01d-actor-roleplay-discovery.md (v1.0, approved — Strategy A)
  - 01e-repo-benchmark.md (v1.1, approved — CR-01..CR-07)
  - 01f-market-product-benchmark.md (v1.2, approved — BR-prop-01..08)
  - 02-research-report.md (v1.1, approved — Q-01:A, Q-02:A, Q-03:A)
  - 03-problem-definition.md (v1.2, approved — PP-01..06, ASM-01..05, SC-01..07)
  - 04-solution-proposal.md (v1.3, approved — Phương án B 37/40)
  - 05-needs-analysis.md (v1.1, approved — 65 mục: 14 BN, 15 SN, 20 UN, 16 NFR)
  - 06-deep-analysis.md (v1.2, approved — 0 TBD, 4 quy trình, 15 GAP, 13 thực thể lõi + 4 danh mục, 10 RSK)
  - ivb-cobalt-diagram-theme.md (IVB Cobalt Liquid Glass)
---

# Tài liệu Yêu cầu Nghiệp vụ (Business Requirements Document — BRD)
## Dự án: Retail RM CRM (`retail-rm-crm`)

- **Phiên bản:** `1.0` | **Ngày lập:** `2026-12-22` | **Trạng thái:** `[APPROVED — Phê duyệt tại GATE 07 ngày 2026-12-22]` | **Câu hỏi mở:** **`0 TBD`**
- **Chế độ:** Mode 2 — Enterprise / Banking (`BABOK v3` & `IEEE 29148:2018`) | **Ngôn ngữ:** Tiếng Việt (`vi`) | **Định dạng:** Raw Markdown (`.md`) — *không xuất Word/DOCX ở pha này*
- **Đơn vị nghiệp vụ mô phỏng:** Khối Khách hàng Cá nhân (Retail Banking — Ngân hàng TNHH Indovina / IVB) | **Ngân sách:** **0đ** (Dự án cá nhân học tập) | **Lộ trình Phase 1 MVP:** **4–6 tuần**
- **Khóa bảo mật `CHG-06` (`REG-INT-03` v1.4) & Chính sách lưu log (`Q-05` Phương án A):** Ẩn hoàn toàn `CIF` & `SĐT` ở Dashboard/Danh sách; tại Chi tiết KH **che mặc định 5 trường nhạy cảm (`SĐT`, `CIF`, `Mức lương/Thu nhập`, `Dư nợ`, `Số tiền kỳ trả nợ`)** + **`1-Tap Unmask`** kèm **`AuditLog` bất biến** và tự che lại sau **30 giây**; **chặn Export (Excel/CSV) cho `RM`** (`Q-04` đã đóng theo `CR-02`); **`Online-first`** (nháp RAM tự hủy sau Timeout **5 phút**); **`App Lock`** (**PIN 6 số / Sinh trắc học**, **5 phút**), **`Privacy Blur`** App Switcher, **`Context-Preserving Re-Auth`**, **`Remote Session Revoke`**; lưu trực tuyến **`AuditLog` & `ReminderLog` 12 tháng** trên môi trường học tập (500 MB) và đặc tả chuẩn **5 năm** ở mức thiết kế doanh nghiệp.
- **Xem nhanh bộ sơ đồ tương tác (offline):** **[Mở Bộ Sơ đồ Tương tác 07 BRD (Click-to-Zoom, Kéo/Thu phóng toàn màn hình)](07-brd-diagrams.html)**

---

## Kiểm soát Tài liệu (Document Control)

| Phiên bản | Ngày | Tác giả | Nội dung thay đổi | Trạng thái |
| :---: | :---: | :--- | :--- | :---: |
| `1.0` | `2026-12-22` | BA Team (Personal Learning Project) | Phát hành bản BRD chính thức Pha 07 hợp nhất SSOT từ `01-intake.md` v2.7, `01c` v1.4, `01d` v1.0, `01e` v1.1, `01f` v1.2, `02` v1.1, `03` v1.2, `04` v1.3, `05` v1.1 và `06` v1.2; khóa **`CHG-06`** và **`Q-05` Phương án A** (`0 TBD`); kèm 5 sơ đồ SVG tiếng Việt có dấu đầy đủ và trình xem HTML offline. | **`[APPROVED]`** *(2026-12-22)* |

> [!TIP]
> **ĐIỂM BA CẦN XEM KỸ TRƯỚC KHI DUYỆT `GATE 07`**
> 1. **Phạm vi & phân tầng MoSCoW (Mục `5.3`):** Kiểm tra tách bạch rõ **8 nhóm tính năng cốt lõi** (`Must Have` Phase 1A/1B) với nhóm **`Should Have` cuối Phase 1B** (`01d` Chiến lược A) và ranh giới **Out of Scope** (`Phase 2 Web`, `Defer`, `Reject`) để bảo vệ khung **4–6 tuần** (`RSK-05`).
> 2. **26 Yêu cầu Nghiệp vụ Solution-Free (Mục `6.1`, `BR-001`–`BR-026`):** Xác nhận tiêu chí nghiệm thu khớp **`BO-01`–`BO-04`** (tạo `Lead < 30 giây`, giảm `≥ 50%` thời gian nhắc nợ `T-3`, `100%` cảnh báo TSĐB ô tô `T-30`/`T-7`, `≥ 90%` xác nhận `ReminderLog`).
> 3. **Khóa bảo mật `CHG-06` & 18 Quy tắc (Mục `6.2`, `RULE-01`–`RULE-18`):** Kiểm tra ẩn hoàn toàn `CIF`/`SĐT` ở Dashboard/Danh sách; che mặc định **5 trường nhạy cảm** tại Chi tiết KH (`SĐT`, `CIF`, `Mức lương/Thu nhập`, `Dư nợ`, `Số tiền kỳ trả nợ`) + **`1-Tap Unmask`** (tự che sau **30 giây** + `AuditLog` bất biến); chặn Export `RM`; `Team Lead` chỉ xem trên Mobile Phase 1 (`Q-04`/`CR-02`); và chính sách lưu log **`Q-05` Phương án A** (**12 tháng** trực tuyến / **5 năm** thiết kế doanh nghiệp).
> 4. **5 sơ đồ & Ma trận truy vết tổng (Mục `4.2`, `5.2`, `5.4`, Phụ lục `A`):** Mở **[07-brd-diagrams.html](07-brd-diagrams.html)** rà soát trực quan luồng **AS-IS / TO-BE / Use Case** và xác nhận độ phủ **`13/13 REG`** + **`65/65` nhu cầu `05 v1.1`**.
> 5. **Ghi chú quy đổi lợi ích giả lập (Mục `1`):** Đối chiếu chú thích giữa mức **`~650 giờ/năm`** (`04 v1.3`, nền ~30 phút/ngày/RM) và biên **`60–90 phút/ngày`** (`06 v1.2`) để thống nhất khi trình bày thuyết minh.

---

## 1. Tóm tắt Điều hành (Executive Summary)

**Retail RM CRM** là dự án xây dựng ứng dụng di động quản trị quan hệ khách hàng dành cho đội ngũ **Chuyên viên QHKH cá nhân (`RM`)** và **Quản lý nhóm QHKH (`Team Lead`)**, mô phỏng hoạt động tác nghiệp thực tế tại **Khối Khách hàng Cá nhân (Retail Banking — IVB)** trong khuôn khổ dự án cá nhân học tập với **ngân sách 0đ** và lộ trình **4–6 tuần** cho **Phase 1 MVP**. Tài liệu Yêu cầu Nghiệp vụ (BRD) này chuyển hóa toàn bộ kết quả phân tích đã phê duyệt từ `01-intake.md` v2.7 đến `06-deep-analysis.md` v1.2 thành bộ mục tiêu kinh doanh SMART (`BO-01`–`BO-04`), yêu cầu nghiệp vụ phi giải pháp (`BR-001`–`BR-026`), quy tắc nghiệp vụ & tuân thủ (`RULE-01`–`RULE-18`) và yêu cầu phi chức năng (`NFR-01`–`NFR-16`) sẵn sàng bàn giao cho các pha đặc tả chi tiết hạ nguồn.

Trong hiện trạng tác nghiệp mô phỏng, đội ngũ **`RM`** quản lý danh mục **150–300 `KHCN`** và hàng chục **`Lead`** bằng 4–5 công cụ rời rạc (sổ tay giấy, danh bạ điện thoại, bảng tính Excel, Zalo cá nhân và tra cứu máy tính bàn tại chi nhánh). Sự phân mảnh này gây ra **6 điểm đau cốt lõi (`P1`–`P6`)**: rơi rụng `Lead` ngoài hiện trường và bỏ sót lịch hẹn gọi lại; mất dấu **Lịch sử cuộc gọi & Ghi chú sau gọi**; đứt gãy dữ liệu giữa **Giai đoạn 1 (`Lead`)**, **Giai đoạn 2 (Core Banking)** và **Giai đoạn 3 (LOS)**; rà soát nhắc nợ `T-3` thủ công tốn 60–90 phút/ngày và dễ sót sổ tiết kiệm đáo hạn; bỏ sót mốc gia hạn **Giấy biên nhận thế chấp (Giấy đi đường)** (6 tháng/lần) và **Bảo hiểm vật chất ô tô thế chấp**; cùng rủi ro nghiêm trọng về lộ lọt thông tin định danh, thu nhập và dư nợ khách hàng trên thiết bị cá nhân.

Giải pháp được lựa chọn tại `04-solution-proposal.md` v1.3 là **Phương án B (37/40 điểm)** — ứng dụng **Mobile CRM đa nền tảng (Phase 1 — iOS & Android)** theo định hướng **Trợ lý Tác nghiệp & Cảnh báo Đa sản phẩm tinh gọn** (`01d` Chiến lược A), sử dụng kiến trúc tầng giao tiếp mở chuẩn **OpenAPI 3.0** dùng chung cho **Phase 2 Web Portal** và hai lớp bộ điều hợp giả lập (`Mock Core Banking Adapter API` & `Mock LOS Adapter API`). Giải pháp thực thi nghiêm ngặt kiến trúc bảo mật *Privacy-by-Design* (**`CHG-06`** — `REG-INT-03` v1.4), tuân thủ đầy đủ **13/13 quy định pháp lý và quy tắc nội bộ giả lập (`REG-01`–`REG-08`, `REG-INT-01`–`REG-INT-05`)** và khóa chặt chính sách lưu giữ nhật ký **`Q-05` Phương án A** (lưu trực tuyến 12 tháng trên môi trường học tập / đặc tả 5 năm ở thiết kế doanh nghiệp).

Khi hoàn thiện Phase 1 với chi phí tiền mặt **0đ** (ước tính ~120–160 giờ công cá nhân trong 4–6 tuần), dự án kỳ vọng mang lại giá trị đo lường rõ ràng trên kịch bản mô phỏng 1 nhóm bán lẻ (**1 `Team Lead` + 10 `RM`**, **2.000 `KHCN`**, **300 `Khoản vay mua ô tô`**): rút ngắn thao tác tạo `Lead` xuống **< 30 giây**, giảm **≥ 50% thời gian rà soát và gửi nhắc nợ `T-3`** *(~650 giờ/năm theo `04 v1.3` trên mức nền ~30 phút/ngày/RM; có thể đạt ~1.300–1.950 giờ/năm nếu tính theo biên cao 60–90 phút/ngày tại `06 v1.2`)*, đạt **100% cảnh báo đúng hạn `T-30` & `T-7`** cho TSĐB ô tô, bảo toàn **100%** lịch sử khi chuyển đổi `Lead` → `CIF` → Khoản vay IVB, và đạt **0 vi phạm** trên toàn bộ bài kiểm thử phân quyền, che số liệu và tuân thủ.

---

## 2. Bối cảnh Nghiệp vụ (Business Background)

### 2.1 Bối cảnh Nghiệp vụ & Động lực Triển khai

Đội ngũ **`RM`** Khối Khách hàng Cá nhân cần một công cụ di động gọn nhẹ, thao tác nhanh một tay ngoài hiện trường nhưng vẫn đáp ứng tiêu chuẩn bảo mật ngân hàng để quản lý trọn vẹn **Hành trình khách hàng 3 giai đoạn**:

1. **Giai đoạn 1 — Khách hàng tiềm năng (`Lead`, chưa có `CIF`):** Tạo nhanh thông tin cơ bản kèm kiểm tra trùng lặp SĐT cách ly theo `RM`, **Ghi chú giọng nói (`Voice-to-Text Note`)** (chỉ lưu văn bản, không lưu tệp âm thanh), **Lịch hẹn gọi lại (`Next Follow-up Date`)**, cờ **`Opt-out`** tiếp thị và ghi nhận **Lịch sử cuộc gọi & Ghi chú sau gọi** tích hợp **Quick Tags** cùng **Cam kết trả nợ (`Promise-to-Pay`)**.
2. **Giai đoạn 2 — `KHCN` đã mở `CIF`:** Chuyển đổi `Lead` sang trạng thái `Converted` liên kết 1-1 với **`CIF`** không xóa lịch sử cũ, đồng bộ chế độ chỉ đọc (`Read-only`) từ **`Mock Core Banking Adapter API`** để quản lý **Danh mục 4 nhóm sản phẩm** (Khoản vay, Thẻ tín dụng, Tiền gửi/Tiết kiệm, Bảo hiểm Bancassurance), theo dõi **Hồ sơ sau tạo CIF**, và mở rộng tinh gọn ở cuối Phase 1B (*Should Have* — `01d` Chiến lược A) với **Cảnh báo đáo hạn Tiền gửi/Tiết kiệm (`T-7 & T-3`)** và lọc **`Thẻ tín dụng` chưa kích hoạt / Cờ gợi ý bán chéo**.
3. **Giai đoạn 3 — `KHCN` có khoản vay tại IVB:** Đồng bộ chế độ chỉ đọc từ **`Mock LOS Adapter API`** để nắm **Hồ sơ năng lực tài chính & pháp lý (LOS)**, **Nợ quá hạn & Nhóm nợ (1–5)** (**`Highest Debt Group Roll-up`**) và **Lịch trả nợ** chi tiết; kiểm soát sát mốc **Giấy đi đường** (6 tháng/lần) và **Bảo hiểm vật chất ô tô thế chấp** đối với **Khoản vay mua ô tô**; đồng thời tự động hóa **Nhắc nợ tự động T-3** trên **Lịch công việc chuẩn Mobile (`Mobile-first Calendar`)** kèm **Mẫu tin nhắn Zalo cá nhân** 1 chạm.

Bổ sung từ các mốc nghiên cứu đã phê duyệt: **`01d-actor-roleplay-discovery.md` v1.0** (Chiến lược A: 3 Must Have + 3 Should Have), **`01e-repo-benchmark.md` v1.1** (`CR-01`–`CR-07`) và **`01f-market-product-benchmark.md` v1.2** (`BR-prop-01`–`BR-prop-08`).

### 2.2 Tuyên bố Vấn đề (IEEE 29148)

- **Vấn đề của** sự phân mảnh dữ liệu, thao tác thủ công và thiếu công cụ di động chuyên biệt xuyên suốt **Hành trình khách hàng 3 giai đoạn** — từ ghi nhận `Lead` thiếu **Ghi chú giọng nói**, thiếu theo dõi **Hồ sơ sau tạo CIF** và **Danh mục 4 nhóm sản phẩm**, đến thiếu giám sát **Hồ sơ năng lực tài chính & pháp lý (LOS)**, **Lịch trả nợ**, **Giấy đi đường** (6 tháng/lần), **Bảo hiểm vật chất ô tô thế chấp**, **Nhắc nợ tự động T-3** và thiếu cơ chế bảo mật dữ liệu trên thiết bị di động (`REG-01`–`REG-04`, `REG-INT-03`).
- **Ảnh hưởng đến** đội ngũ **`RM`** tác nghiệp ngoài hiện trường, **`Team Lead`** cần giám sát danh mục nhóm theo thời gian thực, và gián tiếp ảnh hưởng đến trải nghiệm cùng quyền riêng tư của **`KHCN`** và **`Lead`**.
- **Tác động là** rơi rụng `Lead` và đứt gãy lịch sử tư vấn khi chuyển sang `CIF`; tốn 60–90 phút/ngày rà soát nhắc nợ thủ công dẫn tới nguy cơ **Nợ quá hạn & Nhóm nợ (1–5)** (`REG-07`); rủi ro pháp lý khi quá hạn **Giấy đi đường** (`REG-05`) hoặc gián đoạn bảo hiểm xe thế chấp; và lỗ hổng lộ lọt thông tin nhạy cảm khi lưu dữ liệu khách hàng trên sổ tay, bảng tính và tin nhắn cá nhân (`REG-01`–`REG-04`).
- **Một giải pháp thành công sẽ** cung cấp ứng dụng **Mobile CRM Phase 1 (ngân sách 0đ, 4–6 tuần)** vận hành theo mô hình **`Online-first`**, hợp nhất **Hành trình khách hàng 3 giai đoạn** qua hai lớp bộ điều hợp giả lập, tự động hóa cảnh báo `T-3` và `T-30`/`T-7` lúc `08:00 ICT` kèm **Mẫu tin nhắn Zalo cá nhân** 1 chạm, đồng thời thực thi chặt chẽ **Phân quyền dữ liệu theo RM (`RM Data Isolation`)**, **Ẩn dữ liệu theo màn hình & Che số liệu tài chính (`CHG-06`)** và **Khóa ứng dụng (PIN / Sinh trắc học)**.

### 2.3 Mục tiêu Kinh doanh SMART (`BO-01`–`BO-04`)

| Mã BO | Mục tiêu Kinh doanh (SMART) | Chỉ số Đo lường (Measure) | Đích Đạt được (Target) | Đơn vị / Chủ sở hữu | Liên kết `01` / `03` |
| :---: | :--- | :--- | :--- | :--- | :--- |
| **`BO-01`** | **Số hóa & tăng tốc thu thập `Lead` và quản trị xuyên suốt 3 giai đoạn** trên Mobile CRM Phase 1 trong khung 4–6 tuần với ngân sách 0đ. | Thời gian tạo mới `Lead` kèm ghi chú giọng nói; tỷ lệ bảo toàn lịch sử khi chuyển đổi `Lead` → `CIF` → Khoản vay IVB; độ phủ tính năng Phase 1. | Tạo `Lead` **`< 30 giây`**; bảo toàn **`100%`** lịch sử ghi chú & cuộc gọi; hoàn tất **`8/8`** nhóm tính năng cốt lõi & **`100%` PASS DoR Gate 4** (chi phí tiền mặt **`0đ`**). | Chủ dự án (PO / BA / Builder) | `OBJ-01`, `OBJ-02`, `SC-01`, `SC-02`, `SC-03`, `SC-06` |
| **`BO-02`** | **Nâng cao năng suất nhắc nợ định kỳ `T-3` và giữ chân khách hàng đa sản phẩm** thông qua tự động hóa cảnh báo và chuẩn hóa quy trình chăm sóc qua Zalo cá nhân. | Thời gian rà soát & gửi nhắc nợ `T-3` (giả lập 20 `KHCN`/ngày); tỷ lệ lượt mở Zalo có ghi nhận trạng thái xác nhận trong `ReminderLog`. | Giảm **`≥ 50%`** thời gian rà soát & gửi nhắc nợ `T-3`; đạt **`≥ 90%`** lượt mở Zalo được xác nhận trong `ReminderLog`; kích hoạt cảnh báo đáo hạn tiết kiệm `T-7`/`T-3` (*Should Have* cuối Phase 1B). | Chủ dự án & Nhóm `RM` / `Team Lead` (mô phỏng) | `OBJ-04`, `SC-04` |
| **`BO-03`** | **Đảm bảo tuân thủ tuyệt đối mốc TSĐB đặc thù `Khoản vay mua ô tô`** và kiểm soát sớm rủi ro chuyển nhóm nợ. | Tỷ lệ `KHCN` vay mua ô tô được cảnh báo đúng mốc `T-30` & `T-7` cho cả **Giấy đi đường** và **Bảo hiểm vật chất ô tô thế chấp**; khả năng nhận diện nhóm nợ cao nhất cấp KH. | **`100%`** khoản vay ô tô đang hiệu lực được cảnh báo đúng hạn **`T-30 & T-7`** (và tự đóng khi tất toán); **`100%`** KH vay hiển thị đúng **Nhóm nợ cao nhất (`1–5`)** & **DPD**. | Chủ dự án & `Team Lead` (mô phỏng) | `OBJ-03`, `SC-05` |
| **`BO-04`** | **Bảo vệ tuyệt đối dữ liệu khách hàng & tuân thủ pháp lý (*Compliance-by-Design*)** ngay từ thiết kế Phase 1. | Số vi phạm rò rỉ chéo `RM`, hiển thị trái phép `CIF`/`SĐT`, tệp ghi âm phát sinh, lỗi Export `RM` và độ phủ `13/13` quy định `REG`. | **`0` vi phạm** trên toàn bộ kịch bản kiểm thử bảo mật (**`RM Data Isolation`**, chặn Export `RM`, che 5 trường nhạy cảm + `1-Tap Unmask` 30s, **`0` tệp ghi âm**, **`0` PII cấm trong mẫu Zalo**); **`100%` ánh xạ `13/13 REG`**. | Chủ dự án (kiêm Kiểm soát Tuân thủ) | `SC-01`, `SC-07`, `CHG-06` |

---

## 3. Phân tích Các bên Liên quan (Stakeholder Analysis)

### 3.1 Ma trận RACI & Danh mục Các bên Liên quan

| Bên liên quan (Stakeholder) | Vai trò trong Dự án Phase 1 | RACI (Yêu cầu / Nghiệm thu) | Phạm vi Dữ liệu & Quyền hạn | Tần suất Giao tiếp | Kênh Ưu tiên |
| :--- | :--- | :---: | :--- | :--- | :--- |
| **Chuyên viên QHKH cá nhân (`RM`)** | Người dùng cuối chính: tạo `Lead`, ghi chú giọng nói, gọi nhanh & ghi chú sau gọi, xem dữ liệu Core/LOS, nhận nhắc nợ `T-3`, gửi **Mẫu tin nhắn Zalo cá nhân**, cập nhật gia hạn TSĐB ô tô. | **C** *(tham vấn)* / **I** *(nhận thông tin)* | Quyền **`Own`**: chỉ xem/thao tác `Lead` & `KHCN` mình phụ trách (**`RM Data Isolation`**); **bị chặn Export Excel/CSV** (`CR-02`). | Hằng ngày *(giả lập trong UAT)* | Thông báo trên Mobile App, Zalo cá nhân (nhận/gửi KH) |
| **Quản lý nhóm QHKH (`Team Lead`)** | Người dùng giám sát: theo dõi phễu `Lead` → `CIF`, **`Stale Lead` (> 5 ngày)**, **`Stage Aging`**, tỷ lệ **`Đã gửi nhắc / Chưa nhắc`**, **Nhóm nợ cao nhất** & TSĐB ô tô toàn nhóm. | **C** *(tham vấn)* / **I** *(nhận báo cáo)* | Quyền **`Team`**: xem báo cáo tổng hợp cả nhóm trên Mobile Phase 1 (**chưa mở Export trên Mobile** theo `Q-04`/`CR-02`; mở Export ở Phase 2 Web Portal). | Hằng ngày / Hằng tuần | Dashboard nhóm trên Mobile App, họp đầu ngày |
| **Khách hàng cá nhân (`KHCN`) / `Lead`** | Đối tượng được quản lý trên CRM và là người nhận cuộc gọi / **Mẫu tin nhắn Zalo cá nhân** nhắc nợ, nhắc gia hạn TSĐB hoặc mời tái tục tiết kiệm. | **I** *(tiếp nhận thông báo)* | Không đăng nhập vào hệ thống; có quyền phản đối tiếp thị (**`Opt-out`** theo `REG-02`). | Theo mốc `T-3`, `T-30`/`T-7`, `Next Follow-up` | Zalo cá nhân, cuộc gọi điện thoại |
| **Chủ dự án (BA / Builder kiêm đại diện Tuân thủ & IT Giả lập)** | Đóng vai trò Product Owner, Business Analyst, kiến trúc sư kỹ thuật, kiểm soát tuân thủ (`13/13 REG`) và vận hành bộ điều hợp giả lập + dữ liệu mẫu ẩn danh. | **A** *(chịu trách nhiệm cuối)* / **R** *(trực tiếp thực thi)* | Toàn quyền cấu hình hệ thống giả lập, nạp dữ liệu mẫu ẩn danh `[Sanitized Mock Data]`, tra cứu **`AuditLog` bất biến**, kích hoạt **`Remote Session Revoke`** và phê duyệt mọi cổng Gate. | Liên tục theo mốc Gate | Tài liệu Markdown `.md`, Prototype HTML, Git / Backlog |

> **Lưu ý mở rộng thực tế tại IVB (Phase 3 — ngoài phạm vi dự án cá nhân Phase 1):** Nếu triển khai thật trong ngân hàng, bắt buộc bổ sung lấy ý kiến và phê duyệt từ **`CNB–BMD`** (Chị Chung — Trưởng đơn vị nghiệp vụ), **`LPD`** (Pháp chế: `REG-01`, `REG-02`, `REG-06`), **`RMD`** (Quản trị rủi ro: `REG-07`, `REG-08`), **`CCAMLD`** (Tuân thủ), **`OPD/IBD`** (Vận hành), **`ITD`** (Hạ tầng, tích hợp lõi & Pentest) và **`A&F`** (ngân sách nếu phát sinh chi phí hạ tầng/ZNS).

### 3.2 Kế hoạch Truyền thông Các bên Liên quan

| Nhóm đối tượng | Nội dung truyền thông chính | Tần suất | Kênh thực hiện | Chủ trì |
| :--- | :--- | :--- | :--- | :--- |
| **`RM`** | Hướng dẫn tạo `Lead` < 30s, quy tắc **`1-Tap Unmask`** (tự che 30s), quy tắc **`Pre-Send Freshness Check`**, xác nhận `ReminderLog` sau khi gửi Zalo và cảnh báo không dùng thiết bị không khóa. | Khi phát hành thử nghiệm & khi cập nhật quy tắc | Hướng dẫn trong ứng dụng (Empty State CTA, tooltip) & tài liệu HDSD ngắn gọn | Chủ dự án (BA) |
| **`Team Lead`** | Tóm tắt chỉ số **`Stale Lead` (> 5 ngày)**, **`Stage Aging`**, tỷ lệ **`Đã gửi nhắc / Chưa nhắc`**, danh sách `DPD > 0` và mốc TSĐB ô tô `T-30`/`T-7` cần đôn đốc. | Hằng ngày (sau `08:00 ICT`) & tổng kết tuần | Dashboard giám sát nhóm trên Mobile App | Chủ dự án (BA) / Hệ thống |
| **`KHCN` / `Lead`** | Tin nhắn nhắc nợ `T-3`, nhắc gia hạn **Giấy đi đường** / **Bảo hiểm vật chất ô tô thế chấp** (`T-30`/`T-7`) và mời tái tục **Tiền gửi/Tiết kiệm** (`T-7`/`T-3`, *Should Have*) chuẩn mực, sạch PII nhạy cảm (`REG-INT-02`, `REG-06`). | Theo lịch đến hạn phát sinh | Zalo cá nhân (1 chạm Copy & mở) hoặc Fallback gọi điện | **`RM`** |
| **Chủ dự án (PO / BA / Builder)** | Báo cáo tiến độ theo cổng Gate (`07` → `13`), kết quả kiểm định `ba-self-verify`, theo dõi rủi ro **`RSK-01`–`RSK-10`** và dung lượng CSDL theo **`Q-05` Phương án A**. | Tại mỗi cổng phê duyệt Gate | `approvals.md`, tài liệu Markdown & Backlog `.xlsx` | Chủ dự án |

---

## 4. Hiện trạng (Current State — AS-IS)

### 4.1 Tổng quan 4 Quy trình Hiện trạng (`PROC-01`–`PROC-04`)

Kế thừa từ `06-deep-analysis.md` v1.2, hiện trạng tác nghiệp mô phỏng gồm 4 quy trình phân mảnh, thiếu tự động hóa và tiềm ẩn rủi ro vi phạm quy định ngân hàng:

| Mã quy trình | Tên quy trình | Tác nhân tham gia | Công cụ AS-IS | Điểm đau | Ước lượng thời lượng / lỗi (giả lập) | Quy định chịu rủi ro |
| :---: | :--- | :--- | :--- | :---: | :--- | :--- |
| **`PROC-01`** | Tiếp nhận, chăm sóc **`Lead`** ngoài hiện trường & ghi chú sau gọi | **`RM`**, **`KHCN`** / **`Lead`** | Sổ tay giấy, ghi chú điện thoại, danh bạ máy | `P1`, `P2`, `P6` | 3–5 phút/`Lead`; ~30–40% quên gọi lại & mất ghi chú | `REG-01`, `REG-02`, `REG-INT-03`, `REG-INT-05` |
| **`PROC-02`** | Chuyển đổi **`Lead` → `CIF`**, theo dõi **Hồ sơ sau tạo CIF** & tra cứu Core/LOS | **`RM`**, Core Banking (PC), LOS (PC) | Nhập lại dòng mới trên Excel; tra cứu thủ công trên PC | `P3`, `P6` | 5–10 phút/lượt đối chiếu 2 hệ thống; đứt gãy 100% lịch sử `Lead` | `REG-01`, `REG-07`, `REG-08`, `REG-INT-05` |
| **`PROC-03`** | Rà soát & nhắc nợ **`T-3`** thủ công qua Zalo, theo dõi cam kết & đáo hạn tiết kiệm | **`RM`**, **`KHCN`** | File Excel tự lọc, soạn/dán Zalo cá nhân thủ công | `P4`, `P6` | 60–90 phút/ngày cho ~20 KH đến hạn; dễ sót KH & nhầm số tiền | `REG-02`, `REG-07`, `REG-INT-01`, `REG-INT-02` |
| **`PROC-04`** | Kiểm soát mốc TSĐB **Khoản vay mua ô tô** & báo cáo giám sát nhóm | **`RM`**, **`Team Lead`** | Excel riêng từng `RM`; gom file tay qua Zalo/Email | `P5`, `P6` | 2–4 giờ/tuần gom báo cáo nhóm; dễ sót hạn **Giấy đi đường** & bảo hiểm xe | `REG-01`, `REG-03`, `REG-05`, `REG-06`, `REG-INT-01`, `REG-INT-04` |

### 4.2 Sơ đồ Quy trình Hiện trạng (AS-IS BPMN)

**Sơ đồ AS-IS 1 — Tiếp nhận `Lead`, gọi điện và tra cứu Core Banking / LOS (`PROC-01` & `PROC-02`):**

[![AS-IS — Quy trình tiếp nhận Lead, gọi điện và tra cứu Core Banking / LOS](diagrams/as-is-hanh-trinh-3-giai-doan.svg)](diagrams/as-is-hanh-trinh-3-giai-doan.svg)

> Nhấp trực tiếp vào hình để mở SVG gốc · **[Phóng to & Kéo/Zoom toàn màn hình](07-brd-diagrams.html#diag-2)** · Mã nguồn: [as-is-hanh-trinh-3-giai-doan.puml](diagrams/as-is-hanh-trinh-3-giai-doan.puml)

**Sơ đồ AS-IS 2 — Nhắc nợ Zalo, kiểm soát TSĐB ô tô và báo cáo `Team Lead` (`PROC-03` & `PROC-04`):**

[![AS-IS — Quy trình nhắc nợ Zalo, kiểm soát TSĐB ô tô và báo cáo Team Lead](diagrams/as-is-nhac-no-va-tsdb-o-to.svg)](diagrams/as-is-nhac-no-va-tsdb-o-to.svg)

> Nhấp trực tiếp vào hình để mở SVG gốc · **[Phóng to & Kéo/Zoom toàn màn hình](07-brd-diagrams.html#diag-3)** · Mã nguồn: [as-is-nhac-no-va-tsdb-o-to.puml](diagrams/as-is-nhac-no-va-tsdb-o-to.puml)

### 4.3 Danh mục Điểm đau Hiện trạng (`P1`–`P6`)

| Mã | Mô tả Điểm đau Hiện trạng | Tác động Kinh doanh | Bên Phản ánh (Raised By) | Nguồn (Source) |
| :---: | :--- | :--- | :--- | :--- |
| **`P1`** | Ghi nhận **`Lead`** và ghi chú ngoài hiện trường rời rạc trên sổ tay/nháp; khó gõ tay dài khi di chuyển; không kiểm tra trùng SĐT và quên **`Next Follow-up Date`** dẫn đến `Stale Lead`. | Rơi rụng cơ hội bán hàng, trùng lặp hồ sơ và mất dữ liệu khi thay thiết bị. | **`RM`**, Chủ dự án (BA) | `01-intake.md` v2.7 (`PP-01`), `01d` v1.0 |
| **`P2`** | Không tự động lưu vết **Lịch sử cuộc gọi & Ghi chú sau gọi** khi gọi từ danh bạ cá nhân; thiếu ghi nhanh **`Quick Tags`** và **`Promise-to-Pay`**. | Dễ quên cam kết thanh toán hoặc yêu cầu bổ sung hồ sơ của **`KHCN`**. | **`RM`**, Chủ dự án (BA) | `01-intake.md` v2.7 (`PP-02`), `01d` v1.0 |
| **`P3`** | Dữ liệu bị chia cắt giữa Core Banking (sản phẩm sau mở `CIF`) và LOS (lương, pháp lý, tài chính, dư nợ, **Lịch trả nợ**) trên máy tính bàn; mất lịch sử `Lead` khi mở `CIF`. | Giảm năng suất tra cứu (5–10 phút/lượt), không có góc nhìn 360° di động và không thấy ngay **Nhóm nợ cao nhất cấp KH**. | **`RM`**, **`Team Lead`** | `01-intake.md` v2.7 (`PP-03`), `03` v1.2 |
| **`P4`** | Rà soát danh sách đến hạn và soạn tin nhắn Zalo nhắc nợ thủ công; không có kiểm tra trạng thái thanh toán trước khi nhắc; dễ bỏ sót **Tiền gửi/Tiết kiệm** đáo hạn `T-7`/`T-3` và **Thẻ tín dụng** chưa kích hoạt. | Tốn 60–90 phút/ngày, dễ nhắc trễ/nhắc nhầm dẫn tới phát sinh **Nợ quá hạn & Nhóm nợ (1–5)** và thất thoát huy động/cơ hội bán chéo. | **`RM`**, **`Team Lead`** | `01-intake.md` v2.7 (`PP-04`), `01d` v1.0 |
| **`P5`** | Tự cộng tay hạn **Giấy đi đường** (6 tháng/lần) và **Bảo hiểm vật chất ô tô thế chấp** trên bảng tính rời; **`Team Lead`** gom báo cáo nhóm thủ công. | Rủi ro pháp lý khi khách lưu thông với giấy tờ hết hạn (`REG-05`), chậm tái tục bảo hiểm và tốn 2–4 giờ/tuần tổng hợp báo cáo nhóm. | **`RM`**, **`Team Lead`** | `01-intake.md` v2.7 (`PP-05`), `06` v1.2 |
| **`P6`** | Lưu thông tin `CIF`, SĐT, mức lương và dư nợ dạng trần trên sổ tay, Excel và điện thoại cá nhân thiếu phân quyền, thiếu khóa ứng dụng và thiếu nhật ký truy cập. | Nguy cơ vi phạm nghiêm trọng `REG-01`, `REG-02`, `REG-03`, `REG-04` và `REG-INT-03` khi thất lạc máy hoặc bị nhìn trộm nơi công cộng. | Chủ dự án (kiêm Kiểm soát Tuân thủ) | `01-intake.md` v2.7 (`PP-06`), `01c` v1.4 |

---

## 5. Trạng thái Tương lai (Future State — TO-BE)

### 5.1 Tổng quan Giải pháp Đề xuất (Phương án B — 37/40 điểm)

Theo quyết định đã phê duyệt tại **`04-solution-proposal.md` v1.3** (Gate 1B), **Retail RM CRM** triển khai **Phương án B — Custom Mobile App 0đ**:

- **Nền tảng kỹ thuật cốt lõi:** Ứng dụng di động đa nền tảng **Flutter (iOS & Android)** theo hệ thống thiết kế **IVB Cobalt Liquid Glass (Chế độ Sáng duy nhất)**; Backend REST API chuẩn **OpenAPI 3.0** chạy trên **Supabase Free-tier (PostgreSQL + Row Level Security)** dùng chung **100%** cho **Phase 2 Web Portal**; thông báo đẩy **FCM HTTP v1** kèm Cron **`08:00 ICT`** (và tác vụ health-check **`07:55 ICT`** ngăn tự tạm dừng); cặp **`Mock Core Banking Adapter API`** & **`Mock LOS Adapter API`** tách lớp theo Adapter Pattern.
- **Tích hợp miễn phí trên thiết bị:** Speech-to-Text native iOS/Android (chỉ lưu văn bản thuần, không lưu tệp âm thanh), gọi điện qua `tel:` URI bắt sự kiện quay lại ứng dụng, và mở nhanh **Zalo cá nhân** (1 chạm Copy + Deep Link / Share Sheet + Fallback gọi điện).
- **Lộ trình phân kỳ Phase 1 (4–6 tuần, bảo vệ tiến độ `RSK-05`):**
  - **Phase 1A (Tuần 1–2):** Nền tảng bảo mật (`App Lock`, `Privacy Blur`, `RM Data Isolation`, ẩn `CIF`/`SĐT`), tạo **`Lead`** < 30 giây + **Ghi chú giọng nói** (nháp RAM 5 phút), gọi nhanh & popup ghi chú sau gọi (`Quick Tags` + `Promise-to-Pay`), `Pin Note` & `Starred`.
  - **Phase 1B — Must Have (Tuần 3–5):** Chuyển đổi `Lead` → `Converted` 1-1 `CIF`, đồng bộ **`Mock Core Banking Adapter API`** & **`Mock LOS Adapter API`** (`Last Synced At`, `Highest Debt Group Roll-up`), **5 trường nhạy cảm che mặc định + `1-Tap Unmask` 30s + `AuditLog` bất biến**, **`Mobile-first Calendar`**, Cron `08:00 ICT` + FCM (`T-3`, `T-30`/`T-7`), `Pre-Send Freshness Check`, **Mẫu tin nhắn Zalo cá nhân** + `ReminderLog`, phân hệ **Khoản vay mua ô tô** (tự đóng khi tất toán), và Dashboard giám sát nhóm **`Team Lead`**.
  - **Phase 1B — Should Have (Tuần 6 / Phase 1.5):** **Cảnh báo đáo hạn Tiền gửi/Tiết kiệm (`T-7 & T-3`)** kèm mẫu tin Zalo mời tái tục (`01d` #4), lọc **`Thẻ tín dụng` chưa kích hoạt & Cờ gợi ý bán chéo** (`01d` #5), tra cứu `AuditLog` & **`Remote Session Revoke`**.
  - **Phase 2 (Sau Phase 1):** **Web Portal** dùng chung 100% Backend REST API OpenAPI 3.0 (mở Export báo cáo tổng hợp cho **`Team Lead`**, Kanban Web, đính kèm chứng từ...).

### 5.2 Sơ đồ Quy trình Tương lai (TO-BE BPMN)

**Sơ đồ TO-BE 1 — Hành trình 3 giai đoạn, bảo mật 5 trường nhạy cảm và ghi chú sau gọi (`PROC-01` & `PROC-02`):**

[![TO-BE — Hành trình 3 giai đoạn, bảo mật 5 trường nhạy cảm và ghi chú sau gọi](diagrams/to-be-hanh-trinh-3-giai-doan.svg)](diagrams/to-be-hanh-trinh-3-giai-doan.svg)

> Nhấp trực tiếp vào hình để mở SVG gốc · **[Phóng to & Kéo/Zoom toàn màn hình](07-brd-diagrams.html#diag-4)** · Mã nguồn: [to-be-hanh-trinh-3-giai-doan.puml](diagrams/to-be-hanh-trinh-3-giai-doan.puml)

**Sơ đồ TO-BE 2 — Cron 08h00, Nhắc nợ T-3, Zalo 1 chạm, TSĐB ô tô và Giám sát `Team Lead` (`PROC-03` & `PROC-04`):**

[![TO-BE — Cron 08h00, Nhắc nợ T-3, Zalo 1 chạm, TSĐB ô tô và Team Lead](diagrams/to-be-nhac-no-zalo-va-tsdb-o-to.svg)](diagrams/to-be-nhac-no-zalo-va-tsdb-o-to.svg)

> Nhấp trực tiếp vào hình để mở SVG gốc · **[Phóng to & Kéo/Zoom toàn màn hình](07-brd-diagrams.html#diag-5)** · Mã nguồn: [to-be-nhac-no-zalo-va-tsdb-o-to.puml](diagrams/to-be-nhac-no-zalo-va-tsdb-o-to.puml)

### 5.3 Phạm vi Giải pháp (In Scope vs. Out of Scope)

Khớp **100%** với `01-intake.md` v2.7 và `06-deep-analysis.md` v1.2 — **không có mục nào mâu thuẫn giữa Trong phạm vi và Ngoài phạm vi**:

**Trong phạm vi Phase 1 — Mobile App (In Scope):**

#### 8 nhóm tính năng cốt lõi (`Must Have` — Phase 1A / 1B)
1. **Quản lý `Lead` & Ghi chú giọng nói:** Tạo nhanh thông tin cơ bản, **Ghi chú giọng nói** (chỉ lưu văn bản, nháp RAM 5 phút), kiểm tra trùng SĐT cách ly `RM`, `Converted` không xóa lịch sử, chỉ báo **`Stage Aging`**.
2. **Hồ sơ & Ghi chú khách hàng:** Lưu trữ ghi chú chăm sóc 360°, **`Pin Note`** (tối đa 2/KH), đánh sao **`Starred`**, màn hình trống có CTA hướng dẫn, bảo toàn `created_by` khi chuyển giao, cờ phản đối tiếp thị **`Opt-out`**.
3. **Lịch sử cuộc gọi & Ghi chú sau gọi:** Gọi nhanh trực tiếp từ ứng dụng, bật popup ghi chú sau gọi tích hợp **`Quick Tags` 1 chạm**, ngày **Cam kết trả nợ (`Promise-to-Pay`)** và giữ ngữ cảnh popup sau Re-Auth.
4. **Theo dõi Hồ sơ sau tạo CIF & Đồng bộ Core giả lập:** Xem tiến độ **Hồ sơ sau tạo CIF** và đồng bộ chỉ đọc **`Mock Core Banking Adapter API`** (`Last Synced At`, **Danh mục 4 nhóm sản phẩm**).
5. **Đồng bộ Hồ sơ LOS giả lập:** Đồng bộ chỉ đọc **`Mock LOS Adapter API`** (**Hồ sơ năng lực tài chính & pháp lý (LOS)**, **Nhóm nợ cao nhất cấp KH**).
6. **Theo dõi Lịch trả nợ:** Tra cứu **Lịch trả nợ** chi tiết từng kỳ (gốc, lãi, ngày đến hạn, trạng thái thanh toán, `DPD`).
7. **Kiểm soát đặc thù Khoản vay mua ô tô:** Theo dõi **Giấy đi đường** (mặc định 6 tháng / chỉnh 1–12 tháng, lưu lịch sử gia hạn) và **Bảo hiểm vật chất ô tô thế chấp** (tự do chọn/nhập hãng), cảnh báo **`T-30` & `T-7`**, tự đóng khi tất toán.
8. **Nhắc nợ tự động T-3 & Mẫu tin nhắn Zalo cá nhân:** Quét tự động `08:00 ICT`, **Lịch công việc chuẩn Mobile** tách nhóm việc, `Pre-Send Freshness Check`, **Mẫu tin nhắn Zalo cá nhân** 1 chạm, Fallback gọi điện và **`ReminderLog`**.

#### Mở rộng đa sản phẩm tinh gọn (`Should Have` — cuối Phase 1B, `01d` Chiến lược A)
- **Cảnh báo đáo hạn Tiền gửi/Tiết kiệm (`T-7 & T-3`):** Hiển thị tách nhóm trên lịch công việc kèm **Mẫu tin nhắn Zalo cá nhân** mời tái tục chuẩn `REG-INT-02`.
- **Thẻ tín dụng & Bán chéo:** Lọc nhanh **`Thẻ tín dụng` chưa kích hoạt** và hiển thị **Cờ gợi ý bán chéo (`Cross-sell Tag`)** trên **Danh mục 4 nhóm sản phẩm**.

#### Giám sát nhóm & Bảo mật
- **Dashboard tổng hợp nhóm `Team Lead`:** Theo dõi `Stale Lead > 5 ngày`, `Stage Aging`, tỷ lệ `Đã gửi nhắc / Chưa nhắc`, nhóm nợ cao nhất & TSĐB `T-30`/`T-7` *(chỉ xem trên Mobile Phase 1 theo `Q-04`/`CR-02`)*.
- **Khóa bảo mật `CHG-06` (`REG-INT-03` v1.4):** Ẩn `CIF`/`SĐT` ở Dashboard/Danh sách; che mặc định 5 trường nhạy cảm tại Chi tiết KH + **`1-Tap Unmask`** (tự che 30 giây + `AuditLog` bất biến); chặn Export `RM`; **`Online-first`** (nháp RAM 5 phút); **`App Lock`** 5 phút, **`Privacy Blur`**, **`Context-Preserving Re-Auth`**, **`Remote Session Revoke`**.
- **Nhập dữ liệu kiểm thử:** Hỗ trợ nhập/import tệp dữ liệu mẫu ẩn danh (`[Sanitized Mock Data]`).

**Ngoài phạm vi Phase 1 (Out of Scope — Khóa chống phình phạm vi):**
- **Chuyển sang Phase 2 (Web Portal):** Phiên bản Website dành cho `RM` và `Team Lead` (kèm tính năng Export báo cáo tổng hợp cho `Team Lead` theo `Q-04`/`CR-02`).
- **Hạng mục Defer sang Phase 2 (`CR-07`, `01d`, `01f`):** Kanban Pipeline đa cột & tùy biến góc nhìn bảng trên Web; đính kèm ảnh/tệp chứng từ vào ghi chú; cấu hình Workflow động & Webhook 2 chiều; bảng ngày lễ động (`Skip Non-Work Days`); Check-in GPS & định vị KH gần đây; quản lý mốc tuân thủ chi tiết cho Vay BĐS (bảo hiểm cháy nổ, tái định giá TSĐB, hồ sơ công chứng); theo dõi tái tục phí năm 2+ Bancassurance & Dashboard KPI cá nhân hóa theo quý.
- **Hạng mục Reject hoàn toàn (`01e`, `01f`):** Email Marketing Campaigns / Mail Merge PDF; Customer Portal / Support Cases; AI tóm tắt cuộc gọi / AI chấm điểm `Lead` / AI Agents tự động gửi tin & đồng bộ Email 2 chiều; đồng bộ ngoại tuyến toàn phần trên máy; tích hợp tổng đài VoIP ghi âm; sơ đồ quan hệ hộ gia đình đa tầng (Household Roll-up).
- **Hệ thống thật & dịch vụ có phí:** Kết nối trực tiếp Core Banking/LOS sản xuất của IVB; kênh Zalo OA/ZNS hoặc SMS Brandname trả phí; khởi tạo `CIF` mới, thẩm định/phê duyệt tín dụng hoặc hạch toán trực tiếp trên ứng dụng.

### 5.4 Sơ đồ & Danh mục Use Case (Common Baseline Factoring)

Do dự án có **6 phân hệ chức năng (> 3 phân hệ)**, sơ đồ áp dụng **Common Baseline Factoring** tách riêng 4 năng lực nền dùng chung (**`UC-CMN-01`–`UC-CMN-04`**) khỏi 16 Use Case nghiệp vụ (**`UC-01`–`UC-16`**):

[![Sơ đồ Use Case Tổng thể — Retail RM CRM](diagrams/use-case-retail-rm-crm.svg)](diagrams/use-case-retail-rm-crm.svg)

> Nhấp trực tiếp vào hình để mở SVG gốc · **[Phóng to & Kéo/Zoom toàn màn hình](07-brd-diagrams.html#diag-1)** · Mã nguồn: [use-case-retail-rm-crm.puml](diagrams/use-case-retail-rm-crm.puml)

| Mã UC | Tên Use Case | Phân hệ | Tác nhân chính | Liên kết `BR` | Ưu tiên |
| :---: | :--- | :--- | :--- | :--- | :---: |
| **`UC-CMN-01`** | Đăng nhập, mở khóa `App Lock` (PIN/Sinh trắc học) & giữ ngữ cảnh Re-Auth | Dùng chung | **`RM`**, **`Team Lead`** | `BR-021`, `BR-005` | Must *(1A)* |
| **`UC-CMN-02`** | Tìm kiếm, lọc, sắp xếp danh mục (ẩn hoàn toàn `CIF` & `SĐT`) | Dùng chung | **`RM`**, **`Team Lead`** | `BR-019`, `BR-024` | Must *(1A)* |
| **`UC-CMN-03`** | Mở xem nhanh **`1-Tap Unmask`** 5 trường nhạy cảm (30 giây + `AuditLog`) | Dùng chung | **`RM`** | `BR-009`, `BR-020` | Must *(1B)* |
| **`UC-CMN-04`** | Tra cứu `AuditLog` bất biến & kích hoạt **`Remote Session Revoke`** | Dùng chung | **Chủ dự án (Tuân thủ)** | `BR-022` | Should *(1B)* |
| **`UC-01`** | Tạo mới **`Lead`**, kiểm tra trùng SĐT cách ly `RM`, `Next Follow-up Date` & `Opt-out` | GĐ1 — `Lead` | **`RM`** | `BR-001`, `BR-002` | Must *(1A)* |
| **`UC-02`** | Ghi nhận **Ghi chú giọng nói** (chỉ văn bản) & giữ nháp RAM 5 phút | GĐ1 — `Lead` | **`RM`** | `BR-003` | Must *(1A)* |
| **`UC-03`** | Gọi nhanh & bật popup **Ghi chú sau gọi** (`Quick Tags` + **`Promise-to-Pay`**) | GĐ1 — `Lead` | **`RM`**, **`KHCN`** | `BR-004`, `BR-005` | Must *(1A)* |
| **`UC-04`** | Quản lý ghi chú 360°, **`Pin Note`** (tối đa 2/KH), **`Starred`** & Empty State CTA | GĐ1 — Hồ sơ | **`RM`** | `BR-006` | Must *(1A)* |
| **`UC-05`** | Chuyển đổi **`Lead` → `Converted`** liên kết 1-1 **`CIF`** bảo toàn lịch sử & **`Stage Aging`** | GĐ2 — Vòng đời | **`RM`** | `BR-007` | Must *(1B)* |
| **`UC-06`** | Đồng bộ & xem **Danh mục 4 nhóm sản phẩm**, **Hồ sơ sau tạo CIF** (`Read-only`, `Last Synced At`) | GĐ2 — Core | **`RM`**, Core giả lập | `BR-008`, `BR-026` | Must *(1B)* |
| **`UC-07`** | Đồng bộ & xem **Hồ sơ LOS**, **Lịch trả nợ** & **Nhóm nợ cao nhất cấp KH** | GĐ3 — LOS | **`RM`**, LOS giả lập | `BR-009`, `BR-010`, `BR-026` | Must *(1B)* |
| **`UC-08`** | Nhập / Import dữ liệu kiểm thử ẩn danh (`[Sanitized Mock Data]`) | Hỗ trợ giả lập | **Chủ dự án (Builder)** | `BR-023` | Must *(1B)* |
| **`UC-09`** | Quét lịch **`08:00 ICT`** (health-check `07:55`), tự đóng khi tất toán, gắn `Stale Lead` & đẩy thông báo | Nhắc hạn | Bộ lập lịch & FCM | `BR-011`, `BR-015`, `BR-026` | Must *(1B)* |
| **`UC-10`** | Xem **Lịch công việc chuẩn Mobile** tuần/tháng tách rõ từng nhóm việc | Nhắc hạn | **`RM`** | `BR-012` | Must *(1B)* |
| **`UC-11`** | **`Pre-Send Freshness Check`**, sinh **Mẫu tin nhắn Zalo cá nhân** 1 chạm, Fallback gọi & **`ReminderLog`** | Nhắc hạn | **`RM`**, **`KHCN`**, LOS giả lập | `BR-013`, `BR-014` | Must *(1B)* |
| **`UC-12`** | Theo dõi & gia hạn **Giấy đi đường** (mặc định 6 tháng, chỉnh 1–12) và **Bảo hiểm vật chất ô tô thế chấp** (`T-30`/`T-7`) | TSĐB ô tô | **`RM`**, Bộ lập lịch | `BR-015`, `BR-016` | Must *(1B)* |
| **`UC-13`** | Cảnh báo đáo hạn **Tiền gửi/Tiết kiệm (`T-7 & T-3`)** & mẫu Zalo mời tái tục | Đa SP *(Should)* | **`RM`**, **`KHCN`**, Core giả lập, Bộ lập lịch | `BR-017` | Should *(Cuối 1B)* |
| **`UC-14`** | Lọc **`Thẻ tín dụng` chưa kích hoạt** & xem **Cờ gợi ý bán chéo (`Cross-sell Tag`)** | Đa SP *(Should)* | **`RM`**, Core giả lập | `BR-018` | Should *(Cuối 1B)* |
| **`UC-15`** | Giám sát phễu `Lead` → `CIF`, **`Stale Lead`**, **`Stage Aging`** & tỷ lệ **`Đã gửi nhắc / Chưa nhắc`** | Giám sát nhóm | **`Team Lead`** | `BR-024`, `BR-025` | Must *(1B)* |
| **`UC-16`** | Giám sát **Nhóm nợ cao nhất** (`DPD > 0`) & mốc TSĐB ô tô `T-30`/`T-7` toàn nhóm | Giám sát nhóm | **`Team Lead`** | `BR-025` | Must *(1B)* |

---

## 6. Yêu cầu Nghiệp vụ, Quy tắc Nghiệp vụ & Yêu cầu Phi chức năng

### 6.1 Yêu cầu Nghiệp vụ Solution-Free (`BR-001`–`BR-026`)

> **Nguyên tắc biên soạn:** Toàn bộ `BR-001`–`BR-026` được viết thuần túy theo **ngôn ngữ giá trị nghiệp vụ (WHAT)** — mô tả năng lực nghiệp vụ cần có và giá trị mang lại, **tuyệt đối không nhúng chi tiết kỹ thuật triển khai** (tên bảng/cột cơ sở dữ liệu, giao diện lập trình, thư viện giao diện hay giao thức). Chi tiết ràng buộc và giải pháp kỹ thuật nằm tại Mục `5.1`, `6.2` (`RULE-xx`) và `6.3` (`NFR-xx`).

| Mã BR | Yêu cầu Nghiệp vụ (Solution-Free — WHAT) | Liên kết BO | Nguồn (`05 v1.1` / `06 v1.2` / `CR` / `BR-prop`) | Ưu tiên & Giai đoạn | Tiêu chí Nghiệm thu Nghiệp vụ |
| :---: | :--- | :---: | :--- | :---: | :--- |
| **`BR-001`** | **`RM`** cần tạo nhanh hồ sơ **Khách hàng tiềm năng (`Lead`)** ngoài hiện trường (họ tên, số điện thoại, sản phẩm quan tâm, trạng thái chăm sóc), gắn **Lịch hẹn gọi lại (`Next Follow-up Date`)** và ghi nhận cờ từ chối tiếp thị **`Opt-out`** để không bỏ sót cơ hội bán hàng và tôn trọng quyền phản đối của khách hàng. | `BO-01`, `BO-04` | `BN-01`, `SN-01`, `UN-01`, `GAP-01`, `01d` Must #1/#3 | **Must Have** *(Phase 1A)* | Hoàn tất tạo mới `Lead` trong `< 30 giây`; hiển thị được ngày hẹn gọi lại và trạng thái `Opt-out` trên hồ sơ. |
| **`BR-002`** | Đơn vị nghiệp vụ cần kiểm tra trùng lặp số điện thoại trước khi lưu **`Lead`** trong phạm vi cách ly theo từng **`RM`** để ngăn tạo hồ sơ rác mà vẫn bảo mật tuyệt đối thông tin khách hàng của đồng nghiệp. | `BO-01`, `BO-04` | `BN-01`, `SN-11`, `UN-01`, `GAP-01`, `BR-prop-03` | **Must Have** *(Phase 1A)* | Trùng hồ sơ của chính `RM` → gợi ý mở hồ sơ cũ; trùng hồ sơ của `RM` khác → chỉ thông báo trung lập liên hệ `Team Lead`, không lộ tên KH hay `RM` phụ trách. |
| **`BR-003`** | **`RM`** cần nhập ghi chú nhu cầu khách hàng bằng **Ghi chú giọng nói (`Voice-to-Text Note`)** tiếng Việt chỉ lưu dạng văn bản thuần, cho phép sửa lại trước khi lưu và giữ tạm bản nháp khi mất kết nối ngắn hạn để giảm thao tác gõ tay mà không phát sinh rủi ro lưu tệp ghi âm. | `BO-01`, `BO-04` | `BN-01`, `SN-01`, `SN-11`, `UN-02`, `GAP-01`, `BR-prop-01` | **Must Have** *(Phase 1A)* | Hỗ trợ chuyển giọng nói thành văn bản ≤ 60 giây; `0` tệp ghi âm được lưu; khôi phục được bản nháp khi rớt mạng trong vòng 5 phút Timeout. |
| **`BR-004`** | **`RM`** cần khởi tạo cuộc gọi trực tiếp từ danh sách hoặc chi tiết khách hàng và tự động được nhắc ghi **Ghi chú sau gọi** tích hợp thẻ chọn nhanh (`Quick Tags`) cùng ngày **Cam kết trả nợ (`Promise-to-Pay`)** để lưu vết tương tác ngay trong 3 giây và theo dõi tới ngày thanh toán. | `BO-01`, `BO-02` | `BN-02`, `SN-02`, `UN-03`, `GAP-02`, `01d` Must #2 | **Must Have** *(Phase 1A)* | Ghi nhận đủ thời điểm gọi, thẻ kết quả và ngày cam kết trả nợ (nếu có) trên dòng thời gian chăm sóc khách hàng. |
| **`BR-005`** | **`RM`** cần được giữ nguyên ngữ cảnh hộp thoại ghi chú đang mở nếu ứng dụng tự khóa trong lúc gọi điện hoặc chuyển ứng dụng để không bị mất nội dung chăm sóc dở dang khi xác thực mở khóa lại. | `BO-01`, `BO-04` | `BN-02`, `SN-02`, `UN-03`, `GAP-02`, `BR-prop-02` | **Must Have** *(Phase 1A)* | Sau khi mở khóa lại phiên, đúng hộp thoại ghi chú của khách hàng đang thao tác được khôi phục nguyên trạng. |
| **`BR-006`** | **`RM`** cần quản lý tập trung lịch sử ghi chú 360°, **Ghim ghi chú quan trọng (`Pin Note`)**, **Đánh dấu sao KH ưu tiên (`Starred`)**, có màn hình trống kèm hướng dẫn tạo `Lead` và bảo toàn người tạo gốc khi chuyển giao phụ trách để tra cứu nhanh điểm trọng yếu trước mỗi lần liên hệ. | `BO-01` | `BN-03`, `SN-03`, `UN-04`, `GAP-03`, `CR-03`, `BR-prop-08` | **Must Have** *(Phase 1A)* | Tối đa 2 ghi chú ghim trên mỗi KH; lọc nhanh được nhóm KH ưu tiên; giữ nguyên định danh người tạo ban đầu sau khi đổi người phụ trách. |
| **`BR-007`** | Đơn vị nghiệp vụ cần chuyển đổi **`Lead`** đã mở **`CIF`** sang trạng thái **`Converted`** liên kết một–một mà không xóa bản ghi cũ, đồng thời hiển thị chỉ báo **Thời gian tồn đọng hồ sơ (`Stage Aging`)** để bảo toàn toàn bộ lịch sử tư vấn và phát hiện sớm hồ sơ bị kẹt. | `BO-01` | `BN-03`, `SN-03`, `UN-05`, `GAP-03`, `CR-01`, `CR-04` | **Must Have** *(Phase 1B)* | **`100%`** ghi chú và lịch sử cuộc gọi của `Lead` được kế thừa sau chuyển đổi; hiển thị số ngày ở trạng thái hiện tại trên thẻ hồ sơ. |
| **`BR-008`** | **`RM`** cần tra cứu chế độ chỉ đọc **Danh mục 4 nhóm sản phẩm** (Khoản vay, Thẻ tín dụng, Tiền gửi/Tiết kiệm, Bảo hiểm Bancassurance) và tiến độ **Hồ sơ sau tạo CIF** đồng bộ từ bộ điều hợp Core Banking giả lập kèm mốc thời gian đồng bộ gần nhất để nắm bức tranh tổng thể và độ tươi dữ liệu. | `BO-01` | `BN-04`, `SN-03`, `SN-12`, `UN-06`, `GAP-04`, `BR-prop-05` | **Must Have** *(Phase 1B)* | Hiển thị đủ 4 nhóm sản phẩm, trạng thái hồ sơ sau tạo `CIF` và nhãn mốc đồng bộ gần nhất trên mọi hồ sơ đã đồng bộ. |
| **`BR-009`** | **`RM`** cần tra cứu chế độ chỉ đọc **Hồ sơ năng lực tài chính & pháp lý (LOS)** gồm mức lương/thu nhập, tình trạng pháp lý, tình trạng tài chính, dư nợ và mốc đồng bộ gần nhất từ bộ điều hợp LOS giả lập để giám sát chất lượng khách hàng sau giải ngân. | `BO-01`, `BO-03` | `BN-05`, `SN-03`, `SN-11`, `UN-07`, `GAP-05` | **Must Have** *(Phase 1B)* | Không cho phép `RM` sửa đè các chỉ tiêu từ LOS; mọi chỉ tiêu nhạy cảm mặc định ở trạng thái che bảo vệ. |
| **`BR-010`** | **`RM`** cần theo dõi **Lịch trả nợ** chi tiết từng kỳ (gốc, lãi, ngày đến hạn, số ngày quá hạn, trạng thái thanh toán) và nhìn thấy **Nhóm nợ cao nhất cấp khách hàng (`1–5`)** để ưu tiên tiếp cận các khoản vay có nguy cơ chuyển nhóm nợ. | `BO-03` | `BN-05`, `SN-03`, `UN-08`, `GAP-05`, `BR-prop-04` | **Must Have** *(Phase 1B)* | Hiển thị đúng nhóm nợ cao nhất xuyên suốt mọi khoản vay của khách hàng và sắp xếp ưu tiên theo mức độ quá hạn giảm dần. |
| **`BR-011`** | Đơn vị nghiệp vụ cần hệ thống tự động rà soát hằng ngày vào đầu giờ sáng (**08:00 ICT**) để phát hiện danh sách **`KHCN`** đến hạn trả nợ **`T-3`**, mốc TSĐB ô tô **`T-30`/`T-7`**, hồ sơ **`Stale Lead` (> 5 ngày chưa tương tác)** và gửi cảnh báo chủ động kèm số lượng cho **`RM`**. | `BO-02`, `BO-03` | `BN-06`, `SN-04`, `UN-09`, `GAP-06`, `01d` Must #1 | **Must Have** *(Phase 1B)* | Thông báo phát đúng lịch hằng ngày, thể hiện chính xác số lượng và danh sách cần xử lý theo thứ tự rủi ro giảm dần. |
| **`BR-012`** | **`RM`** cần xem **Lịch công việc chuẩn Mobile (`Mobile-first Calendar`)** dạng tuần/tháng vuốt ngang có phân tách rõ từng nhóm việc theo ngày (Nhắc nợ `T-3`, Hạn TSĐB ô tô, Lịch hẹn gọi lại, và Đáo hạn tiết kiệm) để lập kế hoạch tác nghiệp đầu ngày trực quan trên điện thoại. | `BO-02` | `BN-06`, `SN-04`, `UN-09`, `GAP-06`, `CR-05` | **Must Have** *(Phase 1B)* | Bấm vào từng ngày hiển thị tách riêng từng nhóm việc thay vì gộp phẳng, hỗ trợ chuyển nhanh tới tác nghiệp khách hàng. |
| **`BR-013`** | Đơn vị nghiệp vụ cần tự động kiểm tra tươi trạng thái thanh toán của kỳ trả nợ ngay trước khi mở mẫu nhắc và chặn nhắc nợ nếu kỳ đó đã thanh toán, đồng thời cho phép **`RM`** ghi nhận tình huống *"Khách hàng báo đã nộp tiền — Chờ đối soát"* để tránh nhắc nhầm gây giảm trải nghiệm. | `BO-02` | `BN-07`, `SN-04`, `UN-10`, `GAP-07`, `BR-prop-05` | **Must Have** *(Phase 1B)* | Khóa thao tác gửi nhắc khi kỳ nợ đã thanh toán; lưu được trạng thái chờ đối soát vào nhật ký nhắc nợ. |
| **`BR-014`** | **`RM`** cần hệ thống tự động sinh **Mẫu tin nhắn Zalo cá nhân** lịch sự, sạch dữ liệu định danh/tài chính nhạy cảm, hỗ trợ sao chép 1 chạm mở nhanh Zalo cá nhân kèm phương án dự phòng gọi điện khi số điện thoại chưa có Zalo, và nhắc xác nhận kết quả gửi 1 chạm vào nhật ký nhắc nợ. | `BO-02`, `BO-04` | `BN-07`, `SN-04`, `SN-10`, `UN-10`, `GAP-07`, `BR-prop-06` | **Must Have** *(Phase 1B)* | Hoàn tất chuẩn bị tin nhắn ≤ 2 chạm; không chứa dữ liệu cấm trong mẫu tin; ghi nhận đạt `≥ 90%` lượt mở Zalo vào nhật ký nhắc nợ. |
| **`BR-015`** | **`RM`** cần theo dõi và nhận **Cảnh báo mốc TSĐB ô tô (`T-30 & T-7`)** cho **Giấy biên nhận thế chấp (Giấy đi đường)** (chu kỳ mặc định 6 tháng, cho phép điều chỉnh 1–12 tháng, lưu lịch sử từng lần gia hạn) và tự động đóng cảnh báo khi khoản vay tất toán để không sót nghĩa vụ pháp lý khi lưu thông. | `BO-03` | `BN-08`, `SN-05`, `SN-11`, `UN-11`, `GAP-08`, `BR-prop-07` | **Must Have** *(Phase 1B)* | **`100%`** khoản vay ô tô đang hiệu lực được cảnh báo đúng hai mốc `T-30` & `T-7`; lịch sử gia hạn giữ nguyên chỉ đọc sau tất toán. |
| **`BR-016`** | **`RM`** cần theo dõi hạn tái tục và nhận cảnh báo **`T-30 & T-7`** cho **Bảo hiểm vật chất ô tô thế chấp**, cho phép lựa chọn hoặc nhập tự do nhiều công ty bảo hiểm và sinh nội dung nhắc tái tục trung lập không ép mua qua ngân hàng. | `BO-03`, `BO-04` | `BN-08`, `SN-05`, `SN-10`, `UN-11`, `GAP-08` | **Must Have** *(Phase 1B)* | Trường nhà cung cấp bảo hiểm không khóa cứng một đối tác; nội dung nhắc tái tục không chứa ngôn từ ràng buộc mua bảo hiểm qua ngân hàng. |
| **`BR-017`** | **`RM`** cần nhận **Cảnh báo đáo hạn Tiền gửi/Tiết kiệm (`T-7 & T-3`)** hiển thị tách nhóm trên lịch công việc kèm **Mẫu tin nhắn Zalo cá nhân** mời tái tục chuẩn mực để chủ động giữ chân dòng tiền huy động mà không phát sinh chi phí tích hợp mới. | `BO-02` | `BN-13`, `SN-15`, `UN-19`, `GAP-12`, `01d` Should #4 | **Should Have** *(Cuối Phase 1B)* | Cảnh báo đúng hai mốc `T-7` & `T-3` từ ngày đáo hạn của bộ điều hợp Core giả lập; mẫu tin tuân thủ chuẩn sạch dữ liệu nhạy cảm. |
| **`BR-018`** | **`RM`** cần lọc nhanh nhóm **`KHCN`** có **`Thẻ tín dụng` chưa kích hoạt** và xem **Cờ gợi ý bán chéo (`Cross-sell Tag`)** trên **Danh mục 4 nhóm sản phẩm** để ưu tiên tư vấn tăng tỷ lệ kích hoạt và bán chéo. | `BO-02` | `BN-14`, `SN-15`, `UN-20`, `GAP-13`, `01d` Should #5 | **Should Have** *(Cuối Phase 1B)* | Lọc chính xác khách hàng chưa kích hoạt thẻ hoặc mới sử dụng 1/4 nhóm sản phẩm mà không làm chậm luồng cốt lõi. |
| **`BR-019`** | Đơn vị nghiệp vụ cần áp dụng cơ chế ẩn hoàn toàn mã **`CIF`** và số điện thoại tại màn hình tổng quan và danh sách khách hàng (chỉ giữ nút tác nghiệp nhanh gọi điện và Zalo) nhằm loại bỏ rủi ro lộ thông tin khi **`RM`** làm việc ở nơi công cộng. | `BO-04` | `BN-09`, `SN-06`, `SN-09`, `UN-12`, `GAP-09`, `CHG-06` | **Must Have** *(Phase 1A)* | `0` ký tự `CIF` hay số điện thoại hiển thị dạng văn bản trên Dashboard và Danh sách khách hàng. |
| **`BR-020`** | Đơn vị nghiệp vụ cần che mặc định đúng **5 trường dữ liệu nhạy cảm** tại màn hình Chi tiết khách hàng (số điện thoại, mã `CIF`, mức lương/thu nhập, dư nợ, số tiền kỳ trả nợ), cho phép **`RM`** mở xem nhanh bằng **1 nút bấm (`1-Tap Unmask`)** kèm ghi nhật ký bảo mật bất biến và tự động che lại sau **30 giây**. | `BO-04` | `BN-09`, `SN-06`, `SN-10`, `UN-07`, `UN-12`, `GAP-09`, `CR-06`, `CHG-06` | **Must Have** *(Phase 1B)* | Cả 5 trường đều bị che mặc định khi mở hồ sơ; mỗi lượt bỏ che ghi 1 dòng nhật ký không thể sửa/xóa và tự động che lại đúng sau 30 giây. |
| **`BR-021`** | Đơn vị nghiệp vụ cần bảo vệ phiên làm việc trên thiết bị di động bằng **`App Lock`** (PIN 6 số hoặc Sinh trắc học) tự kích hoạt sau **5 phút** nhàn rỗi, che mờ màn hình xem trước khi chuyển ứng dụng (`Privacy Blur`) và vận hành theo **Kiến trúc trực tuyến ưu tiên (`Online-first`)** không lưu dữ liệu khách hàng nhạy cảm lâu dài xuống thiết bị. | `BO-04` | `BN-09`, `SN-06`, `SN-09`, `UN-12`, `GAP-09`, `BR-prop-01`, `CHG-06` | **Must Have** *(Phase 1A)* | Ứng dụng tự khóa đúng mốc 5 phút nhàn rỗi; ảnh chụp trình chuyển đổi ứng dụng bị làm mờ; bản nháp tạm trong bộ nhớ tự hủy khi hết hạn phiên. |
| **`BR-022`** | Chủ dự án (đại diện Kiểm soát Tuân thủ) cần khả năng tra cứu nhật ký bảo mật bất biến (xem chi tiết, bỏ che 5 trường, sao chép mẫu tin Zalo, khóa/thu hồi phiên, chuyển giao phụ trách) và thu hồi phiên làm việc từ xa khi thiết bị bị thất lạc để đảm bảo khả năng truy vết và phản ứng sự cố. | `BO-04` | `BN-09`, `SN-09`, `SN-10`, `UN-17`, `GAP-14` | **Should Have** *(Phase 1B)* | Sau khi thu hồi phiên từ xa, thiết bị cũ không thể tiếp tục truy cập dữ liệu; nhật ký bảo mật không cho phép chỉnh sửa hay xóa bỏ. |
| **`BR-023`** | Chủ dự án (đại diện Vận hành Giả lập) cần khả năng nhập/import tập dữ liệu mẫu ẩn danh vào môi trường học tập để mô phỏng đầy đủ 3 giai đoạn khách hàng, kiểm chứng các kịch bản nhắc hạn, tất toán và phân quyền mà không dùng dữ liệu khách hàng thật. | `BO-01`, `BO-04` | `BN-04`, `BN-05`, `SN-12`, `UN-16`, `GAP-04` | **Must Have** *(Phase 1B)* | Nhập thành công dữ liệu mẫu chuẩn hóa cho cả 3 giai đoạn; **`100%`** dữ liệu kiểm thử là dữ liệu giả lập đã ẩn danh. |
| **`BR-024`** | Đơn vị nghiệp vụ cần áp dụng phân quyền dữ liệu nghiêm ngặt theo **2 vai trò** (**`RM`** chỉ quản lý danh mục của mình; **`Team Lead`** xem tổng hợp nhóm mình) và **chặn hoàn toàn quyền xuất tệp Excel/CSV đối với `RM`**, trong khi **`Team Lead`** chỉ xem trực quan trên Mobile ở Phase 1 (mở xuất báo cáo ở Phase 2 Web). | `BO-04` | `BN-09`, `BN-10`, `SN-07`, `SN-09`, `GAP-09`, `GAP-10`, `CR-02`, `Q-04` | **Must Have** *(Phase 1A/1B)* | **`RM`** không xem được hồ sơ của `RM` khác và không thể xuất tệp dưới mọi hình thức; **`Team Lead`** xem đủ số liệu nhóm nhưng không có nút xuất trên Mobile Phase 1. |
| **`BR-025`** | **`Team Lead`** cần bảng điều khiển tổng hợp theo thời gian thực về tiến độ chuyển đổi `Lead` → `CIF`, danh sách **`Stale Lead` (> 5 ngày)**, nhãn **`Stage Aging`**, tỷ lệ **`Đã gửi nhắc / Chưa nhắc`** của từng **`RM`**, cùng danh sách khách hàng có **Nhóm nợ cao nhất** / quá hạn và mốc TSĐB ô tô sắp hết hạn để điều phối nhóm kịp thời. | `BO-02`, `BO-03` | `BN-10`, `SN-07`, `UN-13`, `UN-14`, `GAP-10`, `01d` Should #6, `CR-04` | **Must Have** *(Phase 1B)* | Dữ liệu tổng hợp khớp 100% trạng thái tác nghiệp thực tế của các `RM` trong nhóm mà không cần gom báo cáo thủ công. |
| **`BR-026`** | Đơn vị nghiệp vụ cần nền tảng tích hợp tách lớp theo chuẩn mở dùng chung giữa ứng dụng di động Phase 1 và cổng thông tin Web Phase 2, duy trì ổn định trên ngân sách **0đ** để bảo vệ khả năng mở rộng lâu dài và thay thế nguồn dữ liệu lõi mà không phải xây lại nghiệp vụ. | `BO-01` | `BN-11`, `SN-13`, `SN-14`, `UN-18`, `GAP-11`, `GAP-14` | **Should/Could Have** *(Phase 1B)* | Hợp đồng giao tiếp dùng chung được cho Phase 2 Web; nguồn dữ liệu giả lập có thể thay thế ở tầng trung gian mà không đổi luồng người dùng. |

> *Ghi chú phạm vi ngoài Phase 1:* Nhu cầu **`BN-12`**, **`SN-08`**, **`UN-15`** và khoảng cách **`GAP-15`** (Web Portal Phase 2, danh mục Defer & Reject) được khóa chặt tại Mục `5.3` và truy vết riêng tại dòng khóa phạm vi **`OOS-P2`** ở Phụ lục A.

### 6.2 Quy tắc Nghiệp vụ & Tuân thủ (`RULE-01`–`RULE-18`)

> **Tuân thủ Unified ID Schema:** Tuyệt đối **không dùng tiền tố `BR-`** cho Quy tắc Nghiệp vụ; mọi quy tắc, ngưỡng, điều kiện phân quyền và ràng buộc pháp lý đều dùng mã **`RULE-01`–`RULE-18`**.

| Mã RULE | Nội dung Quy tắc Nghiệp vụ | Liên kết BR | Nguồn (`REG` / Quyết định) | Trạng thái |
| :---: | :--- | :--- | :--- | :---: |
| **`RULE-01`** | **Phân quyền dữ liệu theo RM (`RM Data Isolation`):** Mỗi **`RM`** chỉ được xem và thao tác trên danh mục **`Lead`** & **`KHCN`** do mình phụ trách; **`Team Lead`** chỉ xem tổng hợp thuộc nhóm mình quản lý. Tuyệt đối cấm truy cập chéo dữ liệu giữa các `RM`. | `BR-002`, `BR-024`, `BR-025` | `REG-01`, `REG-INT-03` (`01c` v1.4), `Q-03: A` | Đã chốt |
| **`RULE-02`** | **Chặn xuất dữ liệu (`Export Restriction`):** Cấm hoàn toàn tính năng xuất tệp **Excel/CSV** đối với vai trò **`RM`** ở cả giao diện lẫn tầng dịch vụ. **`Team Lead`** chỉ xem trực quan trên Mobile App Phase 1; tính năng xuất báo cáo tổng hợp chỉ được xem xét mở ở **Phase 2 Web Portal**. | `BR-024`, `BR-025` | `REG-01`, `REG-02`, `REG-INT-03`, `CR-02`, `Q-04` | Đã chốt |
| **`RULE-03`** | **Ẩn dữ liệu theo màn hình (`Screen-level Privacy`):** Ẩn hoàn toàn mã **`CIF`** và số điện thoại ở **Dashboard** và **Danh sách KH**; chỉ cung cấp nút tác nghiệp nhanh (gọi điện và mở Zalo). | `BR-019` | `REG-01`, `REG-INT-03` v1.4 (`CHG-06`) | Đã chốt |
| **`RULE-04`** | **Che mặc định 5 trường nhạy cảm & `1-Tap Unmask`:** Tại **Chi tiết KH**, che mặc định đúng **5 trường (`SĐT`, `CIF`, `Mức lương/Thu nhập`, `Dư nợ`, `Số tiền kỳ trả nợ`)**. Hỗ trợ **1 nút bấm mở xem nhanh (`1-Tap Unmask`)** kèm ghi dòng **`AuditLog` bất biến** (`user_id`, `customer_id`, `field_name`, `timestamp`) và **tự động che lại sau 30 giây**. | `BR-009`, `BR-020` | `REG-01`, `REG-02`, `REG-INT-03` v1.4, `CR-06`, `CHG-06` | Đã chốt |
| **`RULE-05`** | **Chính sách `Online-first`, Khóa ứng dụng & `Privacy Blur`:** Không lưu dữ liệu KH nhạy cảm dạng plaintext lâu dài xuống thiết bị; bản nháp ghi chú tạm khi rớt mạng chỉ giữ trong RAM và **tự hủy đúng khi hết Timeout 5 phút** hoặc đăng xuất. **`App Lock`** (**PIN 6 số / Sinh trắc học**) tự kích hoạt sau **5 phút** nhàn rỗi; bắt buộc làm mờ ảnh xem trước App Switcher (`Privacy Blur`), giữ ngữ cảnh popup đang mở sau Re-Auth và hỗ trợ **`Remote Session Revoke`**. | `BR-003`, `BR-005`, `BR-021`, `BR-022` | `REG-02`, `REG-03`, `REG-04`, `REG-INT-03`, `REG-INT-05`, `BR-prop-01/02` | Đã chốt |
| **`RULE-06`** | **Quy tắc `Voice-to-Text Note`:** Chỉ sử dụng nhận dạng giọng nói native miễn phí của hệ điều hành (giới hạn khuyến nghị **≤ 60 giây/lượt**), **chỉ lưu văn bản đã chuyển đổi**, tuyệt đối **cấm lưu tệp ghi âm** hoặc thu âm cuộc gọi nền. | `BR-003` | `REG-02`, `REG-INT-05` (`01c` v1.4), `RSK-03` | Đã chốt |
| **`RULE-07`** | **Chuyển đổi `Lead` → `CIF` không xóa lịch sử & `Stage Aging`:** Khi `Lead` mở `CIF`, chuyển bản ghi sang trạng thái **`Converted`** (tuyệt đối không xóa vật lý), liên kết **1-1** với `CIF` và kế thừa **100%** lịch sử ghi chú & cuộc gọi; bảo toàn `created_by` khi chuyển giao `rm_id`. Hồ sơ hiển thị số ngày ở trạng thái hiện tại (**`Stage Aging`**). | `BR-004`, `BR-006`, `BR-007` | `REG-01`, `REG-03`, `REG-INT-05`, `CR-01`, `CR-04`, `BR-prop-08` | Đã chốt |
| **`RULE-08`** | **Kiểm tra trùng lặp SĐT cách ly `RM`:** Chuẩn hóa SĐT trước khi kiểm tra trùng; nếu trùng hồ sơ của chính `RM` → gợi ý mở hồ sơ cũ; nếu trùng hồ sơ của `RM` khác → trả thông điệp trung lập liên hệ `Team Lead`, **cấm trả tên KH hoặc tên `RM` phụ trách**. | `BR-002` | `REG-01`, `REG-INT-05`, `BR-prop-03` | Đã chốt |
| **`RULE-09`** | **Quản lý cờ `Opt-out` tiếp thị:** Lưu cờ phản đối tiếp thị **`Opt-out`** cho cả **`Lead`** và **`KHCN`**. Không gửi tin quảng cáo/chào bán mới khi khách bật `Opt-out`; riêng **nhắc nợ nghĩa vụ hợp đồng** chuyển ưu tiên sang hình thức gọi điện thay thế theo quy định nghiệp vụ. | `BR-001`, `BR-014`, `BR-017` | `REG-02` (Luật `91/2025/QH15` & NĐ `356/2025/NĐ-CP`), `01d` Must #3 | Đã chốt |
| **`RULE-10`** | **Giới hạn `Pin Note` & Cảnh báo `Stale Lead`:** Mỗi khách hàng chỉ được ghim tối đa **`2` ghi chú quan trọng (`Pin Note`)**. Hồ sơ `Lead` hoặc `KHCN` đang chăm sóc quá **`5` ngày** chưa có tương tác mới (và/hoặc quá hạn `Next Follow-up Date`) được tự động gắn cờ **`Stale Lead`**. | `BR-001`, `BR-006`, `BR-011`, `BR-025` | `01d` Must #1, `CR-03`, `01-intake.md` v2.7 | Đã chốt |
| **`RULE-11`** | **Đồng bộ chỉ đọc (`Read-only`) & `Last Synced At`:** Toàn bộ dữ liệu từ **`Mock Core Banking Adapter API`** và **`Mock LOS Adapter API`** (mức lương/thu nhập, tình trạng pháp lý, tình trạng tài chính, dư nợ, lịch trả nợ, danh mục 4 nhóm sản phẩm) là **chỉ đọc** trên CRM và phải hiển thị nhãn **`Last Synced At`**. | `BR-008`, `BR-009`, `BR-018`, `BR-023` | `REG-08` (TT `39/2016`, `06/2023`, `12/2024`), `REG-INT-05`, `BR-prop-05` | Đã chốt |
| **`RULE-12`** | **Phân loại 5 nhóm nợ & Kéo nhóm nợ cao nhất:** Hiển thị đúng **5 nhóm nợ NHNN** (Nhóm 1: `< 10` ngày; Nhóm 2: `10–90` ngày; Nhóm 3–5: `≥ 91` ngày — NPL) và áp dụng **nguyên tắc kéo nhóm nợ cao nhất cấp KH (`Highest Debt Group Roll-up`)**; sắp xếp ưu tiên danh sách nhắc nợ theo **`DPD giảm dần → T-3`**. | `BR-010`, `BR-011`, `BR-025` | `REG-07` (TT `31/2024/TT-NHNN`), `BR-prop-04` | Đã chốt |
| **`RULE-13`** | **Mốc quét lịch cố định hằng ngày (`08:00 ICT`) & Tự đóng khi tất toán:** Chạy kiểm tra sức khỏe nền tảng lúc **`07:55 ICT`** và quét cảnh báo lúc **`08:00 ICT`** cho các mốc: nhắc nợ **`T-3`**, **Giấy đi đường** **`T-30 & T-7`**, **Bảo hiểm vật chất ô tô thế chấp** **`T-30 & T-7`**, và **đáo hạn Tiền gửi/Tiết kiệm `T-7 & T-3`** (*Should Have*). **Tự động đóng mọi cảnh báo** khi khoản vay chuyển trạng thái tất toán (`Closed / Settled`), giữ nguyên lịch sử chỉ đọc. | `BR-011`, `BR-012`, `BR-015`, `BR-016`, `BR-017`, `BR-025` | `REG-INT-01`, `BR-prop-07`, `RSK-02` | Đã chốt |
| **`RULE-14`** | **Chu kỳ Giấy biên nhận thế chấp (Giấy đi đường):** Bắt buộc lưu `Ngày cấp`, `Chu kỳ` và `Ngày hết hạn`. Chu kỳ mặc định là **`6` tháng**, cho phép điều chỉnh giá trị nguyên **`1–12` tháng** cho trường hợp ngoại lệ; tự động tính `ngày hết hạn = ngày cấp + chu kỳ` và lưu lịch sử mỗi lần gia hạn. | `BR-015` | `REG-05` (Luật `36/2024/QH15` Điều 56, NĐ `21/2021`), `REG-INT-04` | Đã chốt |
| **`RULE-15`** | **Tự do lựa chọn hãng Bảo hiểm vật chất ô tô thế chấp:** Trường công ty bảo hiểm bắt buộc cho phép nhập tự do hoặc chọn từ nhiều nhà cung cấp (không khóa cứng 1 đối tác); mẫu tin nhắn nhắc tái tục **nghiêm cấm chứa ngôn từ ép mua bảo hiểm qua ngân hàng**. | `BR-016` | `REG-06` (Luật `32/2024/QH15` Điều 15 khoản 5, NĐ `21/2021`) | Đã chốt |
| **`RULE-16`** | **Quy chuẩn Mẫu tin nhắn Zalo cá nhân & `Pre-Send Freshness Check`:** Mẫu tin chỉ được chứa các biến tối thiểu (`Họ tên KH`, `Ngày đến hạn`, `Số tiền kỳ / Kỳ hạn`); **tuyệt đối cấm chèn CCCD, full số tài khoản, mức lương hoặc tổng dư nợ**. Bắt buộc chạy kiểm tra tươi dữ liệu trước khi mở Zalo (khóa nút nhắc nếu đã thanh toán `Paid`); hỗ trợ Fallback gọi điện khi SĐT chưa có Zalo và ghi trạng thái vào **`ReminderLog`** qua hộp thoại xác nhận 1 chạm. | `BR-013`, `BR-014`, `BR-017` | `REG-02`, `REG-INT-02`, `Q-03: A`, `BR-prop-05/06`, `RSK-01/04` | Đã chốt |
| **`RULE-17`** | **Chính sách lưu giữ Nhật ký `AuditLog` & `ReminderLog` (`Q-05` Phương án A):** Lưu trữ **`AuditLog`** theo nguyên tắc **chỉ thêm mới, bất biến** (cấm sửa/xóa); áp dụng thời hạn **lưu trực tuyến `12` tháng** trên cơ sở dữ liệu học tập miễn phí (**500 MB**) để kiểm soát dung lượng, và **đặc tả chuẩn lưu trữ `5` năm** ở mức thiết kế doanh nghiệp *(đối chiếu quy định nội bộ IVB trước khi lên Phase 3)*. | `BR-020`, `BR-022`, `BR-026` | `REG-03`, `REG-04`, `Q-05` Phương án A (`2026-12-22`), `RSK-07` | Đã chốt |
| **`RULE-18`** | **Dữ liệu giả lập sạch & Bảo vệ khóa bí mật:** Toàn bộ dữ liệu kiểm thử từ bộ điều hợp giả lập và tệp Import bắt buộc là dữ liệu ẩn danh (**`[Sanitized Mock Data]`**), cấm nạp PII thật của khách hàng. Khóa phiên, mã thông báo xác thực và giá trị băm PIN chỉ lưu trong vùng bảo mật an toàn của hệ điều hành thiết bị; cấm lưu đệm dữ liệu khách hàng ở vùng công cộng. | `BR-021`, `BR-023`, `BR-026` | `REG-04` (TT `50/2024`, SĐBS `77/2025`), `ASM-02` | Đã chốt |

### 6.3 Yêu cầu Phi chức năng (`NFR-01`–`NFR-16`)

Kế thừa **16/16** yêu cầu phi chức năng từ `05-needs-analysis.md` v1.1 (phủ đủ 8 nhóm chuẩn BABOK v3):

| Mã NFR | Nhóm | Nội dung Yêu cầu Phi chức năng | Tiêu chí Kiểm chứng (Acceptance Criterion) | Ưu tiên | Liên kết `REG` / `SC` |
| :---: | :--- | :--- | :--- | :---: | :--- |
| **`NFR-01`** | Hiệu năng | API đọc danh sách và Chi tiết KH phản hồi **`P95 ≤ 1,5 giây`** trên kết nối 4G/Wi-Fi; tổng thời gian tạo mới `Lead` kèm **Ghi chú giọng nói** đạt **`< 30 giây`**. | Đo kiểm trên 100 lượt gọi giả lập và bấm giờ kịch bản UAT tạo `Lead`. | Must *(1A)* | `SC-03`, `REG-INT-05` |
| **`NFR-02`** | Hiệu năng | Cron Job **`08:00 ICT`** quét xong dữ liệu mô phỏng (`2.000 KHCN`, `300 Khoản vay mua ô tô`) và đẩy thông báo FCM HTTP v1 trong **`≤ 60 giây`**. | Ghi log thời gian bắt đầu/kết thúc job trên tập seed 2.000 KH. | Must *(1B)* | `REG-INT-01`, `SC-04`, `SC-05` |
| **`NFR-03`** | Bảo mật | Xác thực **JWT + RBAC 2 vai trò (`RM`, `Team Lead`)**; thực thi **`RM Data Isolation`** bằng **PostgreSQL RLS** đảm bảo **`0` rò rỉ dữ liệu chéo**; chặn API Export Excel/CSV cho `RM` (`HTTP 403`). | Bộ kiểm thử tự động RLS & quyền Export (`RM` A đọc/ghi `RM` B → `0 rows` / `403`). | Must *(1A)* | `REG-01`, `REG-04`, `REG-INT-03`, `SC-07` |
| **`NFR-04`** | Bảo mật | **`Online-first`** (không lưu plaintext lâu dài trên máy; nháp RAM tự hủy sau Timeout **5 phút**), truyền tải **`TLS 1.3`**, lưu JWT/hash PIN trong **`Keychain`/`Keystore`**, cấm cache dữ liệu KH tại public/CDN. | Kiểm tra bộ nhớ cục bộ thiết bị, header mạng TLS 1.3 & Cache-Control. | Must *(1A)* | `REG-02`, `REG-04`, `REG-INT-05`, `SC-07` |
| **`NFR-05`** | Bảo mật | **`App Lock`** (PIN 6 số / Sinh trắc học) tự khóa sau **5 phút** nhàn rỗi; **`Privacy Blur`** App Switcher; **`Context-Preserving Re-Auth`**; **`Remote Session Revoke`**; ẩn `CIF`/`SĐT` danh sách; che 5 trường nhạy cảm Chi tiết KH + **`1-Tap Unmask`** tự che sau **30 giây**. | Kiểm thử thực tế trên thiết bị iOS/Android & đồng hồ đếm 30s / 5 phút. | Must *(1A)* | `REG-01`, `REG-03`, `REG-INT-03`, `SC-07` |
| **`NFR-06`** | Sẵn sàng | Độ sẵn sàng mục tiêu **`≥ 99,0%`** trong giờ làm việc (`07:30–19:00 ICT`) trên hạ tầng 0đ, duy trì bằng health-check tự động lúc **`07:55 ICT`** hằng ngày chống Supabase auto-pause. | Nhật ký chạy thành công liên tục của GitHub Actions health-check. | Should *(1B)* | `ASM-05`, `REG-INT-01`, `RSK-02` |
| **`NFR-07`** | Sẵn sàng | Có kịch bản sao lưu schema PostgreSQL & seed ẩn danh kèm Docker PostgreSQL cục bộ dự phòng, khôi phục môi trường thử nghiệm với **`RTO ≤ 2 giờ`**. | Diễn tập dựng lại môi trường từ script backup. | Could *(1B)* | `ASM-05` |
| **`NFR-08`** | Mở rộng | Thiết kế chỉ mục (`rm_id`, `team_id`, `cif_number`, `next_due_date`, `maturity_date`) và phân trang API đáp ứng **`50 RM / 10.000 KHCN`** trong hạn mức **500 MB** Supabase Free-tier (áp dụng `Q-05` Phương án A). | Kiểm tra kích thước bảng & kế hoạch truy vấn ở quy mô mô phỏng. | Should *(1B)* | `ASM-05`, `SC-02`, `Q-05` |
| **`NFR-09`** | Khả dụng | Giao diện **Flutter (iOS & Android)** tuân thủ 1:1 token **IVB Cobalt Liquid Glass (Chế độ Sáng)** và chuẩn **WCAG 2.1 AA** (tương phản `≥ 4.5:1`, vùng chạm `≥ 44×44 px`, không vỡ nhãn tiếng Việt ở `390px`). | Rà soát đối chiếu UI và kiểm tra tương phản/nhãn tiếng Việt. | Must *(1A)* | `SC-02` |
| **`NFR-10`** | Khả dụng | Tối đa **`2 chạm`** để gọi hoặc sao chép mở **Mẫu tin nhắn Zalo cá nhân**; hỗ trợ **`Quick Tags` 1 chạm**, **`Mobile-first Calendar`** tách nhóm việc, Empty State có CTA tạo `Lead`, ô sửa văn bản sau nhận dạng giọng nói. | Đo số chạm trong kiểm thử kịch bản thực địa trên điện thoại. | Must *(1A)* | `SC-03`, `SC-04`, `CR-05`, `REG-INT-05` |
| **`NFR-11`** | Tuân thủ | Lưu **`AuditLog` bất biến (append-only)** (`user_id`, `customer_id`, `field_name`, `action_type`, `timestamp`), bảo toàn `created_by` khi chuyển giao `rm_id`, **`0` tệp âm thanh**, cờ **`Opt-out`**, chính sách lưu log **`Q-05` Phương án A**. | Kiểm tra phân quyền DB cấm `UPDATE`/`DELETE` trên `audit_logs` & kiểm tra cấu trúc bảng ghi chú. | Must *(1A)* | `REG-01`, `REG-02`, `REG-03`, `REG-04`, `REG-INT-05` |
| **`NFR-12`** | Tuân thủ | Kiểm tra trùng SĐT cách ly `rm_id`; chu kỳ **Giấy đi đường** `1–12` tháng (mặc định **`6`**); hãng bảo hiểm tự do & không ngôn từ ép mua; **`Highest Debt Group Roll-up` (`1–5`)** & DPD; tự đóng khi tất toán; LOS **`Read-only`**. | Test các biên giá trị (`0`, `1`, `6`, `12`, `13`), kịch bản tất toán và trùng SĐT chéo `RM`. | Must *(1B)* | `REG-01`, `REG-05`, `REG-06`, `REG-07`, `REG-08`, `REG-INT-01`, `REG-INT-04` |
| **`NFR-13`** | Tuân thủ | Whitelist biến **Mẫu tin nhắn Zalo cá nhân** sạch PII cấm; **`Pre-Send Freshness Check`**; Fallback gọi điện; **`ReminderLog`**; **`100%`** dữ liệu kiểm thử là **`[Sanitized Mock Data]`**. | Quét tự động template & kiểm thử kịch bản kỳ trả nợ `PAID` trước khi mở Zalo. | Must *(1B)* | `REG-02`, `REG-INT-02`, `ASM-02` |
| **`NFR-14`** | Tích hợp | Backend REST API và cặp **`Mock Core Banking Adapter API`** & **`Mock LOS Adapter API`** tuân thủ **OpenAPI 3.0**, hiển thị **`Last Synced At`**, dùng chung **100%** cho **Phase 2 Web Portal**. | Xác nhận tệp đặc tả OpenAPI 3.0 hợp lệ và thay đổi mock không cần sửa UI. | Must *(1B)* | `REG-04`, `REG-08`, `REG-INT-05`, `SC-02` |
| **`NFR-15`** | Tích hợp | Tích hợp tiện ích OS miễn phí (`speech_to_text` ≤ 60s, `tel:` + `AppLifecycleState.resumed`, `zalo.me/{sdt}` + Share Sheet, FCM HTTP v1); **cấm xin quyền đọc Call Log hệ thống hay ghi âm nền**. | Kiểm tra `Info.plist` (iOS) và `AndroidManifest.xml` (Android) không có quyền cấm. | Must *(1A)* | `REG-02`, `REG-INT-02`, `REG-INT-05`, `RSK-05` |
| **`NFR-16`** | Bảo trì | Mã nguồn Flutter tổ chức theo kiến trúc phân lớp Feature-first, quản lý tập trung token từ bộ thiết kế **IVB Cobalt Liquid Glass** và tài liệu API đầy đủ cho 1 BA/Builder bảo trì. | Kiểm tra cấu trúc repo và tệp token dùng chung khi chuyển sang giai đoạn xây dựng. | Should *(1B)* | `SC-01`, `SC-02` |

---

## 7. Giả định, Ràng buộc & Phụ thuộc (Constraints, Assumptions & Dependencies)

### 7.1 Ràng buộc Khóa cứng (`C-01`–`C-06`)

| Mã | Ràng buộc | Tác động Nghiệp vụ & Kiến trúc |
| :---: | :--- | :--- |
| **`C-01`** | **Ngân sách 0đ** | Chỉ sử dụng Flutter, Supabase Free-tier, FCM HTTP v1, GitHub Actions, Speech-to-Text native và Zalo cá nhân miễn phí; không dùng ZNS/SMS/API trả phí. |
| **`C-02`** | **Lộ trình Phase 1 MVP 4–6 tuần** (1 cá nhân) | Phân tầng MoSCoW rõ: Phase 1A (Tuần 1–2) → Phase 1B Must (Tuần 3–5) → Should Have cuối Phase 1B (Tuần 6); khóa chặt Defer/Reject (`RSK-05`). |
| **`C-03`** | **Tái sử dụng API cho Phase 2 Web** | Mọi Endpoint bắt buộc chuẩn **OpenAPI 3.0**, tách lớp Adapter để mở rộng Web Portal và thay thế nguồn lõi mà không sửa giao diện. |
| **`C-04`** | **Trần lưu trữ Free-tier 500 MB** | Theo dõi tăng trưởng `audit_logs` & `reminder_logs` ở ngưỡng `80%`, áp dụng **`Q-05` Phương án A** (12 tháng trực tuyến / 5 năm thiết kế doanh nghiệp). |
| **`C-05`** | **Tuân thủ `13/13 REG` & `CHG-06`** | Không được cắt giảm `Online-first`, `RM Data Isolation`, chặn Export `RM`, ẩn `CIF`/`SĐT`, che 5 trường nhạy cảm + `1-Tap Unmask` 30s, `Privacy Blur`. |
| **`C-06`** | **Định dạng đầu ra Raw Markdown (`.md`)** | Không xuất Word/DOCX ở Pha 07; tuân thủ Unified ID Schema xuyên suốt bộ tài liệu. |

### 7.2 Giả định Dự án (`ASM-01`–`ASM-05`)

| Mã | Giả định (Kế thừa đồng bộ `03`, `04`, `05 v1.1`, `06 v1.2`) | Tác động nếu thay đổi | Chủ sở hữu |
| :---: | :--- | :--- | :--- |
| **`ASM-01`** | **`RM`** và **`Team Lead`** sử dụng điện thoại iOS/Android có kết nối 4G/5G/Wi-Fi ổn định (`Online-first`) và đã cài sẵn Zalo cá nhân. | Mất sóng kéo dài làm gián đoạn tác nghiệp; chỉ giữ được bản nháp RAM trong vòng 5 phút Timeout (`BR-prop-01`). | Chủ dự án |
| **`ASM-02`** | Toàn bộ dữ liệu **`Mock Core Banking Adapter API`**, **`Mock LOS Adapter API`** và Import Excel là **`[Sanitized Mock Data]`**, tuyệt đối không chứa PII thật. | Vi phạm nghiêm trọng quy định bảo mật nếu nạp dữ liệu khách hàng thật vào hạ tầng miễn phí. | Chủ dự án |
| **`ASM-03`** | 5 khung quy tắc nội bộ giả lập (`REG-INT-01`–`REG-INT-05`, `01c` v1.4) có hiệu lực như chuẩn nội bộ suốt dự án học tập. | Cần rà soát và lập bảng Delta nếu chuyển sang môi trường ngân hàng thật (Phase 3). | Chủ dự án |
| **`ASM-04`** | Do Zalo cá nhân không có Webhook báo gửi tin, độ tin cậy của `ReminderLog` dựa vào xác nhận 1 chạm của **`RM`** khi quay lại ứng dụng (`Q-03: A`). | Giảm độ chính xác báo cáo tỷ lệ **`Đã gửi nhắc / Chưa nhắc`** nếu `RM` bỏ qua hộp thoại (`RSK-01`). | Chủ dự án |
| **`ASM-05`** | Quy mô dữ liệu thử nghiệm nằm trong hạn mức Supabase Free-tier (500 MB) & FCM HTTP v1; health-check `07:55 ICT` ngăn auto-pause. | Phải chuyển sang Docker PostgreSQL cục bộ hoặc nâng cấp gói nếu vượt trần (`RSK-02`, `RSK-07`). | Chủ dự án |

### 7.3 Các Phụ thuộc Chính (`DEP-01`–`DEP-06`)

| Mã | Phụ thuộc | Loại | Ảnh hưởng nếu trễ / lỗi | Biện pháp dự phòng |
| :---: | :--- | :---: | :--- | :--- |
| **`DEP-01`** | **Supabase Free-tier** (PostgreSQL + RLS + Edge Functions) & GitHub Actions (`07:55 ICT`) | Hạ tầng ngoài | Chậm hoặc tạm dừng Cron `08:00 ICT` và API đọc/ghi. | Docker PostgreSQL cục bộ dự phòng (`NFR-07`, `RTO ≤ 2h`). |
| **`DEP-02`** | **Firebase Cloud Messaging (FCM HTTP v1)** | Dịch vụ đẩy | Không đẩy được thông báo sáng **`08:00 ICT`**. | Hiển thị danh sách đến hạn trực tiếp trên Dashboard & **Lịch công việc chuẩn Mobile** khi mở ứng dụng. |
| **`DEP-03`** | **Speech-to-Text native iOS/Android** | Hệ điều hành | Giảm độ chính xác tiếng Việt ở môi trường ồn (`RSK-03`). | Cho phép chỉnh sửa văn bản trước khi lưu + **`Quick Tags`**. |
| **`DEP-04`** | **Zalo cá nhân** (`zalo.me/{sdt}` Deep Link / Share Sheet) | Ứng dụng thứ 3 | Đổi hành vi mở liên kết hoặc SĐT chưa đăng ký Zalo. | Share Sheet hệ điều hành & nút Fallback chuyển sang gọi điện (`tel:`). |
| **`DEP-05`** | **Bộ dữ liệu mẫu ẩn danh (`[Sanitized Mock Data]`)** phủ đủ 3 giai đoạn, vay ô tô, tất toán, tiết kiệm & thẻ | Dữ liệu nội bộ | Không kiểm thử được đầy đủ `BR-008`–`BR-018` và `SC-05`/`SC-07`. | Chuẩn bị seed script chuẩn hóa trước khi vào Phase 1B. |
| **`DEP-06`** | **Bộ token thiết kế IVB Cobalt Liquid Glass** & chuẩn biểu đồ `ivb-cobalt-diagram-theme.md` | Thiết kế | Lệch nhận diện sáng hoặc lỗi tương phản WCAG 2.1 AA. | Kiểm tra đối chiếu trực tiếp tại pha `10-ui-spec.md` & `10b` Prototype HTML. |

---

## 8. Quản trị Rủi ro & Kiểm soát Quản trị IVB (Risks & IVB Governance)

### 8.1 Sổ Đăng ký Rủi ro Hợp nhất (`RSK-01`–`RSK-10`)

Kế thừa đầy đủ **10 rủi ro (`RSK-01`–`RSK-10`)** từ `06-deep-analysis.md` v1.2 (5 rủi ro mức Cao, 5 rủi ro mức Trung bình):

| Mã RSK | Mô tả rủi ro | Phân loại | Xác suất | Tác động | Mức độ | Chiến lược giảm thiểu chính | Chủ sở hữu |
| :---: | :--- | :---: | :---: | :---: | :---: | :--- | :--- |
| **`RSK-01`** | **`RM` bỏ qua xác nhận "Đã gửi Zalo"** làm sai lệch báo cáo `ReminderLog` cho **`Team Lead`**. | Quy trình | M | H | **Cao** | Tự động bật hộp thoại xác nhận 1 chạm khi quay lại ứng dụng (`Q-03: A`, `REG-INT-02`). | BA / Builder |
| **`RSK-02`** | **Supabase Free-tier tự tạm dừng (auto-pause)** sau 7 ngày không truy cập làm lỡ Cron `08:00 ICT`. | Kỹ thuật | M | M | **Trung bình** | Chạy health-check **`07:55 ICT`** hằng ngày + Docker PostgreSQL cục bộ dự phòng (`ASM-05`). | Builder |
| **`RSK-03`** | **`Voice-to-Text Note` tiếng Việt nhận dạng sai** thuật ngữ ngân hàng (`CIF`, `LOS`, `TSĐB`) khi ồn. | Kỹ thuật | H | M | **Trung bình** | Giới hạn ≤ 60s, cho phép chỉnh sửa trước khi lưu, kết hợp **`Quick Tags` 1 chạm**. | Builder |
| **`RSK-04`** | **Rò rỉ dữ liệu tồn dư trong Clipboard** sau khi sao chép **Mẫu tin nhắn Zalo cá nhân**. | Tuân thủ | L | H | **Trung bình** | Whitelist biến mẫu tin (cấm CCCD, full STK, lương, dư nợ); cảnh báo/xóa Clipboard sau xác nhận gửi. | BA / Tuân thủ |
| **`RSK-05`** | **Áp lực tiến độ 4–6 tuần cho 1 cá nhân** và kiểm duyệt quyền ứng dụng trên App Store / Google Play. | Quy trình | M | H | **Cao** | Giữ `01d` mở rộng ở **`Should Have` (cuối Phase 1B)**; khóa Defer `CR-07`/`01f`; cấm xin quyền Call Log/ghi âm nền. | Chủ dự án |
| **`RSK-06`** | **Rò rỉ chéo dữ liệu giữa các `RM`** do cấu hình sai phân quyền hoặc kiểm tra trùng SĐT trả thừa thông tin. | Tuân thủ | L | H | **Cao** | Kiểm thử tự động RLS & kiểm tra trùng SĐT chỉ trả mã trạng thái trung lập (`REG-01`). | Builder / QA |
| **`RSK-07`** | **Chạm trần dung lượng 500 MB** khi `AuditLog` & `ReminderLog` tăng nhanh (`NFR-08`). | Dữ liệu | M | M | **Trung bình** | Payload gọn, cảnh báo ngưỡng `80%`, áp dụng **`Q-05` Phương án A** (12 tháng trực tuyến / 5 năm thiết kế DN). | Chủ dự án |
| **`RSK-08`** | **Lệch trạng thái thanh toán** giữa nguồn LOS giả lập và thực tế khiến nhắc nhầm KH đã nộp tiền. | Dữ liệu | M | H | **Cao** | **`Pre-Send Freshness Check`** khóa nhắc nếu đã `Paid`; hiển thị `Last Synced At` & trạng thái chờ đối soát. | Builder / BA |
| **`RSK-09`** | **Mất bản nháp giọng nói hoặc hộp thoại sau gọi** khi rớt mạng hoặc hết Timeout 5 phút. | Con người | M | M | **Trung bình** | Lưu nháp RAM tự hủy sau 5 phút Timeout (`BR-prop-01`) & giữ nguyên ngữ cảnh sau Re-Auth (`BR-prop-02`). | Builder |
| **`RSK-10`** | **Lộ 5 trường nhạy cảm** do nhìn trộm nơi công cộng hoặc ảnh xem trước App Switcher. | Tuân thủ | M | H | **Cao** | Thực thi **`CHG-06`**: ẩn `CIF`/`SĐT` danh sách; che 5 trường Chi tiết KH + **`1-Tap Unmask` 30s**; **`Privacy Blur`**. | Builder |

### 8.2 Kiểm soát Quản trị IVB (IVB Governance Controls)

- **Maker–Checker (Dual Control):** Phase 1 là ứng dụng CRM theo dõi & nhắc việc — dữ liệu Core Banking và LOS hoàn toàn **chỉ đọc (`Read-only`)**, không hạch toán, không tạo `CIF` và không phê duyệt tín dụng. Việc giám sát chéo được thực hiện qua **`Team Lead`** theo dõi `Stale Lead`, `Đã gửi nhắc / Chưa nhắc` và **`AuditLog` bất biến**. Khi triển khai thật tại IVB (Phase 3), bổ sung luồng Maker–Checker của **`CNB–BMD` / `OPD`** cho chuyển giao `rm_id` hàng loạt và mở quyền xuất báo cáo.
- **RBAC & Chống lạm quyền:** Áp dụng đúng 2 vai trò (`RM` quyền `Own` bị chặn Export; `Team Lead` quyền `Team` chỉ xem trên Mobile Phase 1), thực thi kép ở cả tầng dịch vụ API và tầng cơ sở dữ liệu (**PostgreSQL RLS**). Khi lên Phase 3 tích hợp Active Directory / SSO nội bộ IVB.
- **Audit Trail bất biến:** Ghi nhật ký chỉ thêm mới (cấm sửa/xóa) cho mọi lượt xem Chi tiết KH, **`1-Tap Unmask` 5 trường nhạy cảm**, sao chép mẫu tin Zalo, khóa/thu hồi phiên, chặn xuất tệp và chuyển giao `rm_id`. Áp dụng **`Q-05` Phương án A** (12 tháng trực tuyến trên DB học tập 500 MB; đặc tả lưu trữ WORM/SIEM 5 năm ở thiết kế doanh nghiệp).
- **Tuân thủ NHNN & Đơn vị IVB phối hợp (Phase 3):** Phủ **13/13** quy định Active (`REG-01`–`REG-08` gồm Luật TCTD `32/2024/QH15`, Luật BVDLCN `91/2025/QH15` & NĐ `356/2025/NĐ-CP`, TT `09/2020/TT-NHNN`, TT `50/2024/TT-NHNN` SĐBS `77/2025/TT-NHNN`, Luật TTATGTĐB `36/2024/QH15` & NĐ `21/2021/NĐ-CP`, TT `31/2024/TT-NHNN`, TT `39/2016/TT-NHNN` SĐBS `06/2023` & `12/2024/TT-NHNN`, cùng 5 quy tắc nội bộ giả lập `REG-INT-01`–`REG-INT-05`). Nếu nâng cấp thật tại IVB bắt buộc lấy ý kiến các đầu mối **`CNB–BMD` (Chị Chung)**, **`LPD`**, **`RMD`**, **`CCAMLD`**, **`OPD/IBD`**, **`ITD`**, và **`A&F`**.

---

## 9. Thuật ngữ Chuẩn (Glossary — SSOT `01c-glossary.md` v1.4)

Toàn bộ dự án bắt buộc dùng đúng **30 thuật ngữ chuẩn** dưới đây. Danh sách **90 từ đồng nghĩa cấm dùng** được quản lý tập trung tại **[01c-glossary.md (v1.4)](../01c-domain-knowledge/01c-glossary.md)** để tránh lặp nguyên văn từ cấm vào tài liệu đặc tả.

| Thuật ngữ chuẩn | Viết tắt | Định nghĩa ngắn | Phạm vi áp dụng |
| :--- | :--- | :--- | :--- |
| **Chuyên viên QHKH cá nhân** | `RM` | Nhân sự trực tiếp phát triển, chăm sóc danh mục `Lead` và `KHCN` được phân giao. | Toàn bộ tài liệu, UI & Backlog |
| **Quản lý nhóm QHKH** | `Team Lead` | Cấp quản lý trực tiếp một nhóm `RM`, xem báo cáo tổng hợp và đôn đốc cả nhóm. | Toàn bộ tài liệu, RBAC & UI |
| **Khách hàng tiềm năng** | `Lead` | Khách hàng mới ở GĐ1 (chưa có `CIF`), gồm tên, SĐT, sản phẩm quan tâm, trạng thái & ghi chú. | Toàn bộ tài liệu, GĐ1 |
| **Khách hàng cá nhân** | `KHCN` | Cá nhân đã mở mã `CIF` (GĐ2–GĐ3), có quan hệ tín dụng, thẻ, tiền gửi hoặc bảo hiểm tại IVB. | Toàn bộ tài liệu, UI & Backlog |
| **Hành trình khách hàng 3 giai đoạn** | `3-Stage Lifecycle` | Chuỗi GĐ1 `Lead` (chưa `CIF`) → GĐ2 đã mở `CIF` (Core) → GĐ3 có khoản vay tại IVB (LOS). | Toàn bộ tài liệu, BRD, FS & UI |
| **Ghi chú giọng nói** | `Voice-to-Text Note` | Ghi chú bằng Speech-to-Text native iOS/Android; chỉ lưu văn bản, không lưu tệp ghi âm. | Phase 1 Mobile App |
| **Mã định danh khách hàng** | `CIF` | Mã số duy nhất định danh `KHCN` trên Core Banking; chỉ hiển thị trong Chi tiết KH (che mặc định). | Toàn bộ tài liệu, ERD & API |
| **Hồ sơ sau tạo CIF** | `Post-CIF Application` | Hồ sơ đăng ký sản phẩm/dịch vụ được theo dõi tiến độ sau khi KH đã có mã `CIF`. | GĐ2 Mobile App |
| **Danh mục 4 nhóm sản phẩm** | `Product Portfolio` | Khoản vay, Thẻ tín dụng, Tiền gửi/Tiết kiệm và Bảo hiểm (Bancassurance). | Phase 1 Mobile App |
| **Khoản vay mua ô tô** | `Auto Loan` | Sản phẩm tín dụng trọng tâm có TSĐB xe ô tô, kiểm soát Giấy đi đường và bảo hiểm vật chất xe. | Phase 1 Mobile App |
| **Hồ sơ năng lực tài chính & pháp lý (LOS)** | `LOS Credit & Legal Profile` | Mức lương/thu nhập, tình trạng pháp lý, tình trạng tài chính, dư nợ và lịch trả nợ từ LOS. | GĐ3 Mobile App |
| **Lịch trả nợ** | `Repayment Schedule` | Kế hoạch thanh toán gốc/lãi từng kỳ, ngày đến hạn, trạng thái và số ngày quá hạn (`DPD`). | Phase 1 Mobile App |
| **Nhắc nợ tự động T-3** | `T-3 Repayment Alert` | Cảnh báo tự động trước 3 ngày đến hạn trả nợ kèm số lượng và danh sách KH đến hạn. | Phase 1 Mobile App |
| **Giấy biên nhận thế chấp (Giấy đi đường)** | `Collateral Circulation Receipt` | Văn bản ngân hàng cấp kèm bản sao đăng ký xe để lưu thông (mặc định 6 tháng/lần). | Phân hệ Vay mua ô tô |
| **Bảo hiểm vật chất ô tô thế chấp** | `Collateral Auto Insurance` | Hợp đồng bảo hiểm vật chất xe thế chấp tại ngân hàng, cần theo dõi hạn tái tục hằng năm. | Phân hệ Vay mua ô tô |
| **Cảnh báo mốc TSĐB ô tô (T-30 & T-7)** | `T-30 / T-7 Collateral Alert` | Cảnh báo tự động trước 30 ngày và 7 ngày tới hạn Giấy đi đường hoặc bảo hiểm xe. | Phase 1 Mobile App |
| **Mẫu tin nhắn Zalo cá nhân** | `Personal Zalo Template` | Tin nhắn tự sinh sạch PII nhạy cảm, hỗ trợ 1 chạm Copy & mở nhanh Zalo cá nhân. | Phase 1 Mobile App |
| **Lịch sử cuộc gọi & Ghi chú sau gọi** | `Call Log & Post-Call Note` | Gọi nhanh qua `tel:`, lưu thời điểm gọi và bật popup ghi chú nhanh khi quay lại ứng dụng. | Phase 1 Mobile App |
| **Nợ quá hạn & Nhóm nợ (1–5)** | `Overdue & Debt Group` | Phân loại rủi ro theo 5 nhóm nợ NHNN và kéo nhóm nợ cao nhất cấp KH (Nhóm 3–5: NPL). | BRD, FS & API |
| **Ẩn dữ liệu theo màn hình & Che số liệu tài chính** | `Screen-level Privacy & Financial Masking` | Ẩn `CIF`/`SĐT` ở Dashboard/Danh sách; che 5 trường nhạy cảm tại Chi tiết KH + `1-Tap Unmask` 30s. | UI & Bảo mật |
| **Khóa ứng dụng (PIN / Sinh trắc học)** | `App Lock` | Xác thực bằng mã PIN 6 số hoặc FaceID/TouchID khi mở ứng dụng hoặc sau Timeout 5 phút. | UI & Bảo mật |
| **Kiến trúc trực tuyến ưu tiên** | `Online-first` | Tải dữ liệu trực tuyến, không lưu dữ liệu KH nhạy cảm plaintext lâu dài xuống máy. | Kiến trúc & Bảo mật |
| **Bộ điều hợp Core Banking giả lập** | `Mock Core Banking Adapter API` | Lớp REST API chuẩn OpenAPI 3.0 mô phỏng Core Banking cho GĐ2. | Phase 1 Mobile App |
| **Bộ điều hợp LOS giả lập** | `Mock LOS Adapter API` | Lớp REST API chuẩn OpenAPI 3.0 mô phỏng hệ thống LOS cho GĐ3. | GĐ3 & API |
| **Phân quyền dữ liệu theo RM** | `RM Data Isolation` | RBAC đảm bảo `RM` chỉ xem/thao tác danh mục của mình và bị chặn Export dữ liệu. | RBAC, FS & API |
| **Lịch hẹn gọi lại** | `Next Follow-up Date` | Mốc ngày/giờ `RM` đặt để nhắc tương tác lại, tránh rơi vào trạng thái `Stale Lead` (> 5 ngày). | Phase 1 Mobile App |
| **Cam kết trả nợ** | `Promise-to-Pay` (`PTP`) | Ngày KH cam kết chuyển tiền thanh toán kỳ nợ ghi nhận trên popup sau gọi. | Phase 1 Mobile App |
| **Thời gian tồn đọng hồ sơ** | `Stage Aging` | Số ngày một `Lead` hoặc `Hồ sơ sau tạo CIF` đang nằm ở trạng thái hiện tại. | UI & Báo cáo nhóm |
| **Cảnh báo đáo hạn Tiền gửi/Tiết kiệm (T-7 & T-3)** | `Deposit Maturity Alert` | Cảnh báo tự động trước 7 và 3 ngày đáo hạn sổ tiết kiệm kèm mẫu tin mời tái tục. | Phase 1B *(Should Have)* |
| **Lịch công việc chuẩn Mobile** | `Mobile-first Calendar` | Lịch tuần/tháng vuốt ngang có chấm màu, tách rõ từng nhóm việc theo ngày. | UI & Phase 1B |

---

## 10. Sổ Quyết định Đã Chốt & Câu hỏi Mở (`0` Câu hỏi Mở — `0 TBD`)

Toàn bộ câu hỏi mở của Phase 1 đã được giải quyết dứt điểm — hiện có **`0` câu hỏi mở (`0 TBD`)** chặn việc chuyển sang các pha đặc tả chi tiết:

- **Các quyết định nền (`D-01`–`D-10`, `01-intake.md` v2.7):** Tự chủ trì (dự án học tập mô phỏng IVB), lộ trình **4–6 tuần**, ngân sách **0đ**, 3 nguồn dữ liệu (nhập tay `Lead` + 2 bộ điều hợp giả lập), Zalo 1 chạm có xác nhận `ReminderLog`, RBAC 2 vai trò, lịch quét `08:00 ICT` (`T-3`, `T-30`/`T-7`, tiết kiệm `T-7`/`T-3`), đa nền tảng iOS/Android, danh mục 4 nhóm sản phẩm, khóa bảo mật **`CHG-06`**.
- **Nhóm câu hỏi kỹ thuật & nghiệp vụ (`Q-01`–`Q-05`):** *(Lưu ý tránh nhầm mã ở pha hạ nguồn: trong `01-intake.md` v2.7, `Q-01`–`Q-06` là câu hỏi khởi tạo đã khóa thành `D-03`–`D-09`; còn dãy `Q-01`–`Q-05` dưới đây thuộc các pha phân tích `02`/`05`/`06`.)*
  - **`Q-01` (`02`):** Đã chốt Phương án A — Flutter/Dart đa nền tảng (`2026-12-20`).
  - **`Q-02` (`02`):** Đã chốt Phương án A — Supabase Free-tier (RLS) + FCM HTTP v1 + Cron `08:00 ICT` (`2026-12-20`).
  - **`Q-03` (`02`):** Đã chốt Phương án A — Hộp thoại xác nhận 1 chạm ghi `ReminderLog` sau khi mở Zalo (`2026-12-20`).
  - **`Q-04` (`05`/`06`):** Đã chốt theo **`CR-02`** — Chặn Export Excel/CSV cho `RM`; `Team Lead` chỉ xem trên Mobile Phase 1, mở Export ở Phase 2 Web Portal (`2026-12-21`).
  - **`Q-05` (`05`/`06`):** Đã chốt **Phương án A** — Lưu trực tuyến **`AuditLog` & `ReminderLog` 12 tháng** trên DB học tập (500 MB) và đặc tả chuẩn **5 năm** ở mức thiết kế doanh nghiệp (`2026-12-22`).
- **Lưu ý hậu Phase 1 (không chặn Phase 1):** Trước khi triển khai thật tại IVB (Phase 3), cần xác nhận lại thời hạn lưu trữ `AuditLog` cụ thể theo `TT 09/2020/TT-NHNN` và chính sách nội bộ chính thức của IVB với **`LPD`**, **`RMD`**, **`CCAMLD`** và **`ITD`**.

---

## Phụ lục A — Ma trận Truy vết Tổng (Master Traceability Matrix — RTM)

### A.1 Ma trận Truy vết Chính (`BO` → `05 v1.1` → `GAP` → `BR` → `RULE` → `UC` → `13/13 REG`)

| Mã BR | `BO` | Liên kết `05 v1.1` (`BN`/`SN`/`UN`/`NFR`) | `GAP` (`06 v1.2`) | `RULE` áp dụng | `UC` liên quan | Quy định `REG` | Ưu tiên |
| :---: | :---: | :--- | :---: | :--- | :--- | :--- | :---: |
| **`BR-001`** | `BO-01`, `BO-04` | `BN-01`, `SN-01`, `UN-01`, `NFR-01`, `NFR-11` | `GAP-01` | `RULE-09`, `RULE-10` | `UC-01` | `REG-02`, `REG-INT-05` | Must *(1A)* |
| **`BR-002`** | `BO-01`, `BO-04` | `BN-01`, `SN-11`, `UN-01`, `NFR-12` | `GAP-01` | `RULE-01`, `RULE-08` | `UC-01` | `REG-01`, `REG-INT-05` | Must *(1A)* |
| **`BR-003`** | `BO-01`, `BO-04` | `BN-01`, `SN-01`, `SN-11`, `UN-02`, `NFR-01`, `NFR-04`, `NFR-11`, `NFR-15` | `GAP-01` | `RULE-05`, `RULE-06` | `UC-02` | `REG-02`, `REG-INT-05` | Must *(1A)* |
| **`BR-004`** | `BO-01`, `BO-02` | `BN-02`, `SN-02`, `UN-03`, `NFR-10`, `NFR-15` | `GAP-02` | `RULE-07` | `UC-03` | `REG-03`, `REG-INT-05` | Must *(1A)* |
| **`BR-005`** | `BO-01`, `BO-04` | `BN-02`, `SN-02`, `UN-03`, `NFR-05` | `GAP-02` | `RULE-05` | `UC-03`, `UC-CMN-01` | `REG-03`, `REG-INT-03` | Must *(1A)* |
| **`BR-006`** | `BO-01` | `BN-03`, `SN-03`, `UN-04`, `NFR-10`, `NFR-11` | `GAP-03` | `RULE-07`, `RULE-10` | `UC-04` | `REG-01`, `REG-03`, `REG-INT-05` | Must *(1A)* |
| **`BR-007`** | `BO-01` | `BN-03`, `SN-03`, `UN-05` | `GAP-03` | `RULE-07` | `UC-05` | `REG-01`, `REG-INT-05` | Must *(1B)* |
| **`BR-008`** | `BO-01` | `BN-04`, `SN-03`, `SN-12`, `UN-06`, `NFR-14` | `GAP-04` | `RULE-11` | `UC-06` | `REG-01`, `REG-08`, `REG-INT-05` | Must *(1B)* |
| **`BR-009`** | `BO-01`, `BO-03` | `BN-05`, `SN-03`, `SN-11`, `UN-07`, `NFR-12`, `NFR-14` | `GAP-05` | `RULE-04`, `RULE-11` | `UC-07`, `UC-CMN-03` | `REG-01`, `REG-08`, `REG-INT-05` | Must *(1B)* |
| **`BR-010`** | `BO-03` | `BN-05`, `SN-03`, `UN-08`, `NFR-12` | `GAP-05` | `RULE-12` | `UC-07` | `REG-07`, `REG-INT-05` | Must *(1B)* |
| **`BR-011`** | `BO-02`, `BO-03` | `BN-06`, `SN-04`, `UN-09`, `NFR-02`, `NFR-06` | `GAP-06` | `RULE-10`, `RULE-12`, `RULE-13` | `UC-09` | `REG-07`, `REG-INT-01` | Must *(1B)* |
| **`BR-012`** | `BO-02` | `BN-06`, `SN-04`, `UN-09`, `NFR-10` | `GAP-06` | `RULE-13` | `UC-10` | `REG-INT-01` | Must *(1B)* |
| **`BR-013`** | `BO-02` | `BN-07`, `SN-04`, `UN-10`, `NFR-13` | `GAP-07` | `RULE-16` | `UC-11` | `REG-INT-02` | Must *(1B)* |
| **`BR-014`** | `BO-02`, `BO-04` | `BN-07`, `SN-04`, `SN-10`, `UN-10`, `NFR-10`, `NFR-13`, `NFR-15` | `GAP-07` | `RULE-09`, `RULE-16` | `UC-11` | `REG-02`, `REG-INT-02` | Must *(1B)* |
| **`BR-015`** | `BO-03` | `BN-08`, `SN-05`, `SN-11`, `UN-11`, `NFR-02`, `NFR-12` | `GAP-08` | `RULE-13`, `RULE-14` | `UC-09`, `UC-12` | `REG-05`, `REG-INT-01`, `REG-INT-04` | Must *(1B)* |
| **`BR-016`** | `BO-03`, `BO-04` | `BN-08`, `SN-05`, `SN-10`, `UN-11`, `NFR-12` | `GAP-08` | `RULE-13`, `RULE-15` | `UC-12` | `REG-06`, `REG-INT-01` | Must *(1B)* |
| **`BR-017`** | `BO-02` | `BN-13`, `SN-15`, `UN-19`, `NFR-02`, `NFR-13` | `GAP-12` | `RULE-09`, `RULE-13`, `RULE-16` | `UC-13` | `REG-02`, `REG-INT-01`, `REG-INT-02` | Should *(Cuối 1B)* |
| **`BR-018`** | `BO-02` | `BN-14`, `SN-15`, `UN-20` | `GAP-13` | `RULE-11` | `UC-14` | `REG-01`, `REG-INT-05` | Should *(Cuối 1B)* |
| **`BR-019`** | `BO-04` | `BN-09`, `SN-06`, `SN-09`, `UN-12`, `NFR-05` | `GAP-09` | `RULE-03` | `UC-CMN-02` | `REG-01`, `REG-INT-03` | Must *(1A)* |
| **`BR-020`** | `BO-04` | `BN-09`, `SN-06`, `SN-10`, `UN-07`, `UN-12`, `NFR-05`, `NFR-11` | `GAP-09` | `RULE-04`, `RULE-17` | `UC-CMN-03` | `REG-01`, `REG-02`, `REG-03`, `REG-INT-03` | Must *(1B)* |
| **`BR-021`** | `BO-04` | `BN-09`, `SN-06`, `SN-09`, `UN-12`, `NFR-04`, `NFR-05`, `NFR-09` | `GAP-09` | `RULE-05`, `RULE-18` | `UC-CMN-01` | `REG-02`, `REG-03`, `REG-04`, `REG-INT-03` | Must *(1A)* |
| **`BR-022`** | `BO-04` | `BN-09`, `SN-09`, `SN-10`, `UN-17`, `NFR-05`, `NFR-11` | `GAP-14` | `RULE-05`, `RULE-17` | `UC-CMN-04` | `REG-01`, `REG-03`, `REG-04`, `REG-INT-03` | Should *(1B)* |
| **`BR-023`** | `BO-01`, `BO-04` | `BN-04`, `BN-05`, `SN-12`, `UN-16`, `NFR-13` | `GAP-04`, `GAP-05` | `RULE-11`, `RULE-18` | `UC-08` | `REG-04`, `REG-08`, `REG-INT-05` | Must *(1B)* |
| **`BR-024`** | `BO-04` | `BN-09`, `BN-10`, `SN-07`, `SN-09`, `NFR-03` | `GAP-09`, `GAP-10` | `RULE-01`, `RULE-02` | `UC-CMN-02`, `UC-15` | `REG-01`, `REG-04`, `REG-INT-03` | Must *(1A/1B)* |
| **`BR-025`** | `BO-02`, `BO-03` | `BN-10`, `SN-07`, `UN-13`, `UN-14` | `GAP-10` | `RULE-01`, `RULE-02`, `RULE-10`, `RULE-12`, `RULE-13` | `UC-15`, `UC-16` | `REG-01`, `REG-07`, `REG-INT-01`, `REG-INT-03` | Must *(1B)* |
| **`BR-026`** | `BO-01` | `BN-11`, `SN-13`, `SN-14`, `UN-18`, `NFR-06`, `NFR-07`, `NFR-08`, `NFR-14`, `NFR-16` | `GAP-11`, `GAP-14` | `RULE-17`, `RULE-18` | `UC-06`, `UC-07`, `UC-09` | `REG-04`, `REG-INT-05` | Should/Could *(1B)* |
| **`OOS-P2`** *(Khóa phạm vi)* | — | `BN-12`, `SN-08`, `UN-15` | `GAP-15` | `RULE-02` *(Export `Team Lead` Phase 2)* | Ngoài phạm vi Phase 1 | `REG-02`, `REG-04`, `REG-INT-05` | Won't *(Phase 2 / OOS)* |

### A.2 Ma trận Kiểm soát Độ phủ `13/13` Quy định Active (`01c-regulations.md` v1.4)

| Mã REG | Yêu cầu Nghiệp vụ (`BR`) | Quy tắc (`RULE`) | Phi chức năng (`NFR`) | Use Case (`UC`) | Độ phủ |
| :---: | :--- | :--- | :--- | :--- | :---: |
| **`REG-01`** | `BR-002`, `BR-006`, `BR-007`, `BR-008`, `BR-009`, `BR-018`, `BR-019`, `BR-020`, `BR-022`, `BR-024`, `BR-025` | `RULE-01`, `RULE-02`, `RULE-03`, `RULE-04`, `RULE-07`, `RULE-08` | `NFR-03`, `NFR-05`, `NFR-11`, `NFR-12` | `UC-CMN-02/03/04`, `UC-01/04/05/06/07/14/15/16` | **100%** |
| **`REG-02`** | `BR-001`, `BR-003`, `BR-014`, `BR-017`, `BR-020`, `BR-021` | `RULE-02`, `RULE-04`, `RULE-05`, `RULE-06`, `RULE-09`, `RULE-16` | `NFR-04`, `NFR-11`, `NFR-13`, `NFR-15` | `UC-CMN-01/03`, `UC-01/02/11/13` | **100%** |
| **`REG-03`** | `BR-004`, `BR-005`, `BR-006`, `BR-020`, `BR-021`, `BR-022` | `RULE-05`, `RULE-07`, `RULE-17` | `NFR-05`, `NFR-11` | `UC-CMN-01/03/04`, `UC-03/04` | **100%** |
| **`REG-04`** | `BR-021`, `BR-022`, `BR-023`, `BR-024`, `BR-026` | `RULE-05`, `RULE-17`, `RULE-18` | `NFR-03`, `NFR-04`, `NFR-11`, `NFR-14` | `UC-CMN-01/04`, `UC-08` | **100%** |
| **`REG-05`** | `BR-015` | `RULE-14` | `NFR-12` | `UC-12` | **100%** |
| **`REG-06`** | `BR-016` | `RULE-15` | `NFR-12` | `UC-12` | **100%** |
| **`REG-07`** | `BR-010`, `BR-011`, `BR-025` | `RULE-12` | `NFR-12` | `UC-07`, `UC-09`, `UC-16` | **100%** |
| **`REG-08`** | `BR-008`, `BR-009`, `BR-023` | `RULE-11` | `NFR-12`, `NFR-14` | `UC-06`, `UC-07`, `UC-08` | **100%** |
| **`REG-INT-01`** | `BR-011`, `BR-012`, `BR-015`, `BR-016`, `BR-017`, `BR-025` | `RULE-13` | `NFR-02`, `NFR-06`, `NFR-12` | `UC-09`, `UC-10`, `UC-12`, `UC-13` | **100%** |
| **`REG-INT-02`** | `BR-013`, `BR-014`, `BR-017` | `RULE-16` | `NFR-13`, `NFR-15` | `UC-11`, `UC-13` | **100%** |
| **`REG-INT-03`** | `BR-005`, `BR-019`, `BR-020`, `BR-021`, `BR-022`, `BR-024`, `BR-025` | `RULE-01`, `RULE-02`, `RULE-03`, `RULE-04`, `RULE-05` | `NFR-03`, `NFR-05` | `UC-CMN-01/02/03/04`, `UC-15/16` | **100%** |
| **`REG-INT-04`** | `BR-015` | `RULE-14` | `NFR-12` | `UC-12` | **100%** |
| **`REG-INT-05`** | `BR-001`–`BR-004`, `BR-006`–`BR-010`, `BR-018`, `BR-023`, `BR-026` | `RULE-05`, `RULE-06`, `RULE-07`, `RULE-08`, `RULE-11` | `NFR-01`, `NFR-04`, `NFR-10`, `NFR-11`, `NFR-14`, `NFR-15` | `UC-01`–`UC-08`, `UC-14` | **100%** |

### A.3 Kiểm đếm Độ phủ `65/65` Nhu cầu (`05-needs-analysis.md` v1.1) & `15/15` Khoảng cách (`06 v1.2`)

- **Nhu cầu Nghiệp vụ (`14/14`):** `BN-01`–`BN-11`, `BN-13`, `BN-14` ánh xạ vào `BR-001`–`BR-026`; `BN-12` khóa tại `OOS-P2` (Mục `5.3` & `A.1`).
- **Nhu cầu Các bên liên quan (`15/15`):** `SN-01`–`SN-07`, `SN-09`–`SN-15` ánh xạ vào `BR-001`–`BR-026`; `SN-08` khóa tại `OOS-P2`.
- **Nhu cầu Người dùng (`20/20`):** `UN-01`–`UN-14`, `UN-16`–`UN-20` ánh xạ vào `BR-001`–`BR-026`; `UN-15` khóa tại `OOS-P2`.
- **Yêu cầu Phi chức năng (`16/16`):** `NFR-01`–`NFR-16` kế thừa đầy đủ tại Mục `6.3` và gắn truy vết trong `A.1`.
- **Khoảng cách (`15/15`):** `GAP-01`–`GAP-14` ánh xạ vào `BR-001`–`BR-026`; `GAP-15` khóa tại `OOS-P2`.

---
*Tạo bởi `ba-brd` v1.1.1 (Mode 2 — Enterprise / Banking, BABOK v3 & IEEE 29148:2018) ngày `2026-12-22` — Tuân thủ SSOT `01-intake.md` v2.7, `01c-glossary.md` v1.4 (30 thuật ngữ / 90 từ cấm), `01c-regulations.md` v1.4 (13/13 Active `[Verified]`), `05-needs-analysis.md` v1.1 và `06-deep-analysis.md` v1.2.*
