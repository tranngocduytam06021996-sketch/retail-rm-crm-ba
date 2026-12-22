---
project: Retail RM CRM
slug: retail-rm-crm
phase: 02-research
artifact: 02-research-report.md
version: 1.1
status: approved
date: 2026-12-20
doc_language: vi
output_format: md
pipeline_mode: enterprise
drive_folder_id: 1-HBTnEv5UjUlJG8G4h63-vResTl9U3zZ
ssot_refs:
  - 01-intake.md (v2.4, approved)
  - 01c-glossary.md (v1.3, approved — 25 terms / 75 banned)
  - 01c-regulations.md (v1.3, approved — 13/13 Active Verified)
---

# Báo cáo Nghiên cứu (Research Report): Retail RM CRM

- **Dự án:** Retail RM CRM (`retail-rm-crm`) | **Chế độ:** Mode 2 — Enterprise / Banking (BABOK v3)
- **Đơn vị mô phỏng:** Khối Khách hàng Cá nhân (Retail Banking — Ngân hàng TNHH Indovina / IVB) | **Ngân sách:** 0đ (Dự án cá nhân học tập)
- **Cơ sở SSOT tham chiếu:** `01-intake.md` v2.4, `01c-glossary.md` v1.3 (25 thuật ngữ chuẩn / 75 từ cấm) và `01c-regulations.md` v1.3 (13/13 quy định Active `[Verified]`)
- **Ngày lập:** 2026-12-20 | **Trạng thái:** `[APPROVED]` *(v1.1 — Chốt `Q-01: A`, `Q-02: A`, `Q-03: A` tại Gate 02 ngày 2026-12-20)*

## Tóm tắt Điều hành (Executive Summary)

Thị trường ngân hàng bán lẻ Việt Nam giai đoạn 2025–2026 chứng kiến làn sóng chuyển dịch mạnh mẽ sang công cụ tác nghiệp di động cho **Chuyên viên QHKH cá nhân (`RM`)**. Các nền tảng CRM doanh nghiệp hàng đầu thế giới như Salesforce Financial Services Cloud, Creatio hay Microsoft Dynamics 365 đáp ứng tốt mô hình đa kênh và phân tích dữ liệu lớn, nhưng có chi phí bản quyền và tích hợp lên tới hàng tỷ đồng, quá cồng kềnh với phạm vi dự án học tập ngân sách 0đ. Ở chiều ngược lại, các công cụ thủ công như sổ tay, bảng tính Excel và nhắn tin Zalo rời rạc lại tạo ra điểm mù nghiêm trọng trong việc theo dõi **Hành trình khách hàng 3 giai đoạn**, dễ bỏ sót hạn trả nợ và mốc gia hạn tài sản bảo đảm của **Khoản vay mua ô tô**.

Kết quả rà soát hiện trạng cho thấy điểm nghẽn lớn nhất của đội ngũ `RM` và **Quản lý nhóm QHKH (`Team Lead`)** nằm ở sự đứt gãy dữ liệu giữa ba lớp: ghi nhận **Khách hàng tiềm năng (`Lead`)** ngoài hiện trường, tra cứu danh mục sản phẩm sau khi mở **Mã định danh khách hàng (`CIF`)** trên Core Banking, và theo dõi **Hồ sơ năng lực tài chính & pháp lý (LOS)** cùng **Lịch trả nợ** sau giải ngân. Việc thiếu một điểm chạm di động thống nhất khiến `RM` tốn nhiều thời gian rà soát thủ công, khó ghi chú ngay sau cuộc gọi và đối mặt rủi ro phát sinh **Nợ quá hạn & Nhóm nợ (1–5)** hoặc quá hạn **Giấy biên nhận thế chấp (Giấy đi đường)** và **Bảo hiểm vật chất ô tô thế chấp**.

Về mặt công nghệ và tuân thủ, nghiên cứu khẳng định hoàn toàn khả thi để xây dựng Phase 1 Mobile App (iOS/Android) với ngân sách 0đ bằng kiến trúc **Cross-platform (`Flutter` ưu tiên hoặc `React Native`)** kết hợp **Bộ điều hợp Core Banking giả lập (`Mock Core Banking Adapter API`)**, **Bộ điều hợp LOS giả lập (`Mock LOS Adapter API`)**, cơ sở dữ liệu PostgreSQL (Supabase Free-tier có Row Level Security), và Firebase Cloud Messaging (FCM) miễn phí cho job nhắc lịch 08:00. Thiết kế kỹ thuật phải xử lý triệt để các giới hạn của hệ điều hành di động (iOS chặn đọc Call Log gốc, Zalo cá nhân không hỗ trợ truyền sẵn văn bản qua deep link, Speech-to-Text native giới hạn ~60 giây/phiên) đồng thời tuân thủ 100% 13 quy định pháp lý và nội bộ (`REG-01`–`REG-08` và `REG-INT-01`–`REG-INT-05`).

## 1. Phân tích Đối thủ & Giải pháp Tham chiếu (Competitive Landscape)

### 1.1 Xu hướng Mobile CRM cho RM Ngân hàng Bán lẻ (Việt Nam & Khu vực 2025–2026)

Trong khối ngân hàng bán lẻ tại Việt Nam và Đông Nam Á, ứng dụng di động cho `RM` đã chuyển từ tiện ích bổ trợ sang công cụ tác nghiệp bắt buộc hằng ngày. Các ngân hàng thương mại lớn đang đầu tư mạnh vào mô hình hồ sơ khách hàng 360 độ kết nối dữ liệu giữa Core Banking, hệ thống thẻ và LOS, giúp `RM` chuẩn bị cuộc gặp ngay trên điện thoại thay vì phải quay về chi nhánh mở máy tính bàn.

Bốn xu hướng nổi bật tác động trực tiếp đến thiết kế **Retail RM CRM** bao gồm:
- **Ưu tiên tác nghiệp hiện trường (Mobile-first Field Productivity):** Tập trung rút ngắn số chạm khi tạo `Lead`, ghi chú nhanh bằng **Ghi chú giọng nói (`Voice-to-Text Note`)**, gọi điện và gửi tin chăm sóc ngay trên một màn hình thay vì sao chép giữa nhiều ứng dụng.
- **Cảnh báo chủ động theo sự kiện (Event-driven Alerts):** Tự động nhắc lịch trước các mốc quan trọng (đến hạn trả nợ, đáo hạn tiền gửi, hết hạn giấy tờ tài sản bảo đảm) để ngăn ngừa rủi ro tín dụng thay vì xử lý bị động khi đã phát sinh quá hạn.
- **Bảo mật dữ liệu cá nhân theo thiết kế (Privacy by Design):** Sau khi **Luật Bảo vệ dữ liệu cá nhân số 91/2025/QH15** và **Thông tư 50/2024/TT-NHNN** có hiệu lực, các ứng dụng ngân hàng buộc phải áp dụng **Kiến trúc trực tuyến ưu tiên (`Online-first`)**, ẩn/che dữ liệu nhạy cảm theo màn hình, khóa sinh trắc học và ghi nhật ký truy xuất (**Audit Log**).
- **Kiến trúc tích hợp lỏng theo chuẩn Adapter API:** Tách biệt lớp giao diện CRM với các hệ thống lõi (Core Banking, LOS) thông qua REST API chuẩn OpenAPI 3.0 để dễ mở rộng từ Mobile (Phase 1) sang Web (Phase 2) và thay thế nguồn dữ liệu giả lập bằng hệ thống sản xuất khi cần.

### 1.2 Ma trận So sánh Giải pháp Tham chiếu

| Giải pháp / Nhóm tham chiếu | Phân loại | Tính năng nổi bật | Điểm mạnh | Hạn chế | Mức độ liên quan với Retail RM CRM |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Salesforce Financial Services Cloud (FSC)** | Enterprise Banking CRM (SaaS toàn cầu; triển khai tại Vietcombank 2025) | Hồ sơ tài chính 360 độ, quản lý phễu `Lead`, quản trị tài sản và khoản vay, AI gợi ý bán chéo, ứng dụng di động chuẩn doanh nghiệp. | Hệ sinh thái mạnh, chuẩn hóa quy trình ngân hàng, bảo mật và Audit Log đạt chuẩn quốc tế. | Chi phí bản quyền và triển khai rất cao (hàng tỷ đồng), cấu hình phức tạp, không có sẵn nghiệp vụ đặc thù **Giấy biên nhận thế chấp (Giấy đi đường)** hay **Mẫu tin nhắn Zalo cá nhân** của Việt Nam. | **Cao (Tham khảo kiến trúc):** Học hỏi mô hình phân tầng dữ liệu 360 độ và quản trị vòng đời khách hàng; không dùng trực tiếp do vượt ngân sách 0đ. |
| **Creatio Financial Services** | Enterprise Low-code Banking CRM | Quy trình bán lẻ & cho vay dựng sẵn (BPMN), quản lý danh mục sản phẩm, tự động hóa cảnh báo và nhắc việc đa kênh. | Nền tảng No-code/Low-code linh hoạt, mạnh về luồng phê duyệt và theo dõi trạng thái hồ sơ. | Chi phí license theo người dùng cao; cần đội ngũ tích hợp middleware với Core Banking/LOS; giao diện di động nặng khi tùy biến sâu theo đặc thù VN. | **Trung bình – Cao:** Tham khảo cách tổ chức trạng thái **Hồ sơ sau tạo CIF** và luồng nhắc việc theo sự kiện. |
| **Microsoft Dynamics 365 (Banking)** | Enterprise CRM tích hợp hệ sinh thái | Tích hợp chặt Microsoft Teams/Outlook, báo cáo Power BI cho cấp quản lý, kiểm soát RBAC chi tiết. | Mạnh về báo cáo quản trị cho **Quản lý nhóm QHKH (`Team Lead`)** và phân quyền tổ chức. | Đòi hỏi hạ tầng và bản quyền Microsoft trả phí; chưa tối ưu trải nghiệm tác nghiệp nhanh ngoài hiện trường qua Zalo cá nhân. | **Trung bình:** Tham khảo cấu trúc Dashboard tổng hợp nhóm và mô hình phân quyền RBAC. |
| **Base CRM (Base.vn)** | SaaS CRM nội địa Việt Nam | Quản lý `Lead`, phễu bán hàng có SLA, lịch sử tương tác, hỗ trợ ứng dụng di động và API/Webhook. | Giao diện tiếng Việt thân thiện, triển khai nhanh cho đội ngũ bán hàng tại Việt Nam, chi phí thấp hơn giải pháp ngoại. | Thiết kế tổng quát cho đa ngành, thiếu sâu về nghiệp vụ tín dụng ngân hàng (**Nhóm nợ (1–5)**, **Lịch trả nợ**, **Khoản vay mua ô tô**, **Hồ sơ năng lực tài chính & pháp lý (LOS)**) và vẫn thu phí SaaS. | **Cao (Tham khảo UX Việt Nam):** Tham khảo cách bố trí luồng tạo `Lead` nhanh và giao diện tiếng Việt gọn cho màn hình 390px. |
| **Ứng dụng RM nội bộ tại các ngân hàng TMCP VN** *(nhóm tham chiếu thị trường)* | In-house Mobile RM App | Tra cứu `CIF`, xem danh mục sản phẩm, quản lý KPI bán hàng, nhận cảnh báo đến hạn trả nợ, đăng nhập SSO & sinh trắc học. | Bám sát quy trình nội bộ ngân hàng Việt Nam và yêu cầu bảo mật NHNN (`REG-03`, `REG-04`). | Nhiều ứng dụng vẫn thiên về nhập liệu báo cáo KPI hơn là hỗ trợ thao tác nhanh (1 chạm gọi/nhắn Zalo, **Ghi chú giọng nói**); mã nguồn đóng không thể tái sử dụng cho dự án học tập. | **Rất cao:** Là chuẩn mực đối chiếu trực tiếp cho trải nghiệm `RM`, cơ chế **Khóa ứng dụng (PIN / Sinh trắc học)** và **Phân quyền dữ liệu theo RM (`RM Data Isolation`)**. |
| **Công cụ thủ công (Excel + Ghi chú + Zalo cá nhân)** | Hiện trạng phổ biến | Lưu danh sách KH trên bảng tính, ghi chú cuộc gặp vào ứng dụng Note trên điện thoại, tự lọc ngày đến hạn và soạn tin nhắn Zalo. | Chi phí 0đ, `RM` quen thao tác, linh hoạt tuyệt đối khi nhập ghi chú tự do. | Rời rạc dữ liệu, không có cảnh báo tự động `T-3` hay `T-30`/`T-7`, rủi ro lộ lọt thông tin KH khi lưu file Excel/Note trên máy cá nhân (vi phạm `REG-01`, `REG-02`), `Team Lead` không giám sát được tập trung. | **Rất cao (Điểm xuất phát AS-IS):** Là đối thủ cạnh tranh trực tiếp về thói quen người dùng — ứng dụng mới phải nhanh và tiện hơn Excel/Note mới tạo được tỷ lệ sử dụng hàng ngày. |

### 1.3 Định vị Khác biệt cho Retail RM CRM

Thay vì cố gắng tái tạo một hệ thống CRM đồ sộ như Salesforce, **Retail RM CRM** chọn chiến lược **"Tinh gọn — Đúng việc — Chuẩn ngân hàng"** cho phân khúc **Khách hàng cá nhân (`KHCN`)** tại IVB:
1. Khép kín **Hành trình khách hàng 3 giai đoạn** (GĐ1 `Lead` có **Ghi chú giọng nói** → GĐ2 `KHCN` đồng bộ `Mock Core Banking Adapter API` → GĐ3 KH vay đồng bộ `Mock LOS Adapter API`) trên một hồ sơ duy nhất không trùng lặp.
2. Đi sâu vào nghiệp vụ ngách có giá trị thực tiễn cao nhất của `RM` bán lẻ: **Khoản vay mua ô tô** (kiểm soát chu kỳ 6 tháng của **Giấy biên nhận thế chấp (Giấy đi đường)** và hạn tái tục **Bảo hiểm vật chất ô tô thế chấp** với cảnh báo `T-30` & `T-7`).
3. Giải quyết bài toán thực tế tại Việt Nam với ngân sách 0đ: **Nhắc nợ tự động T-3** kết hợp **Mẫu tin nhắn Zalo cá nhân** (1 chạm Copy & mở Zalo) và **Ẩn dữ liệu theo màn hình & Che số liệu tài chính** để bảo vệ bí mật khách hàng mà không làm chậm tốc độ thao tác của `RM`.

## 2. Đánh giá Hiện trạng Vận hành (Current-State / AS-IS Review)

### 2.1 Tổng quan Hiện trạng Tác nghiệp của RM & Team Lead

Trong mô hình vận hành bán lẻ truyền thống chưa có ứng dụng Mobile CRM chuyên biệt, mỗi **Chuyên viên QHKH cá nhân (`RM`)** thường quản lý từ 150 đến 300 `KHCN` và hàng chục `Lead` đang tiếp cận cùng lúc. Quy trình làm việc hằng ngày của `RM` bị phân mảnh qua ít nhất 4–5 công cụ rời rạc:

1. **Ở Giai đoạn 1 (Tiếp cận `Lead` ngoài thị trường):** Khi gặp khách hàng tại showroom ô tô, quán cà phê hoặc sự kiện, `RM` ghi tạm tên, SĐT và nhu cầu vào sổ tay, danh bạ điện thoại hoặc tự nhắn vào nhóm "Cloud của tôi" trên Zalo. Khi đang di chuyển, việc gõ tay ghi chú dài rất bất tiện, dẫn đến ghi chép sơ sài và nhanh quên bối cảnh tư vấn.
2. **Ở Giai đoạn 2 (Theo dõi sau khi mở `CIF`):** Khi khách hàng đã có `CIF`, `RM` phải đăng nhập máy tính tại chi nhánh để tra cứu **Danh mục 4 nhóm sản phẩm** trên Core Banking và kiểm tra thủ công tiến độ **Hồ sơ sau tạo CIF** qua email hoặc tin nhắn nội bộ với bộ phận hỗ trợ tín dụng.
3. **Ở Giai đoạn 3 (Chăm sóc sau vay & thu hồi nợ tại IVB):** Dữ liệu thẩm định về thu nhập, pháp lý, tài chính nằm ở hệ thống LOS, trong khi **Lịch trả nợ** và tình trạng quá hạn phải tra cứu riêng hoặc nhận file báo cáo cuối ngày. Với **Khoản vay mua ô tô**, `RM` tự tạo bảng Excel cá nhân để theo dõi ngày hết hạn **Giấy biên nhận thế chấp (Giấy đi đường)** (thông lệ 6 tháng/lần) và **Bảo hiểm vật chất ô tô thế chấp**.
4. **Ở góc độ giám sát của `Team Lead`:** **Quản lý nhóm QHKH (`Team Lead`)** phải tổng hợp báo cáo thủ công từ file Excel hoặc tin nhắn báo cáo cuối ngày của từng `RM` để nắm danh sách KH sắp đến hạn trả nợ kỳ này, số lượng `Lead` đang tư vấn và các trường hợp xe thế chấp sắp hết hạn giấy tờ.

### 2.2 Bảng Ánh xạ Điểm đau (Pain Points) và Nguyên nhân Gốc Sơ bộ

| STT | Điểm đau hiện tại (Pain Point) | Nguyên nhân gốc sơ bộ (Preliminary Root Cause) | Tác động nghiệp vụ (Business Impact) |
| :-: | :--- | :--- | :--- |
| **PP-01** | Ghi nhận thông tin `Lead` và ghi chú sau cuộc gặp ngoài hiện trường bị rời rạc, dễ sót chi tiết nhu cầu. | Thiếu ứng dụng di động tạo nhanh `Lead` (< 30 giây) hỗ trợ **Ghi chú giọng nói (`Voice-to-Text Note`)** và phân loại trạng thái tư vấn chuẩn. | Rơi rụng `Lead` tiềm năng, giảm tỷ lệ chuyển đổi sang mở `CIF`, mất lịch sử chăm sóc khi đổi máy hoặc bàn giao nhân sự. |
| **PP-02** | Không lưu vết được lịch sử gọi điện chăm sóc và quên ghi chú ngay sau khi kết thúc cuộc gọi với `KHCN`. | Gọi điện trực tiếp từ danh bạ di động không gắn liền với hồ sơ CRM; không có cơ chế tự động nhắc nhập ghi chú ngay khi kết thúc cuộc gọi. | `RM` không nhớ nội dung khách hàng đã cam kết (ví dụ ngày hứa nộp tiền hoặc bổ sung hồ sơ), làm giảm tính chuyên nghiệp khi gọi lại. |
| **PP-03** | Thiếu góc nhìn 360 độ xuyên suốt giữa Core Banking (sản phẩm sau mở `CIF`) và LOS (lương, pháp lý, tài chính, dư nợ, lịch trả nợ). | Dữ liệu bị chia cắt trên hai hệ thống độc lập, chủ yếu tra cứu trên máy tính bàn tại chi nhánh, chưa hợp nhất vào một hồ sơ di động theo `CIF`. | Giảm năng suất `RM` khi đi thị trường; bỏ lỡ cơ hội bán chéo trong **Danh mục 4 nhóm sản phẩm** (Thẻ tín dụng, Tiền gửi, Bảo hiểm) dựa trên năng lực tài chính từ LOS. |
| **PP-04** | Rà soát danh sách khách hàng đến hạn trả nợ và soạn tin nhắn Zalo nhắc nợ thủ công mất nhiều thời gian, dễ nhắc trễ hoặc sai số tiền/ngày. | Không có cơ chế **Nhắc nợ tự động T-3** tổng hợp số lượng và danh sách đến hạn kỳ này; không có **Mẫu tin nhắn Zalo cá nhân** tự động điền biến số kỳ thanh toán. | Tăng nguy cơ phát sinh **Nợ quá hạn & Nhóm nợ (1–5)**, ảnh hưởng KPI thu hồi nợ và rủi ro kéo nhóm nợ cao nhất theo `REG-07`. |
| **PP-05** | Bỏ sót mốc gia hạn **Giấy biên nhận thế chấp (Giấy đi đường)** chu kỳ 6 tháng và hạn tái tục **Bảo hiểm vật chất ô tô thế chấp**. | Theo dõi thủ công trên Excel cá nhân không có hệ thống cảnh báo đa tầng **T-30 & T-7** gửi Push Notification trực tiếp tới `RM`. | Khách hàng lưu thông trên đường gặp rủi ro pháp lý khi giấy đi đường hết hạn (`REG-05`); tài sản bảo đảm bị gián đoạn bảo hiểm gây rủi ro tín dụng cho ngân hàng. |
| **PP-06** | Rủi ro lộ lọt thông tin `KHCN` khi `RM` lưu file Excel, ảnh chụp màn hình hoặc tin nhắn nháp chứa `CIF`, SĐT, thu nhập, dư nợ trên điện thoại cá nhân. | Thiếu ứng dụng **Online-first** có **Khóa ứng dụng (PIN / Sinh trắc học)**, **Ẩn dữ liệu theo màn hình & Che số liệu tài chính** và **Audit Log**. | Nguy cơ vi phạm nghiêm trọng `REG-01`, `REG-02`, `REG-03`, `REG-04` nếu thiết bị di động bị nhìn trộm ở nơi công cộng hoặc bị thất lạc. |

### 2.3 Khoảng trống Công nghệ & Dữ liệu Hiện tại (Technology & Data Gaps)

- **Chưa có tầng dữ liệu hợp nhất theo vòng đời:** Thiếu mô hình thực thể thống nhất cho phép một bản ghi `Lead` (chưa `CIF`) nâng cấp mượt mà lên `KHCN` (có `CIF` từ Core Banking) và tiếp tục liên kết sang hồ sơ vay (từ LOS) mà vẫn bảo toàn 100% lịch sử cuộc gọi và ghi chú trước đó (`REG-INT-05`).
- **Thiếu lớp trừu tượng hóa tích hợp (Adapter Layer):** Chưa có bộ hợp đồng API chuẩn hóa (**`Mock Core Banking Adapter API`** và **`Mock LOS Adapter API`**) để mô phỏng dữ liệu thực tế ở Phase 1 ngân sách 0đ nhưng vẫn sẵn sàng thay thế bằng kết nối thật ở giai đoạn mở rộng mà không phải viết lại giao diện Mobile/Web.
- **Thiếu cơ chế giám sát tập trung và phân quyền dữ liệu:** Không có lớp kiểm soát **Phân quyền dữ liệu theo RM (`RM Data Isolation`)** kết hợp quyền xem tổng hợp cho `Team Lead`, cũng như thiếu cơ chế thu hồi phiên từ xa (`Remote Session Revoke`) khi nhân viên mất điện thoại.

## 3. Bức tranh Các bên liên quan (Stakeholder Landscape)

### 3.1 Bản đồ Các bên liên quan (BABOK Influence / Interest & RACI Sơ bộ)

| Nhóm bên liên quan | Mức độ Ảnh hưởng | Mức độ Quan tâm | Chiến lược quản lý (BABOK) | Vai trò RACI (Phase 1) | Mối quan tâm & Kỳ vọng chính |
| :--- | :---: | :---: | :--- | :---: | :--- |
| **Chủ dự án (BA / Builder)** *(kiêm Product Owner & Tech Lead)* | Cao | Cao | **Quản lý chặt chẽ (Manage Closely)** | **A / R** | Hoàn thiện bộ tài liệu Pre-Dev đạt chuẩn DoR Gate 4 (100% truy vết từ `01c` đến `11-api-spec.md`), xây dựng thành công Phase 1 Mobile App ngân sách 0đ chạy đủ 8 nhóm tính năng cốt lõi. |
| **Chuyên viên QHKH cá nhân (`RM`)** *(Người dùng chính)* | Trung bình – Cao | Cao | **Quản lý chặt chẽ (Manage Closely)** | **C / I** *(End-User)* | Thao tác cực nhanh trên điện thoại (tạo `Lead` < 30 giây bằng giọng nói, gọi & mở Zalo 1 chạm ngay từ Dashboard/Danh sách), nhận cảnh báo `T-3` và `T-30`/`T-7` đúng giờ, giảm ≥ 50% thời gian rà soát thủ công. |
| **Quản lý nhóm QHKH (`Team Lead`)** *(Người dùng giám sát)* | Cao | Trung bình – Cao | **Giữ hài lòng & Đồng hành (Keep Satisfied / Manage Closely)** | **C / I** *(Supervisor)* | Nắm nhanh số lượng và danh sách `KHCN` sắp đến hạn trả nợ, tỷ lệ xử lý nhắc nợ của từng `RM`, tình trạng gia hạn TSĐB ô tô và tiến độ phễu `Lead` của cả nhóm mà không cần đòi báo cáo Excel thủ công. |
| **Khách hàng cá nhân (`KHCN`) & Khách hàng tiềm năng (`Lead`)** *(Đối tượng thụ hưởng gián tiếp)* | Thấp – Trung bình | Trung bình | **Giữ thông tin & Bảo vệ quyền lợi (Keep Informed)** | **I** | Nhận thông báo nhắc nợ/nhắc hạn **Giấy đi đường** & **Bảo hiểm vật chất ô tô thế chấp** lịch sự, đúng hạn qua Zalo; thông tin định danh, thu nhập và dư nợ được bảo mật tuyệt đối (`REG-01`, `REG-02`); không bị ép mua bảo hiểm (`REG-06`) và được tôn trọng quyền từ chối nhận tin tiếp thị (`Opt-out`). |

### 3.2 Kế hoạch Giao tiếp & Nhu cầu Thông tin theo Từng Nhóm

- **Với Chủ dự án (BA / Builder):** Báo cáo cô đọng theo từng cổng phê duyệt (**Interactive Gate Summary**) sau mỗi mốc tài liệu, kèm kết quả kiểm định tự động `ba-self-verify` và bảng chốt nhanh `Q-xx` để ra quyết định kịp thời.
- **Với nhóm `RM` (góc nhìn thiết kế UX):** Thiết kế hướng tác vụ (Task-oriented), giảm tối đa thao tác gõ phím khi di chuyển, ưu tiên **Icon Gọi nhanh (`tel:`)** và **Icon Zalo nhanh** trên dòng khách hàng trong khi vẫn tuân thủ quy tắc ẩn `CIF`/SĐT khỏi màn hình tổng quan (`REG-INT-03`).
- **Với nhóm `Team Lead`:** Cung cấp góc nhìn tổng hợp (Summary KPI & Danh sách cảnh báo cấp nhóm) theo đúng phân quyền giám sát, hỗ trợ lọc theo `RM` phụ trách và mức độ khẩn cấp (`T-3`, quá hạn **Nhóm nợ (1–5)**, mốc `T-7` TSĐB).
- **Với `KHCN` / `Lead`:** Mọi điểm chạm gửi ra ngoài qua **Mẫu tin nhắn Zalo cá nhân** đều tuân thủ quy chuẩn ngôn từ lịch sự, tối thiểu hóa dữ liệu nhạy cảm (`REG-INT-02`) và chỉ gửi khi không có cờ `Opt-out` (`REG-02`).

## 4. Bức tranh Công nghệ Phù hợp Ngân sách 0đ (Technology Landscape)

### 4.1 Đánh giá Khung phát triển Mobile Cross-platform (Phase 1) & Hướng mở rộng Web (Phase 2)

| Tiêu chí đánh giá | Flutter (Dart) | React Native (TypeScript / Expo) | Nhận xét phù hợp với Retail RM CRM |
| :--- | :--- | :--- | :--- |
| **Chi phí bản quyền** | 0đ (Mã nguồn mở, Google hậu thuẫn). | 0đ (Mã nguồn mở, Meta hậu thuẫn; Expo free-tier). | Cả hai đều đáp ứng tuyệt đối ràng buộc ngân sách 0đ. |
| **Đồng nhất UI & Hiệu ứng Liquid Glass** | Xuất sắc: Tự vẽ toàn bộ UI qua engine **Impeller**, tái tạo chính xác hiệu ứng kính mờ (`BackdropFilter` blur/saturate), gradient và bộ token **IVB Cobalt Liquid Glass** (`#0e70b8`, `#073a5f`, `#38bdf8`, `Plus Jakarta Sans` / `Space Grotesk`) đồng nhất trên cả iOS & Android. | Tốt: Dùng component native của OS, nhưng hiệu ứng kính mờ/đổ bóng nâng cao thường có sai khác nhỏ giữa iOS và Android, cần tinh chỉnh riêng từng nền tảng. | **Flutter có lợi thế rõ rệt** nếu muốn hiện thực hóa đúng bộ token **IVB Cobalt Liquid Glass** (`ivb-cobalt-glass-tokens.css` / `.json`) đã khóa. |
| **Chia sẻ mã nguồn sang Phase 2 Web** | Hỗ trợ Flutter Web từ cùng codebase, nhưng Flutter Web dùng canvas nên kém tối ưu SEO/nhập liệu bảng biểu nặng so với web truyền thống (dù chấp nhận được cho internal admin portal). | **Lợi thế lớn cho Phase 2 Web:** Cùng ngôn ngữ TypeScript/React, dễ tái sử dụng logic nghiệp vụ, DTO, validation và state management sang Next.js/React Web ở Phase 2. | Nếu ưu tiên đồng bộ hệ sinh thái JavaScript/TypeScript xuyên suốt Mobile Phase 1 + Web Phase 2 + Backend Node.js, **React Native (Expo)** rất gọn; nếu ưu tiên UI Mobile mượt và đồng nhất tuyệt đối, **Flutter** vượt trội hơn. |
| **Tích hợp Native (Biometric, Keychain/Keystore, Speech-to-Text, `tel:`)** | Hệ sinh thái plugin chín muồi trên `pub.dev`: `local_auth`, `flutter_secure_storage`, `speech_to_text`, `url_launcher`, `share_plus`, `firebase_messaging`. | Hệ sinh thái mạnh trên `npm`/Expo: `expo-local-authentication`, `expo-secure-store`, `expo-speech-recognition` / `@react-native-voice/voice`, `Linking`, `Share`, `@react-native-firebase/messaging`. | Cả hai đều có đủ thư viện miễn phí, ổn định cho toàn bộ 8 nhóm tính năng Phase 1. |

**Khuyến nghị sơ bộ:** Cả **Flutter** và **React Native (Expo + TypeScript)** đều đáp ứng tốt Phase 1 ngân sách 0đ. Dự án nên chốt sớm lựa chọn khung công nghệ chính tại bảng `Q-01` (ưu tiên **Flutter** nếu đặt trọng tâm vào độ mượt UI Cobalt Liquid Glass trên di động, hoặc **React Native + TypeScript** nếu muốn tái sử dụng tối đa mã nguồn TypeScript cho Phase 2 Web và Backend).

### 4.2 Kiến trúc Backend, Dữ liệu & Tích hợp Giả lập Ngân sách 0đ

Để đáp ứng đồng thời ràng buộc **ngân sách 0đ**, **Kiến trúc trực tuyến ưu tiên (`Online-first`)**, **Phân quyền dữ liệu theo RM (`RM Data Isolation`)** và sẵn sàng dùng chung cho Phase 2 Web, kiến trúc tham chiếu đề xuất gồm 4 tầng gọn nhẹ:

1. **Tầng Database & Auth (Supabase PostgreSQL Free-tier — 0đ):** Cung cấp 500 MB PostgreSQL, 50.000 người dùng hoạt động/tháng, xác thực JWT tích hợp sẵn và đặc biệt là cơ chế **PostgreSQL Row Level Security (RLS)** giúp thực thi **`RM Data Isolation`** ngay ở tầng cơ sở dữ liệu (mỗi `RM` chỉ truy vấn được bản ghi có `rm_id = auth.uid()`, còn `Team Lead` được phép đọc tập hợp bản ghi thuộc `team_id` của mình). *Lưu ý vận hành free-tier:* Dự án Supabase miễn phí tự tạm dừng sau 7 ngày không có truy cập — có thể khắc phục bằng job health-check nhẹ mỗi sáng lúc 07:55 trước khi chạy job nhắc lịch 08:00.
2. **Tầng Backend REST API (OpenAPI 3.0):** Triển khai trên Render / Railway / Fly.io hoặc Supabase Edge Functions (500.000 lượt gọi/tháng miễn phí), cung cấp REST API dùng chung cho cả Mobile (Phase 1) và Web (Phase 2). Mọi endpoint nhạy cảm (xem Chi tiết KH, bỏ che Lương/Dư nợ, sao chép mẫu tin Zalo) đều bắt buộc xác thực JWT + RBAC và ghi nhận **Audit Log** (`REG-03`, `REG-04`).
3. **Lớp tích hợp giả lập theo Adapter Pattern:**
   - **`Mock Core Banking Adapter API`:** Cung cấp các endpoint giả lập đồng bộ theo `CIF` (trả về trạng thái **Hồ sơ sau tạo CIF** và **Danh mục 4 nhóm sản phẩm**: Khoản vay, Thẻ tín dụng, Tiền gửi/Tiết kiệm, Bảo hiểm Bancassurance).
   - **`Mock LOS Adapter API`:** Cung cấp các endpoint giả lập đồng bộ khoản vay tại IVB (trả về **Hồ sơ năng lực tài chính & pháp lý (LOS)** gồm Mức lương/thu nhập, Tình trạng pháp lý, Tình trạng tài chính, Dư nợ, **Nhóm nợ (1–5)**, **Lịch trả nợ** và thông tin TSĐB ô tô).
   - **Cơ chế Nhập tay & Import Excel/CSV:** Bổ sung song song cho phép `RM` tạo mới `Lead` ngay trên App và Chủ dự án nạp bộ dữ liệu thử nghiệm thực tế cho 100% kịch bản kiểm thử (`T-3`, `T-30`, `T-7`, `Nhóm nợ 1–5`).
4. **Hệ thống giao diện (UI Design Tokens):** Kế thừa trực tiếp bộ **IVB Cobalt Liquid Glass Design System** (`ivb-cobalt-glass-tokens.css` và `ivb-cobalt-glass-tokens.json`) đã lưu trong kho dự án, đảm bảo tính nhất quán khi bước sang `10-ui-spec.md` và `10b` Prototype HTML từng Module.

### 4.3 Phân tích Chuyên sâu 5 Bài toán Kỹ thuật Đặc thù trên Mobile OS

| Hạng mục kỹ thuật | Giới hạn thực tế của iOS / Android & Nền tảng thứ 3 | Giải pháp thiết kế đề xuất (Ngân sách 0đ & Chuẩn tuân thủ) |
| :--- | :--- | :--- |
| **1. Gọi nhanh (`tel:`) & `Lịch sử cuộc gọi & Ghi chú sau gọi`** | **iOS chặn tuyệt đối** ứng dụng bên thứ 3 đọc Call Log gốc và thời lượng cuộc gọi thực tế vì chính sách quyền riêng tư của Apple. Android có quyền `READ_CALL_LOG` nhưng Google Play kiểm duyệt rất khắt khe (thường từ chối ứng dụng CRM không phải trình gọi mặc định). | Khi `RM` bấm **icon Gọi nhanh** (trên dòng KH tại Dashboard/Danh sách hoặc trong Chi tiết KH), App gọi `tel:{so_dien_thoai}` (lấy SĐT từ bộ nhớ RAM/API phiên hiện tại mà không hiển thị text SĐT ra màn hình danh sách), đồng thời lưu một cờ phiên gọi tạm (`pending_call_context = {customer_id, started_at}`). Ngay khi `RM` kết thúc cuộc gọi và quay lại App (bắt sự kiện `AppLifecycleState.resumed` sau > 5 giây), App tự động bật **Popup Ghi chú sau gọi** (chọn kết quả cuộc gọi + nhập text hoặc bấm mic **Ghi chú giọng nói**) và lưu vào bảng `CallLog`. |
| **2. `Ghi chú giọng nói` (`Voice-to-Text Note`)** | Speech-to-Text native (`SFSpeechRecognizer` trên iOS, `SpeechRecognizer` trên Android) hỗ trợ tiếng Việt miễn phí, nhưng giới hạn mỗi phiên nhận dạng liên tục **tối đa khoảng 60 giây** và cần mạng ổn định để đạt độ chính xác cao (trừ khi máy đã tải gói ngôn ngữ offline). | Thiết kế luồng bấm giữ/bấm bật mic ghi chú ngắn (≤ 60 giây/lượt, hiển thị đồng hồ đếm ngược và văn bản nhận dạng theo thời gian thực để `RM` sửa lỗi chính tả ngay lập tức). Tuyệt đối **không ghi tệp âm thanh xuống bộ nhớ máy hay tải lên máy chủ**, chỉ lưu chuỗi văn bản đã xác nhận nhằm tuân thủ `REG-02` và `REG-INT-05`. |
| **3. `Mẫu tin nhắn Zalo cá nhân` (Deep Link / Share Sheet)** | Liên kết `https://zalo.me/{so_dien_thoai}` cho phép mở thẳng khung chat Zalo cá nhân với khách hàng, nhưng **Zalo cá nhân không hỗ trợ tham số truyền sẵn nội dung tin nhắn (`prefill text`)** vào ô nhập chat để chống spam. Nếu dùng OS Share Sheet (`share_plus` / `Share`), người dùng phải tự chọn lại người nhận trong danh sách Zalo. | Kết hợp cơ chế **2 chế độ linh hoạt 1 chạm**: (Mặc định) Bấm **icon Zalo** → App hiển thị hộp thoại xem trước **Mẫu tin nhắn Zalo cá nhân** đã điền sẵn biến `{{ten_kh}}`, `{{so_tien_ky}}`, `{{ngay_den_han}}` (đã loại bỏ PII nhạy cảm theo `REG-INT-02`) → `RM` bấm **"Copy & Mở Zalo"** (tự động copy vào Clipboard + mở `https://zalo.me/{sdt}` để `RM` chỉ cần Dán & Gửi), kèm nút phụ **"Chia sẻ qua Share Sheet"**. Khi quay lại App, hiển thị nhắc xác nhận **"Đã gửi thành công"** để ghi `ReminderLog`. |
| **4. Job quét tự động 08:00 & Push Notification (`T-3`, `T-30`, `T-7`)** | Trên Firebase Spark (0đ), Cloud Functions không hoạt động miễn phí; cần một trình lập lịch (Cron) miễn phí để quét dữ liệu mỗi sáng lúc 08:00 giờ Việt Nam (UTC+7). | Dùng **Firebase Cloud Messaging (FCM HTTP v1 API)** — hoàn toàn miễn phí và không giới hạn số lượng tin thông thường cho cả Android và iOS (qua APNs). Kết hợp **Supabase `pg_cron` + Edge Function** (hoặc **GitHub Actions Scheduled Workflow** chạy lúc `01:00 UTC` = `08:00 ICT`) để quét toàn bộ lịch trả nợ (`T-3`), **Giấy đi đường** & **Bảo hiểm ô tô** (`T-30`, `T-7`), sinh bản ghi thông báo trong DB và đẩy FCM tới đúng `RM` và tổng hợp cho `Team Lead` (`REG-INT-01`). |
| **5. Bảo mật Di động (`Online-first`, `Secure Storage`, `App Lock`, `Screen-level Privacy`)** | Lưu JWT hoặc dữ liệu khách hàng trong `SharedPreferences` / `AsyncStorage` dạng thuần sẽ dễ bị trích xuất khi mất máy. Việc hiển thị `CIF`, SĐT, Lương, Dư nợ trên màn hình công cộng tạo nguy cơ nhìn trộm vai (shoulder surfing). | (a) Chỉ lưu Access/Refresh Token và hash mã PIN 6 số trong **Secure Storage (`iOS Keychain` / `Android Keystore`)** (`REG-04`). (b) Dữ liệu `KHCN`/LOS chỉ giữ trên RAM trong phiên hoạt động (**`Online-first`**), xóa trắng khỏi bộ nhớ khi khóa App/đăng xuất (`REG-02`). (c) Tự động khóa App bằng **PIN 6 số / FaceID / TouchID** sau **5 phút nhàn rỗi** và hỗ trợ **Remote Session Revoke** từ máy chủ (`REG-03`). (d) UI tuân thủ tuyệt đối `REG-INT-03`: ẩn hoàn toàn `CIF` & SĐT ở Dashboard/Danh sách KH, hiển thị đầy đủ không mask SĐT trong Chi tiết KH, và dùng component `MaskedField` che mặc định Mức lương/Thu nhập & Dư nợ (nhấn xem ghi **Audit Log**, tự che lại sau 30 giây). |

## 5. Ràng buộc Pháp lý & Nội bộ (Regulatory & Compliance Findings)

Bảng dưới đây ánh xạ đầy đủ **13/13 quy định Active `[Verified]`** từ `01c-regulations.md` v1.3 vào hiện trạng và yêu cầu định hướng cho Phase 1:

| Mã REG | Văn bản / Khung quy định gốc | Khoảng trống hiện trạng (AS-IS Gap) | Yêu cầu định hướng thiết kế giải pháp (Phase 1) |
| :---: | :--- | :--- | :--- |
| **`REG-01`** | Luật Các tổ chức tín dụng số `32/2024/QH15` (Điều 13 — Bảo mật thông tin) | Dữ liệu `KHCN` nằm trong file Excel/Note cá nhân, không phân tách quyền truy cập, không có nhật ký kiểm soát người xem. | Áp dụng **`RM Data Isolation`**, ẩn `CIF` & SĐT khỏi màn hình tổng quan, che mặc định Lương & Dư nợ từ LOS, ghi **Audit Log** mọi lượt mở xem chi tiết, bỏ che số liệu và sao chép tin nhắn. |
| **`REG-02`** | Luật Bảo vệ dữ liệu cá nhân số `91/2025/QH15` & Nghị định `356/2025/NĐ-CP` *(thay thế NĐ `13/2023/NĐ-CP` từ `01/01/2026`)* | Lưu dữ liệu nhạy cảm dạng plaintext trên máy cá nhân; chưa quản lý trạng thái đồng ý/từ chối nhận tin chăm sóc của `Lead` & `KHCN`; rủi ro chèn thừa PII khi nhắn tin thủ công. | Vận hành **`Online-first`** + TLS 1.3; **`Voice-to-Text Note`** chỉ lưu văn bản (không lưu file ghi âm); loại bỏ PII thừa khỏi **Mẫu tin nhắn Zalo cá nhân**; bổ sung cờ **`Opt-out`** cho cả `Lead` và `KHCN`. |
| **`REG-03`** | Thông tư `09/2020/TT-NHNN` (An toàn hệ thống thông tin ngân hàng) | Không có lớp khóa riêng cho dữ liệu CRM trên điện thoại, không vô hiệu hóa được phiên truy cập khi mất thiết bị. | Tích hợp **`App Lock`** (PIN 6 số / Sinh trắc học), **Session Timeout 5 phút**, hỗ trợ **`Remote Session Revoke`** và lưu **Audit Log** truy xuất hồ sơ `Lead`/`KHCN`/LOS. |
| **`REG-04`** | Thông tư `50/2024/TT-NHNN` *(SĐBS bởi `77/2025/TT-NHNN` — Bảo mật dịch vụ trực tuyến)* | Nguy cơ lưu thông tin đăng nhập không mã hóa và thiếu cơ chế giám sát lượt truy cập API chi tiết khách hàng. | Lưu token/PIN trên **Secure Storage (`Keychain`/`Keystore`)**, xác thực toàn bộ API (`Mock Core Banking Adapter API` & `Mock LOS Adapter API`) bằng JWT + RBAC, không cache dữ liệu KH ở tầng public/CDN, ghi log mọi lượt gọi API chi tiết KH. |
| **`REG-05`** | Luật Trật tự, an toàn giao thông đường bộ số `36/2024/QH15` (Điều 56) & Nghị định `21/2021/NĐ-CP` | `RM` theo dõi hạn **Giấy biên nhận thế chấp (Giấy đi đường)** rời rạc trên Excel, dễ quên nhắc KH gia hạn trước khi hết hiệu lực. | Quản lý bắt buộc `Ngày cấp`, `Chu kỳ hiệu lực` (mặc định 6 tháng) và `Ngày hết hạn` trên từng **Khoản vay mua ô tô**, kích hoạt cảnh báo tự động `T-30` & `T-7`. |
| **`REG-06`** | Luật Các tổ chức tín dụng số `32/2024/QH15` (Điều 15 khoản 5) & Nghị định `21/2021/NĐ-CP` | Ghi chú bảo hiểm thủ công thiếu kiểm soát ngôn từ nhắc tái tục, dễ gây hiểu nhầm ép khách hàng mua bảo hiểm qua ngân hàng. | Trường **Công ty bảo hiểm** cho phép nhập tự do / chọn nhiều nhà cung cấp (không khóa cứng 1 đối tác); mẫu tin nhắc tái tục **Bảo hiểm vật chất ô tô thế chấp** tuyệt đối không chứa nội dung ép mua qua ngân hàng. |
| **`REG-07`** | Thông tư `31/2024/TT-NHNN` (Phân loại tài sản có — 5 nhóm nợ) | `RM` khó nắm kịp thời **Số ngày quá hạn (DPD)** và cảnh báo nguy cơ kéo nhóm nợ cao nhất cho toàn bộ dư nợ của một `KHCN`. | Hiển thị rõ **Nhóm nợ (1–5)** và **DPD** trên màn hình **Khoản vay** và **Lịch trả nợ**; ưu tiên sắp xếp danh sách **Nhắc nợ tự động T-3** và gắn cờ cảnh báo nguy cơ chuyển nhóm nợ cho `RM` và `Team Lead`. |
| **`REG-08`** | Thông tư `39/2016/TT-NHNN` *(SĐBS bởi `06/2023/TT-NHNN` & `12/2024/TT-NHNN` — Hoạt động cho vay)* | Thông tin đánh giá năng lực pháp lý và khả năng tài chính trả nợ nằm cô lập trên LOS, `RM` không tra cứu nhanh được khi chăm sóc sau vay. | Đồng bộ chỉ đọc (`Read-only`) **Hồ sơ năng lực tài chính & pháp lý (LOS)** qua `Mock LOS Adapter API` ở Giai đoạn 3 (Mức lương/thu nhập, Tình trạng pháp lý, Tình trạng tài chính, Dư nợ, Lịch trả nợ tại IVB). |
| **`REG-INT-01`** | Khung quy tắc nhắc nợ định kỳ `T-3` & Cảnh báo TSĐB ô tô (`T-30` & `T-7`) *(Giả lập)* | Không có công cụ quét tự động hằng ngày để báo số lượng và danh sách KH đến hạn kỳ này. | Xây dựng job quét hằng ngày lúc **08:00**, gửi Push Notification (FCM) + badge đếm số lượng trên Dashboard `RM` và báo cáo tổng hợp cho `Team Lead`. |
| **`REG-INT-02`** | Khung quy chuẩn nội dung **Mẫu tin nhắn Zalo cá nhân** *(Giả lập)* | `RM` tự gõ tay tin nhắn Zalo nên thiếu nhất quán, mất thời gian và không lưu vết thời điểm đã nhắc nợ. | Thiết lập bộ Template cố định có biến động (`{{ten_kh}}`, `{{ngay_den_han}}`, `{{so_tien_ky}}`), cấm chèn PII/LOS nhạy cảm, lưu `ReminderLog` (thời điểm Copy/Mở Zalo & xác nhận đã gửi). |
| **`REG-INT-03`** | Khung chính sách Hiển thị CIF/SĐT theo màn hình, Che Lương/Dư nợ, Khóa App & RBAC 2 vai trò *(Giả lập)* | Màn hình danh sách dễ lộ `CIF`/SĐT; số liệu thu nhập/dư nợ hiển thị trần; thiếu phân tách 2 vai trò `RM` và `Team Lead`. | Dashboard & Danh sách KH ẩn hoàn toàn `CIF` & SĐT, giữ cặp **icon Gọi nhanh (`tel:`) + icon Zalo nhanh**; Chi tiết KH hiện đầy đủ `CIF` & SĐT (**không mask SĐT**), che mặc định Lương & Dư nợ kèm **Audit Log** và tự che lại sau 30 giây; **App Lock PIN 6 số / Sinh trắc học (5 phút)**; RBAC 2 vai trò (`RM` + `Team Lead`). |
| **`REG-INT-04`** | Khung quy định chu kỳ cấp **Giấy biên nhận thế chấp (Giấy đi đường)** *(Giả lập)* | Chu kỳ gia hạn 6 tháng đôi khi có ngoại lệ (3 tháng hoặc 12 tháng) nhưng file Excel tính tay dễ sai công thức ngày hết hạn. | Trường `chu_ky_giay_di_duong_thang` mặc định `6` (cho phép chỉnh `1–12`), tự động tính `ngay_het_han = ngay_cap + chu_ky` và lưu lịch sử từng lần gia hạn. |
| **`REG-INT-05`** | Khung quản trị **Hành trình 3 giai đoạn (Lead → CIF → LOS)** & **Ghi chú giọng nói** *(Giả lập)* | Khách hàng ở giai đoạn `Lead` bị tách rời với hồ sơ sau khi mở `CIF` và giải ngân vay, gây đứt gãy lịch sử chăm sóc. | Thiết kế thực thể `Customer` nâng cấp liên tục `STAGE_1_LEAD` → `STAGE_2_CIF_CORE` → `STAGE_3_IVB_LOAN_LOS` không tạo bản ghi trùng, bảo toàn toàn bộ lịch sử ghi chú & cuộc gọi; Speech-to-Text native chỉ lưu text, không lưu audio; dữ liệu đồng bộ Core/LOS ở chế độ chỉ đọc (`Read-only`). |

## 6. Tổng hợp Phát hiện Trọng yếu & Rủi ro Sơ bộ (Key Findings & Early Risks)

### 6.1 Các Phát hiện Trọng yếu (Key Findings Summary)

| STT | Phát hiện trọng yếu (Finding) | Hàm ý đối với Thiết kế & Phân tích (Implication) | Mức ưu tiên |
| :-: | :--- | :--- | :---: |
| **F-01** | Các giải pháp Enterprise CRM (Salesforce, Creatio, Dynamics) quá tốn kém và cồng kềnh, trong khi thói quen thực tế của `RM` đang phụ thuộc vào Excel/Note/Zalo cá nhân. | **Retail RM CRM** phải thắng ở tốc độ thao tác (tạo `Lead` < 30 giây, gọi/Zalo 1 chạm) và đi sâu vào nghiệp vụ đặc thù **Khoản vay mua ô tô** + **Nhắc nợ tự động T-3**. | **Rất cao** |
| **F-02** | Đứt gãy dữ liệu giữa `Lead` (GĐ1), Core Banking (GĐ2) và LOS (GĐ3) là nguyên nhân gốc gây giảm năng suất `RM` và bỏ lỡ cơ hội bán chéo. | Thiết kế một mô hình thực thể khách hàng thống nhất theo **Hành trình khách hàng 3 giai đoạn** (`REG-INT-05`) kèm cặp **Adapter API giả lập** chuẩn OpenAPI 3.0. | **Rất cao** |
| **F-03** | Hệ điều hành iOS chặn đọc Call Log gốc và Zalo cá nhân không hỗ trợ truyền sẵn nội dung tin nhắn qua deep link. | Bắt buộc thiết kế cơ chế **Popup Ghi chú sau gọi** dựa trên sự kiện `AppLifecycleState.resumed` và luồng **1 chạm Copy Clipboard + mở `zalo.me/{sdt}` / Share Sheet** kèm xác nhận lưu `ReminderLog`. | **Rất cao** |
| **F-04** | Speech-to-Text native hỗ trợ tiếng Việt miễn phí nhưng giới hạn ~60 giây/phiên và tiềm ẩn rủi ro pháp lý nếu lưu file ghi âm (`REG-02`). | Khóa thiết kế **Ghi chú giọng nói** cho các ghi chú ngắn ≤ 60 giây, hiển thị text thời gian thực để sửa trước khi lưu và tuyệt đối không lưu tệp âm thanh (`REG-INT-05`). | **Cao** |
| **F-05** | Quy tắc kép **Ẩn dữ liệu theo màn hình & Che số liệu tài chính** (`REG-INT-03`) giải quyết được mâu thuẫn giữa bảo mật (`REG-01`–`REG-04`) và tốc độ gọi/nhắn tin của `RM`. | Tách rõ quyền hiển thị theo màn hình (Dashboard/Danh sách ẩn `CIF`/SĐT nhưng giữ icon Gọi/Zalo; Chi tiết KH hiện đầy đủ SĐT không mask và che mặc định Lương/Dư nợ kèm Audit Log 30 giây). | **Rất cao** |
| **F-06** | Cặp hạ tầng miễn phí **Supabase PostgreSQL (RLS) + FCM HTTP v1 + Cron 08:00** đáp ứng trọn vẹn bài toán ngân sách 0đ và sẵn sàng dùng chung cho Phase 2 Web. | Chuẩn hóa REST API dùng chung từ Phase 1, áp dụng RLS để khóa chặt **`RM Data Isolation`** và thiết lập job 08:00 cho `REG-INT-01`. | **Cao** |
| **F-07** | Quy định cấm ép bán bảo hiểm (`REG-06`) và quy tắc kéo nhóm nợ cao nhất (`REG-07`) tác động trực tiếp đến cấu trúc dữ liệu và mẫu tin nhắn. | Không khóa cứng 1 công ty bảo hiểm trong danh mục TSĐB ô tô; hiển thị rõ **Nhóm nợ (1–5)** và **DPD** để ưu tiên xử lý nợ có nguy cơ chuyển nhóm. | **Cao** |
| **F-08** | Dự án đã có sẵn bộ token **IVB Cobalt Liquid Glass Design System** (`ivb-cobalt-glass-tokens.css` / `.json`) trên Google Drive. | Tận dụng trực tiếp bộ token này ở pha `10-ui-spec.md` và `10b` Prototype HTML từng Module (đồng thời cân nhắc ưu thế hiển thị của **Flutter** khi hiện thực hóa ứng dụng thật). | **Trung bình** |

### 6.2 Rủi ro Sơ bộ (Early Risks)

| Mã rủi ro | Mô tả rủi ro | Mức độ | Hướng giảm thiểu (Mitigation) |
| :---: | :--- | :---: | :--- |
| **RSK-01** | **Rủi ro `RM` bỏ qua bước bấm xác nhận "Đã gửi Zalo"** sau khi chuyển sang ứng dụng Zalo cá nhân, làm sai lệch báo cáo tỷ lệ hoàn thành nhắc nợ của `Team Lead`. | Cao | Khi `RM` quay lại App từ Zalo, tự động bật hộp thoại nhỏ 1 chạm ("Bạn đã gửi tin nhắc nợ cho [Tên KH] chưa? — Đã gửi / Chưa gửi") để tối đa hóa tỷ lệ ghi nhận `ReminderLog`. |
| **RSK-02** | **Rủi ro Supabase Free-tier tự tạm dừng (pause)** sau 7 ngày không có truy cập trong quá trình phát triển/demo cá nhân. | Trung bình | Cài đặt một tác vụ định kỳ nhẹ (GitHub Actions ping health-check trước job 08:00) hoặc cung cấp script Docker PostgreSQL cục bộ dự phòng. |
| **RSK-03** | **Rủi ro nhận dạng giọng nói tiếng Việt sai thuật ngữ chuyên ngành ngân hàng** (`CIF`, `LOS`, `TSĐB`, tên riêng KH) trong môi trường ồn ngoài hiện trường. | Trung bình | Luôn hiển thị hộp văn bản cho `RM` chỉnh sửa nhanh trước khi bấm Lưu; cung cấp thêm các thẻ chọn nhanh (Quick Tags) cho trạng thái cuộc gọi và sản phẩm quan tâm. |
| **RSK-04** | **Rủi ro rò rỉ dữ liệu khách hàng trong bộ nhớ đệm (Clipboard)** sau khi `RM` bấm Copy **Mẫu tin nhắn Zalo cá nhân**. | Trung bình | Đảm bảo mẫu tin nhắn tuyệt đối không chứa CCCD, full số tài khoản, lương hay tổng dư nợ (`REG-INT-02`), và tự động cảnh báo/làm sạch clipboard nếu hệ điều hành hỗ trợ sau khi xác nhận gửi. |

### 6.3 Quyết định Định hướng Đã Chốt tại Gate 02 (`Q-01`–`Q-03` — `[APPROVED]`)

| Mã | Hạng mục định hướng | Quyết định đã chốt (2026-12-20) | Hàm ý cho `03-problem-definition.md` & `04-solution-proposal.md` |
| :-: | :--- | :--- | :--- |
| **`Q-01`** | Khung Mobile Cross-platform Phase 1 | **Phương án A — `Flutter (Dart)`** | Đồng nhất tuyệt đối giao diện **IVB Cobalt Liquid Glass** trên iOS & Android bằng engine Impeller; REST API dùng chung OpenAPI 3.0 cho Phase 2 Web. |
| **`Q-02`** | Hạ tầng lưu trữ & Job 08:00 ngân sách 0đ | **Phương án A — `Supabase Free-tier (PostgreSQL + RLS) + FCM + Cron 08:00`** | Thực thi **`RM Data Isolation`** ngay tại PostgreSQL RLS, bắn Push Notification miễn phí qua FCM HTTP v1 lúc 08:00 và kèm health-check nhẹ tránh tự tạm dừng sau 7 ngày. |
| **`Q-03`** | Cơ chế xác nhận đã gửi sau khi Copy & Mở Zalo (`RSK-01`) | **Phương án A — Tự bật popup xác nhận 1 chạm** | Ngay khi `RM` quay lại App từ Zalo cá nhân, bật hộp thoại xác nhận 1 chạm ("Đã gửi / Chưa gửi") để ghi nhận chính xác `ReminderLog` theo `REG-INT-02`. |

## 7. Đề xuất Bước tiếp theo (Recommended Next Steps)

1. Trình bày kết quả nghiên cứu tại **Gate 02 (`02-research-report.md`)** để Chủ dự án (BA) phê duyệt và chốt tùy chọn định hướng `Q-01`–`Q-03` (nếu muốn khóa sớm).
2. Sau khi được phê duyệt (`[APPROVED]`), cập nhật `approvals.md` và chuyển sang mốc tiếp theo trong **Mode 2 (BABOK v3)**: **`03-problem-definition.md`** (`ba-problem-definition` — xây dựng Problem Statement, 5 Whys, sơ đồ xương cá Fishbone, SWOT và Ma trận Tác động dựa trên 6 điểm đau `PP-01`–`PP-06`).

---
*Tạo bởi `ba-research` trong `ba-pipeline` v2.8 ngày 2026-12-20 — Tuân thủ SSOT `01c-glossary.md` v1.3 & `01c-regulations.md` v1.3.*
