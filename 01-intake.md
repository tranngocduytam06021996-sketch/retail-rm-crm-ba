---
project: Retail RM CRM
slug: retail-rm-crm
sponsor: Personal Learning Project (Self-Sponsored — Mô phỏng nghiệp vụ IVB)
date: 2026-12-21
version: 2.7
status: approved
tbd_count: 0
doc_language: vi
output_format: md
pipeline_mode: enterprise
drive_folder_id: 1-HBTnEv5UjUlJG8G4h63-vResTl9U3zZ
drive_folder_url: https://drive.google.com/drive/folders/1-HBTnEv5UjUlJG8G4h63-vResTl9U3zZ
is_core_upgrade: false
needs_design_system: false
ui_visual_mode: html-modules
---

# Hồ sơ Khởi tạo Dự án (Project Intake): Retail RM CRM

## 1. Định danh Dự án (Project Identity)

| Trường thông tin | Giá trị |
| --- | --- |
| Tên dự án | **Retail RM CRM** |
| Mã dự án (Slug) | `retail-rm-crm` |
| Kịch bản khởi tạo | **Scenario A — Xây dựng mới (Greenfield)** |
| Chế độ BA Pipeline | **Mode 2 — Enterprise / Banking** (BABOK v3 + Backlog-as-Hub) |
| Ngôn ngữ tài liệu | **Tiếng Việt (`vi`)** |
| Định dạng đầu ra | **Raw Markdown (`.md`)**, Product Backlog (**`.xlsx`**), Prototype **HTML từng Module (`10b`)** — **Không tạo Word/Google Docs** |
| Thư mục Google Drive | [BA Project - Retail RM CRM](https://drive.google.com/drive/folders/1-HBTnEv5UjUlJG8G4h63-vResTl9U3zZ) |
| Người bảo trợ (Sponsor) | **Cá nhân tự chủ trì (Personal Learning Project)** |
| Đơn vị nghiệp vụ mô phỏng | **Khối Khách hàng Cá nhân (Retail Banking — Ngân hàng TNHH Indovina / IVB)** |
| Mức độ ưu tiên | **Cao (Dự án học tập & thực hành end-to-end)** |
| Lộ trình & Ngân sách | **4–6 tuần cho Phase 1 MVP** (linh hoạt theo tiến độ cá nhân) \| **Ngân sách 0đ** (công cụ miễn phí / mã nguồn mở) |

## 2. Bối cảnh Nghiệp vụ (Business Context)

### Vấn đề / Cơ hội (Problem / Opportunity)
**Chuyên viên QHKH cá nhân (`RM`)** cần một **ứng dụng Mobile CRM (Phase 1)** quản lý trọn **Hành trình khách hàng 3 giai đoạn**:
1. **Khách hàng tiềm năng (`Lead` — chưa có CIF):** `RM` tạo nhanh **tên, SĐT, sản phẩm quan tâm, trạng thái tiếp cận/tư vấn, Lịch hẹn gọi lại (`Next Follow-up Date`)** và **Ghi chú giọng nói (`Voice-to-Text Note`)**.
2. **Khách hàng cá nhân (`KHCN`) đã mở CIF:** **Đồng bộ dữ liệu từ Bộ điều hợp Core Banking giả lập** để nắm toàn bộ **Danh mục 4 nhóm sản phẩm** KH đang dùng tại ngân hàng, theo dõi **Hồ sơ sau tạo CIF** và hỗ trợ cảnh báo đa sản phẩm tinh gọn (**đáo hạn Tiền gửi/Tiết kiệm `T-7 & T-3`**, **trạng thái kích hoạt Thẻ tín dụng & cờ gợi ý bán chéo** — *Should Have*).
3. **KHCN có khoản vay tại IVB:** **Đồng bộ dữ liệu từ Bộ điều hợp LOS giả lập** để nắm **Hồ sơ năng lực tài chính & pháp lý (LOS)** gồm **mức lương/thu nhập, tình trạng pháp lý, tình trạng tài chính, dư nợ và Lịch trả nợ tại IVB**; riêng **Khoản vay mua ô tô** kiểm soát sát **Giấy biên nhận thế chấp (Giấy đi đường — 6 tháng/lần)** và **Bảo hiểm vật chất ô tô thế chấp**, đồng thời nhận **Nhắc nợ tự động T-3** kèm **Mẫu tin nhắn Zalo cá nhân**.

### Điểm đau hiện tại (Current Pain Points)
- **Khách hàng tiềm năng (`Lead`)** đang tiếp cận/tư vấn thường chỉ ghi chép rời rạc trên sổ tay hoặc tin nhắn nháp; khi đi thị trường **khó gõ tay ghi chú dài** và dễ quên **Lịch hẹn gọi lại (`Next Follow-up Date`)** dẫn tới `Stale Lead`.
- **Thông tin KH, SĐT và Lịch sử cuộc gọi & Ghi chú sau gọi** phân tán, thiếu cơ chế ghi chú nhanh (**Quick Tags** & **Cam kết trả nợ `Promise-to-Pay`**) ngay sau cuộc gọi.
- **Thiếu bức tranh tổng thể 360°** giữa **Core Banking** (sản phẩm đang dùng sau mở `CIF`, đáo hạn tiết kiệm, kích hoạt thẻ) và **LOS** (lương, pháp lý, tài chính, dư nợ, **Lịch trả nợ** tại IVB).
- **Rủi ro bỏ sót mốc tài sản đảm bảo ô tô**: quá hạn **Giấy đi đường (chu kỳ 6 tháng)** hoặc chậm tái tục **Bảo hiểm vật chất ô tô thế chấp**.
- **Rà soát danh sách đến hạn và soạn tin Zalo thủ công** tốn thời gian, dễ nhắc trễ dẫn đến phát sinh **Nợ quá hạn & Nhóm nợ (1–5)**.

### Tác động nghiệp vụ nếu không triển khai (Business Impact)
- **Rơi rụng Khách hàng tiềm năng (`Lead`)** do không theo sát trạng thái tư vấn, lịch hẹn gọi lại và ghi chú nhu cầu kịp thời.
- Gia tăng rủi ro **Nợ quá hạn & Nhóm nợ (1–5)** do nhắc nợ không kịp thời trước kỳ thanh toán.
- **Giảm trải nghiệm khách hàng** khi không được nhắc gia hạn **Giấy đi đường**, tái tục **Bảo hiểm vật chất ô tô thế chấp** hoặc đáo hạn **Tiền gửi/Tiết kiệm** đúng hạn.
- **Giảm năng suất đội ngũ `RM`** do phải tra cứu rời rạc giữa sổ tay cá nhân, Core Banking và LOS.

### Tác nhân kích hoạt (Trigger)
Nhu cầu số hóa công cụ tác nghiệp hàng ngày cho đội ngũ **Chuyên viên QHKH cá nhân (`RM`)**, triển khai **Phase 1 trên Mobile App** (định hướng **Trợ lý Tác nghiệp & Cảnh báo Đa sản phẩm tinh gọn** — `01d` Chiến lược A) trước khi mở rộng sang **Phase 2 trên Website**.

## 3. Mục tiêu và Tiêu chí Thành công (Objectives & Success Criteria)

### Mục tiêu nghiệp vụ (Business Objectives)
1. Triển khai **Mobile CRM (Phase 1 — Cross-platform iOS & Android)** quản lý xuyên suốt **Hành trình khách hàng 3 giai đoạn**: **`Lead` mới (có Ghi chú giọng nói & `Next Follow-up Date`)** → **`KHCN` đã có `CIF` (đồng bộ `Mock Core Banking Adapter API`)** → **`KHCN` có khoản vay (đồng bộ `Mock LOS Adapter API` tại IVB)**.
2. Quản lý tập trung **hồ sơ KH, SĐT, ghi chú chăm sóc, Lịch sử cuộc gọi & Ghi chú sau gọi (`Quick Tags` + `Promise-to-Pay`)** và **Hồ sơ sau tạo CIF**.
3. Số hóa kiểm soát **mốc tuân thủ Khoản vay mua ô tô**: **Giấy biên nhận thế chấp (Giấy đi đường — 6 tháng/lần)** và **Bảo hiểm vật chất ô tô thế chấp** với **Cảnh báo mốc TSĐB ô tô (T-30 & T-7)**, mở rộng linh hoạt sang **Cảnh báo đáo hạn Tiền gửi/Tiết kiệm (T-7 & T-3)** và lọc **Thẻ tín dụng chưa kích hoạt** (*Should Have*).
4. **Nhắc nợ tự động T-3** (báo **số lượng + danh sách KH đến hạn kỳ này**) và **tự động sinh Mẫu tin nhắn Zalo cá nhân** (1 chạm Copy & mở nhanh Zalo).

### Chỉ số đo lường chính (Key KPIs)
- Hoàn thiện **100% bộ tài liệu Pre-Dev đạt chuẩn DoR Gate 4**.
- Build chạy thông suốt **8/8 nhóm tính năng cốt lõi Phase 1** trên **Mock Core Banking & Mock LOS Adapter API + nhập/import tay**.
- Mục tiêu nghiệp vụ giả lập: **giảm ≥ 50% thời gian rà soát & gửi nhắc nợ T-3**, **100% KH vay ô tô được cảnh báo đúng hạn T-30 & T-7**, rút ngắn thao tác tạo `Lead` mới xuống **< 30 giây nhờ Ghi chú giọng nói**.

### Định nghĩa Hoàn thành (Definition of Done)
Đạt **PASS tại DoR Gate 4** (0 Blocker, 100% truy vết từ `01c` đến `11-api-spec.md`) và hoàn thiện **Phase 1 Mobile App** đáp ứng đầy đủ phạm vi và tiêu chuẩn bảo mật **Ẩn dữ liệu theo màn hình & Che số liệu tài chính (5 trường nhạy cảm + `1-Tap Unmask`) + Khóa ứng dụng (PIN / Sinh trắc học)**.

## 4. Các bên liên quan & Phân quyền (Stakeholders & RBAC)

| Nhóm đối tượng | Vai trò / Quyền hạn (Đã chốt `Q-03: A`, `01d`, `CR-02`) |
| --- | --- |
| **Chuyên viên QHKH cá nhân (`RM`)** | **Vai trò chính Phase 1**: tạo `Lead` mới (**Ghi chú giọng nói**, **Lịch hẹn gọi lại `Next Follow-up Date`**), quản lý **danh mục `Lead` & `KHCN` do mình phụ trách** (**Phân quyền dữ liệu theo RM (`RM Data Isolation`)** — quyền `Own`), dùng **Quick Tags** & **Cam kết trả nợ (`Promise-to-Pay`)** sau cuộc gọi, xem dữ liệu đồng bộ **Core Banking & LOS**, nhận **Nhắc nợ tự động T-3** (cùng **đáo hạn tiết kiệm `T-7`/`T-3`** & cờ bán chéo *Should Have*) và gửi **Mẫu tin nhắn Zalo cá nhân**. **Bị chặn quyền Export dữ liệu (Excel/CSV)** (`CR-02`). |
| **Quản lý nhóm QHKH (`Team Lead`)** | **Vai trò giám sát Phase 1**: xem **báo cáo tổng hợp & danh sách KH sắp đến hạn / tiến độ tư vấn / Thời gian tồn đọng hồ sơ (`Stage Aging`) / cảnh báo `Stale Lead` (> 5 ngày chưa tương tác) / thống kê trạng thái tác nghiệp (`Đã gửi nhắc / Chưa nhắc` từ `ReminderLog`)** của cả nhóm (quyền `Team`) để đôn đốc thu hồi nợ và gia hạn TSĐB; chỉ `Team Lead` có quyền xuất báo cáo tổng hợp khi mở ở Phase 2 (`CR-02`, `01d` Should Have #6). |
| **Khách hàng cá nhân (`KHCN`)** | Đối tượng được quản lý trên CRM (từ `Lead` đến `KHCN` hiện hữu/vay vốn tại IVB) và là **người nhận tin nhắn nhắc nợ/nhắc hạn qua Zalo cá nhân**. |
| **Chủ dự án (BA / Builder)** | Đóng vai trò **Product Owner + BA + Tech Lead** phê duyệt mọi cổng Gate và cấu hình **Mock Core Banking & Mock LOS API**. |

## 5. Phạm vi Dự án (Scope)

### Trong phạm vi Phase 1 — Mobile App (In Scope — 8 Nhóm tính năng cốt lõi + `01d` Strategy A + `CR-01..07` + `01f` Adopt)
1. **Quản lý Khách hàng tiềm năng (`Lead`) & Ghi chú giọng nói (`Voice-to-Text Note`):**
   - Cho phép `RM` tạo nhanh **Tên khách hàng**, **Số điện thoại**, **Sản phẩm khách hàng quan tâm**, **Trạng thái chăm sóc** *(Đang tiếp cận, Đang tư vấn, Chờ bổ sung hồ sơ, Đã chuyển đổi CIF...)* và **Ghi chú nhanh**.
   - **Lịch hẹn gọi lại (`Next Follow-up Date`) & Cảnh báo `Stale Lead` (`01d` Must Have #1):** Cho phép đặt ngày/giờ hẹn tương tác tiếp theo cho `Lead`/`KHCN`; tự động gắn cờ cảnh báo **`Stale Lead`** khi hồ sơ quá **5 ngày** chưa tương tác để đẩy lên Dashboard **`RM`** và **`Team Lead`**.
   - **Kiểm tra trùng lặp SĐT trước khi lưu (`BR-prop-03` — Gate `01f`):** Kiểm tra trùng SĐT trong phạm vi `rm_id` (`RM Data Isolation`): nếu trùng hồ sơ của chính `RM` thì gợi ý mở hồ sơ cũ; nếu trùng `KHCN` thuộc `RM` khác chỉ báo thông điệp trung lập liên hệ `Team Lead` mà **không lộ tên KH hay `RM` phụ trách** (`REG-01`).
   - **Hỗ trợ Ghi chú giọng nói (`Voice-to-Text Note`)** bằng Speech-to-Text native iOS/Android (**chỉ lưu văn bản, không lưu file ghi âm** theo `REG-02`, `REG-INT-05`) kèm **khôi phục bản nháp tạm trong RAM khi rớt mạng** và tự hủy khi hết Session Timeout 5 phút (`BR-prop-01` — Gate `01f`).
   - **Chuyển đổi `Lead` → `CIF` không xóa lịch sử (`CR-01`):** Khi `Lead` mở `CIF`, bản ghi `Lead` chuyển sang trạng thái `Converted`, liên kết 1-1 với mã `CIF` và tự động thừa kế toàn bộ `Voice-to-Text Note` + lịch sử gọi trước đó.
   - **Chỉ báo Thời gian tồn đọng hồ sơ (`Stage Aging` — `CR-04`):** Hiển thị nhãn số ngày hồ sơ đang ở trạng thái hiện tại *(VD: "Đang tư vấn · 5 ngày")* giúp `RM` và `Team Lead` phát hiện hồ sơ bị kẹt.
2. **Quản lý Hồ sơ & Ghi chú khách hàng (Customer Profile & Notes):** Lưu trữ tập trung **thông tin KH**, **SĐT** và **lịch sử ghi chú** chăm sóc xuyên suốt vòng đời; hỗ trợ **Ghim ghi chú quan trọng (`Pin Note`, tối đa 1–2 ghi chú/KH)**, **Đánh dấu sao KH ưu tiên (`Starred`)** (`CR-03`), **Màn hình trống có CTA hướng dẫn & bảo toàn `created_by` khi chuyển giao `rm_id`** (`BR-prop-08` — Gate `01f`), và **cờ từ chối nhận tin chăm sóc (`Opt-out`)** theo `REG-02` (`01d` Must Have #3, `TS-06` — Gate `01f`).
3. **Lịch sử cuộc gọi & Ghi chú sau gọi (`Q-05: A`, `BR-prop-02`, `01d` Must Have #2):** Bấm **icon Gọi nhanh** (`tel:` URI) từ Dashboard/Danh sách hoặc Chi tiết KH, tự động ghi nhận lịch sử gọi và **bật popup ghi chú ngắn (hỗ trợ text/giọng nói) ngay khi quay lại App**; tích hợp **Quick Tags 1 chạm** (`Không nghe máy`, `Hẹn gọi lại`, `Đã hứa nộp tiền`, `Đã gửi hồ sơ`) và trường **Cam kết trả nợ (`Promise-to-Pay`)** theo dõi từ `T-3` đến `T-0`; **giữ nguyên ngữ cảnh popup sau khi mở khóa lại (`Context-Preserving Re-Auth`)** nếu cuộc gọi kéo dài vượt Session Timeout 5 phút (Gate `01f`).
4. **Theo dõi Hồ sơ sau tạo CIF & Đồng bộ Bộ điều hợp Core Banking giả lập:**
   - Theo dõi **tình trạng xử lý Hồ sơ sau tạo CIF** (kèm nhãn `Stage Aging` theo `CR-04` và giữ liên kết lịch sử từ `Lead` `Converted` theo `CR-01`).
   - **Đồng bộ dữ liệu từ Bộ điều hợp Core Banking giả lập** (chế độ chỉ đọc `Read-only`, kèm **nhãn mốc đồng bộ gần nhất `Last Synced At`** theo `TS-04` — Gate `01f`) để hiển thị **Danh mục 4 nhóm sản phẩm** (**Khoản vay**, **Thẻ tín dụng**, **Tiền gửi/Tiết kiệm**, **Bảo hiểm / Bancassurance**) và **chi tiết từng sản phẩm**.
   - **Mở rộng đa sản phẩm tinh gọn *(Should Have — cuối Phase 1B, `01d` Strategy A)*:**
     - **Cảnh báo đáo hạn Tiền gửi/Tiết kiệm (`T-7 & T-3`)** (`01d` Should Have #4) đọc trường `maturity_date` từ **`Mock Core Banking Adapter API`** kèm **Mẫu tin nhắn Zalo cá nhân** mời tái tục chuẩn `REG-INT-02`.
     - **Trạng thái kích hoạt `Thẻ tín dụng` & Cờ gợi ý bán chéo (`Cross-sell Tag`)** (`01d` Should Have #5) trên **Danh mục 4 nhóm sản phẩm** để lọc nhanh KH chưa kích hoạt thẻ hoặc mới dùng 1/4 nhóm sản phẩm.
5. **Đồng bộ Hồ sơ năng lực tài chính & pháp lý (LOS) tại IVB:**
   - Với `KHCN` có khoản vay, **đồng bộ từ Bộ điều hợp LOS giả lập** (chỉ đọc `Read-only`, có nhãn `Last Synced At`) gồm: **mức lương / thu nhập**, **tình trạng pháp lý**, **tình trạng tài chính**, **dư nợ hiện tại**, **Nợ quá hạn & Nhóm nợ (1–5)** và **Lịch trả nợ chi tiết tại IVB**.
   - **Kéo nhóm nợ cao nhất cấp khách hàng (`Highest Debt Group Roll-up` — `BR-prop-04`, Gate `01f`):** Hiển thị `max_debt_group` theo `REG-07` và ưu tiên sắp xếp theo `DPD giảm dần → T-3`.
6. **Theo dõi Lịch trả nợ (Repayment Schedule):** Tra cứu **Lịch trả nợ chi tiết theo từng kỳ** (gốc, lãi, ngày đến hạn, trạng thái thanh toán, `DPD`) của khách hàng vay tại IVB.
7. **Theo dõi đặc thù Khoản vay mua ô tô (`Q-04: A`, `BR-prop-07`):**
   - Theo dõi **Giấy biên nhận thế chấp (Giấy đi đường)** (chu kỳ mặc định **6 tháng/lần**, cho phép điều chỉnh `1–12` tháng theo `REG-INT-04`), kích hoạt **Cảnh báo mốc TSĐB ô tô (T-30 & T-7)**.
   - Theo dõi **Bảo hiểm vật chất ô tô thế chấp** (cho phép nhập/chọn tự do công ty bảo hiểm theo `REG-06`), cảnh báo **`T-30 & T-7`**.
   - **Tự động đóng cảnh báo khi khoản vay tất toán (`Closed / Settled` — `BR-prop-07`, Gate `01f`)** nhưng giữ nguyên lịch sử chỉ đọc để đối chiếu.
8. **Nhắc nợ tự động T-3, Lịch công việc chuẩn Mobile & Mẫu tin nhắn Zalo cá nhân (`Q-02: A`, `CR-05`, `BR-prop-05`, `BR-prop-06`):**
   - **Scheduled Job hàng ngày (08:00)** chạy cố định cho các mốc (`T-3` trả nợ, `T-30 & T-7` **Giấy đi đường**, `T-30 & T-7` **Bảo hiểm vật chất ô tô thế chấp**, và **`T-7 & T-3` đáo hạn Tiền gửi/Tiết kiệm** *— Should Have*), tự động nhắc `RM` kèm **số lượng** và **danh sách KH đến hạn kỳ này**.
   - **Lịch công việc chuẩn Mobile (`Mobile-first Calendar` — `CR-05`):** Giao diện lịch tuần/tháng dạng vuốt ngang có chấm màu phân loại, bấm vào từng ngày hiển thị **tách rõ từng nhóm việc** *(Nhắc nợ `T-3`, Hạn TSĐB ô tô `T-30`/`T-7`, Lịch hẹn gọi lại, Đáo hạn tiết kiệm `T-7`/`T-3` — Should Have)*.
   - **Kiểm tra tươi dữ liệu trước khi nhắc nợ (`BR-prop-05` — Gate `01f`):** Kiểm tra nhanh trạng thái kỳ trả nợ từ Mock LOS API trước khi sinh mẫu tin (khóa nút nhắc nếu đã `Paid`, hỗ trợ ghi nhận *"KH báo đã nộp tiền — Chờ đối soát"*).
   - **Tự động sinh Mẫu tin nhắn Zalo cá nhân** (chuẩn `REG-INT-02`, `REG-06`) kèm nút **1 chạm Copy & mở nhanh Zalo cá nhân** (Deep Link / Share Sheet), **popup xác nhận 1 chạm ghi `ReminderLog` + nút Fallback chuyển sang Gọi điện (`tel:`) khi SĐT chưa có Zalo** (`BR-prop-06` — Gate `01f`).

### Ngoài phạm vi Phase 1 (Out of Scope)
- **Phiên bản Website dành cho nhân viên:** Chuyển sang **Phase 2**.
- **Hạng mục Defer sang Phase 2 (`CR-07`, `01d` & Gate `01f`):** Kanban Pipeline đa cột & tùy biến góc nhìn bảng trên Web cho `Team Lead`; đính kèm ảnh/file chứng từ vào Ghi chú (Object Storage mã hóa); cấu hình Workflow động & Webhook 2 chiều; **bảng ngày nghỉ lễ động (`Skip Non-Work Days`)**; **Check-in GPS & Định vị khách hàng gần đây (`Nearby Customers`)**; **quản lý mốc tuân thủ chi tiết cho Vay BĐS** *(bảo hiểm cháy nổ, chu kỳ tái định giá TSĐB, hồ sơ công chứng)*; **theo dõi tái tục phí năm 2+ Bảo hiểm (`Bancassurance`) & Dashboard KPI cá nhân hóa theo quý**.
- **Hạng mục loại bỏ hoàn toàn (Reject — Gate `01e` & Gate `01f`):** Email Marketing Campaigns / Mail Merge PDF; Customer Portal / Support Cases; **AI tóm tắt cuộc gọi / AI chấm điểm `Lead` / AI Agents tự động gửi tin** & đồng bộ Email 2 chiều; **đồng bộ ngoại tuyến toàn phần dữ liệu trên máy (Full Offline Sync)**; **tích hợp tổng đài VoIP ghi âm**; **sơ đồ quan hệ hộ gia đình đa tầng (Household Roll-up)**.
- **Kết nối hạ tầng Core/LOS sản xuất của IVB hoặc kênh Zalo OA/ZNS có phí:** Không thuộc Phase 1 (dùng **Mock Core Banking & Mock LOS API** theo chuẩn Adapter Pattern).
- **Phê duyệt tín dụng, hạch toán Core Banking, khởi tạo `CIF` mới trực tiếp trên App:** Không nằm trong Phase 1.

### Ràng buộc (Constraints)
- **Lộ trình 2 giai đoạn:** **Phase 1 (Mobile App — Cross-platform)** trước, **Phase 2 (Web App)** sau — kiến trúc dữ liệu & REST API phải **dùng chung cho cả Mobile và Web**.
- **Chi phí 0đ:** Toàn bộ công cụ mock dữ liệu, Speech-to-Text (native iOS/Android OS), gửi tin Zalo và lưu trữ đều ưu tiên giải pháp miễn phí / mã nguồn mở.
- **Kiểm soát tải tiến độ (`RSK-05`):** Nhóm tính năng mở rộng `01d` (`Đáo hạn tiết kiệm T-7/T-3`, `Kích hoạt Thẻ tín dụng & Cross-sell Tag`) được phân tầng rõ ở mức **`Should Have` (cuối Phase 1B)** để bảo vệ tiến độ **4–6 tuần** của 1 cá nhân.

## 6. Bối cảnh Kỹ thuật, Tích hợp & Bảo mật (Technical & Compliance Context)

### Kiến trúc nguồn dữ liệu & Giả lập (`Q-01: A`)
- **Mô hình Hybrid (Mock Core Banking & Mock LOS Adapter API + Nhập/Import tay):**
  - **Bộ điều hợp Core Banking giả lập:** Đồng bộ theo `CIF` để lấy **Danh mục 4 nhóm sản phẩm & chi tiết sản phẩm** tại ngân hàng (chỉ đọc `Read-only`, kèm `Last Synced At`, hỗ trợ trường `maturity_date` & trạng thái kích hoạt thẻ cho `Should Have`).
  - **Bộ điều hợp LOS giả lập:** Đồng bộ hồ sơ khoản vay để lấy **Hồ sơ năng lực tài chính & pháp lý (LOS)**, **dư nợ, Nhóm nợ (1–5), Lịch trả nợ tại IVB** cùng thông tin TSĐB ô tô (**Giấy đi đường**, **Bảo hiểm vật chất ô tô thế chấp**).
  - **Nhập tay / Import Excel:** Cho phép `RM` tạo `Lead` mới trực tiếp trên App và nhập/import dữ liệu test ở môi trường học tập.
  - Khi nâng cấp kết nối hạ tầng thật: chỉ thay lớp Adapter ở Backend, **không phải sửa giao diện Mobile App**.

### Điểm tích hợp & Bảo mật Mobile Phase 1 (`Q-02: A`, `Q-05: A`, `Q-06: A`, `CR-02`, `CR-06`, Gate `01f`, chốt `CHG-06`)
- **Ghi chú giọng nói (`Voice-to-Text Note`):** Sử dụng **Speech-to-Text native iOS/Android** (miễn phí, hỗ trợ tiếng Việt), **chỉ lưu văn bản, không lưu file ghi âm** (`REG-02`, `REG-INT-05`).
- **Zalo (`Q-02: A`):** **1 chạm Copy Mẫu tin nhắn Zalo cá nhân & mở nhanh Zalo** qua Deep Link / Share Sheet (miễn phí 100%), xác nhận `ReminderLog` qua popup 1 chạm + Fallback Gọi điện (`BR-prop-06`).
- **Cuộc gọi trên Mobile OS (`Q-05: A`):** **Cross-platform (Flutter / React Native)**; gọi qua `tel:` URI từ App và bắt sự kiện quay lại App để **mở popup ghi chú nhanh (kèm Quick Tags & `Promise-to-Pay`)**, giữ ngữ cảnh sau Re-Auth (`BR-prop-02`).
- **Bảo mật dữ liệu trên thiết bị (Khóa theo `01c-regulations.md` v1.4 — `REG-INT-03`, chốt `CHG-06` ngày `2026-12-21`):**
  - **Kiến trúc trực tuyến ưu tiên (`Online-first`)**, **chặn quyền Export dữ liệu với vai trò `RM`** (`CR-02`).
  - **Ẩn dữ liệu theo màn hình & Che số liệu tài chính (`REG-INT-03`):** **(1) Ẩn hoàn toàn `CIF` & `SĐT` ở Dashboard và Danh sách KH** (tác nghiệp nhanh bằng icon Gọi/Zalo); **(2) Trong Chi tiết KH, che (`Masking`) mặc định 5 trường nhạy cảm (`SĐT`, `CIF`, `Mức lương/Thu nhập`, `Dư nợ`, `Số tiền kỳ trả nợ`) và hỗ trợ 1 nút bấm mở xem nhanh (`1-Tap Unmask`)** kèm **Audit Log bất biến** (`user_id`, `customer_id`, `field_name`, `timestamp`) và tự che lại sau **30 giây**.
  - **Khóa ứng dụng (PIN / Sinh trắc học FaceID/TouchID)** sau Session Timeout 5 phút, **thu hồi phiên từ xa (`Remote Session Revoke`)**, và **che màn hình xem trước App Switcher (`Privacy Blur`)** (`TS-05`, `REG-03`, `REG-04`).

### Quy định & Tuân thủ (Regulatory / Compliance)
Đã khóa **30 thuật ngữ chuẩn / 90 từ cấm** tại **`01c-glossary.md` v1.4** và **13/13 quy định Active `[Verified]`** tại **`01c-regulations.md` v1.4** (`GATE 01c`):
- **8 văn bản pháp lý (`REG-01`–`REG-08`):** Luật Các TCTD `32/2024/QH15` (Điều 13 & Điều 15 khoản 5), Luật Bảo vệ dữ liệu cá nhân `91/2025/QH15` & NĐ `356/2025/NĐ-CP`, Thông tư `09/2020/TT-NHNN`, Thông tư `50/2024/TT-NHNN` (SĐBS `77/2025/TT-NHNN`), Luật TTATGTĐB `36/2024/QH15` & NĐ `21/2021/NĐ-CP`, Thông tư `31/2024/TT-NHNN`, Thông tư `39/2016/TT-NHNN` (SĐBS `06/2023` & `12/2024/TT-NHNN`).
- **5 khung quy tắc nội bộ giả lập (`REG-INT-01`–`REG-INT-05`):** Nhắc nợ `T-3`, TSĐB `T-30`/`T-7` & đáo hạn tiết kiệm `T-7`/`T-3`; chuẩn hóa **Mẫu tin nhắn Zalo cá nhân** + Freshness Check; **Ẩn dữ liệu theo màn hình & Che 5 trường nhạy cảm + `1-Tap Unmask`**, chặn Export RM, Privacy Blur & Context-Preserving Re-Auth; chu kỳ **Giấy đi đường** mặc định 6 tháng (`1–12`); quản trị **Hành trình khách hàng 3 giai đoạn** (`Converted` không xóa), Duplicate Check SĐT & `Voice-to-Text` chỉ lưu văn bản.

## Bảng Tổng hợp 10 Quyết định Đã Chốt (Closed Decisions — `0 TBD`)

| Mã | Hạng mục | Quyết định đã chốt |
| :-: | :--- | :--- |
| `D-01` | Sponsor & Đơn vị | **Cá nhân tự chủ trì (Personal Learning Project)** — mô phỏng **Retail Banking IVB** |
| `D-02` | Timeline & Ngân sách | **4–6 tuần Phase 1 MVP** \| **Ngân sách 0đ** (Open-source / Free-tier) |
| `D-03` (`Q-01`) | Nguồn dữ liệu | **3 nguồn:** Nhập tay `Lead` (+ `Voice-to-Text Note` + Check trùng SĐT + `Next Follow-up Date`) \| **Mock Core Banking API** (`CIF`/4 nhóm SP + `Last Synced At` + `maturity_date`) \| **Mock LOS API** (Lương, Pháp lý, Tài chính, Dư nợ, Nhóm nợ 1–5 & Lịch trả nợ IVB) |
| `D-04` (`Q-02`) | Gửi tin nhắn Zalo | **Tự động sinh Mẫu tin nhắn Zalo cá nhân + Kiểm tra tươi dữ liệu + 1 chạm Copy & mở Zalo + Popup xác nhận `ReminderLog` & Fallback Gọi điện** |
| `D-05` (`Q-03`) | Phân quyền (RBAC) | **2 vai trò: `RM`** (quyền `Own`, **chặn Export**) + **`Team Lead`** (quyền `Team` xem tổng hợp nhóm, **`Stale Lead`**, tỷ lệ `Đã gửi nhắc / Chưa nhắc`) (`CR-02`, `01d`) |
| `D-06` (`Q-04`) | Mốc nhắc hạn & Lịch | **Scheduled Job cố định (`08:00`)**: Nhắc nợ **`T-3`** (ưu tiên `max_debt_group`) \| **Giấy đi đường** & **Bảo hiểm vật chất ô tô thế chấp** **`T-30 & T-7`** (tự đóng khi tất toán) \| **Đáo hạn Tiền gửi/Tiết kiệm `T-7 & T-3`** *(Should Have)* + **Lịch công việc chuẩn Mobile** tách nhóm việc (`CR-05`, `01d`) |
| `D-07` (`Q-05`) | Nền tảng Mobile | **Cross-platform (iOS & Android)**; bấm Gọi từ App → bật popup Note khi quay lại (Quick Tags + `Promise-to-Pay` + giữ ngữ cảnh sau Re-Auth) + **Voice-to-Text native** (giữ nháp RAM khi rớt mạng) + `Pin Note`/`Starred`/`Stage Aging` (`CR-03`, `CR-04`, `01d`) |
| `D-08` | Danh mục sản phẩm | **4 nhóm:** Khoản vay *(trọng tâm Khoản vay mua ô tô)*, Thẻ tín dụng *(theo dõi kích hoạt — Should Have)*, Tiền gửi/Tiết kiệm *(đáo hạn `T-7`/`T-3` — Should Have)*, Bảo hiểm (`Bancassurance`) |
| `D-09` (`Q-06`) | Bảo mật Mobile | **Online-first + Chặn Export RM + Ẩn `CIF`/`SĐT` ở Dashboard/Danh sách + Che mặc định 5 trường nhạy cảm ở Chi tiết KH (`SĐT`, `CIF`, `Mức lương/Thu nhập`, `Dư nợ`, `Số tiền kỳ trả nợ`) kèm `1-Tap Unmask` & Audit Log Unmask (tự che lại 30s) + Khóa PIN/Sinh trắc học + App Switcher Privacy Blur + Cờ `Opt-out`** (`REG-INT-03` v1.4, chốt `CHG-06`) |
| `D-10` | KPI Phase 1 | **Đạt DoR Gate 4**, chạy đủ **8 nhóm tính năng cốt lõi**, tạo `Lead` **< 30s**, giả lập **giảm ≥ 50% thời gian nhắc nợ T-3** |

## Bước tiếp theo (Next Steps)

- [x] Hợp nhất và chốt **`01-intake.md` v2.7 (`0 TBD`, raw Markdown, thống nhất 1 bản duy nhất tại `intake/retail-rm-crm/intake.md` & `documents/01-intake.md`)** (`status: approved` — đồng bộ `01d` Strategy A + `01e` `CR-01..07` + `01f` `BR-prop-01..08` + chốt `CHG-06` **5 trường nhạy cảm + `1-Tap Unmask`**)
- [x] **Anchor `01b`** (`design-system-architect` Phase 1–2) — **`[SKIPPED]`** theo yêu cầu BA
- [x] **Milestone `01c`** (`ba-domain-knowledge` — Khóa **`01c-glossary.md` & `01c-regulations.md` v1.4** tại **`GATE 01c`**: 30 thuật ngữ / 90 từ cấm, 13/13 Active `[Verified]`)
- [x] **Milestone `01d`** (`01d-actor-roleplay-discovery.md` v1.0) — **`[APPROVED — Gate 01d]`** ngày `2026-12-21`
- [x] **Milestone `01e`** (`01e-repo-benchmark.md` v1.1 — EspoCRM & Twenty CRM) — **`[APPROVED — Gate 01e]`** ngày `2026-12-21`
- [x] **Milestone `01f`** (`01f-market-product-benchmark.md` v1.2 — Salesforce FSC, MISA AMIS, Zoho CRM) — **`[APPROVED — Gate 01f]`** ngày `2026-12-21`
- [ ] Phê duyệt **`GATE 05`** (`05-needs-analysis.md` v1.1) và chuyển sang **`06-deep-analysis.md`** / **`07-brd.md`**

*Cập nhật v2.7 (hợp nhất Split-Brain `intake` v2.5/v2.6, nạp đầy đủ `01d` Strategy A và chốt `CHG-06` **5 trường nhạy cảm + `1-Tap Unmask`** theo `01c` v1.4) ngày 2026-12-21*
