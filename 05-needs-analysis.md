---
project: Retail RM CRM
slug: retail-rm-crm
phase: 05-needs-analysis
artifact: 05-needs-analysis.md
version: 1.1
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
  - 01d-actor-roleplay-discovery.md (v1.0, approved — Strategy A)
  - 01e-repo-benchmark.md (v1.1, approved — CR-01..CR-07)
  - 01f-market-product-benchmark.md (v1.2, approved — BR-prop-01..08)
  - 02-research-report.md (v1.1, approved — Q-01:A, Q-02:A, Q-03:A)
  - 03-problem-definition.md (v1.2, approved — PP-01..06, ASM-01..05, SC-01..07)
  - 04-solution-proposal.md (v1.3, approved — Option B 37/40)
  - ivb-cobalt-diagram-theme.md (IVB Cobalt Liquid Glass)
---

# Phân tích Nhu cầu (Needs Analysis): Retail RM CRM

- **Dự án:** Retail RM CRM (`retail-rm-crm`) | **Chế độ:** Mode 2 — Enterprise / Banking (BABOK v3)
- **Đơn vị mô phỏng:** Khối Khách hàng Cá nhân (Retail Banking — Ngân hàng TNHH Indovina / IVB) | **Ngân sách:** **0đ** (Dự án cá nhân học tập)
- **Phương án giải pháp nền tảng:** **Phương án B (37/40 điểm)** — Custom Mobile App 0đ (**Flutter + Supabase Free-tier RLS + FCM + Cron `08:00` + `Mock Core Banking Adapter API` & `Mock LOS Adapter API`** dùng chung OpenAPI 3.0 cho Phase 2 Web)
- **Cơ sở SSOT tham chiếu:** `01-intake.md` **v2.7**, `01c-glossary.md` **v1.4** (**30 thuật ngữ chuẩn / 90 từ cấm**), `01c-regulations.md` **v1.4** (**13/13 quy định Active `[Verified]`**), `01d` v1.0 (**Strategy A**), `01e` v1.1 (**`CR-01`–`CR-07`**), `01f` v1.2 (**`BR-prop-01`–`BR-prop-08`**), `03-problem-definition.md` **v1.2**, `04-solution-proposal.md` **v1.3** và `ivb-cobalt-diagram-theme.md`
- **Ngày cập nhật:** `2026-12-21` *(v1.1 — Đồng bộ toàn diện `01d` + `01e` + `01f` + chốt `CHG-06` 5 trường nhạy cảm + `1-Tap Unmask`)* | **Trạng thái:** `[APPROVED]` *(Phê duyệt tại Gate 05 ngày 2026-12-21)*

## 1. Nhu cầu Nghiệp vụ (Business Needs — `BN-01` đến `BN-14`)

Các nhu cầu nghiệp vụ dưới đây được phân rã trực tiếp từ 4 mục tiêu kinh doanh (`OBJ-01`–`OBJ-04` trong `01-intake.md` v2.7), 6 điểm đau (`PP-01`–`PP-06`), 7 tiêu chí thành công (`SC-01`–`SC-07`), các phát hiện `01d`/`01e`/`01f` và kiến trúc **Phương án B** đã phê duyệt tại Gate 1B:

| Mã BN | Tuyên bố Nhu cầu Nghiệp vụ (Business Need Statement) | Liên kết Mục tiêu / Điểm đau / KPI | Ưu tiên (MoSCoW) | Quy định liên quan (`01c`) |
| :-: | :--- | :--- | :---: | :--- |
| **`BN-01`** | Số hóa quy trình tạo mới và phân loại **Khách hàng tiềm năng (`Lead`)** ngoài hiện trường dưới **30 giây**, tích hợp **Kiểm tra trùng lặp SĐT (`Pre-Save Duplicate Check`)** cách ly theo `rm_id` (trùng của RM khác chỉ báo trung lập không lộ tên KH/RM), **Ghi chú giọng nói (`Voice-to-Text Note`)** chỉ lưu văn bản (kèm **khôi phục nháp tạm trong RAM** tự hủy khi hết Timeout **5 phút**), **Lịch hẹn gọi lại (`Next Follow-up Date`)** và cờ từ chối tiếp thị **`Opt-out`**. | `OBJ-01`, `PP-01`, `SC-03`, `01d`, `01f` | **Must Have** *(Phase 1A)* | `REG-01`, `REG-02`, `REG-INT-05` |
| **`BN-02`** | Chuẩn hóa việc ghi nhận **Lịch sử cuộc gọi & Ghi chú sau gọi** khi **Chuyên viên QHKH cá nhân (`RM`)** bấm gọi trực tiếp từ ứng dụng (`tel:` URI) trên iOS & Android và tự động bật popup ghi chú nhanh tích hợp **Quick Tags 1 chạm** (`Không nghe máy`, `Hẹn gọi lại`, `Đã hứa nộp tiền`, `Đã gửi hồ sơ`), trường **Cam kết trả nợ (`Promise-to-Pay`)** và **bảo toàn ngữ cảnh popup sau khi mở khóa lại (`Context-Preserving Re-Auth`)**. | `OBJ-02`, `PP-02`, `SC-06`, `01d`, `01f` | **Must Have** *(Phase 1A)* | `REG-03`, `REG-INT-03`, `REG-INT-05` |
| **`BN-03`** | Hợp nhất xuyên suốt **Hành trình khách hàng 3 giai đoạn** (`STAGE_1_LEAD` → `STAGE_2_CIF_CORE` → `STAGE_3_IVB_LOAN_LOS`) trên một thực thể `Customer` duy nhất: chuyển đổi `Lead` sang `Converted` (**không xóa bản ghi cũ**, liên kết 1-1 với **`CIF`**) bảo toàn **100%** lịch sử ghi chú & cuộc gọi, hỗ trợ **Ghim ghi chú quan trọng (`Pin Note`, tối đa 1–2 ghi chú/KH)**, **Đánh dấu sao KH ưu tiên (`Starred`)**, nhãn **Thời gian tồn đọng hồ sơ (`Stage Aging`)**, và bảo toàn `created_by` khi chuyển giao `rm_id`. | `OBJ-01`, `OBJ-02`, `PP-03`, `SC-06`, `CR-01/03/04`, `01f` | **Must Have** *(Phase 1B)* | `REG-01`, `REG-03`, `REG-INT-05` |
| **`BN-04`** | Đồng bộ chế độ chỉ đọc (**`Read-only`**) kèm nhãn mốc đồng bộ gần nhất **`Last Synced At`** cho **Danh mục 4 nhóm sản phẩm** (Khoản vay, Thẻ tín dụng, Tiền gửi/Tiết kiệm, Bảo hiểm Bancassurance) và tiến độ **Hồ sơ sau tạo CIF** thông qua **`Mock Core Banking Adapter API`** kết hợp nhập/import Excel thử nghiệm. | `OBJ-01`, `OBJ-02`, `PP-03`, `SC-02`, `01f` | **Must Have** *(Phase 1B)* | `REG-01`, `REG-08`, `REG-INT-05` |
| **`BN-05`** | Đồng bộ chế độ chỉ đọc (**`Read-only`**) kèm nhãn **`Last Synced At`** cho **Hồ sơ năng lực tài chính & pháp lý (LOS)** (Mức lương/thu nhập, Tình trạng pháp lý, Tình trạng tài chính, Dư nợ, **Nợ quá hạn & Nhóm nợ (1–5)**, **DPD**) và **Lịch trả nợ** chi tiết từng kỳ qua **`Mock LOS Adapter API`**; hiển thị **Nhóm nợ cao nhất cấp khách hàng (`Highest Debt Group Roll-up`)** và **tự động đóng cảnh báo** khi khoản vay chuyển trạng thái tất toán (`Closed / Settled`). | `OBJ-01`, `PP-03`, `SC-02`, `01f` | **Must Have** *(Phase 1B)* | `REG-07`, `REG-08`, `REG-INT-01`, `REG-INT-05` |
| **`BN-06`** | Tự động hóa cơ chế **Nhắc nợ tự động T-3** vào lúc **08:00 ICT** hằng ngày qua Push Notification (**FCM**), hiển thị số lượng và danh sách **Khách hàng cá nhân (`KHCN`)** đến hạn kỳ này sắp xếp ưu tiên theo **`DPD giảm dần → T-3`**, tích hợp trên **Lịch công việc chuẩn Mobile (`Mobile-first Calendar`)** dạng tuần/tháng vuốt ngang **tách rõ từng nhóm việc theo ngày** để giảm **≥ 50%** thời gian rà soát nhắc nợ. | `OBJ-04`, `PP-04`, `SC-04`, `CR-05` | **Must Have** *(Phase 1B)* | `REG-07`, `REG-INT-01` |
| **`BN-07`** | Tự động sinh **Mẫu tin nhắn Zalo cá nhân** chuẩn mực (không chứa CCCD, full số tài khoản, mức lương hoặc tổng dư nợ), thực hiện **kiểm tra tươi dữ liệu (`Pre-Send Freshness Check`)** trước khi mở Zalo (khóa nhắc nếu đã `Paid`, hỗ trợ *"KH báo đã nộp tiền — Chờ đối soát"*), **1 chạm Copy & mở nhanh Zalo** (kèm Share Sheet & **Fallback chuyển sang Gọi điện `tel:`** khi SĐT chưa có Zalo) và popup xác nhận 1 chạm ghi **`ReminderLog`** (`Q-03: A`). | `OBJ-04`, `PP-04`, `SC-04`, `01f` | **Must Have** *(Phase 1B)* | `REG-02`, `REG-INT-02` |
| **`BN-08`** | Số hóa kiểm soát mốc tuân thủ đặc thù **Khoản vay mua ô tô**: theo dõi **Giấy biên nhận thế chấp (Giấy đi đường)** (chu kỳ mặc định **6 tháng**, điều chỉnh **1–12 tháng**, lưu lịch sử gia hạn) và **Bảo hiểm vật chất ô tô thế chấp** (không khóa cứng 1 công ty bảo hiểm), phát **Cảnh báo mốc TSĐB ô tô (T-30 & T-7)** đạt tỷ lệ **100%** và **tự động đóng cảnh báo khi khoản vay tất toán (`Closed / Settled`)** (giữ lịch sử chỉ đọc). | `OBJ-03`, `PP-05`, `SC-05`, `01f` | **Must Have** *(Phase 1B)* | `REG-05`, `REG-06`, `REG-INT-01`, `REG-INT-04` |
| **`BN-09`** | Thực thi toàn diện kiến trúc bảo mật *Privacy-by-Design* cho Mobile CRM: **Kiến trúc trực tuyến ưu tiên (`Online-first`)**, **Phân quyền dữ liệu theo RM (`RM Data Isolation`)**, **chặn quyền Export dữ liệu (Excel/CSV) đối với `RM`** (`CR-02`), **Ẩn dữ liệu theo màn hình & Che số liệu tài chính** (ẩn hoàn toàn `CIF` & `SĐT` tại Dashboard/Danh sách; **trong Chi tiết KH che mặc định 5 trường nhạy cảm `SĐT`, `CIF`, `Mức lương/Thu nhập`, `Dư nợ`, `Số tiền kỳ trả nợ` kèm `1-Tap Unmask`**, tự che lại sau **30 giây** và **Audit Log bất biến** — chốt `CHG-06`), **Khóa ứng dụng (PIN / Sinh trắc học)** sau **5 phút** nhàn rỗi, **App Switcher `Privacy Blur`**, **`Context-Preserving Re-Auth`** và **`Remote Session Revoke`**. | `OBJ-01`, `PP-06`, `SC-07`, `CR-02`, `CHG-06`, `01f` | **Must Have** *(Phase 1A/1B)* | `REG-01`, `REG-02`, `REG-03`, `REG-04`, `REG-INT-03` |
| **`BN-10`** | Cung cấp năng lực giám sát tổng hợp theo thời gian thực cho **Quản lý nhóm QHKH (`Team Lead`)** về tiến độ chuyển đổi `Lead` → `CIF`, danh sách **`Stale Lead` (> 5 ngày chưa tương tác)**, nhãn **`Stage Aging`**, danh sách `KHCN` đến hạn `T-3` (kèm **thống kê tỷ lệ `Đã gửi nhắc / Chưa nhắc`** từ `ReminderLog`) và mốc TSĐB ô tô sắp hết hạn của cả nhóm. | `OBJ-02`, `OBJ-03`, `OBJ-04`, `PP-04`, `PP-05`, `SC-02`, `01d`, `CR-04` | **Must Have** *(Phase 1B)* | `REG-01`, `REG-07`, `REG-INT-01`, `REG-INT-03` |
| **`BN-11`** | Thiết lập nền tảng Backend **REST API OpenAPI 3.0** tách lớp **Adapter Pattern** vận hành ổn định trên **ngân sách 0đ** (Flutter + Supabase Free-tier + FCM + health-check `07:55 ICT`), cho phép tái sử dụng **100% Backend** cho **Phase 2 Web Portal** và thay thế nguồn dữ liệu lõi mà không sửa giao diện. | `OBJ-01`, `SC-01`, `SC-02` | **Should Have** *(Phase 1B)* | `REG-04`, `REG-INT-05` |
| **`BN-12`** | Khóa ranh giới loại trừ khỏi Phase 1 gồm **Web Portal (Phase 2)**, các hạng mục **Defer Phase 2** (`CR-07`: Kanban Web, đính kèm chứng từ, Workflow động; `01d`: tuân thủ chi tiết Vay BĐS, tái tục phí năm 2+ Bancassurance & Dashboard KPI quý; `01f`: bảng ngày lễ động, Check-in GPS), và các hạng mục **Reject** (Mass Email, Customer Portal, AI Agents/AI tóm tắt cuộc gọi, đồng bộ ngoại tuyến toàn phần, VoIP ghi âm, Household Roll-up, kênh Zalo OA/ZNS có phí). | Ràng buộc phạm vi `01-intake.md` v2.7 & `01d`/`01e`/`01f` | **Won't Have** *(Phase 2 / OOS)* | `REG-02`, `REG-04`, `REG-INT-05` |
| **`BN-13`** | Cung cấp **Cảnh báo đáo hạn Tiền gửi/Tiết kiệm (T-7 & T-3)** đọc trường `maturity_date` từ **`Mock Core Banking Adapter API`** kèm **Mẫu tin nhắn Zalo cá nhân** mời tái tục chuẩn `REG-INT-02`, hiển thị tách nhóm riêng trên **Lịch công việc chuẩn Mobile (`Mobile-first Calendar`)** để giữ chân dòng tiền huy động với chi phí **0đ**. | `OBJ-03`, `PP-04`, `01d` *(Strategy A — Should #4)* | **Should Have** *(Phase 1B)* | `REG-02`, `REG-INT-01`, `REG-INT-02` |
| **`BN-14`** | Theo dõi trạng thái kích hoạt **`Thẻ tín dụng`** và gắn **Cờ gợi ý bán chéo (`Cross-sell Tag`)** trên **Danh mục 4 nhóm sản phẩm** từ **`Mock Core Banking Adapter API`**, giúp **`RM`** lọc nhanh KH chưa kích hoạt thẻ hoặc mới dùng 1/4 nhóm sản phẩm mà không phát sinh tích hợp mới. | `OBJ-02`, `PP-03`, `01d` *(Strategy A — Should #5)* | **Should Have** *(Phase 1B)* | `REG-01`, `REG-INT-05` |

## 2. Nhu cầu các Bên liên quan (Stakeholder Needs — `SN-01` đến `SN-15`)

Nhu cầu được trích xuất cho đầy đủ 4 nhóm bên liên quan trong hệ sinh thái dự án (`RM`, `Team Lead`, Pháp chế/Tuân thủ/Bảo mật, và IT/Kiến trúc giả lập & Phase 2 Web — trong bối cảnh dự án cá nhân, Chủ dự án BA/Builder đồng thời đại diện kiểm soát hai nhóm sau):

| Mã SN | Tuyên bố Nhu cầu Bên liên quan (Stakeholder Need Statement) | Bên liên quan (Stakeholder) | Ưu tiên (MoSCoW) | Liên kết `BN` |
| :-: | :--- | :--- | :---: | :--- |
| **`SN-01`** | Cần tạo mới và cập nhật trạng thái **Khách hàng tiềm năng (`Lead`)** cực nhanh ngoài thị trường bằng **Ghi chú giọng nói** tiếng Việt (chỉ lưu văn bản, giữ nháp tạm trong RAM khi rớt mạng), **Kiểm tra trùng lặp SĐT**, đặt **Lịch hẹn gọi lại (`Next Follow-up Date`)**, và gắn cờ **`Opt-out`** khi khách từ chối liên hệ. | **Chuyên viên QHKH cá nhân (`RM`)** | **Must Have** | `BN-01` |
| **`SN-02`** | Cần thực hiện cuộc gọi 1 chạm qua **icon Gọi nhanh** (`tel:`) ngay từ Dashboard, Danh sách KH hoặc Chi tiết KH, lưu **Lịch sử cuộc gọi & Ghi chú sau gọi** trong **3 giây** bằng **Quick Tags 1 chạm** + **Cam kết trả nợ (`Promise-to-Pay`)** và giữ nguyên popup sau Re-Auth. | **Chuyên viên QHKH cá nhân (`RM`)** | **Must Have** | `BN-02` |
| **`SN-03`** | Cần tra cứu góc nhìn **360°** xuyên suốt **Hành trình khách hàng 3 giai đoạn** (`Lead` `Converted` giữ lịch sử → `CIF` + **Danh mục 4 nhóm sản phẩm** + **Hồ sơ sau tạo CIF** → **Hồ sơ năng lực tài chính & pháp lý (LOS)** + **Lịch trả nợ**), kèm **`Pin Note`**, **`Starred`**, **`Stage Aging`**, **`Last Synced At`** và **`Highest Debt Group Roll-up`**. | **Chuyên viên QHKH cá nhân (`RM`)** | **Must Have** | `BN-03`, `BN-04`, `BN-05` |
| **`SN-04`** | Cần nhận Push Notification **Nhắc nợ tự động T-3** lúc `08:00`, theo dõi trên **Lịch công việc chuẩn Mobile (`Mobile-first Calendar`)** tách rõ nhóm việc, chạy **`Pre-Send Freshness Check`**, sao chép nhanh **Mẫu tin nhắn Zalo cá nhân** (kèm **Fallback gọi điện `tel:`**) và xác nhận trạng thái đã gửi vào **`ReminderLog`**. | **Chuyên viên QHKH cá nhân (`RM`)** | **Must Have** | `BN-06`, `BN-07` |
| **`SN-05`** | Cần nhận **Cảnh báo mốc TSĐB ô tô (T-30 & T-7)** cho **Giấy đi đường** (tự tính hạn 6 tháng hoặc ngoại lệ `1–12` tháng, lưu lịch sử gia hạn) và **Bảo hiểm vật chất ô tô thế chấp** (tự do chọn/nhập công ty bảo hiểm), tự đóng cảnh báo khi khoản vay tất toán. | **Chuyên viên QHKH cá nhân (`RM`)** | **Must Have** | `BN-08` |
| **`SN-06`** | Cần giao diện di động **IVB Cobalt Liquid Glass** rõ ràng, mở khóa nhanh bằng **PIN 6 số / Sinh trắc học**, ẩn `CIF`/`SĐT` tại Dashboard/Danh sách, **che mặc định 5 trường nhạy cảm tại Chi tiết KH kèm `1-Tap Unmask`** (tự che sau **30 giây**), có `Privacy Blur` khi chuyển ứng dụng và màn hình trống có CTA tạo `Lead`. | **Chuyên viên QHKH cá nhân (`RM`)** | **Must Have** | `BN-09` |
| **`SN-07`** | Cần bảng điều khiển giám sát tổng hợp theo thời gian thực toàn nhóm: phễu chuyển đổi `Lead` → `CIF`, cảnh báo **`Stale Lead` (> 5 ngày)** & **`Stage Aging`**, danh sách `KHCN` đến hạn `T-3` theo từng `RM` và **Nhóm nợ (1–5)** kèm **tỷ lệ `Đã gửi nhắc / Chưa nhắc`**, và danh sách mốc TSĐB ô tô `T-30`/`T-7` *(chỉ xem trực quan trên Mobile Phase 1 theo `CR-02`)*. | **Quản lý nhóm QHKH (`Team Lead`)** | **Must Have** | `BN-10` |
| **`SN-08`** | Cần cổng **Web Portal** màn hình rộng để phân tích sâu danh mục nhóm, xuất báo cáo định kỳ và hỗ trợ nhập liệu hàng loạt tại chi nhánh. | **Quản lý nhóm QHKH (`Team Lead`)** | **Won't Have** *(Phase 2)* | `BN-12` |
| **`SN-09`** | Cần thực thi nghiêm ngặt **Phân quyền dữ liệu theo RM (`RM Data Isolation`)** ở tầng CSDL (**PostgreSQL RLS**), **chặn quyền Export (Excel/CSV) cho `RM`** (`CR-02`), **Kiến trúc trực tuyến ưu tiên (`Online-first`)**, lưu token/PIN trong **`Keychain`/`Keystore`**, **App Lock** sau **5 phút** nhàn rỗi, **App Switcher `Privacy Blur`** và **`Remote Session Revoke`** (`REG-01`–`REG-04`, `REG-INT-03`). | **Pháp chế, Tuân thủ & Bảo mật** *(BA đại diện)* | **Must Have** | `BN-09` |
| **`SN-10`** | Cần hệ thống **Audit Log bất biến** ghi nhận mọi lượt xem Chi tiết KH, **`1-Tap Unmask` 5 trường nhạy cảm** (`SĐT`, `CIF`, `Mức lương/Thu nhập`, `Dư nợ`, `Số tiền kỳ trả nợ`, tự che sau **30 giây**), sao chép mẫu tin Zalo và bảo toàn `created_by` khi chuyển giao `rm_id`; kiểm soát mẫu tin không chứa PII/LOS nhạy cảm và không chứa ngôn từ ép mua bảo hiểm (`REG-01`, `REG-02`, `REG-06`, `REG-INT-02`, `REG-INT-03`). | **Pháp chế, Tuân thủ & Bảo mật** *(BA đại diện)* | **Must Have** | `BN-07`, `BN-08`, `BN-09` |
| **`SN-11`** | Cần bảo đảm **Ghi chú giọng nói** tuyệt đối không lưu tệp âm thanh (nháp RAM tự hủy sau **5 phút** Timeout), kiểm tra trùng SĐT cách ly `rm_id` không lộ thông tin KH của RM khác, dữ liệu Core Banking/LOS ở chế độ **`Read-only`** (`REG-08`), quản lý cờ **`Opt-out`** và lưu đủ ngày cấp/chu kỳ/ngày hết hạn **Giấy đi đường** (`REG-05`, `REG-INT-04`). | **Pháp chế, Tuân thủ & Bảo mật** *(BA đại diện)* | **Must Have** | `BN-01`, `BN-05`, `BN-08` |
| **`SN-12`** | Cần xây dựng cặp **`Mock Core Banking Adapter API`** & **`Mock LOS Adapter API`** theo chuẩn **OpenAPI 3.0** (hỗ trợ `Last Synced At`, `maturity_date`, trạng thái kích hoạt thẻ, trạng thái tất toán `Closed / Settled`) kèm chức năng nhập/import Excel dữ liệu mẫu ẩn danh (`[Sanitized Mock Data]`). | **IT / Kiến trúc Giả lập & Phase 2 Web** *(Builder)* | **Must Have** | `BN-04`, `BN-05`, `BN-11` |
| **`SN-13`** | Cần đảm bảo toàn bộ nền tảng chạy ổn định trên **ngân sách 0đ** (Supabase Free-tier 500 MB + FCM HTTP v1 + job health-check `07:55 ICT` chống auto-pause) và tái sử dụng **100% REST API** cho **Phase 2 Web Portal**. | **IT / Kiến trúc Giả lập & Phase 2 Web** *(Builder)* | **Should Have** | `BN-11` |
| **`SN-14`** | Cần tài liệu hợp đồng API (OpenAPI/Swagger), tập dữ liệu hạt giống (seed data) chuẩn hóa và kịch bản kiểm thử RLS/bảo mật tự động để đảm bảo chất lượng bàn giao và khả năng mở rộng. | **IT / Kiến trúc Giả lập & Phase 2 Web** *(Builder)* | **Could Have** | `BN-11` |
| **`SN-15`** | Cần nhận **Cảnh báo đáo hạn Tiền gửi/Tiết kiệm (T-7 & T-3)** kèm mẫu tin Zalo mời tái tục và bộ lọc **Thẻ tín dụng chưa kích hoạt / Cờ gợi ý bán chéo 4 nhóm sản phẩm** để bảo vệ KPI huy động và bán chéo trên dữ liệu Mock Core API sẵn có. | **Chuyên viên QHKH cá nhân (`RM`)** | **Should Have** | `BN-13`, `BN-14` |

## 3. Chân dung Người dùng & Nhu cầu Người dùng (User Personas & Needs — `UN-01` đến `UN-20`)

### 3.1 Persona 1: Chuyên viên QHKH cá nhân (`RM`) — Nguyễn Minh Tuấn

- **Vai trò & Quy mô danh mục:** **Chuyên viên QHKH cá nhân (`RM`)** trực tiếp phát triển và chăm sóc **180–250 `KHCN`** (gồm **30–40 `Khoản vay mua ô tô`**, sổ **Tiền gửi/Tiết kiệm** và **Thẻ tín dụng**) cùng **25–40 `Lead`** đang tư vấn.
- **Mục tiêu (Goals):** Ghi nhận `Lead` và lịch sử tương tác ngoài hiện trường dưới **30 giây**; không bỏ quên `Next Follow-up Date`, mốc **Nhắc nợ tự động T-3**, mốc **TSĐB ô tô** hay sổ tiết kiệm sắp đáo hạn; thao tác nhanh, gọn và bảo mật trên điện thoại.
- **Điểm đau (Frustrations):** Ghi chú rời rạc trên sổ tay/tin nhắn nháp (`PP-01`); quên gọi lại `Lead` và ghi cam kết sau cuộc gọi (`PP-02`); thiếu góc nhìn hợp nhất giữa Core Banking và LOS (`PP-03`); lọc Excel và soạn tin nhắn Zalo thủ công, sót đáo hạn tiết kiệm/thẻ chưa kích hoạt (`PP-04`, `PP-05`); lo ngại lộ thông tin khách hàng ở nơi công cộng (`PP-06`).
- **Bối cảnh tác nghiệp di động (Context):** Di chuyển liên tục ngoài hiện trường (showroom ô tô, gặp khách hàng ngoài giờ, quán cà phê), sử dụng điện thoại iOS/Android kết nối 4G/5G và ứng dụng Zalo cá nhân; thường thao tác một tay.

| Mã UN | Nhu cầu Người dùng (User Need — `As / I need / So that`) | Ưu tiên (MoSCoW) | Liên kết `SN` |
| :-: | :--- | :---: | :---: |
| **`UN-01`** | Với vai trò **`RM`**, tôi cần tạo nhanh hồ sơ **Khách hàng tiềm năng (`Lead`)** (Tên, SĐT có **kiểm tra trùng lặp cách ly `rm_id`**, Sản phẩm quan tâm, Trạng thái, **Lịch hẹn gọi lại `Next Follow-up Date`**, cờ `Opt-out`) trong **< 30 giây** để không tạo hồ sơ trùng và không bỏ sót khách nóng khi đi thị trường. | **Must Have** *(Phase 1A)* | `SN-01`, `SN-11` |
| **`UN-02`** | Với vai trò **`RM`**, tôi cần dùng **Ghi chú giọng nói (`Voice-to-Text Note`)** tiếng Việt (≤ 60 giây, chỉ lưu văn bản, cho phép sửa lại trước khi lưu, **giữ bản nháp tạm trong RAM khi rớt mạng** và tự hủy khi hết Timeout **5 phút**) để ghi nhanh nhu cầu khách hàng mà không mất chữ khi mất sóng và vẫn tuân thủ `REG-02`. | **Must Have** *(Phase 1A)* | `SN-01`, `SN-11` |
| **`UN-03`** | Với vai trò **`RM`**, tôi cần bấm **icon Gọi nhanh** (`tel:`) trực tiếp từ Dashboard, Danh sách KH hoặc Chi tiết KH và được tự động lưu **Lịch sử cuộc gọi** kèm bật popup **Ghi chú sau gọi** có **Quick Tags 1 chạm** + trường **Cam kết trả nợ (`Promise-to-Pay`)** (giữ nguyên popup sau Re-Auth) để xử lý xong trong 3 giây và theo dõi tới ngày `T-0`. | **Must Have** *(Phase 1A)* | `SN-02` |
| **`UN-04`** | Với vai trò **`RM`**, tôi cần xem và cập nhật dòng thời gian ghi chú chăm sóc xuyên suốt vòng đời, **Ghim ghi chú quan trọng (`Pin Note`, tối đa 1–2 ghi chú/KH)** và **Đánh dấu sao KH ưu tiên (`Starred`)** để nắm ngay lưu ý quan trọng trước mỗi lần liên hệ. | **Must Have** *(Phase 1A)* | `SN-02`, `SN-03` |
| **`UN-05`** | Với vai trò **`RM`**, tôi cần chuyển đổi **`Lead`** sang trạng thái **`Converted`** liên kết 1-1 với mã **`CIF`** (`STAGE_2_CIF_CORE`) **không xóa bản ghi cũ**, kèm nhãn **Thời gian tồn đọng hồ sơ (`Stage Aging`)** để bảo toàn **100%** lịch sử ghi chú và cuộc gọi cũ. | **Must Have** *(Phase 1B)* | `SN-03` |
| **`UN-06`** | Với vai trò **`RM`**, tôi cần xem **Danh mục 4 nhóm sản phẩm** đang sử dụng và tiến độ **Hồ sơ sau tạo CIF** đồng bộ **`Read-only`** (hiển thị nhãn **`Last Synced At`** và **`Stage Aging`**) từ **`Mock Core Banking Adapter API`** để theo sát hồ sơ và độ tươi dữ liệu. | **Must Have** *(Phase 1B)* | `SN-03`, `SN-12` |
| **`UN-07`** | Với vai trò **`RM`**, tôi cần xem **Hồ sơ năng lực tài chính & pháp lý (LOS)** dạng **`Read-only`** (có **`Last Synced At`**) với cơ chế **che mặc định 5 trường nhạy cảm** (`SĐT`, `CIF`, `Mức lương/Thu nhập`, `Dư nợ`, `Số tiền kỳ trả nợ`) và **1 nút bấm mở xem nhanh (`1-Tap Unmask`)** kèm **Audit Log**, tự che lại sau **30 giây**. | **Must Have** *(Phase 1B)* | `SN-03`, `SN-06`, `SN-10` |
| **`UN-08`** | Với vai trò **`RM`**, tôi cần tra cứu **Lịch trả nợ** chi tiết từng kỳ (gốc, lãi, ngày đến hạn, trạng thái thanh toán) cùng **Nhóm nợ cao nhất cấp KH (`Highest Debt Group Roll-up`)** và **DPD** để ưu tiên xử lý sớm các khoản vay có nguy cơ chuyển nhóm nợ. | **Must Have** *(Phase 1B)* | `SN-03`, `SN-04` |
| **`UN-09`** | Với vai trò **`RM`**, tôi cần nhận Push Notification **Nhắc nợ tự động T-3** vào lúc **08:00 ICT** cùng **Lịch công việc chuẩn Mobile (`Mobile-first Calendar`)** dạng tuần/tháng vuốt ngang **tách rõ từng nhóm việc** theo ngày (`DPD giảm dần → T-3`, TSĐB ô tô `T-30`/`T-7`, `Next Follow-up Date`) để chủ động lên kế hoạch đầu ngày. | **Must Have** *(Phase 1B)* | `SN-04` |
| **`UN-10`** | Với vai trò **`RM`**, tôi cần hệ thống chạy **`Pre-Send Freshness Check`** trước khi mở mẫu tin, tự động sinh **Mẫu tin nhắn Zalo cá nhân** chuẩn mực (chỉ chứa Họ tên, Ngày đến hạn, Số tiền kỳ — không chứa PII nhạy cảm), cho phép **1 chạm Copy & mở Zalo** (kèm **Fallback gọi điện `tel:`** khi không có Zalo), và xác nhận 1 chạm ghi **`ReminderLog`** (hoặc *"KH báo đã nộp tiền — Chờ đối soát"*). | **Must Have** *(Phase 1B)* | `SN-04`, `SN-10` |
| **`UN-11`** | Với vai trò **`RM`**, tôi cần nhận **Cảnh báo mốc TSĐB ô tô (T-30 & T-7)**, cập nhật gia hạn **Giấy biên nhận thế chấp (Giấy đi đường)** (chu kỳ mặc định **6 tháng**, chỉnh được `1–12` tháng, lưu lịch sử) và **Bảo hiểm vật chất ô tô thế chấp** (tự do chọn/nhập công ty bảo hiểm), đồng thời hệ thống tự đóng cảnh báo khi khoản vay tất toán (`Closed / Settled`). | **Must Have** *(Phase 1B)* | `SN-05`, `SN-10`, `SN-11` |
| **`UN-12`** | Với vai trò **`RM`**, tôi cần ứng dụng ẩn hoàn toàn `CIF` & `SĐT` ở Dashboard/Danh sách, **che mặc định 5 trường nhạy cảm trong Chi tiết KH kèm `1-Tap Unmask`**, bật **`Privacy Blur` ở App Switcher**, có **Empty State kèm CTA tạo `Lead`** và tự khóa bằng **PIN 6 số / Sinh trắc học** sau **5 phút** nhàn rỗi. | **Must Have** *(Phase 1A)* | `SN-06`, `SN-09` |
| **`UN-19`** | Với vai trò **`RM`**, tôi cần nhận **Cảnh báo đáo hạn Tiền gửi/Tiết kiệm (T-7 & T-3)** từ **`Mock Core Banking Adapter API`** hiển thị tách nhóm trên **Lịch công việc chuẩn Mobile** kèm **Mẫu tin nhắn Zalo cá nhân** mời tái tục chuẩn `REG-INT-02` để giữ chân dòng tiền huy động. | **Should Have** *(Phase 1B)* | `SN-15` |
| **`UN-20`** | Với vai trò **`RM`**, tôi cần lọc nhanh các **`KHCN`** có **`Thẻ tín dụng` chưa kích hoạt** và xem **Cờ gợi ý bán chéo (`Cross-sell Tag`)** trên **Danh mục 4 nhóm sản phẩm** để chủ động tăng tỷ lệ active thẻ và bán chéo. | **Should Have** *(Phase 1B)* | `SN-15` |

### 3.2 Persona 2: Quản lý nhóm QHKH (`Team Lead`) — Trần Thu Hà

- **Vai trò & Quy mô danh mục:** **Quản lý nhóm QHKH (`Team Lead`)** điều phối trực tiếp **10 `RM`**, chịu trách nhiệm chất lượng danh mục **2.000 `KHCN`** (gồm **300 `Khoản vay mua ô tô`**), kiểm soát tỷ lệ **Nợ quá hạn & Nhóm nợ (1–5)**, tiến độ `Lead` và tuân thủ gia hạn TSĐB toàn nhóm.
- **Mục tiêu (Goals):** Nắm bắt tức thời tiến độ tư vấn `Lead`, **`Stale Lead`**, **`Stage Aging`**, tình trạng nhắc nợ `T-3` (`Đã gửi nhắc / Chưa nhắc`) và mốc TSĐB ô tô mà không phải chờ `RM` gửi báo cáo tay.
- **Điểm đau (Frustrations):** Mất thời gian tổng hợp báo cáo thủ công; thiếu minh bạch về việc `RM` đã gửi tin nhắn nhắc nợ `T-3` hay chưa (`PP-04`, `PP-05`); khó phát hiện `Lead` bị ngâm quá 5 ngày.
- **Bối cảnh tác nghiệp di động (Context):** Kiểm tra nhanh bảng điều khiển nhóm trên điện thoại vào đầu giờ sáng (sau `08:00`) và cuối ngày làm việc; tôn trọng phân quyền bảo mật (`REG-01`, `REG-INT-03`).

| Mã UN | Nhu cầu Người dùng (User Need — `As / I need / So that`) | Ưu tiên (MoSCoW) | Liên kết `SN` |
| :-: | :--- | :---: | :---: |
| **`UN-13`** | Với vai trò **`Team Lead`**, tôi cần xem bảng tổng hợp tiến độ tư vấn `Lead` → `CIF`, cảnh báo **`Stale Lead` (> 5 ngày chưa tương tác)**, nhãn **`Stage Aging`**, và danh sách `KHCN` đến hạn trả nợ **`T-3`** kèm **thống kê tỷ lệ `Đã gửi nhắc / Chưa nhắc` (`ReminderLog`)** theo từng `RM` trong nhóm *(chỉ xem trên Mobile Phase 1, không Export theo `CR-02`)*. | **Must Have** *(Phase 1B)* | `SN-07` |
| **`UN-14`** | Với vai trò **`Team Lead`**, tôi cần lọc và theo dõi danh sách khách hàng có **Nhóm nợ cao nhất cấp KH (`Highest Debt Group Roll-up`)** / `DPD > 0` và danh sách mốc TSĐB ô tô **`T-30`/`T-7`** sắp hết hạn của toàn nhóm để xử lý sớm các điểm nghẽn tuân thủ. | **Must Have** *(Phase 1B)* | `SN-07` |
| **`UN-15`** | Với vai trò **`Team Lead`**, tôi cần truy cập cổng **Web Portal** trên máy tính để phân tích sâu danh mục và xuất báo cáo định kỳ cho chi nhánh ở giai đoạn mở rộng. | **Won't Have** *(Phase 2)* | `SN-08` |

### 3.3 Persona 3: Chủ dự án kiêm Quản trị Giả lập & Tuân thủ (BA / Builder)

- **Vai trò & Quy mô danh mục:** Chủ dự án học tập kiêm nhiệm **BA, Kiến trúc sư Giả lập và Kiểm soát Tuân thủ**, chịu trách nhiệm nạp bộ dữ liệu mẫu ẩn danh (`[Sanitized Mock Data]`), vận hành cặp **Mock Adapter API** và kiểm chứng **13/13 `REG-xx`/`REG-INT-xx`**.
- **Mục tiêu (Goals):** Vận hành trơn tru toàn bộ hệ thống trên **ngân sách 0đ**; kiểm thử đầy đủ phạm vi `01-intake.md` v2.7, **PostgreSQL RLS**, chặn Export RM, **Audit Log bất biến** và giữ tầng API **OpenAPI 3.0** sẵn sàng cho Phase 2 Web.
- **Điểm đau (Frustrations):** Giới hạn **Supabase Free-tier** tự tạm dừng sau 7 ngày (`RSK-02`); cần mô phỏng chân thực dữ liệu Core Banking và LOS mà tuyệt đối không dùng PII khách hàng thật (`ASM-02`).
- **Bối cảnh tác nghiệp (Context):** Làm việc trên môi trường phát triển cá nhân, dùng công cụ quản trị API, tệp Excel/CSV mẫu ẩn danh và thiết bị kiểm thử iOS/Android.

| Mã UN | Nhu cầu Người dùng (User Need — `As / I need / So that`) | Ưu tiên (MoSCoW) | Liên kết `SN` |
| :-: | :--- | :---: | :---: |
| **`UN-16`** | Với vai trò **Chủ dự án / Builder**, tôi cần nhập/import tệp Excel/CSV dữ liệu mẫu ẩn danh (`[Sanitized Mock Data]`) và cấu hình phản hồi cho **`Mock Core Banking Adapter API`** & **`Mock LOS Adapter API`** (kể cả `maturity_date`, trạng thái kích hoạt thẻ, `Closed / Settled`) để kiểm thử đầy đủ luồng 3 giai đoạn mà không chạm hệ thống sản xuất. | **Must Have** *(Phase 1B)* | `SN-12` |
| **`UN-17`** | Với vai trò **Kiểm soát Tuân thủ**, tôi cần tra cứu bảng **`AuditLog`** (lượt xem Chi tiết KH, **`1-Tap Unmask` 5 trường nhạy cảm**, sao chép mẫu tin Zalo, bảo toàn `created_by` khi đổi `rm_id`) và kích hoạt **`Remote Session Revoke`** khi kiểm thử kịch bản mất thiết bị để xác minh tuân thủ `REG-01`–`REG-04`. | **Should Have** *(Phase 1B)* | `SN-09`, `SN-10` |
| **`UN-18`** | Với vai trò **Quản trị Giả lập**, tôi cần theo dõi trạng thái tác vụ health-check `07:55 ICT`, Cron `08:00 ICT` và bộ tài liệu **OpenAPI 3.0** để đảm bảo hạ tầng 0đ không bị auto-pause và sẵn sàng cho Phase 2 Web. | **Could Have** *(Phase 1B)* | `SN-13`, `SN-14` |

## 4. Yêu cầu Phi chức năng Mức cao (High-Level NFRs — `NFR-01` đến `NFR-16`)

### 4.1 Danh mục Yêu cầu Phi chức năng theo 8 Nhóm Chuẩn BABOK v3

| Mã NFR | Nhóm (Category) | Tuyên bố Yêu cầu Phi chức năng (Requirement Statement) | Ưu tiên (MoSCoW) | Liên kết `REG` / `SC` |
| :-: | :--- | :--- | :---: | :--- |
| **`NFR-01`** | **Performance** | Thời gian phản hồi API đọc danh sách và Chi tiết KH đạt **`P95 ≤ 1,5 giây`** trên kết nối 4G/Wi-Fi; tổng thời gian thao tác tạo mới **`Lead`** kèm **Ghi chú giọng nói** đạt **`< 30 giây`**. | **Must Have** | `SC-03`, `REG-INT-05` |
| **`NFR-02`** | **Performance** | Cron Job quét dữ liệu định kỳ lúc **`08:00 ICT`** phải hoàn tất tổng hợp (`T-3` trả nợ, `T-30`/`T-7` TSĐB ô tô, và `T-7`/`T-3` đáo hạn tiết kiệm *Should Have*) và gửi Push Notification (**FCM HTTP v1**) cho quy mô nhóm mô phỏng (**2.000 `KHCN`**, **300 `Khoản vay mua ô tô`**) trong **`≤ 60 giây`**. | **Must Have** | `REG-INT-01`, `SC-04`, `SC-05` |
| **`NFR-03`** | **Security** | Mọi yêu cầu API bắt buộc xác thực **JWT + RBAC 2 vai trò (`RM`, `Team Lead`)**; thực thi **Phân quyền dữ liệu theo RM (`RM Data Isolation`)** trực tiếp tại tầng CSDL bằng **PostgreSQL Row Level Security (RLS)** đảm bảo **`0` rò rỉ dữ liệu chéo** và **chặn hoàn toàn API Export dữ liệu (Excel/CSV) đối với vai trò `RM`** (`HTTP 403`). | **Must Have** | `REG-01`, `REG-04`, `REG-INT-03`, `SC-07` |
| **`NFR-04`** | **Security** | Thực thi **Kiến trúc trực tuyến ưu tiên (`Online-first`)** (không lưu dữ liệu `KHCN` dạng plaintext lâu dài xuống máy; bản nháp tạm khi rớt mạng chỉ giữ trong **RAM** và **tự động hủy khi hết Session Timeout 5 phút**), mã hóa truyền tải **`TLS 1.3`**, lưu JWT/hash PIN trong **Secure Storage (`Keychain` iOS / `Keystore` Android)** và cấm cache dữ liệu KH tại tầng public/CDN. | **Must Have** | `REG-02`, `REG-04`, `REG-INT-05`, `SC-07` |
| **`NFR-05`** | **Security** | Thực thi **Khóa ứng dụng (PIN 6 số / Sinh trắc học)** tự kích hoạt sau **`5 phút` nhàn rỗi** kèm **che màn hình App Switcher (`Privacy Blur`)**, **`Context-Preserving Re-Auth`** cho popup đang mở, **`Remote Session Revoke`**, và quy tắc kép **Ẩn dữ liệu theo màn hình & Che số liệu tài chính** (ẩn hoàn toàn `CIF` & `SĐT` tại Dashboard/Danh sách; **trong Chi tiết KH che mặc định 5 trường nhạy cảm `SĐT`, `CIF`, `Mức lương/Thu nhập`, `Dư nợ`, `Số tiền kỳ trả nợ` kèm `1-Tap Unmask`**, tự che lại sau **`30 giây`** và **Audit Log bất biến** — chốt `CHG-06`). | **Must Have** | `REG-01`, `REG-03`, `REG-INT-03`, `SC-07` |
| **`NFR-06`** | **Availability** | Đạt độ sẵn sàng mục tiêu **`≥ 99,0%`** trong khung giờ làm việc (`07:30–19:00 ICT`) trên hạ tầng **ngân sách 0đ**, duy trì bằng job ping health-check tự động lúc **`07:55 ICT`** hằng ngày để ngăn Supabase Free-tier auto-pause (`RSK-02`). | **Should Have** | `ASM-05`, `REG-INT-01` |
| **`NFR-07`** | **Availability** | Có kịch bản sao lưu schema PostgreSQL và bộ dữ liệu kiểm thử ẩn danh kèm Docker PostgreSQL cục bộ dự phòng, đảm bảo khôi phục môi trường thử nghiệm với **`RTO ≤ 2 giờ`**. | **Could Have** | `ASM-05` |
| **`NFR-08`** | **Scalability** | Thiết kế lược đồ CSDL (đánh chỉ mục `rm_id`, `team_id`, `cif_number`, `next_due_date`, `maturity_date`) và phân trang API đáp ứng tối thiểu **`50 RM` / `10.000 KHCN`** trong hạn mức **500 MB** Supabase Free-tier và cho phép nâng cấp gói không đổi cấu trúc bảng. | **Should Have** | `ASM-05`, `SC-02` |
| **`NFR-09`** | **Usability** | Giao diện **Flutter (iOS & Android)** tuân thủ 1:1 bộ token **IVB Cobalt Liquid Glass Design System (Chế độ Sáng duy nhất)** và chuẩn tiếp cận **WCAG 2.1 AA** (tỷ lệ tương phản chữ `≥ 4.5:1`, vùng chạm tối thiểu `44×44 px`, không tràn/vỡ nhãn tiếng Việt trên màn hình `390px`). | **Must Have** | `SC-02` |
| **`NFR-10`** | **Usability** | Tối ưu thao tác một tay ngoài hiện trường: tối đa **`2 chạm`** để gọi điện hoặc sao chép mở **Mẫu tin nhắn Zalo cá nhân**; hỗ trợ **Quick Tags 1 chạm** trên popup sau gọi, **Lịch công việc chuẩn Mobile (`Mobile-first Calendar`)** tách rõ nhóm việc, **màn hình trống có CTA tạo `Lead`** và ô sửa văn bản sau **Ghi chú giọng nói** (`RSK-03`). | **Must Have** | `SC-03`, `SC-04`, `CR-05`, `REG-INT-05` |
| **`NFR-11`** | **Compliance** | Lưu **`AuditLog` bất biến (append-only)** (`user_id`, `customer_id`, `field_name`, `action_type`, `timestamp`) cho mọi lượt xem Chi tiết KH, **`1-Tap Unmask` 5 trường nhạy cảm** và sao chép mẫu tin Zalo; bảo toàn `created_by` khi chuyển giao `rm_id`; kiểm soát **Ghi chú giọng nói** chỉ lưu văn bản (**`0` tệp âm thanh**) và cờ **`Opt-out`** cho cả `Lead` & `KHCN`. | **Must Have** | `REG-01`, `REG-02`, `REG-03`, `REG-04`, `REG-INT-05` |
| **`NFR-12`** | **Compliance** | Đảm bảo tuân thủ nghiệp vụ tín dụng, giao thông và cách ly dữ liệu: kiểm tra trùng SĐT cách ly theo `rm_id` (thông điệp trung lập khi trùng RM khác); bắt buộc theo dõi ngày cấp, chu kỳ (mặc định **`6` tháng**, chỉnh `1–12` tháng) và ngày hết hạn **Giấy đi đường**; trường công ty bảo hiểm tự do nhà cung cấp và cấm ngôn từ ép mua bảo hiểm; hiển thị **`Highest Debt Group Roll-up` (1–5)** & **DPD**; **tự động đóng cảnh báo khi khoản vay tất toán (`Closed / Settled`)**; đồng bộ **`Read-only`** hồ sơ LOS. | **Must Have** | `REG-01`, `REG-05`, `REG-06`, `REG-07`, `REG-08`, `REG-INT-01`, `REG-INT-04` |
| **`NFR-13`** | **Compliance** | Khóa cấu trúc **Mẫu tin nhắn Zalo cá nhân** chỉ gồm Họ tên, Ngày đến hạn, Số tiền kỳ/Kỳ hạn (cấm chèn CCCD, full số tài khoản, mức lương, tổng dư nợ); bắt buộc **`Pre-Send Freshness Check`**, **Fallback gọi điện `tel:`** khi SĐT không có Zalo và lưu **`ReminderLog`**; toàn bộ dữ liệu kiểm thử bắt buộc là **`[Sanitized Mock Data]`**. | **Must Have** | `REG-02`, `REG-INT-02`, `ASM-02` |
| **`NFR-14`** | **Integration** | Toàn bộ tầng Backend REST API và cặp **`Mock Core Banking Adapter API`** & **`Mock LOS Adapter API`** tuân thủ đặc tả **OpenAPI 3.0**, hiển thị **`Last Synced At`**, dùng chung **100%** giữa Phase 1 Mobile App và **Phase 2 Web Portal**, tách biệt lớp Adapter để thay thế nguồn lõi mà không sửa giao diện. | **Must Have** | `REG-04`, `REG-08`, `REG-INT-05`, `SC-02` |
| **`NFR-15`** | **Integration** | Tích hợp ổn định các tiện ích hệ điều hành miễn phí trên iOS & Android (`speech_to_text` ≤ 60 giây, `tel:` URI + `AppLifecycleState.resumed`, `zalo.me/{sdt}` kèm Share Sheet dự phòng, FCM HTTP v1); tuyệt đối **không xin quyền đọc Call Log hệ thống hay ghi âm nền** để đảm bảo qua kiểm duyệt Store (`RSK-05`). | **Must Have** | `REG-02`, `REG-INT-02`, `REG-INT-05` |
| **`NFR-16`** | **Maintainability** | Tổ chức mã nguồn Flutter theo kiến trúc phân lớp tách bạch theo Module (Feature-first), quản lý tập trung token thiết kế từ `ivb-cobalt-glass-tokens.json` và tài liệu hóa đặc tả API để 1 BA/Builder bảo trì thuận lợi trên **ngân sách 0đ**. | **Should Have** | `SC-01`, `SC-02` |

### 4.2 Ma trận Kiểm soát Độ phủ 13/13 Quy định Active (`REG-01`–`REG-08` & `REG-INT-01`–`REG-INT-05`)

| Mã REG | Ánh xạ Nhu cầu Nghiệp vụ (`BN`) | Ánh xạ Nhu cầu Bên liên quan (`SN`) | Ánh xạ Nhu cầu Phi chức năng (`NFR`) | Độ phủ |
| :-: | :--- | :--- | :--- | :---: |
| **`REG-01`** | `BN-01`, `BN-03`, `BN-04`, `BN-09`, `BN-10`, `BN-14` | `SN-06`, `SN-09`, `SN-10`, `SN-15` | `NFR-03`, `NFR-05`, `NFR-11`, `NFR-12` | **100%** |
| **`REG-02`** | `BN-01`, `BN-07`, `BN-09`, `BN-12`, `BN-13` | `SN-01`, `SN-09`, `SN-10`, `SN-11`, `SN-15` | `NFR-04`, `NFR-11`, `NFR-13`, `NFR-15` | **100%** |
| **`REG-03`** | `BN-02`, `BN-03`, `BN-09` | `SN-09`, `SN-10` | `NFR-05`, `NFR-11` | **100%** |
| **`REG-04`** | `BN-09`, `BN-11`, `BN-12` | `SN-09`, `SN-12`, `SN-13` | `NFR-03`, `NFR-04`, `NFR-11`, `NFR-14` | **100%** |
| **`REG-05`** | `BN-08` | `SN-05`, `SN-11` | `NFR-12` | **100%** |
| **`REG-06`** | `BN-08` | `SN-05`, `SN-10` | `NFR-12` | **100%** |
| **`REG-07`** | `BN-05`, `BN-06`, `BN-10` | `SN-04`, `SN-07` | `NFR-12` | **100%** |
| **`REG-08`** | `BN-04`, `BN-05` | `SN-03`, `SN-11`, `SN-12` | `NFR-12`, `NFR-14` | **100%** |
| **`REG-INT-01`** | `BN-05`, `BN-06`, `BN-08`, `BN-10`, `BN-13` | `SN-04`, `SN-05`, `SN-07`, `SN-15` | `NFR-02`, `NFR-06`, `NFR-12` | **100%** |
| **`REG-INT-02`** | `BN-07`, `BN-13` | `SN-04`, `SN-10`, `SN-15` | `NFR-13`, `NFR-15` | **100%** |
| **`REG-INT-03`** | `BN-02`, `BN-09`, `BN-10` | `SN-06`, `SN-07`, `SN-09`, `SN-10` | `NFR-03`, `NFR-05` | **100%** |
| **`REG-INT-04`** | `BN-08` | `SN-05`, `SN-11` | `NFR-12` | **100%** |
| **`REG-INT-05`** | `BN-01`, `BN-02`, `BN-03`, `BN-04`, `BN-05`, `BN-11`, `BN-12`, `BN-14` | `SN-01`, `SN-02`, `SN-03`, `SN-11`, `SN-12`, `SN-15` | `NFR-01`, `NFR-04`, `NFR-10`, `NFR-11`, `NFR-14`, `NFR-15` | **100%** |

## 5. Sơ đồ Phân cấp Yêu cầu (Requirements Hierarchy — Mermaid)

Sơ đồ dưới đây thể hiện luồng truy vết một chiều từ **Mục tiêu & KPI (`OBJ` / `SC`)** → **Nhu cầu Nghiệp vụ (`BN-01..14`)** → **Nhu cầu Bên liên quan (`SN-01..15`)** → **Nhu cầu Người dùng (`UN-01..20`) & Yêu cầu Phi chức năng (`NFR-01..16`)**, áp dụng bảng màu **IVB Cobalt Liquid Glass** và chuẩn hiển thị **Rule 10**:

```mermaid
%%{init: {
  'theme': 'base',
  'flowchart': {
    'htmlLabels': true,
    'curve': 'basis',
    'nodeSpacing': 22,
    'rankSpacing': 34,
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
  subgraph L1["1. Mục tiêu & KPI"]
    O1["OBJ-01,02 / SC-03,06<br/>Hành trình 3 GĐ<br/>Lead < 30s & Quick Tags"]
    O2["OBJ-03,04 / SC-04,05<br/>Nhắc T-3, Mobile Calendar<br/>TSĐB ô tô & Tiết kiệm"]
    O3["SC-01,02,07 / 0đ<br/>5-field 1-Tap Unmask<br/>Chặn Export RM & 13 REG"]
  end

  subgraph L2["2. Nhu cầu Nghiệp vụ"]
    B1["BN-01..05<br/>Lead, DupCheck, PTP,<br/>Converted, Core & LOS"]
    B2["BN-06..08,10,13,14<br/>Mobile Calendar, Zalo,<br/>TSĐB, Tiết kiệm & Thẻ"]
    B3["BN-09,11,12<br/>Bảo mật 5-field, API 0đ<br/>& Khóa phạm vi P2"]
  end

  subgraph L3["3. Các Bên liên quan"]
    S1["SN-01..03,06,15<br/>RM: 3 GĐ, Đa SP<br/>& 1-Tap Unmask"]
    S2["SN-04,05,07,08<br/>RM & Team Lead:<br/>T-3, Stale Lead, TSĐB"]
    S3["SN-09..14<br/>Tuân thủ & IT:<br/>RLS, Privacy Blur, Mock"]
  end

  subgraph L4["4. Người dùng & NFR"]
    U1["UN-01..08,12<br/>Lead, Voice, PTP,<br/>Pin Note & App Lock"]
    U2["UN-09..11,13..15,19,20<br/>Zalo, Ô tô, Tiết kiệm,<br/>Thẻ & Team Lead"]
    U3["UN-16..18<br/>Mock API, Audit<br/>& Vận hành 0đ"]
    N1["NFR-01..05,09,10<br/>Hiệu năng, RLS, RAM Draft,<br/>5-field Unmask & Glass UI"]
    N2["NFR-06..08,11..16<br/>13/13 REG, Freshness,<br/>OpenAPI & Hạ tầng 0đ"]
  end

  O1 --> B1
  O2 --> B2
  O3 --> B3
  B1 --> S1
  B2 --> S2
  B3 --> S3
  S1 --> U1
  S2 --> U2
  S3 --> U3
  S1 --> N1
  S3 --> N1
  S3 --> N2

  style L1 fill:#f0f7ff,stroke:#93c5fd,stroke-width:1.5px,color:#073a5f
  style L2 fill:#eef7ff,stroke:#0e70b8,stroke-width:1.5px,color:#073a5f
  style L3 fill:#f8fafc,stroke:#94a3b8,stroke-width:1.5px,color:#073a5f
  style L4 fill:#fefce8,stroke:#facc15,stroke-width:1.5px,color:#713f12
  style O1 fill:#ecfdf5,stroke:#047857,stroke-width:1.5px,color:#064e3b
  style O2 fill:#ecfdf5,stroke:#047857,stroke-width:1.5px,color:#064e3b
  style O3 fill:#ecfdf5,stroke:#047857,stroke-width:1.5px,color:#064e3b
  style B1 fill:#ffffff,stroke:#0e70b8,stroke-width:1.5px,color:#0f172a
  style B2 fill:#ffffff,stroke:#0e70b8,stroke-width:1.5px,color:#0f172a
  style B3 fill:#ffffff,stroke:#0e70b8,stroke-width:1.5px,color:#0f172a
  style S1 fill:#dbeeff,stroke:#38bdf8,stroke-width:1.5px,color:#0f172a
  style S2 fill:#dbeeff,stroke:#38bdf8,stroke-width:1.5px,color:#0f172a
  style S3 fill:#fef9c3,stroke:#b45309,stroke-width:1.5px,color:#78350f
  style U1 fill:#ffffff,stroke:#0e70b8,stroke-width:1.5px,color:#0f172a
  style U2 fill:#ffffff,stroke:#0e70b8,stroke-width:1.5px,color:#0f172a
  style U3 fill:#ffffff,stroke:#64748b,stroke-width:1.5px,color:#0f172a
  style N1 fill:#fff1f2,stroke:#e11d48,stroke-width:1.5px,color:#881337
  style N2 fill:#fef9c3,stroke:#b45309,stroke-width:1.5px,color:#78350f
```

## 6. Bảng Tổng hợp Ưu tiên MoSCoW (MoSCoW Prioritization Summary)

Toàn bộ **65 mục nhu cầu** (`14 BN` + `15 SN` + `20 UN` + `16 NFR`) được phân bổ ưu tiên khớp chặt với lộ trình triển khai **Phase 1A (Tuần 1–2)** → **Phase 1B (Tuần 3–6, có phân tầng `Should Have` bảo vệ tiến độ `RSK-05`)** → **Phase 2 Web Portal**:

| Mức Ưu tiên (MoSCoW) | Nhu cầu Nghiệp vụ (`BN` — 14) | Nhu cầu Bên liên quan (`SN` — 15) | Nhu cầu Người dùng (`UN` — 20) | Yêu cầu Phi chức năng (`NFR` — 16) | Tổng số |
| :--- | :--- | :--- | :--- | :--- | :-: |
| **Must Have — Phase 1A** *(Tuần 1–2: Nền tảng, Bảo mật & GĐ1 `Lead`)* | `BN-01`, `BN-02`, `BN-09` *(nền tảng)* | `SN-01`, `SN-02`, `SN-06`, `SN-09` | `UN-01`, `UN-02`, `UN-03`, `UN-04`, `UN-12` | `NFR-01`, `NFR-03`, `NFR-04`, `NFR-05`, `NFR-09`, `NFR-10`, `NFR-11`, `NFR-15` | **20** |
| **Must Have — Phase 1B** *(Tuần 3–6: GĐ2/GĐ3, `T-3`, Mobile Calendar, TSĐB & `Team Lead`)* | `BN-03`, `BN-04`, `BN-05`, `BN-06`, `BN-07`, `BN-08`, `BN-10` | `SN-03`, `SN-04`, `SN-05`, `SN-07`, `SN-10`, `SN-11`, `SN-12` | `UN-05`, `UN-06`, `UN-07`, `UN-08`, `UN-09`, `UN-10`, `UN-11`, `UN-13`, `UN-14`, `UN-16` | `NFR-02`, `NFR-12`, `NFR-13`, `NFR-14` | **28** |
| **Should Have** *(Cuối Phase 1B / Phase 1.5 — gồm `01d` Đa sản phẩm)* | `BN-11`, `BN-13`, `BN-14` | `SN-13`, `SN-15` | `UN-17`, `UN-19`, `UN-20` | `NFR-06`, `NFR-08`, `NFR-16` | **11** |
| **Could Have** *(Tối ưu bổ sung nếu dư quỹ thời gian)* | — | `SN-14` | `UN-18` | `NFR-07` | **3** |
| **Won't Have** *(Phase 2 Web Portal & Out-of-Scope Phase 1)* | `BN-12` | `SN-08` | `UN-15` | — | **3** |
| **Tổng cộng** | **14 `BN`** *(10 Must / 3 Should / 1 Won't)* | **15 `SN`** *(11 Must / 2 Should / 1 Could / 1 Won't)* | **20 `UN`** *(15 Must / 3 Should / 1 Could / 1 Won't)* | **16 `NFR`** *(12 Must / 3 Should / 1 Could)* | **65** |

## 7. Giả định & Câu hỏi mở (Assumptions & Open Questions)

### 7.1 Giả định Kế thừa & Cập nhật Trạng thái (`ASM-01`–`ASM-05`)

| Mã | Giả định Ràng buộc (Kế thừa từ `03` & `04`) | Chủ sở hữu (Owner) | Trạng thái | Mốc kiểm chứng |
| :-: | :--- | :--- | :---: | :--- |
| **`ASM-01`** | `RM` và `Team Lead` sử dụng điện thoại iOS/Android có kết nối Internet ổn định (4G/5G/Wi-Fi) phục vụ **`Online-first`** và đã cài đặt ứng dụng Zalo cá nhân. | Chủ dự án (BA / Builder) | **Đang hiệu lực** | Kiểm thử thực tế Phase 1A |
| **`ASM-02`** | Dữ liệu từ **`Mock Core Banking Adapter API`**, **`Mock LOS Adapter API`** và tệp Import Excel đều là dữ liệu mẫu ẩn danh (**`[Sanitized Mock Data]`**), phản ánh đúng cấu trúc nghiệp vụ Khối KHCN IVB nhưng không chứa PII khách hàng thật. | Chủ dự án (BA / Builder) | **Đang hiệu lực** | `09-functional-spec.md` & `10b` Prototype |
| **`ASM-03`** | 5 khung quy tắc nội bộ giả lập (`REG-INT-01`–`REG-INT-05`, **`01c` v1.4**) giữ nguyên giá trị hiệu lực như quy chế chuẩn trong toàn bộ dự án học tập. | Chủ dự án (BA) | **Đã khóa (`01c` v1.4)** | Duy trì tới DoR Gate 4 |
| **`ASM-04`** | Do Zalo cá nhân không cung cấp Webhook báo trạng thái gửi tin, tỷ lệ hoàn thành nhắc nợ trong **`ReminderLog`** dựa trên xác nhận 1 chạm của `RM` tại popup khi quay lại App (`Q-03: A`), kèm Fallback chuyển sang Gọi điện (`tel:`). | Chủ dự án (BA / Builder) | **Đã khóa (`Q-03: A`)** | Kiểm thử UX tại `10b` & Phase 1B |
| **`ASM-05`** | Quy mô dữ liệu mô phỏng nằm trong hạn mức **Supabase Free-tier (500 MB)** và **FCM HTTP v1**; tác vụ ping health-check lúc **`07:55 ICT`** ngăn CSDL tự tạm dừng (`RSK-02`). | Chủ dự án (Builder) | **Đang hiệu lực** | Thiết lập hạ tầng Phase 1A |

### 7.2 Câu hỏi mở & Quyết định Đã Chốt (`Q-04` Đã chốt / `Q-05` Không chặn)

| Mã | Câu hỏi mở cần xác nhận | Trạng thái / Phương án A (Khuyến nghị) | Phương án B | Phương án C | Owner & Mốc xử lý |
| :-: | :--- | :--- | :--- | :--- | :--- |
| **`Q-04`** | Phạm vi xuất dữ liệu của **`Team Lead`** trên **Mobile App Phase 1** (`SN-07`, `UN-13`)? | **`[ĐÃ CHỐT theo CR-02 / CHG-02]`** — **`RM` bị chặn Export (Excel/CSV)**; **`Team Lead` chỉ xem trực quan trên Mobile App Phase 1**, tính năng xuất báo cáo tổng hợp chuyển sang **Phase 2 Web Portal** (`Online-first`, `REG-02`). | — | — | Đã khóa ngày `2026-12-21` |
| **`Q-05`** | Chính sách lưu giữ **`AuditLog`** & **`ReminderLog`** trên hạ tầng **Supabase Free-tier (500 MB)** (`NFR-11`, `ASM-05`)? | **Lưu 12 tháng trực tuyến** trên DB học tập và đặc tả chuẩn lưu trữ **5 năm** ở mức thiết kế doanh nghiệp để cân bằng dung lượng 500 MB. | Tự động xóa log cũ hơn **90 ngày** bằng Cron định kỳ trên môi trường học tập. | Lưu không giới hạn và dọn thủ công khi dung lượng DB vượt **80%**. | Chủ dự án (BA / Builder) — Chốt trước **`09-functional-spec.md`** |

---
*Tạo bởi `ba-needs-analysis` (v1.1.0) trong `ba-pipeline` v2.9 ngày 2026-12-21 — Đồng bộ toàn diện `01-intake.md` v2.7, `01c-glossary.md` v1.4 (30 thuật ngữ / 90 từ cấm), `01c-regulations.md` v1.4 (13/13 Active `[Verified]`), `01d` v1.0, `01e` v1.1, `01f` v1.2 và chốt `CHG-06` **5 trường nhạy cảm + `1-Tap Unmask`**.*
