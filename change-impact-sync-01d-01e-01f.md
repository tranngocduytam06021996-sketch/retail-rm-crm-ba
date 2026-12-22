---
project: Retail RM CRM
slug: retail-rm-crm
artifact: change-impact-sync-01d-01e-01f.md
date: 2026-12-21
version: 1.0
status: superseded
superseded_by: ../reviews/change-impact-sync-01c-to-05-v2.md
doc_language: vi
mode: What-If & Pre-Sync Impact Analysis
change_sources:
  - 01e-repo-benchmark.md (v1.1, approved — CR-01..CR-07 -> 01-intake.md v2.5)
  - 01d-actor-roleplay-discovery.md (v1.0, approved — Strategy A: 3 Must Have + 3 Should Have)
  - 01f-market-product-benchmark.md (v1.0, draft — 5 Adopt + 1 Differentiate + SSOT Conflict)
---

# Đánh giá Tác động Dây chuyền (Change Impact Analysis): Đồng bộ `01d` + `01e` + `01f` lên `01c`–`05`

> **Lưu ý:** Bản nháp `v1.0` này đã được thay thế (`superseded`) bởi báo cáo mới nhất [change-impact-sync-01c-to-05-v2.md](../reviews/change-impact-sync-01c-to-05-v2.md) (đã thực thi đồng bộ ngày `2026-12-21`).

- **Dự án:** **Retail RM CRM** (`retail-rm-crm`) | **Domain:** Ngân hàng Bán lẻ (Retail Banking — mô phỏng IVB)
- **Ngữ cảnh quét:** Bộ tài liệu lõi `01c`–`05` được lập ngày `2026-12-20` dựa trên `01-intake.md` v2.4. Ngày `2026-12-21`, dự án phát sinh **3 nguồn cập nhật mới** (`01e` đã duyệt vào `01-intake.md` v2.5, `01d` đã duyệt Strategy A, và `01f` đang `[DRAFT]` chờ Gate 01f).
- **Chế độ thực thi:** **What-If & Pre-Sync Analysis** — chưa chỉnh sửa bất kỳ file nào trên local hay Google Drive cho tới khi BA phê duyệt Lộ trình Đồng bộ tại Mục 5.
- **Lợi thế thời điểm:** Dự án mới dừng ở **`05-needs-analysis.md` (`[PENDING — Gate 05]`)**, chưa khởi tạo `06`–`13`, Product Backlog `.xlsx` và thư mục `10b-modules/`, nên chi phí đồng bộ hiện ở mức **thấp nhất toàn vòng đời**.

## 1. Tóm tắt Thay đổi (Change Delta — CHG-xx)

Toàn bộ chênh lệch giữa 3 nguồn ngày `2026-12-21` so với nền tài liệu `01c`–`05` ngày `2026-12-20` được tách thành **14 hạng mục thay đổi nguyên tử (`CHG-01` đến `CHG-14`)**:

| Mã CHG | Nguồn gốc | Phân loại | Mô tả thay đổi nguyên tử | Trạng thái nguồn |
| :-: | :--- | :---: | :--- | :---: |
| **`CHG-01`** | `01e` (`CR-01`) / `01-intake` v2.5 | `Chỉnh sửa (Modify)` | Chuẩn hóa quy tắc chuyển đổi **Khách hàng tiềm năng (`Lead`) → `KHCN` có `CIF`** không xóa bản ghi cũ (`Converted` status, liên kết 1-1 với `CIF`, thừa kế 100% **Ghi chú giọng nói** và **Lịch sử cuộc gọi**). | Đã duyệt (`01e`) |
| **`CHG-02`** | `01e` (`CR-02`) / `01-intake` v2.5 | `Đổi ràng buộc/pháp lý (Constraint/REG)` | Bổ sung ràng buộc **chặn quyền Export dữ liệu (Excel/CSV)** đối với vai trò **Chuyên viên QHKH cá nhân (`RM`)**; chỉ **Quản lý nhóm QHKH (`Team Lead`)** / Admin xuất báo cáo tổng hợp ở Phase 2 Web. | Đã duyệt (`01e`) |
| **`CHG-03`** | `01e` (`CR-03`) / `01-intake` v2.5 | `Thêm mới (Add)` | Bổ sung chức năng **Ghim ghi chú quan trọng (`Pin Note`, tối đa 1–2 ghi chú/KH)** và **Đánh dấu sao KH ưu tiên (`Starred`)** để lọc nhanh trên Mobile. | Đã duyệt (`01e`) |
| **`CHG-04`** | `01e` (`CR-04`) / `01-intake` v2.5 | `Thêm mới (Add)` | Bổ sung **nhãn thời gian tồn đọng (`Stage Aging`)** hiển thị số ngày hồ sơ nằm ở trạng thái hiện tại trên thẻ KH và báo cáo **Team Lead**. | Đã duyệt (`01e`) |
| **`CHG-05`** | `01e` (`CR-05`) / `01-intake` v2.5 | `Chỉnh sửa (Modify)` | Bổ sung **Lịch công việc chuẩn Mobile (`Mobile-first Calendar`)** (thanh tuần/tháng vuốt ngang có chấm màu, tách rõ từng nhóm việc theo ngày: Nhắc nợ `T-3`, Hạn TSĐB `T-30`/`T-7`, Lịch hẹn gọi lại) kết hợp Scheduled Job hàng ngày. | Đã duyệt (`01e`) |
| **`CHG-06`** | `01e` (`CR-06`) vs `01c` (`REG-INT-03`) & `01f` Mục 2.1 | `Đổi ràng buộc/pháp lý (Constraint/REG)` | **Xung đột phạm vi Masking & Audit Log Unmask:** `01-intake.md` v2.5 (`CR-06`) ghi che mặc định **5 trường** (`SĐT`, `CIF`, `Mức lương`, `Dư nợ`, `Số tiền kỳ trả nợ`), mâu thuẫn với **`REG-INT-03`** (không mask SĐT, ẩn `CIF`/SĐT ở danh sách, chỉ che mặc định **Mức lương/Thu nhập & Dư nợ**). **`[Rủi ro vỡ ràng buộc]`** | Cần BA chốt |
| **`CHG-07`** | `01e` (`CR-07`) / `01-intake` v2.5 | `Đổi ràng buộc/pháp lý (Constraint/REG)` | Khóa tường minh danh mục **Defer sang Phase 2** (Kanban Web cho Team Lead, đính kèm ảnh chứng từ vào Note, Workflow Builder động) vào Out-of-Scope Phase 1. | Đã duyệt (`01e`) |
| **`CHG-08`** | `01d` (Strategy A — Must Have #1) | `Thêm mới (Add)` | Bổ sung **Lịch hẹn gọi lại (`Next Follow-up Date`)** cho `Lead`/`KHCN` và **Cảnh báo `Stale Lead` (> 5 ngày chưa tương tác)** hiển thị trên Dashboard RM và Team Lead. | Đã duyệt (`01d`) |
| **`CHG-09`** | `01d` (Strategy A — Must Have #2) | `Chỉnh sửa (Modify)` | Nâng cấp Popup **Lịch sử cuộc gọi & Ghi chú sau gọi** với **Quick Tags 1 chạm** (`Không nghe máy`, `Hẹn gọi lại`, `Đã hứa nộp tiền`, `Đã gửi hồ sơ`) và trường **Ngày cam kết trả nợ (`Promise-to-Pay`)** theo dõi từ `T-3` đến `T-0`. | Đã duyệt (`01d`) |
| **`CHG-10`** | `01d` (Strategy A — Should Have #4) | `Thêm mới (Add)` | Bổ sung **Cảnh báo đáo hạn `Tiền gửi/Tiết kiệm` (`T-7 & T-3`)** đọc trường `maturity_date` từ **`Mock Core Banking Adapter API`** kèm **Mẫu tin nhắn Zalo cá nhân** mời tái tục chuẩn `REG-INT-02`. **`[Rủi ro vỡ ràng buộc]`** *(tăng tải tiến độ 4–6 tuần)* | Đã duyệt (`01d`) |
| **`CHG-11`** | `01d` (Strategy A — Should Have #5, #6) | `Thêm mới (Add)` | Bổ sung **Trạng thái kích hoạt `Thẻ tín dụng` & Cờ gợi ý bán chéo (`Cross-sell Tag`)** theo **Danh mục 4 nhóm sản phẩm** (từ Mock Core API) và **Thống kê trạng thái tác nghiệp (`Đã gửi nhắc / Chưa nhắc`)** trên Dashboard **Team Lead**. | Đã duyệt (`01d`) |
| **`CHG-12`** | `01f` (Adopt #1 — `TS-01`, `BR-prop-03`) | `Thêm mới (Add)` | Bổ sung **Kiểm tra trùng lặp SĐT khi tạo `Lead` (Pre-Save Duplicate Check)** tuân thủ **`RM Data Isolation`**: trùng trong `rm_id` gợi ý mở hồ sơ cũ; trùng `KHCN` thuộc RM khác chỉ báo trung lập không lộ tên KH/RM. | Chờ Gate `01f` |
| **`CHG-13`** | `01f` (Adopt #2, #4 — `TS-04`, `BR-prop-04/05/07`) | `Thêm mới (Add)` | Bổ sung nhãn **`Last Synced At`**, **Kiểm tra tươi dữ liệu trước khi nhắc nợ (`Pre-Send Freshness Check` + trạng thái chờ đối soát)**, **Kéo nhóm nợ cao nhất cấp KH (`Highest Debt Group Roll-up` — `REG-07`)**, và **Tự đóng cảnh báo khi khoản vay tất toán (`Closed / Settled`)**. | Chờ Gate `01f` |
| **`CHG-14`** | `01f` (Adopt #3, #5 & Diff #6 — `TS-05/06`, `BR-prop-01/02/06`) | `Chỉnh sửa (Modify)` | Bổ sung **Khôi phục nháp tạm trong RAM khi rớt mạng** (tự hủy khi hết Timeout 5 phút, giữ chuẩn **`Online-first`**), **Bảo toàn ngữ cảnh popup sau Re-Auth**, **Che màn hình App Switcher (`Privacy Blur`)**, và **Fallback chuyển sang Gọi điện (`tel:`)** khi SĐT không có Zalo. | Chờ Gate `01f` |

> **Ghi chú đối chiếu `01d` Must Have #3 (Cờ `Opt-out` tiếp thị theo `REG-02`):** Hạng mục này **đã được đưa vào** `01c-regulations.md` v1.3 và `05-needs-analysis.md` v1.0 (`BN-01`, `SN-01`, `SN-11`, `UN-01`, `NFR-11`), nên không phát sinh xung đột ở `01c`/`05`; chỉ cần đảm bảo đồng bộ tường minh vào `01-intake.md` v2.6.

## 2. Kiểm tra Rủi ro Vỡ Ràng buộc (Constraint & Compliance Check)

Đối chiếu toàn bộ **14 `CHG-xx`** với 4 trụ cột ràng buộc cốt lõi của dự án (**Ngân sách 0đ**, **Tiến độ 4–6 tuần / 1 cá nhân**, **Kiến trúc Phương án B — Flutter + Supabase Free-tier RLS + Mock Adapter API**, và **13/13 quy định `REG-xx`/`REG-INT-xx`**):

| Mã CHG | Trạng thái kiểm định | Chi tiết rủi ro vỡ ràng buộc | Khuyến nghị xử lý (Go / No-Go / Defer) |
| :-: | :-: | :--- | :--- |
| **`CHG-06`** | **`[Rủi ro vỡ ràng buộc]`** *(Nghiêm trọng — Xung đột SSOT)* | **`01-intake.md` v2.5 (`CR-06`)** yêu cầu che mặc định **5 trường** (`SĐT`, `CIF`, `Mức lương`, `Dư nợ`, `Số tiền kỳ trả nợ`), **mâu thuẫn trực tiếp** với **`01c-regulations.md` v1.3 (`REG-INT-03`)**, **`01c-glossary.md` v1.3** (quy định rõ không mask SĐT ở màn hình Chi tiết KH), `01d` (Câu hỏi 6 — RM cần thấy rõ SĐT trong Chi tiết KH), và `05-needs-analysis.md` (`BN-09`, `UN-12`, `NFR-05`). Nếu không chốt lại sẽ gây đứt gãy toàn bộ UI Spec, API Spec và Test Cases. | **Bắt buộc chốt trước khi đồng bộ:** Chọn **Phương án giữ `REG-INT-03`** (ẩn `CIF`/SĐT tại Dashboard & Danh sách; hiện đầy đủ không mask SĐT ở Chi tiết KH; áp dụng **Masking + Audit Log Unmask** cho **3 trường tài chính LOS**: `Mức lương/Thu nhập`, `Dư nợ`, và `Số tiền kỳ trả nợ`), sau đó sửa lại `01-intake.md` (`CR-06`) cho khớp `01c`. |
| **`CHG-10`** & tổ hợp **`CHG-05` + `CHG-08`..`CHG-14`** | **`[Rủi ro vỡ ràng buộc]`** *(Trung bình — Tiến độ 4–6 tuần)* | **Ngân sách 0đ và Kiến trúc Phương án B KHÔNG bị vỡ** (toàn bộ vẫn chạy trên Supabase Free-tier + Mock Core/LOS API + FCM). Tuy nhiên, việc cộng dồn **7 CR từ `01e` + 6 hạng mục từ `01d` + 5 cụm `Adopt` từ `01f`** (đặc biệt là **Mobile-first Calendar `CHG-05`** và **Đáo hạn Tiền gửi/Tiết kiệm `CHG-10`**) làm tăng khoảng **25–35% khối lượng phát triển Phase 1B**, chạm trần năng lực **4–6 tuần của 1 cá nhân (`RSK-05`)**. | **Go có phân tầng Phase 1A / 1B / 1C:** Giữ các mục bảo mật & lỗi vận hành trọng yếu (`CHG-01`, `02`, `06`, `08`, `09`, `12`, `13`, `14`) là **Must Have (Phase 1A/1B)**; giữ **`CHG-10` (Đáo hạn tiết kiệm)** và **`CHG-11` (Thẻ tín dụng & Cross-sell)** ở đúng mức **Should Have (cuối Phase 1B / Phase 1.5)** để không trễ mốc MVP lõi nếu thiếu quỹ thời gian. |
| **`CHG-01`..`05`, `07`..`09`, `11`..`14`** | **Đạt (Không vỡ ràng buộc)** | Tuân thủ 100% **ngân sách 0đ**, **Kiến trúc trực tuyến ưu tiên (`Online-first`)** (`CHG-14` chỉ giữ nháp trong RAM và tự hủy sau 5 phút Timeout), **không lưu file ghi âm** (`REG-02`), **không chạm Core/LOS sản xuất** (`Out-of-Scope`). | **Go** (riêng `CHG-12`–`CHG-14` đợi BA bấm duyệt `GATE 01f` rồi đồng bộ cùng 1 đợt để tránh sửa 2 lần). |

## 3. Ma trận Ảnh hưởng Tài liệu (Artifact Impact Matrix)

Quét **100% tài liệu đang active** trong thư mục dự án `retail-rm-crm` (không có file `[OLD-*]` nào trong thư mục):

| STT | Tài liệu Active (Phiên bản hiện tại) | Mức ảnh hưởng | Lý do tác động & Phạm vi bị lệch | Mã `CHG-xx` tác động |
| :-: | :--- | :---: | :--- | :--- |
| 1 | **`01-intake.md`** *(v2.5 `[APPROVED]` — kho `intake/` & Drive)* | **`Bắt buộc sửa`** *(High)* | Đã có `CR-01`–`CR-07`, nhưng **chưa đồng bộ Strategy A từ `01d`** (`CHG-08`..`11`), **chưa có 5 cụm `Adopt` từ `01f`** (`CHG-12`..`14`), và đang **xung đột `CR-06` vs `REG-INT-03`** (`CHG-06`). | `CHG-06`, `CHG-08`–`CHG-14` |
| 2 | **`documents/01c-domain-knowledge/01c-glossary.md`** *(v1.3 `[APPROVED]`)* | **`Bắt buộc sửa`** *(High)* | Thiếu thuật ngữ SSOT cho các khái niệm mới xuất hiện xuyên suốt hạ nguồn (`Lịch hẹn gọi lại`, `Cam kết trả nợ`, `Thời gian tồn đọng hồ sơ`, `Cảnh báo đáo hạn Tiền gửi/Tiết kiệm T-7 & T-3`, `Lịch công việc Mobile`); cần rà lại thuật ngữ **Ẩn dữ liệu theo màn hình & Che số liệu tài chính** theo kết quả chốt `CHG-06`. | `CHG-04`, `CHG-05`, `CHG-06`, `CHG-08`, `CHG-09`, `CHG-10` |
| 3 | **`documents/01c-domain-knowledge/01c-regulations.md`** *(v1.3 `[APPROVED]`)* | **`Bắt buộc sửa`** *(High)* | Cần cập nhật trực tiếp 4 quy tắc nội bộ giả lập: **`REG-INT-01`** (thêm mốc đáo hạn tiết kiệm `T-7 & T-3` và quy tắc tự đóng cảnh báo khi tất toán), **`REG-INT-02`** (mẫu tin mời tái tục tiết kiệm + `Pre-Send Freshness Check` + Fallback gọi điện), **`REG-INT-03`** (chốt `CHG-06`, bổ sung chặn Export RM `CHG-02` và `App Switcher Privacy Blur` `CHG-14`), **`REG-INT-05`** (chuyển đổi `Converted` không xóa `CHG-01` + Duplicate Check SĐT `CHG-12`). | `CHG-01`, `CHG-02`, `CHG-06`, `CHG-10`, `CHG-12`, `CHG-13`, `CHG-14` |
| 4 | **`documents/needs-analysis/05-needs-analysis.md`** *(v1.0 `[PENDING — Gate 05]`)* | **`Bắt buộc sửa`** *(High)* | Đang ở trạng thái Draft chờ duyệt Gate 05 và bám theo `01-intake.md` v2.4; **thiếu toàn bộ 14 `CHG-xx`** (chưa có `Pin Note`, `Starred`, `Stage Aging`, `Mobile-first Calendar`, chặn Export RM, `Next Follow-up`, `Stale Lead`, `Promise-to-Pay`, đáo hạn tiết kiệm, kích hoạt thẻ, Duplicate Check, `Last Synced At`, `Privacy Blur`). Cần cập nhật lên **v1.1** trước khi chốt Gate 05. | `CHG-01`–`CHG-14` |
| 5 | **`documents/problem-definition/03-problem-definition.md`** *(v1.1 `[APPROVED]`)* | **`Nên sửa nhẹ`** *(Medium)* | Bản chất vấn đề gốc không đổi, nhưng Mục 6 (`Problem Scope`) và Mục 7 (`SC-02`) đang ghi cứng *"8 nhóm tính năng trong `01-intake.md` v2.4"* và chưa phản ánh điểm đau bổ sung từ `01d` (quên Follow-up Lead, sót đáo hạn tiết kiệm, thiếu trạng thái kích hoạt thẻ). | `CHG-05`, `CHG-07`, `CHG-08`, `CHG-10`, `CHG-11` |
| 6 | **`documents/solution-proposal/04-solution-proposal.md`** *(v1.2 `[APPROVED]`)* | **`Nên sửa nhẹ`** *(Medium)* | Phương án B (`37/40`), công nghệ Flutter + Supabase RLS + Mock API và ngân sách 0đ **không đổi**; chỉ cần cập nhật phạm vi Phase 1B (thêm `Mobile-first Calendar`, Cron đáo hạn tiết kiệm) và nâng mức cảnh báo rủi ro tiến độ **`RSK-05`** khi gộp thêm `01d` + `01e` + `01f`. | `CHG-05`, `CHG-07`, `CHG-10`, `CHG-11` |
| 7 | **`approvals.md`** *(Active)* | **`Nên sửa nhẹ`** *(Medium)* | Chưa ghi nhận dòng milestone **`01f-market-product-benchmark.md`**; cần cập nhật lại bảng phiên bản sau khi đồng bộ `01-intake.md` v2.6, `01c` v1.4, `05` v1.1. | Toàn bộ `CHG-01`–`CHG-14` |
| 8 | **`documents/research/02-research-report.md`** *(v1.1 `[APPROVED]`)* | **`Giữ nguyên`** *(None / Low)* | Các quyết định công nghệ (`Q-01: A` Flutter, `Q-02: A` Supabase RLS + FCM + Cron 08:00, `Q-03: A` Popup xác nhận Zalo) hoàn toàn đáp ứng cả 14 `CHG-xx` trên ngân sách 0đ; không cần sửa. | — |
| 9 | **Bộ Design System & Prototype mẫu** (`ivb-cobalt-design-system-readme.md`, `ivb-cobalt-glass-tokens.*`, `ivb-cobalt-diagram-theme.md`, `ivb-crm-glass-v2.html`, `ivb-crm-lean-v1.html`) | **`Giữ nguyên`** *(None / Low)* *(Lưu ý cho `10-ui-spec`)* | Hệ thống màu **IVB Cobalt Liquid Glass (Light-only)** và bộ token gốc giữ nguyên 100%. Chỉ ghi chú kế thừa các component mới (`Mobile-first Calendar`, badge `Stage Aging`, `Pin Note`/`Starred`, `Quick Tags`, `Last Synced At`) khi bắt đầu lập `10-ui-spec.md` và `10b-modules/*.html`. | `CHG-03`, `CHG-04`, `CHG-05`, `CHG-09`, `CHG-13` |
| 10 | **Hạ nguồn chưa khởi tạo** (`06-deep-analysis` → `13-dev-handoff-manifest`, `08-Product Backlog.xlsx`, `10b-modules/`) | **`Giữ nguyên`** *(Chưa tồn tại)* | Chưa phát sinh file nên **0 chi phí sửa ngược**; sẽ thừa hưởng trực tiếp bản SSOT `01c` v1.4 và `05-needs-analysis.md` v1.1 ngay khi khởi tạo. | — |

## 4. Bản đồ Tác động Mã ID (ID Ripple Map)

Liệt kê chính xác theo từng lớp mã ID cần **Thêm / Sửa / Giữ nguyên** (không xóa cứng mã đã phê duyệt):

### 4.1. Lớp SSOT (`01c-glossary.md` & `01c-regulations.md`)
- **`01c-glossary.md` (v1.3 → v1.4):**
  - **Thêm 5 thuật ngữ mới (`Term 26–30`):** `Lịch hẹn gọi lại (Next Follow-up Date)`, `Cam kết trả nợ (Promise-to-Pay)`, `Thời gian tồn đọng hồ sơ (Stage Aging)`, `Cảnh báo đáo hạn Tiền gửi/Tiết kiệm (T-7 & T-3)`, và `Lịch công việc chuẩn Mobile (Mobile-first Calendar)`.
  - **Sửa 1 thuật ngữ (`Term 20`):** Làm rõ danh sách trường che mặc định trong **Ẩn dữ liệu theo màn hình & Che số liệu tài chính** sau khi BA chốt `CHG-06` (đề xuất thêm `Số tiền kỳ trả nợ` cạnh `Mức lương/Thu nhập` & `Dư nợ`, vẫn **không mask SĐT**).
- **`01c-regulations.md` (v1.3 → v1.4):**
  - **Sửa `REG-INT-01`:** Bổ sung mốc quét **đáo hạn `Tiền gửi/Tiết kiệm` (`T-7 & T-3`)** (`CHG-10`) và quy tắc tự đóng cảnh báo khi khoản vay `Closed / Settled` (`CHG-13`).
  - **Sửa `REG-INT-02`:** Bổ sung mẫu tin Zalo mời tái tục tiết kiệm (`CHG-10`), `Pre-Send Freshness Check` (`CHG-13`), và tùy chọn Fallback gọi điện khi không có Zalo (`CHG-14`).
  - **Sửa `REG-INT-03`:** Khóa dứt điểm phạm vi Masking (`CHG-06`), bổ sung **chặn Export dữ liệu đối với vai trò `RM`** (`CHG-02`), **App Switcher Privacy Blur** và **Context-Preserving Re-Auth** (`CHG-14`).
  - **Sửa `REG-INT-05`:** Bổ sung trạng thái `Converted` không xóa bản ghi Lead (`CHG-01`), **Pre-Save Duplicate Check theo SĐT** (`CHG-12`), và **Volatile Draft Recovery trong RAM** tự hủy khi hết Timeout 5 phút (`CHG-14`).
  - **Giữ nguyên:** `REG-01`–`REG-08` và `REG-INT-04` (chỉ bổ sung ghi chú nhấn mạnh nguyên tắc `Highest Debt Group Roll-up` tại `REG-07`).

### 4.2. Lớp Upstream (`03-problem-definition.md`, `04-solution-proposal.md`, `05-needs-analysis.md`)
- **`03-problem-definition.md` (v1.1 → v1.2, sửa nhẹ):**
  - **Sửa `PP-01`:** Bổ sung khía cạnh rơi rụng `Lead` do thiếu lịch hẹn gọi lại (`CHG-08`).
  - **Sửa `PP-04`:** Bổ sung khía cạnh bỏ sót đáo hạn sổ tiết kiệm `T-7/T-3` và thẻ tín dụng chưa kích hoạt (`CHG-10`, `CHG-11`).
  - **Sửa `SC-02`:** Cập nhật phạm vi từ *"8 nhóm tính năng"* thành *"Phạm vi `01-intake.md` v2.6 (Strategy A + `CR-01`..`CR-07` + `01f` Adopt)"*.
- **`04-solution-proposal.md` (v1.2 → v1.3, sửa nhẹ):**
  - **Sửa `RSK-05`:** Cập nhật mức đánh giá rủi ro tiến độ 4–6 tuần khi tích hợp thêm `Mobile-first Calendar` (`CHG-05`) và cụm `Should Have` (`CHG-10`, `CHG-11`), gắn biện pháp giảm thiểu phân tầng Phase 1B/1.5.
  - **Sửa bảng Phasing (Phase 1B):** Bổ sung `Mobile-first Calendar` và Cron đáo hạn tiết kiệm vào lộ trình Phase 1B.
- **`05-needs-analysis.md` (v1.0 → v1.1, bắt buộc sửa trước Gate 05):**
  - **Sửa `BN-01`..`BN-12`:** Cập nhật `BN-01` (thêm Duplicate Check `CHG-12`, `Next Follow-up` `CHG-08`), `BN-02` (thêm Quick Tags & `Promise-to-Pay` `CHG-09`), `BN-03` (thêm `Converted` không xóa `CHG-01`, `Pin Note`/`Starred` `CHG-03`, `Stage Aging` `CHG-04`), `BN-05` (thêm `Last Synced At`, `Highest Debt Group Roll-up`, tự đóng khi tất toán `CHG-13`), `BN-06` & `BN-07` (thêm `Mobile-first Calendar` `CHG-05`, `Freshness Check` `CHG-13`, Fallback gọi điện `CHG-14`), `BN-09` (thêm chặn Export RM `CHG-02`, chốt `CHG-06`, `Privacy Blur` & `Context-Preserving Re-Auth` `CHG-14`), `BN-10` (thêm `Stale Lead` `CHG-08`, `Stage Aging` `CHG-04`, tỷ lệ Đã nhắc/Chưa nhắc `CHG-11`), `BN-12` (khóa Defer `CR-07`).
  - **Thêm `BN-13` (Should Have):** Cảnh báo đáo hạn **Tiền gửi/Tiết kiệm (`T-7 & T-3`)** + Mẫu tin Zalo mời tái tục (`CHG-10`).
  - **Thêm `BN-14` (Should Have):** Theo dõi trạng thái kích hoạt **Thẻ tín dụng** & Cờ gợi ý bán chéo 4 nhóm sản phẩm (`CHG-11`).
  - **Thêm `SN-15` (Should Have — `RM`):** Nhu cầu giữ chân dòng tiền huy động & nhận diện cơ hội bán chéo/thẻ chưa kích hoạt (`BN-13`, `BN-14`).
  - **Sửa `SN-01`..`SN-10` & `UN-01`..`UN-14`:** Bổ sung chi tiết `CHG-01`..`CHG-14` vào các câu nhu cầu tương ứng và **thêm `UN-19`, `UN-20` (Should Have)** cho đáo hạn tiết kiệm & kích hoạt thẻ/bán chéo.
  - **Sửa `NFR-03`, `NFR-04`, `NFR-05`, `NFR-10`, `NFR-11`, `NFR-12`:** Bổ sung chặn Export RM ở tầng RLS/API (`CHG-02`), Volatile Draft Recovery trong RAM (`CHG-14`), App Switcher Privacy Blur (`CHG-14`), Context-Preserving Re-Auth (`CHG-14`), Duplicate Check cách ly RM (`CHG-12`), và cập nhật bảng tổng hợp MoSCoW (từ **60 mục** lên **~65 mục**) + Sơ đồ Mermaid Mục 5.
  - **Chốt luôn câu hỏi mở `Q-04` trong `05-needs-analysis.md`:** Khớp hoàn toàn với **`CHG-02` (`CR-02`)** (RM bị chặn Export; Team Lead chỉ xem trực quan trên Mobile Phase 1, xuất báo cáo ở Phase 2 Web).

### 4.3. Lớp Hub & Downstream (`06`–`13`, Backlog `.xlsx`, `10b-modules/*.html`)
- **Chưa phát sinh mã ID (`BR-xxx`, `EPIC_n.USm`, `UC-xxx`, `SCR-xxx`, `ERR-xxx`):** Toàn bộ sẽ được sinh sạch ngay từ đầu dựa trên `01c` v1.4 và `05-needs-analysis.md` v1.1, không bị đứt truy vết hay phải đánh dấu `deprecated`.

## 5. Lộ trình Đồng bộ Ngắn nhất (Sync Execution Plan)

Thực hiện **đúng thứ tự từ gốc đến ngọn** để chỉ sửa 1 lần duy nhất và không tạo mâu thuẫn vòng lặp:

| Bước | Tên file | Mục cần sửa đúng chỗ (không viết lại cả file) | Ước lượng công sức |
| :-: | :--- | :--- | :-: |
| **0** | **Quyết định BA (Trước khi sửa file)** | **(1) Duyệt `GATE 01f`** (chốt 5 cụm `Adopt` `CHG-12`–`CHG-14`); **(2) Chốt `CHG-06`** (đề xuất giữ `REG-INT-03`: không mask SĐT, chỉ che mặc định 3 trường tài chính LOS `Lương`, `Dư nợ`, `Số tiền kỳ trả nợ` kèm Audit Log); **(3) Xác nhận giữ `CHG-10` & `CHG-11`** ở mức **Should Have (cuối Phase 1B)**. | `Nhỏ` *(2 phút)* |
| **1** | **`01-intake.md`** *(v2.5 → v2.6)* | Sửa `CR-06` (Mục 6 & `D-09`) theo quyết định `CHG-06`; bổ sung 6 mục Strategy A (`01d`) vào Mục 5 & cờ `Opt-out`; bổ sung 5 cụm `Adopt` (`01f`) vào Mục 5/6. | `Nhỏ` |
| **2** | **`01c-glossary.md`** *(v1.3 → v1.4)* | Thêm 5 thuật ngữ mới (`Term 26–30`) và chuẩn hóa định nghĩa `Term 20` (**Ẩn dữ liệu theo màn hình & Che số liệu tài chính**). | `Nhỏ` |
| **3** | **`01c-regulations.md`** *(v1.3 → v1.4)* | Cập nhật đúng 4 dòng **`REG-INT-01`**, **`REG-INT-02`**, **`REG-INT-03`**, **`REG-INT-05`** và ghi chú `REG-07` theo Bản đồ Mục 4.1. | `Nhỏ` |
| **4** | **`05-needs-analysis.md`** *(v1.0 → v1.1)* | Cập nhật `BN-01..12`, thêm `BN-13..14`, `SN-15`, `UN-19..20`, cập nhật `NFR-03/04/05/10/11/12`, chốt `Q-04` theo `CR-02`, cập nhật bảng MoSCoW & sơ đồ Mermaid, chạy `ba-self-verify` rồi duyệt **Gate 05**. | `Vừa` |
| **5** | **`03-problem-definition.md`** *(v1.1 → v1.2)* & **`04-solution-proposal.md`** *(v1.2 → v1.3)* | Chỉ vá nhẹ Mục 1.2 (`PP-01`, `PP-04`), Mục 6–7 (`SC-02`) của `03` và bảng `RSK-05` + Phasing Phase 1B của `04` (giữ nguyên toàn bộ phân tích & điểm số Phương án B). | `Nhỏ` |
| **6** | **`approvals.md`** | Ghi nhận kết quả `GATE 01f` và cập nhật phiên bản mới (`01-intake` v2.6, `01c` v1.4, `03` v1.2, `04` v1.3, `05` v1.1) trước khi chuyển sang **`06-deep-analysis.md`**. | `Nhỏ` |

> **Khuyến nghị chốt hạ cho BA:** Chạy **Bước 0** ngay bây giờ để khóa 3 quyết định (`GATE 01f`, `CHG-06`, và phân tầng `Should Have` cho `CHG-10`/`CHG-11`), sau đó thực thi **Bước 1 → Bước 6** trong một lượt đồng bộ gọn nhẹ trước khi mở `06-deep-analysis.md` và `07-brd.md`.
