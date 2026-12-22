---
project: Retail RM CRM
slug: retail-rm-crm
milestone: 01f-market-product-benchmark
date: 2026-12-21
version: 1.2
status: approved
approved_date: 2026-12-21
doc_language: vi
output_format: md
pipeline_mode: enterprise
drive_folder_id: 1-HBTnEv5UjUlJG8G4h63-vResTl9U3zZ
ssot_refs:
  - 01-intake.md (v2.7, approved)
  - 01c-glossary.md (v1.4, approved — 30 terms / 90 banned)
  - 01c-regulations.md (v1.4, approved — 13/13 Active Verified)
  - 01d-actor-roleplay-discovery.md (v1.0, approved)
  - 01e-repo-benchmark.md (v1.1, approved — CR-01..CR-07)
products_benchmarked:
  - Salesforce Financial Services Cloud (FSC) Mobile
  - MISA AMIS CRM Mobile
  - Zoho CRM Mobile
---

# Báo cáo Đối chuẩn Sản phẩm Thị trường (Market Product Benchmark): Retail RM CRM

- **Dự án:** **Retail RM CRM** (`retail-rm-crm`) | **Chế độ:** Mode 2 — Enterprise / Banking (Mô phỏng Khối Bán lẻ IVB)
- **Milestone:** `01f` (Market Product Benchmarking & Competitive Analysis) | **Trạng thái:** `[APPROVED — GATE 01f ngày 2026-12-21]`
- **Đầu vào SSOT bắt buộc:** `01-intake.md` (v2.5 → đồng bộ sang v2.7), `01c-glossary.md` (v1.4 — 30 thuật ngữ chuẩn / 0 từ cấm), `01c-regulations.md` (v1.4 — 13/13 quy định `[Verified]`), đối chiếu bổ sung `01d-actor-roleplay-discovery.md` và `01e-repo-benchmark.md` (`CR-01`–`CR-07`).
- **Tuyên bố cách ly dữ liệu ngoài (External Data Isolation Guard):** Toàn bộ thông tin sản phẩm thương mại, tài liệu tính năng và phản hồi người dùng trên kho ứng dụng / G2 chỉ được sử dụng như **dữ liệu tham khảo thị trường**; không suy đoán thông số đóng kín (mọi hạng mục chưa có dữ liệu công khai được gắn nhãn `[TBD]`).

## 1. Tổng quan Đối chuẩn & Bối cảnh Thị trường

Báo cáo đối chuẩn **3 sản phẩm thương mại tiêu biểu** *(đã được BA xác nhận tại `GATE 01f` — `Q-01`)* đại diện cho 3 trục chuẩn mực cốt lõi của **Retail RM CRM**: **(1) Chuẩn mực Ngân hàng Bán lẻ toàn cầu**, **(2) Chuẩn mực tác nghiệp thị trường & Zalo tại Việt Nam**, và **(3) Chuẩn mực UX Mobile-first có gói miễn phí**.

| Tiêu chí | **Salesforce Financial Services Cloud (FSC) Mobile** | **MISA AMIS CRM Mobile** | **Zoho CRM Mobile** |
| :--- | :--- | :--- | :--- |
| **Vai trò đối chuẩn** | Sản phẩm dẫn đầu toàn cầu mảng Ngân hàng & Quản lý quan hệ KHCN | Sản phẩm thương mại phổ biến hàng đầu tại Việt Nam (hơn 280.000–350.000 doanh nghiệp) | Sản phẩm toàn cầu mạnh về trải nghiệm di động gọn nhẹ (có bản Free tối đa 3 người dùng) |
| **Phân khúc mục tiêu** | Ngân hàng thương mại quy mô lớn, Private/Retail Banking toàn cầu | Doanh nghiệp SME & Enterprise tại Việt Nam có đội ngũ đi thị trường | Cá nhân, nhóm kinh doanh nhỏ đến doanh nghiệp vừa & lớn |
| **Nền tảng hỗ trợ** | Web Lightning + Mobile App (iOS, Android) | Web + Mobile App (iOS, Android), liên thông hệ sinh thái MISA AMIS | Web + Mobile App (iOS, Android), hệ sinh thái Zoho |
| **Điểm mạnh cốt lõi** | **Hồ sơ 360° tài chính** (Financial Accounts, Household), **Action Plans** (tự bỏ qua ngày nghỉ lễ khi tính hạn), **Document Checklist Items**, phân quyền & Audit Trail cấp ngân hàng | **Tác nghiệp hiện trường Việt Nam**: gọi điện & nhắn **Zalo cá nhân** (hỗ trợ đến 20 tài khoản) / Zalo OA, đồng bộ lịch điện thoại, ghi nhận tương tác nhanh, báo cáo quản lý thời gian thực | **UX di động tối ưu 1 tay**: **Ghi chú giọng nói** gắn vào bản ghi, ghi nhật ký cuộc gọi tức thì, tìm kiếm toàn cục (Global Search), thẻ nhãn (Tags), cảnh báo lịch hẹn |
| **Chi phí thương mại** | Rất cao (bản quyền doanh nghiệp + chi phí triển khai 10–16 tuần) | Trả phí thuê bao theo người dùng/gói + phụ phí tích hợp kênh ngoài | Có gói Free giới hạn; gói trả phí từ cấp Standard trở lên |
| **Độ tương đồng với `01-intake.md` v2.5** | **Cao về nghiệp vụ ngân hàng** (Hồ sơ sau tạo CIF, khoản vay, kiểm soát tuân thủ), nhưng quá nặng cho ngân sách 0đ & 4–6 tuần | **Rất cao về hành vi RM Việt Nam** (đi thị trường, gọi điện, nhắn Zalo, phân quyền RM vs Team Lead), nhưng không chuyên sâu nghiệp vụ Core Banking / LOS & TSĐB ô tô | **Cao về UX Mobile-first** (Voice Note, Call Log, nhắc việc, tìm kiếm nhanh), nhưng thiếu lớp bảo mật ngân hàng & đặc thù **Khoản vay mua ô tô** |

## <span style="color: #16a34a;">2. Yêu cầu ẩn & Chuẩn mực thị trường (Table Stakes & NFR)</span>

Phân tích 3 sản phẩm thương mại làm lộ ra **7 yêu cầu nền tảng (Table Stakes)** mà Stakeholder thường mặc định "ứng dụng nào cũng phải có" nên không nêu rõ trong `01-intake.md` v2.5, kèm ánh xạ trực tiếp sang **13/13 quy định trong `01c-regulations.md` v1.3**:

| Mã TS | Yêu cầu ẩn (Table Stakes / NFR) | Nguồn thị trường học được | Ánh xạ `REG-xx` / `01-intake.md` | Tác động nếu bỏ sót ở Phase 1 |
| :-: | :--- | :--- | :--- | :--- |
| **TS-01** | **Kiểm tra trùng lặp `Lead` & `KHCN` theo SĐT (Duplicate Detection)** trước khi lưu mới hoặc chuyển đổi sang `CIF` | MISA AMIS CRM & Zoho CRM đều chặn/cảnh báo trùng SĐT ngay trên form tạo mới để tránh 2 hồ sơ rời rạc | `REG-INT-05`, `CR-01` (liên kết 1-1 Lead → CIF) | RM tạo trùng cùng 1 **Khách hàng tiềm năng (`Lead`)** nhiều lần khi đi showroom, làm phân mảnh **Ghi chú giọng nói** và **Lịch sử cuộc gọi & Ghi chú sau gọi**. |
| **TS-02** | **Tìm kiếm nhanh đa tiêu chí (< 1 giây) mà không làm lộ SĐT/CIF trên danh sách kết quả** | Zoho CRM Mobile (Global Search) & Salesforce Mobile (Instant Lookup) coi tìm kiếm nhanh là thao tác số 1 trước khi gặp khách | `REG-01`, `REG-INT-03` (ẩn `CIF` & SĐT ở Dashboard/Danh sách) | Khi khách gọi bất ngờ, RM không tìm ra hồ sơ trong 5 giây; nếu hiển thị thẳng SĐT/CIF trên kết quả tìm kiếm lại vi phạm `REG-INT-03`. |
| **TS-03** | **Tự động điều chỉnh mốc nhắc theo ngày làm việc / cuối tuần (Business-Day Deadline Awareness)** | Salesforce FSC **Action Plans** có thiết lập `Skip Non-Work Days for Deadlines` để không đẩy hạn xử lý rơi vào Thứ Bảy/Chủ Nhật | `REG-INT-01` (**Nhắc nợ tự động T-3**, **Cảnh báo mốc TSĐB ô tô T-30 & T-7**) | Nếu ngày đến hạn rơi vào Thứ Hai mà `T-3` rơi vào Thứ Sáu tối hoặc cuối tuần, RM có thể bỏ lỡ cửa sổ liên hệ giờ hành chính hoặc nhắc trễ sang ngày chuyển nhóm nợ (`REG-07`). |
| **TS-04** | **Trạng thái đồng bộ dữ liệu minh bạch (`Last Synced At` + Freshness Indicator)** cho dữ liệu **chỉ đọc (`Read-only`)** từ Core Banking & LOS | Salesforce FSC & Creatio Banking hiển thị rõ mốc đồng bộ cuối cùng cho Financial Accounts để RM biết số dư/dư nợ mới hay cũ | `REG-08`, `REG-INT-05` (**Bộ điều hợp Core Banking giả lập**, **Bộ điều hợp LOS giả lập**) | RM nhìn thấy kỳ trả nợ vẫn ghi "Chưa thanh toán" dù khách đã nộp tiền sáng nay (do độ trễ đồng bộ), dẫn tới gửi **Mẫu tin nhắn Zalo cá nhân** nhắc nợ nhầm gây phản cảm. |
| **TS-05** | **Khóa phiên tự động khi ẩn ứng dụng (Background App Lock) & che màn hình xem trước (App Switcher Privacy Blur)** | Chuẩn bảo mật Mobile Banking & Salesforce Mobile Security Policies (bảo vệ dữ liệu nhạy cảm khi chuyển sang app Zalo/Điện thoại) | `REG-01`, `REG-03`, `REG-04`, `REG-INT-03` (**Khóa ứng dụng PIN / Sinh trắc học**, Timeout 5 phút) | Khi RM vừa mở xem **Mức lương/Thu nhập** hoặc **Dư nợ** rồi bấm chuyển sang Zalo, ảnh chụp màn hình tự động (OS App Switcher) vẫn lưu nguyên số liệu tài chính. |
| **TS-06** | **Cơ chế chống gửi tin trùng & tôn trọng cờ từ chối nhận tin (`Opt-out` / `Do Not Contact`)** | MISA AMIS CRM & Salesforce FSC kiểm tra trạng thái liên hệ gần nhất và cờ `Opt-out` trước khi cho phép gửi tin chăm sóc | `REG-02` (Luật 91/2025/QH15 — quyền phản đối tiếp thị), `REG-INT-02` (`ReminderLog`) | RM vô tình gửi 2 lần tin nhắc nợ trong cùng ngày hoặc gửi tin giới thiệu sản phẩm cho **Khách hàng tiềm năng (`Lead`)** đã yêu cầu ngừng liên hệ. |
| **TS-07** | **Nhật ký kiểm toán truy xuất không thể sửa xóa (Immutable Audit Trail) & thu hồi phiên từ xa** | Salesforce FSC Audit Trail & chuẩn an toàn CNTT ngân hàng khi nhân sự nghỉ việc hoặc mất điện thoại | `REG-01`, `REG-03`, `REG-04`, `CR-02`, `CR-06` | Không truy vết được ai đã bấm xem (Unmask) thu nhập/dư nợ hoặc không thể cắt quyền truy cập ngay khi RM làm rơi điện thoại. |

### <span style="color: #16a34a;">2.1. Thống nhất SSOT sau `GATE 01f` — Chốt `CHG-06` theo `01c-regulations.md` v1.4 (`REG-INT-03`)</span>

- **Lịch sử đối chiếu tại `GATE 01f` (`v1.1`):** Thời điểm duyệt `01f` ngày `2026-12-21`, `Q-02: A` tạm tham chiếu `01c-regulations.md` v1.3 (không che SĐT ở Chi tiết KH, che 3 trường tài chính).
- **Quyết định khóa SSOT cuối cùng (`CHG-06` — `2026-12-21`, đồng bộ `v1.2`):** Theo chốt Bước 0 của BA tại báo cáo `change-impact-sync-01c-to-05-v2.md`, dự án thống nhất 100% theo **`01c-regulations.md` v1.4 (`REG-INT-03`)** và **`01c-glossary.md` v1.4 (`Term 20`)**: **(1) Ẩn hoàn toàn `CIF` & `SĐT` ở Dashboard và Danh sách KH** (tác nghiệp nhanh qua icon Gọi/Zalo); **(2) Trong Chi tiết KH, che (`Masking`) mặc định 5 trường nhạy cảm (`SĐT`, `CIF`, `Mức lương/Thu nhập`, `Dư nợ`, `Số tiền kỳ trả nợ`) và hỗ trợ 1 nút bấm mở xem nhanh (`1-Tap Unmask`)** kèm **Audit Log bất biến** và tự che lại sau **30 giây**.

## <span style="color: #16a34a;">3. Edge Cases & Luồng ngoại lệ học được</span>

Tổng hợp **8 tình huống biên (Edge Cases)** thực tế phát sinh trong vận hành của Salesforce FSC, MISA AMIS CRM và Zoho CRM trên thiết bị di động, chuyển hóa thành đề xuất **Quy tắc nghiệp vụ (`BR-prop-xx`)** và **Negative Cases** cho Retail RM CRM:

| Mã | Tình huống biên (Edge Case) | Nguồn học được | Rủi ro thực tế trên Mobile RM | Đề xuất Quy tắc nghiệp vụ (`BR-prop-xx`) / Negative Case |
| :-: | :--- | :--- | :--- | :--- |
| **EC-01** | **Rớt mạng 4G / Chập chờn khi đang lưu `Lead` hoặc `Voice-to-Text Note`** | MISA AMIS CRM & Salesforce Mobile (phàn nàn mất dữ liệu vừa nhập khi mất sóng ở tầng hầm/showroom) | RM vừa đọc 40 giây **Ghi chú giọng nói** cho **Khách hàng tiềm năng (`Lead`)**, bấm Lưu thì gặp lỗi mạng và mất sạch văn bản; nhưng `REG-02` & `REG-INT-03` lại yêu cầu **Kiến trúc trực tuyến ưu tiên (`Online-first`)** không lưu dữ liệu KH dạng plaintext lâu dài trên máy. | **`BR-prop-01` (Volatile Draft Recovery):** Lưu tạm văn bản ghi chú nháp trong bộ nhớ RAM / vùng nhớ mã hóa tạm của phiên hiện tại; hiển thị banner *"Mất kết nối — Bấm Thử lại"* để gửi lại khi có mạng mà không xóa form, và **tự động hủy bản nháp khi hết Session Timeout 5 phút hoặc đăng xuất** (tuân thủ `REG-02`, `Online-first`). |
| **EC-02** | **Session Timeout (5 phút) kích hoạt đúng lúc RM đang gọi điện hoặc chuyển sang Zalo** | Salesforce Mobile (người dùng phàn nàn bị văng phiên đăng nhập khi quay lại từ cuộc gọi) | RM bấm **icon Gọi nhanh** (`tel:`), nói chuyện với khách 7 phút rồi quay lại App để ghi popup **Ghi chú sau gọi** thì bị buộc mở khóa lại và mất ngữ cảnh cuộc gọi vừa kết thúc. | **`BR-prop-02` (Context-Preserving Re-Auth):** Khi quay lại App sau > 5 phút, bắt buộc xác thực **Khóa ứng dụng (PIN / Sinh trắc học)** theo `REG-03` / `REG-INT-03`, nhưng **giữ nguyên trạng thái popup Ghi chú sau gọi (hoặc popup xác nhận đã gửi Zalo)** ngay sau khi mở khóa thành công. |
| **EC-03** | **Khách hàng đã có `CIF` trên Core Banking nhưng RM lại tạo mới như `Lead` (hoặc 1 SĐT có 2 hồ sơ)** | MISA AMIS CRM & Zoho CRM (xung đột bản ghi khi chuyển đổi Lead) | Khách cũ của chi nhánh liên hệ vay thêm ô tô; RM tạo mới ở Giai đoạn 1 gây trùng lặp dữ liệu với hồ sơ đã đồng bộ từ **Bộ điều hợp Core Banking giả lập**. | **`BR-prop-03` (Pre-Save Phone Match):** Khi nhập SĐT tạo `Lead`, hệ thống kiểm tra trong phạm vi `rm_id` hiện tại (`RM Data Isolation` — không tiết lộ hồ sơ của RM khác theo `REG-01`): nếu trùng `Lead`/`KHCN` của chính RM, gợi ý mở thẳng hồ sơ cũ; nếu trùng `KHCN` thuộc RM khác, chỉ báo thông điệp trung lập *"SĐT đã tồn tại trên hệ thống — Vui lòng liên hệ Team Lead"* mà **không lộ tên KH hay tên RM phụ trách**. |
| **EC-04** | **Khách hàng có nhiều khoản vay hoặc cùng lúc có nhiều kỳ trả nợ quá hạn (Cross-Loan DPD)** | Salesforce FSC Lending & `REG-07` (nguyên tắc kéo nhóm nợ cao nhất) | Một **KHCN** vừa có khoản vay BĐS (Nhóm 2, DPD 12 ngày) vừa có **Khoản vay mua ô tô** (trong hạn); nếu App hiển thị độc lập từng khoản mà không gắn cờ kéo nhóm nợ, RM đánh giá sai mức độ khẩn cấp. | **`BR-prop-04` (Highest Debt Group Roll-up):** Trên màn hình Chi tiết KH và danh sách **Nhắc nợ tự động T-3**, hiển thị **Nhóm nợ cao nhất (`max_debt_group`)** ở cấp khách hàng kèm nhãn cảnh báo đỏ khi có bất kỳ khoản vay nào phát sinh `DPD >= 1`, sắp xếp ưu tiên theo thứ tự `DPD giảm dần → T-3`. |
| **EC-05** | **Khách hàng đã thanh toán trước ngày `T-3` hoặc dữ liệu LOS chưa kịp đồng bộ** | Salesforce FSC & Zoho Automation (gửi nhắc nhở thừa cho tác vụ đã hoàn tất) | Job 08:00 quét thấy kỳ trả nợ còn 3 ngày nên bắn cảnh báo; đến 10:00 khách đã chuyển tiền, nhưng chiều RM mới mở App bấm gửi **Mẫu tin nhắn Zalo cá nhân** nhắc nợ. | **`BR-prop-05` (Pre-Send Freshness Check & Manual Skip):** Trước khi mở mẫu tin Zalo nhắc nợ, App gọi kiểm tra nhanh trạng thái kỳ thanh toán mới nhất từ **Bộ điều hợp LOS giả lập** (nếu đã `Paid`, hiện cảnh báo xanh *"Kỳ này đã thanh toán"* và khóa nút nhắc nợ); đồng thời cho phép RM chọn trạng thái *"KH báo đã nộp tiền — Chờ đối soát"* trong `ReminderLog`. |
| **EC-06** | **RM chuyển sang Zalo nhưng không bấm gửi (Hủy giữa chừng) hoặc SĐT chưa đăng ký Zalo** | MISA AMIS CRM (tích hợp Zalo cá nhân gặp lỗi khi SĐT chặn tìm kiếm / chưa tạo tài khoản Zalo) | Do Zalo cá nhân không có callback trạng thái gửi về App, nếu App tự đánh dấu *"Đã gửi"* ngay lúc bấm Copy & Mở Zalo sẽ gây sai lệch báo cáo **Team Lead**. | **`BR-prop-06` (Explicit Delivery Confirmation & Fallback):** Chỉ ghi nhận `status = SENT` trong `ReminderLog` khi RM quay lại App và bấm xác nhận *"Đã gửi Zalo"* trên popup 1 chạm; nếu SĐT không tìm thấy trên Zalo, cung cấp tùy chọn nhanh *"Không có Zalo → Chuyển sang Gọi điện (`tel:`)"* và lưu vết lý do. |
| **EC-07** | **Khoản vay mua ô tô tất toán sớm hoặc đổi chu kỳ cấp Giấy đi đường (3 tháng / 12 tháng)** | Salesforce FSC Collateral & `REG-05`, `REG-INT-04` | Khách tất toán xong **Khoản vay mua ô tô** nhưng job tự động vẫn tiếp tục bắn cảnh báo **T-30 & T-7** gia hạn **Giấy biên nhận thế chấp (Giấy đi đường)** và **Bảo hiểm vật chất ô tô thế chấp**. | **`BR-prop-07` (Loan Closure Alert Termination):** Khi trạng thái khoản vay từ **Bộ điều hợp LOS giả lập** chuyển sang `Closed / Settled`, tự động đóng toàn bộ lịch cảnh báo `T-3`, `T-30`, `T-7` của khoản vay đó (nhưng giữ nguyên lịch sử chỉ đọc để đối chiếu); khi gia hạn **Giấy đi đường**, tự động lưu bản ghi lịch sử kỳ cũ và tính `ngay_het_han = ngay_cap + chu_ky` (mặc định 6 tháng, cho sửa `1–12` theo `REG-INT-04`). |
| **EC-08** | **Trạng thái dữ liệu trống (Empty State) & Phân quyền chuyển giao hồ sơ khi RM nghỉ việc** | Getfly CRM / MISA AMIS CRM (bàn giao danh mục khi nhân sự nghỉ) & `REG-01`, `REG-03` | RM mới nhận việc mở App thấy màn hình trắng trơn không rõ thao tác, hoặc RM cũ nghỉ việc để lại 100 **KHCN** cần **Team Lead** điều chuyển mà vẫn giữ nguyên `Audit Log` người tạo cũ. | **`BR-prop-08` (Guided Empty State & Audit-Safe Reassignment):** Màn hình trống hiển thị CTA tạo **Khách hàng tiềm năng (`Lead`)** 1 chạm; khi chuyển giao `rm_id` (thao tác Admin/Team Lead hoặc Mock Seed), toàn bộ **Ghi chú giọng nói**, **Lịch sử cuộc gọi & Ghi chú sau gọi** và `Audit Log` cũ giữ nguyên định danh `created_by` ban đầu, không ghi đè thành RM mới. |

## 4. Vật mẫu Elicitation & Mô hình hóa (UX & Data Entities)

### 4.1. Sơ đồ So sánh Luồng Tác nghiệp Hiện trường (Chuẩn Thị trường vs. Thiết kế Mục tiêu Retail RM CRM)

```mermaid
%%{init: {
  'theme': 'base',
  'flowchart': {
    'htmlLabels': true,
    'curve': 'basis',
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
flowchart LR
  subgraph MK["Mô hình CRM Thị trường (Salesforce / MISA / Zoho)"]
    M1["Tạo Lead /<br/>Chặn trùng SĐT"] --> M2["Ghi chú giọng nói<br/>hoặc Call Log"]
    M2 --> M3["Đồng bộ 360°<br/>(Core / Tài chính)"]
    M3 --> M4["Nhắc việc theo<br/>ngày làm việc"]
    M4 --> M5["Nhắn Zalo / Gọi<br/>& Lưu lịch sử"]
  end

  subgraph IVB["Thiết kế Mục tiêu Retail RM CRM (Phase 1 — 0đ)"]
    R1["Tạo Lead < 30s<br/>+ Check trùng SĐT<br/>+ Voice-to-Text"] --> R2["Chuyển đổi CIF<br/>giữ lịch sử<br/>(Mock Core API)"]
    R2 --> R3["Hồ sơ LOS & TSĐB<br/>Che Lương/Dư nợ<br/>+ Audit Log"]
    R3 --> R4["Mobile Calendar<br/>T-3 / T-30 / T-7<br/>+ Freshness Check"]
    R4 --> R5["1 chạm Zalo/Gọi<br/>+ Popup xác nhận<br/>ReminderLog"]
  end

  M1 -.->|"Adopt:<br/>Duplicate Check"| R1
  M3 -.->|"Adopt:<br/>Last Synced At"| R3
  M4 -.->|"Differentiate:<br/>Tách nhóm việc"| R4
  M5 -.->|"Differentiate:<br/>Không cần ZNS"| R5

  style R1 fill:#ecfdf5,stroke:#047857,color:#073a5f
  style R3 fill:#fef9c3,stroke:#b45309,color:#073a5f
  style R5 fill:#eef7ff,stroke:#0e70b8,color:#073a5f
```

### 4.2. Bộ Vật mẫu UX (Elicitation Samples) dùng để hỏi nhanh Stakeholder

| Luồng màn hình mẫu | Pattern đối thủ đáng tham chiếu | Câu hỏi Elicitation mẫu cho BA chốt nhanh (*Giữ A / Bỏ B / Sửa C*) |
| :--- | :--- | :--- |
| **1. Thanh điều hướng & Màn hình Hôm nay (Today Hub)** | **Zoho CRM Mobile** (Today tab gom Tasks/Calls/Events) + **MISA AMIS CRM** (Widget KPI & việc quá hạn) | **Giữ** bố cục gom việc cần làm hôm nay theo mức ưu tiên (`DPD` → `T-3` → `T-30/T-7` → Follow-up); **Bỏ** biểu đồ doanh số phức tạp chiếm nửa màn hình; **Sửa** theo `CR-05` tách rõ nhóm việc trên **Mobile-first Calendar** và ẩn hoàn toàn `CIF`/SĐT (`REG-INT-03`). |
| **2. Hồ sơ Khách hàng 360° (Customer Detail)** | **Salesforce FSC** (Tab Details / Financial Accounts / Related / Activity Timeline) | **Giữ** thanh tab gọn 4 mục: `Tổng quan & Ghi chú` (`Pin Note` trên cùng), `Sản phẩm (Core)`, `Khoản vay & TSĐB (LOS)`, `Lịch sử gọi & Nhắc nợ`; **Bỏ** mô hình cây gia đình (Household Graph) cồng kềnh; **Sửa** bổ sung nhãn `Last Synced At` và nút mắt mở che có Audit Log (`REG-01`, `REG-INT-03`). |
| **3. Tác nghiệp Gọi & Ghi chú nhanh 1 tay** | **Zoho CRM Mobile** (Nút Voice Note + Log Call tức thì) + **MISA AMIS CRM** (Bấm gọi / mở Zalo từ danh sách) | **Giữ** thao tác 1 chạm icon Gọi / icon Zalo ngay trên dòng danh sách; **Bỏ** lưu tệp âm thanh đính kèm (vi phạm `REG-02`, `REG-INT-05`); **Sửa** chỉ dùng Speech-to-Text native lưu text + tự bật popup ghi chú khi quay lại từ `tel:` URI. |
| **4. Danh sách Cảnh báo TSĐB Ô tô & Nhắc nợ** | **Salesforce FSC Action Plans & Document Checklist** (trạng thái `Pending` / `Completed` / `Overdue`) | **Giữ** trạng thái xử lý rõ ràng cho từng mốc **Giấy đi đường** (6 tháng) & **Bảo hiểm vật chất ô tô thế chấp** (`Chưa nhắc`, `Đã gửi Zalo`, `Đã gia hạn`); **Bỏ** quy trình phê duyệt đa cấp nội bộ (ngoài phạm vi Phase 1); **Sửa** gắn nút 1 chạm sinh **Mẫu tin nhắn Zalo cá nhân** chuẩn `REG-INT-02` & `REG-06`. |

### 4.3. So sánh Thực thể Dữ liệu Cốt lõi (Data Entities Reference)

| Thực thể mục tiêu (`Retail RM CRM`) | Tương đương trên Salesforce FSC / MISA / Zoho | Thuộc tính cốt lõi học được cần bổ sung / lưu ý |
| :--- | :--- | :--- |
| **`Customer` (`Lead` → `KHCN`)** | `Lead` + `Person Account` (Salesforce FSC) / `Contact` (Zoho) | Hợp nhất 1 thực thể theo `lifecycle_stage` (`STAGE_1_LEAD` → `STAGE_2_CIF_CORE` → `STAGE_3_IVB_LOAN_LOS`) kèm `converted_at`, `is_starred`, `stage_entered_at` (`Stage Aging`), `marketing_opt_out` (`REG-02`). |
| **`ProductPortfolio` (4 nhóm SP)** | `FinancialAccount` (Salesforce FSC) | `cif_number`, `product_group` (Khoản vay / Thẻ tín dụng / Tiền gửi / Bảo hiểm), `status`, `maturity_date` *(dùng cho cảnh báo đáo hạn nếu mở rộng từ `01d`)*, `last_synced_at` (**Read-only** từ Mock Core API). |
| **`LoanAndCollateral` (LOS & Ô tô)** | `LoanApplication` + `Collateral` + `InsurancePolicy` (Salesforce FSC) | `income_masked`, `legal_status`, `financial_status`, `outstanding_balance`, `dpd_days`, `debt_group` (1–5 theo `REG-07`), `circulation_receipt_cycle_months` (mặc định `6`, `REG-INT-04`), `insurance_provider_name` (nhập tự do theo `REG-06`), `last_synced_at`. |
| **`ActivityAndReminder` (`Note`, `CallLog`, `ReminderLog`)** | `Task` + `Call` + `ActionPlanItem` (Salesforce / Zoho / MISA) | `activity_type` (`VOICE_TEXT_NOTE`, `CALL`, `ZALO_REMINDER`), `is_pinned` (`CR-03`), `template_code`, `confirmed_sent_at`, `skip_reason` (tránh báo cáo ảo khi hủy gửi Zalo). |
| **`AuditLog`** | `FieldAuditTrail` / `EventMonitoring` (Salesforce FSC) | `user_id`, `customer_id`, `action_type` (`VIEW_DETAIL`, `UNMASK_FIELD`, `COPY_ZALO_TEMPLATE`), `field_name`, `device_info`, `created_at` (chỉ thêm mới — append-only theo `REG-01`, `REG-03`, `REG-04`). |

## 5. Rủi ro vận hành & Nỗi đau người dùng (Voice of Customer)

Tổng hợp từ nghiên cứu đánh giá người dùng thực tế (G2, Google Play, App Store và tổng hợp đánh giá ngành CRM di động) đối với **Salesforce Mobile**, **MISA AMIS CRM** và **Zoho CRM Mobile**, rút ra **5 vết xe đổ vận hành** mà **Retail RM CRM** cần thiết kế phòng tránh ngay từ đầu:

1. **Quá nhiều bước bấm để hoàn tất 1 thao tác nhỏ (Click Fatigue & Complex Navigation):**
   - *Phản hồi thị trường:* Người dùng **Salesforce Mobile** và **Zoho CRM** thường phàn nàn trên G2/App Store về giao diện dày đặc, cấu hình phức tạp và mất quá nhiều lượt chạm chỉ để đóng 1 cuộc gọi hoặc cập nhật trạng thái hồ sơ.
   - *Bài học thiết kế cho Retail RM CRM:* Khóa mục tiêu **< 30 giây tạo `Lead`** và **≤ 2 chạm** cho mọi tác vụ hằng ngày (gọi điện, copy mẫu tin Zalo, lưu **Ghi chú giọng nói**); tuân thủ nguyên tắc tối giản ít chữ của bộ thiết kế **IVB Cobalt Liquid Glass**.
2. **Đơ ứng dụng, mất dữ liệu nháp khi mạng chập chờn hoặc đồng bộ lỗi:**
   - *Phản hồi thị trường:* Đánh giá 1–2 sao của **Zoho CRM Mobile** (Google Play) phản ánh tình trạng đứng ứng dụng phải buộc thoát (force close), còn **Salesforce Mobile** và **MISA AMIS** bị phàn nàn khi mất kết nối mạng đột ngột dễ mất nội dung đang nhập liệu.
   - *Bài học thiết kế cho Retail RM CRM:* Dù tuân thủ **Kiến trúc trực tuyến ưu tiên (`Online-first`)**, bắt buộc có cơ chế giữ bản nháp tạm thời trong RAM (`BR-prop-01`), hiển thị rõ trạng thái mạng và chỉ tải dữ liệu phân trang gọn nhẹ (pagination + lazy load lịch trả nợ).
3. **Bất tiện từ xác thực lặp lại & đứt gãy ngữ cảnh khi chuyển ứng dụng:**
   - *Phản hồi thị trường:* Phân tích hơn 9.000 đánh giá **Salesforce Mobile** trên Google Play cho thấy "authentication challenges" (rắc rối xác thực/đăng nhập lại) là nguyên nhân hàng đầu tạo trải nghiệm tiêu cực.
   - *Bài học thiết kế cho Retail RM CRM:* Kết hợp **Sinh trắc học (FaceID/TouchID)** mở khóa trong < 1 giây làm mặc định sau lần đăng nhập đầu, kèm cơ chế bảo toàn màn hình/popup đang dở (`BR-prop-02`) sau khi mở khóa lại.
4. **Hụt hẫng kỳ vọng khi tích hợp Zalo / Kênh thứ ba thiếu ổn định hoặc tốn phí ẩn:**
   - *Phản hồi thị trường:* Các CRM Việt Nam (MISA AMIS, Getfly) thường bị doanh nghiệp nhỏ phàn nàn về chi phí phát sinh và độ ổn định khi kết nối đa kênh Zalo OA/ZNS hoặc tổng đài VoIP qua bên thứ ba.
   - *Bài học thiết kế cho Retail RM CRM:* Kiên định với giải pháp **ngân sách 0đ** đã chốt (`D-04`): **Mẫu tin nhắn Zalo cá nhân** 1 chạm Copy & mở nhanh Zalo (Deep Link / Share Sheet) + popup xác nhận `ReminderLog` (`BR-prop-06`) — không phụ thuộc API trả phí, không lỗi kết nối 3rd-party.
5. **Khác biệt lớn giữa giao diện Web và Mobile khiến quản lý khó giám sát:**
   - *Phản hồi thị trường:* Người dùng CRM đa nền tảng thường phàn nàn dữ liệu tìm kiếm hoặc báo cáo trên Mobile bị cắt xén so với bản Web, khiến **Quản lý nhóm QHKH (`Team Lead`)** không dùng được app.
   - *Bài học thiết kế cho Retail RM CRM:* Thiết kế sẵn màn hình giám sát tinh gọn cho **Team Lead** trên Mobile Phase 1 (tập trung đúng 3 chỉ số rủi ro sống còn: số KH `T-3`/`DPD` chưa nhắc, số hồ sơ TSĐB ô tô `T-7` chưa xử lý, và danh sách hồ sơ tồn đọng `Stage Aging`), dùng chung tầng REST API chuẩn bị sẵn cho Phase 2 Web.

## <span style="color: #16a34a;">6. Ma trận Kiểm soát Phạm vi & Chống bẫy Sao chép</span>

### 6.1. Ma trận Phân loại 4 Mức (`Adopt` / `Differentiate` / `Defer` / `Reject`)

Mọi phát hiện từ 3 sản phẩm thương mại được sàng lọc chặt chẽ với **`01-intake.md` v2.5** (*Phase 1 Mobile App, 4–6 tuần, ngân sách 0đ, 8 nhóm tính năng cốt lõi + `CR-01`..`CR-07`*) và **`01c-regulations.md` v1.3**:

| STT | Hạng mục phát hiện từ thị trường | Phân loại | Lý do đối chiếu `01-intake.md` v2.5 & `01c` SSOT | Kiểm định Anti-Pattern (Chống Feature Parity & Tunnel Vision) |
| :-: | :--- | :---: | :--- | :--- |
| **1** | **Kiểm tra trùng lặp SĐT khi tạo `Lead` (có cách ly dữ liệu giữa các RM)** *(MISA / Zoho — `TS-01`, `BR-prop-03`)* | **`Adopt`** | Bổ trợ trực tiếp cho `CR-01` (Lead → CIF 1-1) và `REG-01` (`RM Data Isolation`). Effort **Thấp**, ngăn lỗi dữ liệu rác ngay từ đầu vào. | **Đạt:** Không sao chép cơ chế gộp hồ sơ phức tạp (Merge Wizard); chỉ chặn/cảnh báo trùng SĐT gọn nhẹ đúng mục tiêu tạo Lead < 30s. |
| **2** | **Hiển thị mốc đồng bộ dữ liệu (`Last Synced At`) & kiểm tra tươi dữ liệu trước khi nhắc nợ** *(Salesforce FSC — `TS-04`, `BR-prop-05`)* | **`Adopt`** | Khớp kiến trúc **Mock Core Banking / Mock LOS Adapter API** (`D-03`, `REG-08`). Effort **Rất thấp**, ngăn rủi ro RM nhắc nợ nhầm khách đã thanh toán. | **Đạt:** Giải quyết thẳng nỗi đau cốt lõi của RM ngân hàng thay vì sao chép tính năng chung. |
| **3** | **Khôi phục bản nháp ghi chú tạm thời trong RAM khi rớt mạng + Giữ ngữ cảnh popup sau Re-Auth** *(Bài học VoC — `BR-prop-01`, `BR-prop-02`)* | **`Adopt`** | Bảo vệ trải nghiệm hiện trường (Voice Note & Call Log) mà vẫn tuân thủ tuyệt đối **Kiến trúc trực tuyến ưu tiên (`Online-first`)** và `REG-02`, `REG-03`. Effort **Thấp**. | **Đạt:** Tránh vết xe đổ đánh giá 1 sao của CRM thị trường mà không phá vỡ chính sách bảo mật. |
| **4** | **Cảnh báo kéo nhóm nợ cao nhất cấp KH (`Highest Debt Group Roll-up`) & tự đóng cảnh báo khi tất toán** *(Salesforce FSC + `REG-07` — `BR-prop-04`, `BR-prop-07`)* | **`Adopt`** | Bắt buộc để tuân thủ **Thông tư 31/2024/TT-NHNN (`REG-07`)** và **Luật 36/2024/QH15 (`REG-05`)**. Effort **Thấp**. | **Đạt:** Bám sát bài toán cốt lõi kiểm soát nợ quá hạn & TSĐB ô tô trong `01-intake.md`. |
| **5** | **Che màn hình xem trước App Switcher (Privacy Blur) & cờ `Opt-out` từ chối nhận tin chăm sóc** *(Salesforce Security + `REG-02` — `TS-05`, `TS-06`)* | **`Adopt`** | Đáp ứng trực tiếp **Luật 91/2025/QH15 (`REG-02`)** và **Thông tư 50/2024/TT-NHNN (`REG-04`)**; các CRM phổ thông (MISA/Zoho) không có sẵn. Effort **Rất thấp**. | **Đạt:** Yêu cầu tuân thủ bắt buộc của ngành ngân hàng Việt Nam, không phải tính năng trang trí. |
| **6** | **1 chạm Copy & Mở Zalo cá nhân kèm Popup xác nhận `ReminderLog` + Fallback Gọi điện (0đ)** *(Làm tốt hơn MISA AMIS — `BR-prop-06`)* | **`Differentiate`** | Vượt trội hơn mô hình trả phí/lỗi 3rd-party của CRM thương mại bằng luồng 0đ ổn định, vẫn đo lường được tỷ lệ hoàn thành cho **Team Lead** (`REG-INT-02`). | **Đạt:** Tận dụng chính ràng buộc 0đ thành lợi thế đơn giản, tốc độ và không phụ thuộc nhà cung cấp ngoài. |
| **7** | **Thiết kế chuyên sâu TSĐB Vay mua ô tô (Giấy đi đường 6 tháng + Bảo hiểm tự do nhà cung cấp) & Mobile Calendar tách nhóm việc** *(Vượt trội so với CRM đa ngành)* | **`Differentiate`** | Không có CRM phổ thông nào (MISA, Zoho) dựng sẵn bộ quy tắc **Giấy đi đường (`REG-05`, `REG-INT-04`)** và **Bảo hiểm vật chất ô tô thế chấp (`REG-06`)** tối ưu 1 tay trên Mobile. | **Đạt:** Đây là giá trị khác biệt cốt lõi của dự án; lưu ý cân đối thêm phát hiện từ `01d-actor-roleplay` (đáo hạn tiết kiệm / thẻ tín dụng) nếu BA muốn mở rộng ở Phase 1.5/2 để tránh **Tunnel Vision**. |
| **8** | **Bỏ qua ngày nghỉ lễ khi tính hạn (`Skip Non-Work Days`) & Lịch hẹn gọi lại (`Next Follow-up`) cho Lead** *(Salesforce FSC Action Plans + `01d`)* | **`Defer`** *(riêng `Next Follow-up` đã duyệt theo `01d`)* | Cấu hình bảng ngày lễ Tết Việt Nam động phù hợp **Phase 2** (Phase 1 giữ cố định mốc `T-3`, `T-30`, `T-7` theo `D-06` và cảnh báo trực quan ngày rơi vào cuối tuần). | **Đạt:** Tránh phình logic lịch nghỉ lễ phức tạp vào MVP 4–6 tuần. |
| **9** | **Check-in GPS ngoài thị trường & Định vị khách hàng gần đây (Nearby Customers)** *(MISA AMIS / Zoho)* | **`Defer`** | Không nằm trong 8 nhóm tính năng cốt lõi; phát sinh yêu cầu xin quyền định vị nền và lưu dữ liệu vị trí cá nhân nhạy cảm (`REG-02`). Đẩy sang **Phase 2** (nếu cần quản trị tuyến). | **Đạt:** Chống **Feature Parity Trap** — RM ngân hàng cần chất lượng tư vấn & kiểm soát nợ hơn là chấm công GPS đi tuyến như Sales phân phối hàng tiêu dùng. |
| **10** | **Trợ lý AI tóm tắt cuộc gọi & Chấm điểm Lead bằng AI (MISA AVA / Einstein AI)** *(Salesforce / MISA)* | **`Reject`** | Vi phạm ràng buộc **ngân sách 0đ** (`D-02`), mâu thuẫn `REG-INT-05` (**không lưu file ghi âm**), và tạo rủi ro đẩy dữ liệu tài chính nhạy cảm (`REG-01`, `REG-02`) sang hạ tầng AI bên thứ ba. | **Đạt:** Loại bỏ hoàn toàn để giữ kỷ luật kiến trúc và tuân thủ pháp lý. |
| **11** | **Đồng bộ ngoại tuyến toàn tập dữ liệu trên máy (Full Offline Sync), Tích hợp Tổng đài VoIP ghi âm & Xuất Excel tự do cho RM** *(Zoho / MISA)* | **`Reject`** | **Vi phạm trực tiếp `01c-regulations.md` v1.3:** Full Offline trái **Kiến trúc trực tuyến ưu tiên (`Online-first`)** (`REG-02`); ghi âm cuộc gọi trái `REG-INT-05`; Export tự do trái `CR-02` & `REG-01`. | **Đạt:** Tuân thủ nghiêm nguyên tắc loại bỏ tính năng đối thủ khi xung đột `REG-xx`. |
| **12** | **Sơ đồ quan hệ hộ gia đình đa tầng (Household Roll-up) & Kênh Zalo OA/ZNS trả phí** *(Salesforce FSC / MISA)* | **`Reject`** | Ngoài phạm vi Phase 1 (`01-intake.md` Mục 5 Out-of-Scope); vượt khung 4–6 tuần và vi phạm ràng buộc **chi phí 0đ**. | **Đạt:** Tránh bẫy sao chép kiến trúc Private Banking cồng kềnh vào bài toán Retail RM MVP. |

### 6.2. Tổng kết Kiểm định Anti-Pattern

- **Chống bẫy Feature Parity Trap:** Đã chủ động **`Reject`** 3 nhóm tính năng "bóng bẩy" nhưng độc hại với MVP/pháp lý ngân hàng (AI tóm tắt cuộc gọi, Full Offline Sync, Zalo OA/ZNS trả phí) và **`Defer`** 2 nhóm tính năng ngoài lõi (Check-in GPS, lịch nghỉ lễ động), chỉ giữ lại **5 hạng mục `Adopt`** có effort thấp nhưng lấp thẳng lỗ hổng vận hành và tuân thủ.
- **Chống bẫy Tunnel Vision:** Các quy tắc `Adopt` (`BR-prop-01` → `BR-prop-08`) áp dụng xuyên suốt **Hành trình khách hàng 3 giai đoạn** (`Lead` → `CIF` → Khoản vay LOS) và đồng bộ tốt với cảnh báo lệch trọng tâm từ **`01d-actor-roleplay-discovery.md`** (giữ cấu trúc `ProductPortfolio` mở rộng sẵn trường `maturity_date` để sẵn sàng bổ sung cảnh báo đáo hạn tiết kiệm/thẻ mà không phải đập đi xây lại mô hình dữ liệu).

### Kết quả Cổng Duyệt BA (`GATE 01f` — `[APPROVED]` ngày `2026-12-21`, đồng bộ `v1.2`)

- **Trạng thái:** **`[APPROVED]`** toàn bộ báo cáo `01f-market-product-benchmark.md` (v1.2) theo lựa chọn **`[1]`** (cập nhật đồng bộ `CHG-06`):
  - **`Q-01`:** Chốt 3 sản phẩm đối chuẩn (**Salesforce FSC Mobile**, **MISA AMIS CRM Mobile**, **Zoho CRM Mobile**).
  - **`Q-02` *(đã cập nhật theo chốt `CHG-06` ngày `2026-12-21`)*:** Đồng bộ **`01-intake.md` v2.7** theo đúng **`REG-INT-03` (`01c-regulations.md` v1.4)**: ẩn `CIF`/`SĐT` ở Dashboard & Danh sách; trong Chi tiết KH **che mặc định 5 trường nhạy cảm (`SĐT`, `CIF`, `Mức lương/Thu nhập`, `Dư nợ`, `Số tiền kỳ trả nợ`) kèm `1-Tap Unmask`**, Audit Log bất biến và tự che lại sau **30 giây**.
  - **`Q-03`:** Nạp toàn bộ **5 nhóm `Adopt`** (`BR-prop-01` → `BR-prop-08`) cùng danh mục `Defer`/`Reject` vào **`01-intake.md` v2.7** và ghi nhận tại `approvals.md`.