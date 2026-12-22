---
project: Retail RM CRM
slug: retail-rm-crm
milestone: 01e-repo-benchmark
date: 2026-12-21
version: 1.1
status: approved
approved_date: 2026-12-21
intake_ref: 01-intake.md (v2.5)
repos_benchmarked:
  - https://github.com/espocrm/espocrm
  - https://github.com/twentyhq/twenty
---

# Báo cáo Nghiên cứu & Đối chiếu Mã nguồn Mở (Repo Benchmark): Retail RM CRM

## 1. Tổng quan & Đối tượng Repo Nghiên cứu

Báo cáo này đối chiếu **2 repository CRM mã nguồn mở** với phạm vi đã chốt trong **`01-intake.md` v2.4** của dự án **Retail RM CRM** (*Mobile App Cross-platform Phase 1 cho RM/Sales KHCN & Team Lead mô phỏng IVB, quản lý 3 giai đoạn Lead + Voice Note → CIF/Core Banking → Khoản vay/LOS & nhắc nợ T-3/Zalo, lộ trình 4–6 tuần, ngân sách 0đ*).

| Tiêu chí | Repo 1: **EspoCRM** | Repo 2: **Twenty CRM** |
| :--- | :--- | :--- |
| **Đường dẫn (GitHub)** | [github.com/espocrm/espocrm](https://github.com/espocrm/espocrm) | [github.com/twentyhq/twenty](https://github.com/twentyhq/twenty) |
| **Tài liệu chính thức** | [docs.espocrm.com](https://docs.espocrm.com/) | [docs.twenty.com](https://docs.twenty.com/) |
| **Mức độ phổ biến** | ~3.7k stars \| ~1.1k forks | ~60k stars \| ~9.8k forks |
| **Kiến trúc kỹ thuật** | PHP + Single-Page App (SPA) + REST API | Node.js / NestJS / TypeScript / React / PostgreSQL + REST & GraphQL API |
| **Giấy phép (License)** | **GNU AGPL-3.0** | **GNU AGPL-3.0** *(có điều khoản ngoại lệ cho ứng dụng mở rộng & một số file thương mại)* |
| **Phạm vi khoanh vùng phân tích** | `Leads & Conversion`, `Activities (Calls/Meetings/Tasks) & Reminders`, `Stream (Notes & Audit)`, `Roles & Teams (ACL)`, `Entity Manager / REST API` | `People & Custom Objects`, `Notes & Tasks`, `Views & Pipelines`, `Workflows (Schedule/Record Triggers)`, `Permissions (Object/Field-level)`, `REST/GraphQL API` |
| **Module ngoài phạm vi đã lược bỏ** | `Campaigns / Mass Email`, `Mail Merge (in thư giấy PDF)`, `Customer Portal`, `Support Cases` | `AI Agents`, `Email Sync / Mass Email`, `SSO Enterprise`, `Code/HTTP custom workflows nâng cao` *(Ghi chú: Twenty chưa có Mobile App native)* |

---

## 2. Phân tích Chức năng, Cơ chế & Lợi ích (What - How - Why)

### 2.1. Phân tích Repo 1: EspoCRM

| STT | Chức năng (What) & Actor | Cơ chế hoạt động (How) | Lợi ích mang lại (Why) | Nguồn dẫn chứng |
| :-: | :--- | :--- | :--- | :--- |
| **E-01** | **Quản lý Lead & Chuyển đổi không xóa lịch sử**<br>*(Actor: RM / Sales)* | Tạo Lead thủ công hoặc qua API; khi đủ điều kiện, bấm nút `Convert` để chuyển sang `Contact` / `Opportunity` (ở chế độ B2C không bắt buộc tạo `Account`). Bản ghi Lead **không bị xóa** mà chuyển sang trạng thái `Converted` và liên kết tại panel `Converted To`. Hỗ trợ đánh dấu sao (`Starred`) để lọc nhanh bản ghi ưu tiên. | Bảo toàn 100% lịch sử tiếp cận và ghi chú nhu cầu khi Lead mở mã CIF, giúp RM không bị đứt gãy ngữ cảnh chăm sóc. | `docs.espocrm.com/user-guide/sales-management/`<br>`github.com/espocrm/espocrm/issues/3032` |
| **E-02** | **Hoạt động, Cuộc gọi & Đa mốc nhắc lịch**<br>*(Actor: RM)* | Cung cấp 3 loại hoạt động mặc định (`Calls`, `Meetings`, `Tasks`) gắn trực tiếp vào panel `Activities` của Lead/Contact. Hỗ trợ tối đa 10 mốc nhắc (`reminderMaxCount = 10`) dạng Popup/Email; hệ thống tự động ẩn các mốc nhắc đã quá thời điểm hiện tại. `Task` hỗ trợ ngày đến hạn (`Date Due`) linh hoạt có hoặc không kèm giờ. | Giảm tối đa nguy cơ bỏ sót lịch gọi lại, lịch nhắc nợ và các mốc tuân thủ định kỳ (T-30, T-7, T-3). | `docs.espocrm.com/user-guide/activities-and-calendar/`<br>`docs.espocrm.com/administration/config-params/` |
| **E-03** | **Dòng thời gian tương tác & Ghi chú kiểm toán (`Stream`)**<br>*(Actor: RM, Team Lead)* | Mỗi bản ghi có panel `Stream` tự động ghi nhận bài đăng ghi chú (`Post`), thay đổi trạng thái, cập nhật trường được kiểm toán (`Audited field`), đổi người phụ trách và tự cập nhật trường `Stream Updated At`. Cho phép **ghim (`Pin`)** ghi chú quan trọng, đính kèm ảnh/tài liệu và `@mention` đồng nghiệp cùng Team. | Gom toàn bộ ghi chú chăm sóc và lịch sử biến động hồ sơ về 1 dòng thời gian duy nhất; ghi chú quan trọng không bị trôi. | `docs.espocrm.com/user-guide/stream/` |
| **E-04** | **Phân quyền 4 cấp theo Bản ghi & Nhóm (`Roles & Teams ACL`)**<br>*(Actor: RM, Team Lead, Admin)* | Kiểm soát 5 hành động (`create`, `read`, `edit`, `delete`, `stream`) với 4 cấp phạm vi (`all`, `team`, `own`, `no`) thông qua `Baseline Role` + `Team Role` (quyền rộng hơn ghi đè quyền hẹp hơn). Tách riêng quyền xuất dữ liệu (`Export Permission`) và quyền chuyển giao hồ sơ (`Assignment Permission` giới hạn trong Team). | Đáp ứng chặt chẽ mô hình Data Isolation: RM chỉ xem/sửa KH mình (`own`) và **bị chặn Export**, trong khi Team Lead xem tổng hợp cả nhóm (`team`). | `docs.espocrm.com/administration/roles-management/`<br>`docs.espocrm.com/development/acl/` |
| **E-05** | **Quản trị Thực thể tùy biến & REST API**<br>*(Actor: Admin / Tech Lead)* | Cho phép định nghĩa Custom Entity, Custom Fields và quan hệ bằng metadata JSON Schema, đồng thời cung cấp REST API đồng nhất cho mọi thực thể. | Rút ngắn thời gian mở rộng các thực thể đặc thù ngân hàng (Khoản vay, TSĐB ô tô) mà không phá vỡ cấu trúc lõi. | `github.com/espocrm/espocrm` (README) |

### 2.2. Phân tích Repo 2: Twenty CRM

| STT | Chức năng (What) & Actor | Cơ chế hoạt động (How) | Lợi ích mang lại (Why) | Nguồn dẫn chứng |
| :-: | :--- | :--- | :--- | :--- |
| **T-01** | **Mô hình Dữ liệu Chuẩn & Thực thể Tùy biến (`Custom Objects`)**<br>*(Actor: RM, Admin)* | Cung cấp 5 đối tượng chuẩn (`People`, `Companies`, `Opportunities`, `Tasks`, `Notes`) và cho phép tạo `Custom Objects` kèm quan hệ 1-N / N-N (ví dụ: Khoản vay, Bảo hiểm xe). Đối tượng tắt (`Deactivate`) được ẩn khỏi giao diện nhưng vẫn giữ nguyên dữ liệu và có thể `Reactivate`. | Mô hình hóa sạch 3 giai đoạn khách hàng và 4 nhóm sản phẩm ngân hàng mà không nhồi nhét quá nhiều trường vào hồ sơ `People`. | `docs.twenty.com/user-guide/data-model/capabilities/objects`<br>`docs.twenty.com/getting-started/core-concepts/data-model` |
| **T-02** | **Ghi chú tự do & Tác vụ liên kết đa thực thể (`Notes & Tasks`)**<br>*(Actor: RM)* | `Notes` lưu ghi chú tự do, `Tasks` lưu đầu việc có `Due Date`, `Assignee`, `Status`; cả hai đều gắn được vào `People`, `Opportunities` hoặc Custom Object. UI hỗ trợ cơ chế lưu tự động (`auto-save on the fly`) không cần chuyển chế độ Edit/Save nhiều bước. | Tối ưu trải nghiệm nhập liệu nhanh cho RM khi đang di chuyển ngoài thị trường hoặc ghi chú ngay sau cuộc gọi. | `docs.twenty.com/user-guide/data-model/capabilities/objects`<br>`docs.twenty.com/user-guide/workflows/capabilities/workflow-triggers` |
| **T-03** | **Đa góc nhìn Pipeline & Theo dõi thời gian tồn đọng (`Views`)**<br>*(Actor: RM, Team Lead)* | Hỗ trợ `Table View` (có Grouping), `Kanban View` kèm theo dõi thời gian hồ sơ nằm ở từng bước (*Track How Long Opportunities Stay in Each Stage*), `Calendar View` cho Tasks đến hạn, và chế độ `Unlisted View` (chỉ người tạo nhìn thấy). | Giúp RM và Team Lead phát hiện ngay các Lead tư vấn quá lâu hoặc hồ sơ sau tạo CIF bị kẹt chưa giải ngân. | `docs.twenty.com/user-guide/views-pipelines/how-tos/restrict-access-to-your-view` |
| **T-04** | **Tự động hóa theo Lịch & Sự kiện (`Workflows`)**<br>*(Actor: Hệ thống, RM, Admin)* | Chạy tự động theo 4 nhóm trigger: `Schedule` (ngày/tuần/cron), `Record events` (tạo/cập nhật), `Manual Trigger` (Single/Bulk) và `Webhook`; hỗ trợ các bước `Search Records`, `Filter`, `Delay`, `Iterator`, `Create/Update Record`. | Cung cấp mẫu kiến trúc rõ ràng cho tiến trình quét tự động hàng ngày: nhắc nợ T-3 và nhắc giấy đi đường/bảo hiểm ô tô T-30 & T-7. | `docs.twenty.com/user-guide/workflows/overview`<br>`docs.twenty.com/user-guide/workflows/capabilities/workflow-triggers` |
| **T-05** | **Phân quyền Cấp Trường & API REST/GraphQL Tự động**<br>*(Actor: Admin, RM, Tech Lead)* | Hỗ trợ phân quyền đến cấp bản ghi (`Row-level`), cấp trường nhạy cảm (`Field permissions`) và gán quyền riêng cho `API Keys`. Mọi đối tượng chuẩn hay tùy biến đều tự động có endpoint REST & GraphQL và Webhook đồng bộ. | Bổ trợ trực tiếp cho yêu cầu che/bảo vệ trường nhạy cảm (Lương, Dư nợ, SĐT, CIF) và kiến trúc REST API dùng chung cho Phase 1 Mobile + Phase 2 Web. | `docs.twenty.com/user-guide/permissions-access/overview`<br>`docs.twenty.com/developers/extend/api` |

---

## <span style="background-color: #dcfce7; color: #166534; padding: 2px 6px; border-radius: 4px;">🟢 3. Đối chiếu 01-intake.md & Ma trận Sàng lọc 4 Mức</span>

Đối chiếu trực tiếp từng tính năng với mục tiêu và ràng buộc của **`01-intake.md` v2.4** (*Phase 1 Mobile App Cross-platform, 4–6 tuần, ngân sách 0đ, 8 nhóm tính năng cốt lõi, Online-first + Masking + PIN/Sinh trắc học, Mock Core Banking & Mock LOS API*):

| STT | Tính năng tham khảo (Nguồn Repo) | Phân loại | Đối chiếu với `01-intake.md` & Lý do quyết định |
| :-: | :--- | :---: | :--- |
| **1** | **Chuyển đổi Lead → CIF giữ nguyên lịch sử (`Converted` status)** *(EspoCRM `E-01`)* | **Adopt** | Giải quyết trực tiếp luồng 3 giai đoạn trong `01-intake.md`: khi Lead mở CIF và đồng bộ Core Banking, toàn bộ Voice Note và lịch sử gọi trước đó phải được giữ nguyên và liên kết chặt chẽ, không tạo bản ghi trùng hoặc mất dấu. |
| **2** | **Tách riêng quyền `Export = No` cho RM & RBAC `Own` / `Team`** *(EspoCRM `E-04`)* | **Adopt** | Khớp 100% với `D-05` (RM chỉ xem KH mình, Team Lead xem nhóm) và `D-09` (bảo mật dữ liệu KHCN). Bổ sung luật chặn RM xuất danh sách KH/SĐT/Dư nợ giúp lấp lỗ hổng bảo mật thường bị quên ở MVP. |
| **3** | **Ghim ghi chú quan trọng (`Pin Note`) & Đánh dấu KH ưu tiên (`Starred`)** *(EspoCRM `E-01`, `E-03`)* | **Adopt** | Effort rất nhỏ nhưng giá trị thực chiến cực cao trên màn hình Mobile: RM ghim 1–2 lưu ý quan trọng nhất (ví dụ: *"KH hay quên đóng lãi ngày 15"*, *"Hẹn đổi giấy đi đường cuối tháng"*) ngay đầu hồ sơ KH. |
| **4** | **Chỉ báo thời gian hồ sơ tồn đọng (`Stage Aging Indicator`)** *(Twenty `T-03`)* | **Simplify** | Bản gốc dùng Kanban đa cột (nặng trên Mobile). Tinh gọn thành badge số ngày nằm ở trạng thái hiện tại (ví dụ: *"Đang tư vấn · 6 ngày"*, *"Chờ bổ sung hồ sơ · 4 ngày"*) giúp RM & Team Lead phát hiện hồ sơ kẹt mà không cần Kanban. |
| **5** | **Động cơ nhắc lịch định kỳ theo Cron (`Scheduled Reminder Engine`)** *(EspoCRM `E-02` + Twenty `T-04`)* | **Simplify** | Không xây dựng giao diện Workflow Builder kéo-thả như Twenty. Tinh gọn thành 3 rule chạy ngầm cố định theo `D-06`: quét lịch trả nợ **T-3**, quét giấy đi đường **T-30 & T-7**, quét bảo hiểm ô tô **T-30 & T-7**. |
| **6** | **Kiểm soát truy cập trường nhạy cảm + Nhật ký xem (`Field-level + Audit`)** *(Twenty `T-05` + EspoCRM `E-03`)* | **Simplify** | Không cần màn hình cấu hình quyền từng field động cho Admin ở Phase 1. Khóa cứng danh sách trường nhạy cảm theo `D-09` (SĐT, CIF, Lương, Dư nợ, Số tiền) hiển thị dạng Masking và ghi log mỗi lượt bấm "Xem". |
| **7** | **Lịch công việc chuẩn Mobile (`Mobile-first Calendar`)** *(Twenty `T-03` + EspoCRM `E-02`)* | **Simplify** | *(Đã tinh chỉnh theo quyết định BA)* Giữ trải nghiệm **Calendar phù hợp màn hình Mobile** (thanh lịch tuần/tháng vuốt ngang có chấm màu phân loại), bấm vào từng ngày xem **tách rõ từng nhóm việc** *(Nhắc nợ T-3, Hạn TSĐB T-30/T-7, Lịch hẹn gọi lại)* thay vì gộp chung một danh sách phẳng quá hạn chế. |
| **8** | **Kanban Pipeline đa cột & Tùy biến góc nhìn bảng (`Table/Unlisted Views`)** *(EspoCRM `E-01` + Twenty `T-03`)* | **Defer** | Rất hữu ích cho Team Lead/Quản lý theo dõi phễu toàn nhóm, nhưng phù hợp màn hình lớn của **Phase 2 (Web App)** hơn là Mobile Phase 1. |
| **9** | **Đính kèm ảnh/file chứng từ vào Ghi chú (`Stream Attachments`)** *(EspoCRM `E-03`)* | **Defer** | Có giá trị cho lưu ảnh giấy đi đường/giấy chứng nhận bảo hiểm, nhưng kéo theo yêu cầu lưu trữ file mã hóa (Object Storage) và kiểm soát dung lượng/chi phí — đẩy sang **Phase 2**. |
| **10** | **Workflow Builder cấu hình động & Webhook 2 chiều** *(Twenty `T-04`, `T-05`)* | **Defer** | Quá phức tạp cho MVP 4–6 tuần; chỉ nên cân nhắc ở **Phase 2** khi cần mở rộng kết nối hệ thống thật hoặc nhiều quy tắc nghiệp vụ mới. |
| **11** | **Email Marketing Campaigns, Target Lists & Mail Merge PDF** *(EspoCRM — lược bỏ)* | **Reject** | Lệch hoàn toàn hành vi RM KHCN tại Việt Nam (tương tác chủ yếu qua **Zalo & Điện thoại**); xây dựng tính năng mass email gây lãng phí nguồn lực. |
| **12** | **Customer Portal & Hệ thống Ticket Hỗ trợ (`Cases`)** *(EspoCRM — lược bỏ)* | **Reject** | Sai đối tượng sử dụng: ứng dụng dành riêng cho **RM & Team Lead nội bộ**, khách hàng cá nhân không đăng nhập vào CRM. |
| **13** | **AI Agents tự động gửi tin & Đồng bộ hộp thư Email 2 chiều** *(Twenty — lược bỏ)* | **Reject** | Vi phạm ràng buộc **ngân sách 0đ** (chi phí API LLM), đồng thời tiềm ẩn rủi ro pháp lý/bảo mật khi đẩy dữ liệu tài chính KHCN ra dịch vụ AI bên thứ ba. |

---

## 4. Rủi ro Scope Creep, Tuân thủ & Bản quyền

### 4.1. Rủi ro Scope Creep (Phình phạm vi MVP)
- **Bẫy cấu hình động (Over-engineering):** Cả EspoCRM (`Entity Manager`) và Twenty (`Custom Objects` + `Workflow Builder`) đều thiết kế theo hướng nền tảng cấu hình tổng quát cho mọi ngành nghề. Nếu đưa cơ chế tạo bảng/tạo workflow động vào Retail RM CRM Phase 1, dự án sẽ vỡ tiến độ **4–6 tuần** của mô hình học tập 1 người.
- **Bẫy giao diện Desktop trên Mobile:** Twenty CRM chưa có ứng dụng Mobile native; việc bê nguyên Kanban đa cột hay bảng nhiều cột sang màn hình điện thoại sẽ làm hỏng trải nghiệm thao tác 1 tay (< 30 giây tạo Lead) của RM ngoài thị trường.

### 4.2. Khoảng trống Tuân thủ (Compliance Gap — Đặc thù Ngân hàng Việt Nam)
Hai repo quốc tế **không đáp ứng sẵn** các yêu cầu pháp lý và nghiệp vụ đặc thù của ngành ngân hàng Việt Nam nêu tại Mục 6 của `01-intake.md`:
1. **Luật Các tổ chức tín dụng 2024 & Nghị định 13/2023/NĐ-CP (PDPD):** Cả hai repo không có cơ chế **Data Masking mặc định trên giao diện** cho SĐT, CIF, Mức lương, Dư nợ và không có nhật ký kiểm toán chuyên biệt cho thao tác **bấm xem (Unmask) dữ liệu nhạy cảm** cũng như xử lý dữ liệu giọng nói (Voice-to-Text).
2. **Thông tư 09/2020/TT-NHNN (An toàn hệ thống CNTT ngân hàng):** Không có lớp bảo vệ thiết bị di động bắt buộc gồm **khóa ứng dụng bằng PIN/Sinh trắc học (FaceID/TouchID)**, tự động khóa phiên (idle timeout) và chính sách Online-first không lưu dữ liệu tài chính nhạy cảm cục bộ.
3. **Nghiệp vụ & Kênh tương tác Việt Nam:** Không có tích hợp **Zalo** (1 chạm Copy & mở Deep Link/Share Sheet) và không có mô hình thực thể chuẩn cho **đồng bộ Core Banking (CIF), đồng bộ LOS, Giấy đi đường chu kỳ 6 tháng và Bảo hiểm ô tô thế chấp**.

### 4.3. Rủi ro Bản quyền (License Risk)
- **EspoCRM (`GNU AGPL-3.0`) — Rủi ro CAO nếu tái sử dụng mã nguồn:** Giấy phép Copyleft mạnh nhất; nếu sửa đổi mã nguồn và triển khai chạy qua mạng cho người dùng (kể cả nội bộ theo dạng web/app service), bắt buộc phải công khai toàn bộ mã nguồn đã chỉnh sửa theo AGPL-3.0.
- **Twenty CRM (`GNU AGPL-3.0` + điều khoản ngoại lệ & file thương mại) — Rủi ro CAO nếu sửa lõi:** Dù có ngoại lệ cho ứng dụng độc lập giao tiếp bên ngoài, mọi chỉnh sửa trực tiếp trên mã nguồn lõi Twenty vẫn chịu ràng buộc AGPL-3.0 và một số tính năng nâng cao chịu giấy phép thương mại.
- **Khuyến nghị hành động:** Chỉ sử dụng 2 repo này làm **tài liệu tham khảo nghiệp vụ, mô hình dữ liệu và UX pattern (Clean-room design)**; **không sao chép mã nguồn trực tiếp** vào dự án Retail RM CRM.

---

## <span style="background-color: #dcfce7; color: #166534; padding: 2px 6px; border-radius: 4px;">🟢 5. Đề xuất Cập nhật 01-intake.md (Draft CR)</span>

Dưới đây là **7 đề xuất cập nhật có kiểm soát** (chỉ lọc từ nhóm **Adopt** và **Simplify**) để làm giàu `01-intake.md` v2.4 trước khi bước sang các pha đặc tả chi tiết, đảm bảo giữ nguyên mốc **4–6 tuần** và **ngân sách 0đ**:

| Mã CR | Phân loại | Mục bị ảnh hưởng trong `01-intake.md` | Nội dung đề xuất bổ sung / tinh chỉnh | Giá trị & Tác động Effort |
| :-: | :-: | :--- | :--- | :--- |
| **CR-01** | **Adopt** | Mục 5 (Tính năng 1 & 4 — Lead & CIF) | Bổ sung quy tắc **chuyển đổi Lead → KH đã có CIF không xóa bản ghi cũ**: Lead chuyển sang trạng thái `Converted`, liên kết 1-1 với mã CIF và tự động thừa kế toàn bộ Voice Note + lịch sử gọi trước đó. | Tránh mất lịch sử tư vấn; Effort **Thấp**. |
| **CR-02** | **Adopt** | Mục 4 (RBAC) & Mục 6 (Bảo mật) | Bổ sung ràng buộc **chặn quyền Export dữ liệu (Excel/CSV) đối với vai trò RM**; chỉ Team Lead/Admin mới có quyền xuất báo cáo tổng hợp (nếu bật ở Phase 2). | Giảm rủi ro rò rỉ danh sách KHCN & dư nợ; Effort **Rất thấp**. |
| **CR-03** | **Adopt** | Mục 5 (Tính năng 2 — Hồ sơ & Ghi chú) | Bổ sung chức năng **Ghim ghi chú quan trọng (`Pin Note`, tối đa 1–2 ghi chú/KH)** và **Đánh dấu sao KH ưu tiên (`Starred`)** để lọc nhanh trên Mobile. | Tăng tốc tra cứu thực địa cho RM; Effort **Thấp**. |
| **CR-04** | **Simplify** | Mục 5 (Tính năng 1 & 4 — Trạng thái Lead & Hồ sơ sau CIF) | Bổ sung **nhãn thời gian tồn đọng (`Stage Aging`)** hiển thị số ngày hồ sơ đang ở trạng thái hiện tại *(VD: "Chờ bổ sung hồ sơ · 5 ngày")* trên thẻ KH và báo cáo Team Lead. | Thay thế gọn nhẹ cho Kanban, giúp phát hiện hồ sơ kẹt; Effort **Thấp**. |
| **CR-05** | **Simplify** | Mục 5 (Tính năng 7 & 8 — Nhắc hạn & Lịch chăm sóc) | Chuẩn hóa cơ chế **Scheduled Job hàng ngày** trên Backend cho 3 mốc cố định (`T-3` trả nợ, `T-30 & T-7` giấy đi đường, `T-30 & T-7` bảo hiểm ô tô), kết hợp **Lịch công việc chuẩn Mobile (Mobile-first Calendar tuần/tháng vuốt ngang có chấm màu)** hiển thị **tách rõ từng nhóm việc theo ngày** (Nhắc nợ T-3, Hạn TSĐB, Lịch hẹn gọi lại) thay vì gộp phẳng. | Giữ trải nghiệm Calendar trực quan trên Mobile mà không over-engineer Workflow Builder; Effort **Trung bình**. |
| **CR-06** | **Simplify** | Mục 6 (Bảo mật `D-09`) | Làm rõ cơ chế **Audit Log lượt bấm xem (Unmask)** gắn với 5 trường nhạy cảm cố định (`SĐT`, `CIF`, `Mức lương`, `Dư nợ`, `Số tiền kỳ trả nợ`) lưu `user_id`, `customer_id`, `field_name`, `timestamp`. | Lấp khoảng trống tuân thủ Luật TCTD 2024 & NĐ 13/2023; Effort **Thấp**. |
| **CR-07** | **Simplify** | Mục 5 (Ngoài phạm vi Phase 1) | Ghi nhận tường minh các hạng mục **Defer sang Phase 2** (Kanban Web cho Team Lead, đính kèm ảnh chứng từ vào Note, Workflow Builder) để khóa chặt phạm vi chống Scope Creep. | Bảo vệ tiến độ 4–6 tuần của MVP; Effort **Không phát sinh**. |

---

### Kết quả Cổng Duyệt BA (Gate `01e` — `[APPROVED]` ngày `2026-12-21`)

- **Trạng thái:** **ĐÃ DUYỆT TOÀN BỘ `CR-01` → `CR-07`** (kèm điều chỉnh của BA tại Mục 7 / `CR-05`: giữ giao diện **Mobile-first Calendar** tách rõ từng nhóm việc theo ngày thay vì gộp chung một danh sách phẳng).
- **Đồng bộ:** Đã cập nhật trực tiếp vào `intake/retail-rm-crm/intake.md` (**v2.5**) và ghi nhận tại `approvals.md`.
