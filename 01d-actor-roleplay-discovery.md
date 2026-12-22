---
project: Retail RM CRM
slug: retail-rm-crm
phase: 01d-actor-roleplay
artifact: 01d-actor-roleplay-discovery.md
version: 1.0
status: approved
doc_language: vi
source_intake: intake.md (v2.4)
ssot_refs:
  - 01c-glossary.md (v1.3)
  - 01c-regulations.md (v1.3)
date: 2026-12-21
---

# 01d - Nghiên cứu Đóng vai Tác nhân & Khám phá Outside-In (Actor Roleplay Discovery)

- **Dự án:** **Retail RM CRM** (`retail-rm-crm`) | **Chế độ:** Mode 2 — Enterprise / Banking (Mô phỏng khối Retail Banking — IVB)
- **Đầu vào đối chiếu:** `01-intake.md` (v2.4 — `approved`), `01c-glossary.md` (v1.3 — `approved`), `01c-regulations.md` (v1.3 — `approved`)
- **Mục tiêu:** Đánh giá độc lập theo hướng **Outside-In** để xác định ứng dụng Mobile CRM Phase 1 đang giải quyết **vai trò gì**, phát hiện sớm **hiệu ứng lệch trọng tâm (Tunnel Vision)** trong `01-intake.md`, bóc tách điểm đau thực tế của từng tác nhân và đề xuất điều chỉnh phạm vi theo **MoSCoW** tuân thủ **ngân sách 0đ** cùng **13/13 quy định `REG-xx` / `REG-INT-xx`**.

### Tóm tắt bối cảnh & Tác nhân trích xuất từ `01-intake.md` (v2.4)

- **Domain:** Ngân hàng Bán lẻ (**Retail Banking** — mô phỏng nghiệp vụ IVB).
- **Tác nhân chính (Primary):** **Chuyên viên QHKH cá nhân (`RM`)** — sử dụng hàng ngày trên Mobile App (iOS & Android) để quản lý **Hành trình khách hàng 3 giai đoạn** (`Lead` → `KHCN` đã có `CIF` đồng bộ Core Banking → `KHCN` có khoản vay đồng bộ LOS).
- **Tác nhân thứ cấp (Secondary):** **Quản lý nhóm QHKH (`Team Lead`)** (xem báo cáo tổng hợp & danh sách KH đến hạn của cả nhóm), **Khách hàng cá nhân (`KHCN`)** (đối tượng thụ hưởng chăm sóc & nhận **Mẫu tin nhắn Zalo cá nhân**), và **Chủ dự án (BA / Builder)**.
- **Phạm vi In-Scope hiện tại:** 8 nhóm tính năng cốt lõi (tạo **Khách hàng tiềm năng (`Lead`)** + **Ghi chú giọng nói (`Voice-to-Text Note`)**, hồ sơ & ghi chú, **Lịch sử cuộc gọi & Ghi chú sau gọi**, **Hồ sơ sau tạo CIF** & đồng bộ **Bộ điều hợp Core Banking giả lập**, đồng bộ **Bộ điều hợp LOS giả lập**, **Lịch trả nợ**, theo dõi đặc thù **Khoản vay mua ô tô** với **Giấy biên nhận thế chấp (Giấy đi đường)** & **Bảo hiểm vật chất ô tô thế chấp**, **Nhắc nợ tự động T-3** & **Mẫu tin nhắn Zalo cá nhân**).
- **Ràng buộc & Out-of-Scope:** Phase 1 chỉ triển khai **Mobile App**, **ngân sách 0đ**, dùng **Mock Core Banking Adapter API** & **Mock LOS Adapter API**; **Out-of-Scope** gồm Website (Phase 2), kết nối Core/LOS sản xuất, kênh Zalo doanh nghiệp trả phí, phê duyệt tín dụng, hạch toán Core và tạo CIF mới trực tiếp trên App; bắt buộc tuân thủ **Kiến trúc trực tuyến ưu tiên (`Online-first`)**, **Ẩn dữ liệu theo màn hình & Che số liệu tài chính**, **Khóa ứng dụng (PIN / Sinh trắc học)** và **Phân quyền dữ liệu theo RM (`RM Data Isolation`)**.

## 1. Kiểm toán Toàn cảnh Vai trò ngoài đời (Outside-In Portfolio Audit)

Để tránh bị trói buộc vào phạm vi đã viết sẵn trong `01-intake.md`, bảng dưới đây quét **toàn bộ danh mục công việc và áp lực KPI thực tế** mà một **Chuyên viên QHKH cá nhân (`RM`)** và **Quản lý nhóm QHKH (`Team Lead`)** tại khối bán lẻ ngân hàng thương mại (như IVB) phải gánh hàng tháng, sau đó mới đối chiếu ngược lại `01-intake.md`.

### 1.1. Danh mục mảng việc & sản phẩm thực tế của Chuyên viên QHKH cá nhân (`RM`)

| STT | Mảng việc / Dòng sản phẩm thực tế | Tỷ trọng thời gian & áp lực KPI (ước tính) | Công việc cốt lõi ngoài đời của RM | Đối chiếu `01-intake.md` v2.4 | Nhãn kiểm toán |
| :-: | :--- | :-: | :--- | :--- | :-: |
| 1 | **Vay mua bất động sản / Xây sửa nhà (TSĐB là BĐS)** | **25–30%** | Tư vấn hạn mức, thẩm định sơ bộ thu nhập/DSR, theo dõi tiến độ định giá TSĐB, công chứng, đăng ký giao dịch bảo đảm, nhắc **bảo hiểm cháy nổ bắt buộc** & tái định giá định kỳ, nhắc nợ hàng tháng. | Chỉ xuất hiện chung trong nhóm "Khoản vay" đồng bộ từ LOS; chưa có mốc theo dõi TSĐB BĐS (bảo hiểm cháy nổ, lịch tái định giá). | `Blind Spot` |
| 2 | **Tiền gửi / Tiết kiệm & CASA (Huy động vốn)** | **20–25%** | Chăm sóc KH gửi tiết kiệm, theo dõi **sổ tiết kiệm sắp đáo hạn** (T-7 / T-3) để mời tái tục và giữ vốn cuối tháng/quý, theo dõi biến động số dư CASA lớn để tư vấn chuyển đổi kỳ hạn. | Mới dừng ở hiển thị danh mục sản phẩm đang dùng từ Core Banking; **hoàn toàn chưa có cảnh báo đáo hạn sổ tiết kiệm**. | `Blind Spot` |
| 3 | **Khoản vay mua ô tô (`Auto Loan`)** | **15–20%** | Tiếp nhận Lead từ showroom/saler xe, tư vấn gói vay, hoàn thiện hồ sơ giải ngân, nhắc nợ định kỳ, theo dõi **Giấy biên nhận thế chấp (Giấy đi đường)** 6 tháng/lần và **Bảo hiểm vật chất ô tô thế chấp** hàng năm. | Có hẳn 1 nhóm tính năng riêng (Mục 5.7), quy tắc `REG-05`, `REG-06`, `REG-INT-04` và cảnh báo 2 mốc `T-30 & T-7` rất chi tiết. | `Over-focused` |
| 4 | **Thẻ tín dụng (`Credit Card`)** | **12–15%** | Mở thẻ cho KH mới hoặc bán chéo KH hiện hữu, theo dõi trạng thái in/giao thẻ, **nhắc KH kích hoạt & chi tiêu giao dịch đầu tiên** (để tính KPI), nhắc ngày đến hạn thanh toán sao kê tránh phí phạt/quá hạn. | Chỉ xuất hiện là 1 trong 4 nhóm sản phẩm đồng bộ từ Core Banking; **chưa có theo dõi trạng thái kích hoạt thẻ và ngày đến hạn sao kê**. | `Blind Spot` |
| 5 | **Phát triển `Lead`, Follow-up & Bán chéo (`Cross-sell`)** | **10–15%** | Tạo nhanh thông tin **Khách hàng tiềm năng (`Lead`)** khi đi thị trường, đặt **lịch hẹn gọi lại (`Next Follow-up`)**, theo dõi **Hồ sơ sau tạo CIF** và lọc KH mới dùng 1 sản phẩm để chào bán chéo. | Đã có GĐ1 tạo Lead + **Ghi chú giọng nói (`Voice-to-Text Note`)** và GĐ2 **Hồ sơ sau tạo CIF**, nhưng **thiếu lịch nhắc hẹn gọi lại (`Next Action`)** và **gợi ý/lọc khoảng trống bán chéo**. | `Covered` |
| 6 | **Bảo hiểm (`Bancassurance`) & Vay tín chấp cá nhân** | **8–10%** | Tư vấn nhu cầu bảo vệ tự nguyện (tuân thủ nghiêm `REG-06` cấm ép mua kèm vay), nhắc tái tục phí năm 2+ để giữ tỷ lệ duy trì (`Persistency`); theo dõi vay không TSĐB theo lương (đặc biệt nhạy cảm với biến động việc làm/DPD). | Chỉ nằm ở mức danh mục hiển thị chung; chưa có mốc nhắc tái tục phí bảo hiểm tự nguyện hay cảnh báo sớm biến động khoản vay không TSĐB. | `Blind Spot` |

### 1.2. Toàn cảnh vai trò thực tế của Quản lý nhóm QHKH (`Team Lead`)

| Mảng việc thực tế của Team Lead | Tỷ trọng thời gian | Đối chiếu `01-intake.md` v2.4 | Nhãn kiểm toán |
| :--- | :-: | :--- | :-: |
| **Giám sát rủi ro quá hạn & chuyển nhóm nợ (`REG-07`)** | **30%** | Đã có quyền xem danh sách KH sắp đến hạn của cả nhóm để đôn đốc. | `Covered` |
| **Đôn đốc gia hạn TSĐB (Ô tô & BĐS)** | **15%** | Mới phủ TSĐB **Khoản vay mua ô tô** (`T-30 & T-7`); chưa có TSĐB BĐS. | `Over-focused` |
| **Kiểm soát tiến độ chuyển đổi Lead & Hồ sơ tồn đọng** | **25%** | Có nhắc đến "tiến độ tư vấn của cả nhóm" nhưng chưa định nghĩa chỉ số **Lead quá hạn chưa chăm sóc (`Stale Lead`)** hoặc hồ sơ tắc ở khâu nào. | `Covered` |
| **Điều phối KPI huy động (đáo hạn tiết kiệm) & bán chéo nhóm** | **30%** | Hoàn toàn vắng mặt trong phạm vi báo cáo nhóm ở `01-intake.md`. | `Blind Spot` |

> **Phát hiện Tunnel Vision cốt lõi:** `01-intake.md` v2.4 đang đặt tên sản phẩm rộng là **Retail RM CRM** (bao quát **Danh mục 4 nhóm sản phẩm**: Khoản vay, Thẻ tín dụng, Tiền gửi/Tiết kiệm, Bảo hiểm), nhưng ở tầng nghiệp vụ sâu lại bị **`Over-focused`** vào **Khoản vay mua ô tô** (~15–20% khối lượng thực tế) và nhắc nợ vay, trong khi bỏ trống (`Blind Spot`) các động lực KPI sống còn khác của RM là **đáo hạn Tiền gửi/Tiết kiệm** (~20–25%), **kích hoạt/sao kê Thẻ tín dụng** (~12–15%) và **nhắc lịch Follow-up Lead** (tránh rơi rụng ngay sau khi tạo Lead).

## 2. Bản đồ Deep-Dive 4 trục & Định vị Vai trò của App

### 2.1. Bảng Deep-Dive 4 trục theo từng mảng việc thực tế

| Tác nhân & Mảng việc | Tác nhân đang làm gì (Hiện tại) | Họ cần gì (Mục tiêu / KPI) | Pain point ở đâu (Điểm đau thực tế) | Giải pháp của App (Phase 1 — Tuân thủ SSOT & 0đ) |
| :--- | :--- | :--- | :--- | :--- |
| **RM — Phát triển `Lead` & Follow-up** | Ghi tên, SĐT, nhu cầu lên sổ tay, Zalo Cloud hoặc ghi chú điện thoại ngay sau khi gặp khách/saler showroom. | Tạo Lead dưới **30 giây**, không bỏ sót khách nóng, nâng tỷ lệ chuyển đổi từ **Khách hàng tiềm năng (`Lead`)** sang mở `CIF`. | Khi đi thị trường khó gõ dài; tạo xong không có lịch hẹn nhắc gọi lại nên **quên follow-up sau 2–3 ngày** làm khách chốt sang ngân hàng khác. | Tạo nhanh Lead kèm **Ghi chú giọng nói (`Voice-to-Text Note`)** (chỉ lưu văn bản theo `REG-02`, `REG-INT-05`); bổ sung trường **Ngày hẹn liên hệ lại (`Next Follow-up`)** đẩy vào danh sách việc cần làm sáng hàng ngày. |
| **RM — Theo dõi `Hồ sơ sau tạo CIF` & Core Banking** | Mở máy tính tra cứu Core Banking và hỏi thăm bộ phận hỗ trợ tín dụng/vận hành để biết hồ sơ đang ở bước nào. | Nắm nhanh 360° sản phẩm KH đang dùng và biết hồ sơ nào bị kẹt để kịp bổ sung chứng từ cho khách. | Ra ngoài gặp khách không tra được nhanh KH đang có những sản phẩm gì tại IVB; dễ lộ `CIF`/SĐT khi mở màn hình trước mặt người khác. | Đồng bộ **Bộ điều hợp Core Banking giả lập** hiển thị 4 nhóm sản phẩm & tiến độ **Hồ sơ sau tạo CIF**; áp dụng **Ẩn dữ liệu theo màn hình & Che số liệu tài chính** (`REG-01`, `REG-INT-03`). |
| **RM — Quản lý Khoản vay & Nhắc nợ `T-3`** | Cuối tuần/đầu tuần xuất Excel lịch trả nợ từ hệ thống, lọc tay từng khách sắp đến hạn rồi gõ từng tin Zalo. | Giữ tỷ lệ quá hạn & **Nợ quá hạn & Nhóm nợ (1–5)** (`REG-07`) thấp nhất, không để KH vô tình quên nộp tiền dẫn tới nhảy Nhóm 2. | Rà soát thủ công mất 30–60 phút/ngày; dễ sót khách kỳ lẻ; gõ tin Zalo thủ công dễ nhầm số tiền hoặc lỡ gửi thông tin nhạy cảm. | Tự động chạy **Nhắc nợ tự động T-3** (`REG-INT-01`), hiển thị số lượng + danh sách KH ưu tiên theo DPD/Nhóm nợ; **Mẫu tin nhắn Zalo cá nhân** (`REG-INT-02`) chuẩn hóa 1 chạm Copy & mở nhanh Zalo. |
| **RM — Kiểm soát `Khoản vay mua ô tô`** | Tự lập file Excel hoặc đặt lịch điện thoại cá nhân để nhớ ngày hết hạn **Giấy đi đường** (6 tháng) và **Bảo hiểm vật chất ô tô thế chấp**. | 100% KH vay ô tô được nhắc gia hạn kịp thời, không bị CSGT xử phạt vì giấy hết hạn (`REG-05`) và không đứt quãng bảo hiểm TSĐB. | File Excel rời rạc, quên nhắc sớm trước 30 ngày nên sát ngày mới giục khách gây trải nghiệm xấu; dễ nhầm giữa nhiều khách. | Quản lý tự động chu kỳ **Giấy đi đường** (mặc định 6 tháng, tùy chỉnh 1–12 tháng theo `REG-INT-04`) và **Bảo hiểm vật chất ô tô thế chấp** (tự do chọn công ty bảo hiểm theo `REG-06`), cảnh báo **`T-30 & T-7`**. |
| **RM — Huy động `Tiền gửi/Tiết kiệm` (Blind Spot)** | Nhờ bộ phận giao dịch hoặc tự kiểm tra báo cáo đáo hạn tiết kiệm cuối tuần trên máy tính văn phòng. | Giữ chân dòng tiền tái tục đạt KPI huy động ròng, tránh để KH rút sổ sang ngân hàng khác lãi suất cao hơn. | Khi biết sổ đáo hạn thì đã **đúng ngày đáo hạn** — KH đã rút chuyển khoản đi nơi khác mất rồi. | Bổ sung cờ **Cảnh báo sổ tiết kiệm sắp đáo hạn (`T-7 & T-3`)** lấy từ dữ liệu `Product Portfolio` của **Bộ điều hợp Core Banking giả lập** (không phát sinh chi phí tích hợp mới) kèm mẫu tin Zalo chúc mừng/mời tái tục. |
| **RM — `Thẻ tín dụng` & Bán chéo (Blind Spot)** | Mở thẻ xong thường bỏ quên, chỉ biết khách chưa kích hoạt khi cuối tháng bị chốt KPI thiếu thẻ active. | Tăng tỷ lệ kích hoạt thẻ trong 30 ngày đầu và nhận diện nhanh KH chỉ mới dùng 1 sản phẩm để chào bán chéo. | Không có danh sách lọc nhanh "KH có thẻ chưa kích hoạt" hoặc "KH có khoản vay nhưng chưa mở thẻ/tiền gửi". | Bổ sung trạng thái **Chưa kích hoạt / Ngày đến hạn sao kê** trên thẻ từ Mock Core API và bộ lọc **Cơ hội bán chéo (`Cross-sell Tag`)** theo **Danh mục 4 nhóm sản phẩm**. |
| **RM — Gọi điện & Lưu lịch sử chăm sóc** | Gọi bằng trình quay số mặc định của điện thoại, sau đó quên ghi lại khách đã hứa ngày nào nộp tiền hoặc hẹn gặp lúc mấy giờ. | Ghi nhận cam kết trả nợ (`Promise-to-Pay`) hoặc kết quả tư vấn trong 15 giây ngay sau cuộc gọi. | Trên iOS không đọc được nhật ký gọi hệ thống; cuối ngày nhớ mang máng rồi ghi lại sơ sài hoặc bỏ luôn. | **Lịch sử cuộc gọi & Ghi chú sau gọi** (`tel:` URI từ icon Gọi nhanh) tự bật popup ghi chú (text hoặc **Ghi chú giọng nói**) khi quay lại App. |
| **Team Lead — Giám sát rủi ro & Hiệu suất nhóm** | Hỏi miệng từng RM trong buổi họp sáng hoặc chờ RM gửi file Excel tổng hợp cuối ngày/cuối tuần. | Nắm tức thời danh sách KH sắp quá hạn, KH có nguy cơ chuyển nhóm nợ (`REG-07`), TSĐB sắp hết hạn và Lead bị bỏ quên của cả nhóm. | Dữ liệu báo cáo bị trễ và "làm đẹp" thủ công; chỉ phát hiện sự cố khi khoản vay đã quá hạn hoặc giấy đi đường đã quá hạn. | Màn hình tổng hợp dành cho **Quản lý nhóm QHKH (`Team Lead`)** đọc trực tiếp dữ liệu thật (không cần RM nhập báo cáo phụ): đếm số KH đến hạn `T-3` chưa gửi nhắc, cảnh báo TSĐB `T-7` chưa xử lý, và **Lead quá 5 ngày chưa tương tác**. |
| **KHCN — Trải nghiệm được chăm sóc** | Nhận tin nhắn nhắc nợ rời rạc, đôi khi sát giờ đóng tiền mới được báo hoặc bị nhắc trễ hạn giấy đi đường. | Được nhắc lịch trả nợ, gia hạn giấy đi đường, đáo hạn tiết kiệm **sớm, lịch sự, chính xác** và được **bảo mật thông tin cá nhân**. | Lo ngại lộ thông tin thu nhập/dư nợ qua tin nhắn; khó chịu nếu bị thúc ép mua bảo hiểm kèm khoản vay. | Nhận **Mẫu tin nhắn Zalo cá nhân** chuẩn mực, **không lộ CCCD/thu nhập/tổng dư nợ** (`REG-02`, `REG-INT-02`), ngôn từ tái tục bảo hiểm trung lập không ép buộc (`REG-06`). |

### 2.2. Định vị Vai trò của App (App Role Positioning)

- **Độ phủ khối lượng công việc thực tế hiện tại (`01-intake.md` v2.4):** App hiện giải quyết tốt khoảng **45–50% khối lượng công việc tác nghiệp di động hàng ngày** của một **Chuyên viên QHKH cá nhân (`RM`)** đa năng. Cụ thể: rất mạnh ở mảng **quản lý Lead cơ bản + ghi chú nhanh**, **nhắc nợ khoản vay T-3** và **đặc thù tuân thủ Khoản vay mua ô tô**, nhưng còn để trống khoảng **50%** giá trị ở mảng **giữ chân huy động (đáo hạn tiết kiệm)**, **kích hoạt Thẻ tín dụng**, **nhắc lịch hẹn Follow-up Lead** và **theo dõi TSĐB BĐS**.
- **Khuyến nghị chiến lược định vị cho BA (chọn 1 trong 2 hướng rõ ràng để tránh làm nửa vời):**
  1. **Chiến lược A (Khuyến nghị mạnh): Trợ lý Tác nghiệp & Cảnh báo Đa sản phẩm tinh gọn (`Lightweight All-in-One RM Companion`)**
     - Giữ nguyên khung kiến trúc **Hành trình khách hàng 3 giai đoạn** và **Mock Core Banking / Mock LOS Adapter API** của `01-intake.md` v2.4, nhưng nâng cấp các khối cảnh báo từ "chỉ phục vụ vay ô tô & nhắc nợ" thành **Trung tâm Cảnh báo Đa sản phẩm (Unified Action Center)**: bổ sung **Nhắc lịch Follow-up Lead**, **Đáo hạn Tiền gửi/Tiết kiệm (`T-7 & T-3`)**, **Nhắc kích hoạt & sao kê Thẻ tín dụng**, và **mở rộng mốc TSĐB sang BĐS (bảo hiểm cháy nổ)** — tất cả đều tận dụng dữ liệu sẵn có từ Mock API với **chi phí 0đ**, đẩy độ phủ công việc thực tế của RM lên **~75–80%**.
  2. **Chiến lược B (Phương án dự phòng nếu muốn giữ scope cực gọn trong 4 tuần): CRM Chuyên sâu Tín dụng & Vay mua ô tô (`Auto-Loan & Repayment Specialist CRM`)**
     - Giữ nguyên 8 nhóm tính năng trong `01-intake.md` v2.4, chỉ bổ sung **Lịch hẹn Follow-up Lead** và **Cam kết trả nợ (`Promise-to-Pay`)**, đồng thời **tuyên bố rõ ngay trong `01-intake.md`** rằng Phase 1 định vị cho **RM chuyên doanh Tín dụng / Vay mua ô tô**, còn cảnh báo chuyên sâu cho **Tiền gửi/Tiết kiệm** và **Thẻ tín dụng** dời sang Phase 2 để tránh gây hụt hẫng kỳ vọng.

## 3. Lịch trình 1 ngày thực tế (Day-in-the-Life)

### 3.1. Một ngày làm việc của Chuyên viên QHKH cá nhân (`RM`)

| Khung giờ | Hoạt động thực tế | Công cụ đang dùng | Điểm đau | Cơ hội cho App (Retail RM CRM) |
| :--- | :--- | :--- | :--- | :--- |
| **08:00 – 08:45** | Họp giao ban đầu ngày với **Team Lead**; kiểm tra danh sách KH đến hạn trả nợ, sổ tiết kiệm sắp đáo hạn và hồ sơ vay đang chờ bổ sung. | Core Banking trên PC, file Excel cá nhân, nhóm Zalo chi nhánh. | Phải mở 3–4 nơi mới gom đủ danh sách cần gọi trong ngày; hay sót KH đến hạn lẻ hoặc sổ tiết kiệm đáo hạn đúng hôm nay. | Mở App (qua **Khóa ứng dụng PIN/Sinh trắc học**), xem ngay **Dashboard Hôm nay** gom đủ badge: **Nhắc nợ T-3**, **TSĐB T-30/T-7**, **Lịch Follow-up Lead** và (nếu mở rộng) **Đáo hạn tiết kiệm T-7**. |
| **08:45 – 10:30** | Gọi điện & nhắn Zalo nhắc nợ kỳ này cho KH vay, nhắc KH vay ô tô chuẩn bị làm **Giấy đi đường** / tái tục bảo hiểm, gọi KH có thẻ chưa kích hoạt. | Điện thoại cá nhân, Zalo cá nhân, sổ ghi chép tay. | Gõ tay từng tin nhắn Zalo tốn 30–45 phút; gọi xong không nhớ ghi lại khách hẹn ngày mấy chuyển tiền; dễ gõ nhầm số tiền kỳ. | Bấm **icon Gọi nhanh** / **icon Zalo** ngay trên danh sách (ẩn `CIF`/SĐT chống nhìn trộm theo `REG-INT-03`); 1 chạm Copy **Mẫu tin nhắn Zalo cá nhân** chuẩn `REG-INT-02` & lưu popup ghi chú sau gọi. |
| **10:30 – 12:00** | Xử lý **Hồ sơ sau tạo CIF** tại văn phòng: kiểm tra thu nhập, pháp lý, thẩm định trên LOS, phối hợp bộ phận hỗ trợ tín dụng bổ sung chứng từ. | Hệ thống LOS trên PC, Email nội bộ, điện thoại. | Khi KH gọi hỏi "hồ sơ anh tới đâu rồi" lúc RM vừa rời bàn làm việc thì không trả lời chính xác được ngay. | Tra nhanh trạng thái **Hồ sơ sau tạo CIF** và **Hồ sơ năng lực tài chính & pháp lý (LOS)** dạng chỉ đọc (`REG-08`); bấm mở che **Mức lương/Dư nợ** khi cần (có Audit Log theo `REG-01`). |
| **13:30 – 16:00** | Đi thị trường: gặp đối tác showroom ô tô, môi giới BĐS hoặc gặp trực tiếp KHCN tại quán cà phê/công ty để tư vấn vay, mở thẻ, gửi tiết kiệm. | Điện thoại, sổ tay, tờ rơi PDF, Zalo. | Đang di chuyển ngoài đường không thể gõ ghi chú dài; mở danh sách khách ở quán cà phê rất ngại người ngồi cạnh nhìn thấy SĐT hay dư nợ của khách khác. | Tạo **Khách hàng tiềm năng (`Lead`)** trong **< 30 giây** bằng **Ghi chú giọng nói (`Voice-to-Text Note`)** (chỉ lưu văn bản); màn hình danh sách tự ẩn `CIF`/SĐT, che mặc định Lương & Dư nợ. |
| **16:00 – 17:30** | Kiểm tra dòng tiền KH đã nộp vào tài khoản trả nợ chưa; cập nhật tiến độ cho **Team Lead**; chốt lịch hẹn ngày mai. | Core Banking, Zalo nhóm, Excel báo cáo cuối ngày. | Mất thêm 20–30 phút nhập lại báo cáo tay cho Team Lead về việc đã nhắc những khách nào, bao nhiêu Lead mới. | Mọi thao tác **Xác nhận đã gửi Zalo**, **Lịch sử cuộc gọi & Ghi chú sau gọi** và trạng thái Lead tự động tổng hợp lên báo cáo **Team Lead** — RM **không phải gõ báo cáo kép**. |
| **17:30 – 18:30** | Trên đường về vẫn nhận tin nhắn hỏi thủ tục từ khách hàng hoặc saler gửi Lead mới. | Zalo cá nhân, điện thoại. | Tin nhắn trôi nhanh trong hàng chục nhóm chat; sáng hôm sau dễ quên mất Lead vừa nhận tối qua. | Lưu nhanh Lead mới + đặt **Ngày hẹn gọi lại** sáng mai trong 15 giây rồi đóng App (tự khóa phiên sau 5 phút theo `REG-03`, `REG-INT-03`). |

### 3.2. Nhịp làm việc hằng ngày của Quản lý nhóm QHKH (`Team Lead`)

- **08:00 – 09:00:** Quét nhanh rủi ro toàn nhóm (ai có KH sắp quá hạn `T-3` chưa liên hệ, ai có **Khoản vay mua ô tô** sắp hết hạn **Giấy đi đường** mốc `T-7`, ai có hồ sơ tắc quá SLA).
- **10:00 – 16:00:** Đi gặp KH lớn cùng RM, duyệt sơ bộ phương án tiếp cận, xử lý khiếu nại và hỗ trợ gỡ vướng hồ sơ tín dụng.
- **16:30 – 18:00:** Rà soát tỷ lệ hoàn thành nhắc nợ trong ngày của 8 RM và đánh giá nguồn Lead đầu vào để dự báo chỉ tiêu tháng.

## 4. Phỏng vấn Nhập vai Đa tác nhân (8-10 câu hỏi)

### Hồ sơ nhân vật giả lập

1. **Nguyễn Minh Tuấn (29 tuổi) — Chuyên viên QHKH cá nhân (`RM`):** 4 năm kinh nghiệm tại IVB TP.HCM, phụ trách danh mục **145 KHCN** đang active (55 vay BĐS, 32 **Khoản vay mua ô tô**, 25 vay không TSĐB, 70 **Thẻ tín dụng**, 60 sổ **Tiền gửi/Tiết kiệm**) và ~35 **Khách hàng tiềm năng (`Lead`)**/tháng.
2. **Trần Thị Thu Hà (36 tuổi) — Quản lý nhóm QHKH (`Team Lead`):** 10 năm kinh nghiệm ngân hàng bán lẻ, quản lý trực tiếp nhóm **8 RM**, chịu KPI tổng giải ngân, huy động ròng, thẻ kích hoạt và kiểm soát tỷ lệ nợ Nhóm 2 / NPL (`REG-07`).
3. **Lê Hoàng Nam (38 tuổi) — Khách hàng cá nhân (`KHCN`):** Kỹ sư trưởng, đang có 1 **Khoản vay mua ô tô**, 1 **Thẻ tín dụng** và 1 sổ **Tiền gửi/Tiết kiệm** tại IVB.

### Câu hỏi 1 (Kiểm chứng thiên lệch sản phẩm `Over-focused` — Hỏi RM Tuấn)
> **BA:** *"App hiện tại thiết kế rất sâu cho **Khoản vay mua ô tô** (nhắc **Giấy đi đường** 6 tháng, **Bảo hiểm vật chất ô tô thế chấp** mốc `T-30 & T-7`) và **Nhắc nợ tự động T-3**. Nếu chỉ có từng đó, App giải quyết được bao nhiêu phần áp lực KPI hàng tháng của anh?"*

**RM Tuấn:** *"Thẳng thắn nhé, phần vay ô tô với nhắc nợ T-3 rất đúng chỗ ngứa, giúp tôi đỡ bị khách mắng vì hết hạn giấy đi đường. Nhưng danh mục của tôi có tới 55 khách vay nhà đất và 60 khách gửi tiết kiệm — riêng **huy động tiết kiệm chiếm gần 25% KPI thưởng quý** của tôi. Tháng trước tôi bị hụt KPI huy động chỉ vì quên mất 2 cuốn sổ tổng 3 tỷ đáo hạn đúng thứ Sáu, khách rút chuyển sang ngân hàng khác luôn trong buổi sáng. Nếu App đã đồng bộ **Danh mục 4 nhóm sản phẩm** từ Core rồi mà không báo **sổ tiết kiệm sắp đáo hạn T-7** thì tôi vẫn phải mở Excel máy tính mỗi sáng."*

### Câu hỏi 2 (Kiểm chứng thứ tự ưu tiên giữa các mảng việc — Hỏi RM Tuấn)
> **BA:** *"Nếu nguồn lực Phase 1 có hạn và anh chỉ được chọn thêm tối đa 2 thứ ngoài 8 tính năng hiện tại để dùng App hàng ngày thay sổ tay, anh chọn gì?"*

**RM Tuấn:** *"Số 1 chắc chắn là **nhắc lịch hẹn gọi lại (`Next Follow-up`) cho Lead** — vì tôi dùng **Ghi chú giọng nói** lưu khách xong rất sướng, nhưng 3 hôm sau bận quá quên gọi lại là mất khách ngay. Số 2 là **cảnh báo sổ tiết kiệm sắp đáo hạn T-7/T-3** (hoặc ít nhất lọc được khách nào có thẻ tín dụng chưa kích hoạt), vì hai cái đó ảnh hưởng trực tiếp tới tiền lương tháng của tôi."*

### Câu hỏi 3 (Thực tế sử dụng `Voice-to-Text Note` ngoài thị trường — Hỏi RM Tuấn)
> **BA:** *"Tính năng **Ghi chú giọng nói (`Voice-to-Text Note`)** chỉ lưu văn bản và không lưu file ghi âm theo quy định bảo vệ dữ liệu cá nhân (`REG-02`). Khi anh đứng ở showroom ô tô hay quán cà phê ồn ào, anh dùng tính năng này thế nào?"*

**RM Tuấn:** *"Tôi rất thích việc **không lưu file ghi âm** vì bản thân tôi cũng ngại lưu âm thanh nhạy cảm trong máy. Nhưng ngoài đường hay có tạp âm, giọng nói chuyển sang chữ đôi lúc sai tên riêng hoặc số tiền (ví dụ '800 triệu' ra 'tám trăm triệu' hoặc nhầm tên khách). Nên sau khi đọc xong, App bắt buộc phải cho tôi **chạm sửa lại text ngay trong 1 màn hình** trước khi bấm Lưu, chứ đừng tự lưu cứng luôn."*

### Câu hỏi 4 (Thực tế `Lịch sử cuộc gọi & Ghi chú sau gọi` — Hỏi RM Tuấn)
> **BA:** *"App cho bấm **icon Gọi nhanh** rồi khi anh quay lại App sẽ bật popup ghi chú ngắn. Có tình huống nào popup này làm anh thấy phiền không?"*

**RM Tuấn:** *"Có chứ! Ví dụ tôi gọi cho khách 3 lần đều thuê bao hoặc khách bận không nghe máy. Nếu lần nào quay lại App cũng bắt tôi gõ ghi chú mới cho đóng popup thì rất ức chế. Tôi cần **3–4 nút chọn nhanh 1 chạm (Quick Tags)** như `Không nghe máy`, `Hẹn gọi lại`, `Đã hứa nộp tiền`, `Đã gửi hồ sơ` — chạm 1 cái là xong trong 3 giây, chỉ khi nào cần chi tiết tôi mới đọc **Voice-to-Text**."*

### Câu hỏi 5 (Nhắc nợ T-3 & Cam kết trả nợ — Hỏi RM Tuấn)
> **BA:** *"Khi gửi **Mẫu tin nhắn Zalo cá nhân** nhắc nợ `T-3`, điều gì hay xảy ra nhất sau đó khiến anh phải theo dõi lại?"*

**RM Tuấn:** *"Không phải khách nào nhận tin T-3 cũng chuyển tiền ngay. Khoảng 30% khách sẽ nhắn lại kiểu 'anh kẹt tiền, chiều ngày đến hạn anh mới nộp' hoặc 'cho anh trễ 1 ngày'. Nếu App chỉ có trạng thái `Đã gửi tin Zalo` mà không có chỗ ghi **Ngày khách hứa trả (`Promise-to-Pay`)** thì tới đúng ngày T-0 tôi lại quên kiểm tra xem khách đã nộp thật chưa, rất dễ lọt sang **Nợ quá hạn**."*

### Câu hỏi 6 (Bảo mật hiển thị tại hiện trường — Hỏi RM Tuấn)
> **BA:** *"Quy tắc bảo mật `REG-INT-03` yêu cầu ẩn `CIF` và SĐT ở Dashboard/Danh sách, che mặc định **Mức lương/Thu nhập** và **Dư nợ** (bấm xem có ghi log). Điều này có làm anh thao tác chậm đi không?"*

**RM Tuấn:** *"Ngược lại, tôi cực kỳ ủng hộ! Ngồi quán cà phê gặp khách mới mà mở danh sách thấy lồ lộ SĐT hay dư nợ của khách khác thì cực kỳ nguy hiểm và thiếu chuyên nghiệp. Miễn là ngoài danh sách vẫn có sẵn **icon Gọi nhanh** và **icon Zalo** để tôi tác nghiệp 1 chạm, còn lúc vào **Chi tiết KH** thì hiện đủ SĐT (không bị che) để tôi đọc cho khách xác nhận, còn lương với dư nợ bấm hình con mắt mới hiện ra là quá hợp lý."*

### Câu hỏi 7 (Kiểm chứng lệch trọng tâm dưới góc nhìn quản lý — Hỏi Team Lead Hà)
> **BA:** *"Chị Hà, với vai trò **Quản lý nhóm QHKH (`Team Lead`)**, nếu báo cáo trên App chỉ thống kê danh sách nhắc nợ `T-3` và mốc TSĐB **Khoản vay mua ô tô**, chị có mở App hàng ngày không?"*

**Team Lead Hà:** *"Tôi sẽ mở App mỗi sáng để soi rủi ro **chuyển nhóm nợ (`REG-07`)** và giấy đi đường ô tô, nhưng nếu chỉ có vậy thì tôi mới dùng được nửa sức mạnh của App. Cái tôi đau đầu ngang ngửa nợ quá hạn là **Lead đầu vào bị ngâm**: RM tạo Lead xong để trạng thái `Đang tiếp cận` cả 10 ngày không thấy tương tác, hoặc **Hồ sơ sau tạo CIF** bị kẹt không ai đẩy. App nên báo đỏ cho tôi thấy RM nào có **KH đến hạn T-3 nhưng chưa bấm gửi nhắc** và **Lead nào quá 5 ngày chưa cập nhật**."*

### Câu hỏi 8 (Ranh giới kiểm soát & dữ liệu giữa Team Lead và RM — Hỏi Team Lead Hà)
> **BA:** *"Chị có cần đọc toàn bộ nội dung ghi chú cá nhân hay xem mức lương chi tiết của khách hàng do từng RM quản lý không?"*

**Team Lead Hà:** *"Không cần soi chi tiết từng dòng tâm sự hay mức lương của khách đâu — xem nhiều quá vừa vi phạm nguyên tắc tối thiểu dữ liệu (`REG-01`, `REG-02`), vừa làm anh em RM cảm giác bị giám sát từng li từng tí rồi họ quay lại ghi sổ tay ngoài. Tôi chỉ cần thấy **chỉ số tổng hợp theo từng RM** (số KH đến hạn `T-3` đã nhắc/chưa nhắc, số TSĐB sắp hết hạn `T-7` chưa xử lý, số Lead mới/đang tư vấn/quá hạn follow-up) và danh sách KH có **DPD > 0** để cùng RM gỡ khó."*

### Câu hỏi 9 (Góc nhìn Khách hàng cá nhân về tin nhắn Zalo & Bảo mật — Hỏi KHCN Nam)
> **BA:** *"Anh Nam, khi nhận tin nhắn nhắc nợ hoặc nhắc gia hạn **Giấy đi đường** qua **Zalo cá nhân** từ RM, anh quan tâm và e ngại điều gì nhất?"*

**KHCN Nam:** *"Tôi rất thích được nhắc trước 3 ngày đóng tiền và nhắc trước 1 tháng vụ **Giấy đi đường** vì đi làm bận hay quên, lỡ công an dừng xe mà giấy hết hạn thì rắc rối lắm. Nhưng tôi **rất kỵ tin nhắn ghi rõ tổng dư nợ hay số CCCD** vì đôi lúc điện thoại tôi để trên bàn làm việc hoặc con nhỏ cầm chơi. Chỉ cần ghi rõ họ tên tôi, số tiền kỳ này và ngày đến hạn là đủ lịch sự và an toàn rồi."*

### Câu hỏi 10 (Góc nhìn Khách hàng cá nhân về tái tục bảo hiểm — Hỏi KHCN Nam)
> **BA:** *"Với **Bảo hiểm vật chất ô tô thế chấp**, anh mong muốn RM thông báo thế nào khi sắp đến hạn tái tục?"*

**KHCN Nam:** *"Nhắc sớm trước 1 tháng để tôi chủ động tài chính và gửi yêu cầu tái tục, nhưng đừng dùng giọng ép tôi bắt buộc phải mua đúng một hãng bảo hiểm duy nhất của ngân hàng. Nếu ngân hàng cho tôi chọn trong danh sách các công ty bảo hiểm đủ điều kiện rồi tôi gửi giấy chứng nhận thụ hưởng lại cho RM thì tôi thấy rất tôn trọng khách hàng."* *(Khớp chặt yêu cầu pháp lý `REG-06`)*

## 5. Ma trận Xung đột Lợi ích giữa các Tác nhân

| Chiều xung đột | Mong muốn của **RM** | Mong muốn của **Team Lead** | Mong muốn của **KHCN** / Tuân thủ (`REG`) | Giải pháp cân bằng UX & Kiến trúc |
| :--- | :--- | :--- | :--- | :--- |
| **1. Tốc độ nhập liệu vs. Độ chi tiết báo cáo** | Nhập càng ít càng tốt (dưới 30 giây/Lead, 3 giây sau cuộc gọi), ghét làm báo cáo cuối ngày. | Muốn thấy trạng thái chăm sóc chính xác theo thời gian thực để đôn đốc kịp thời. | Không ảnh hưởng trực tiếp, nhưng muốn RM nhớ đúng lịch hẹn của mình. | Thiết kế **Quick Tags 1 chạm** sau cuộc gọi + **Ghi chú giọng nói (`Voice-to-Text`)**; hệ thống **tự động tổng hợp trạng thái** (`Đã gửi Zalo`, `Số cuộc gọi`, `Ngày hẹn`) lên Dashboard Team Lead — xóa bỏ hoàn toàn thao tác báo cáo kép. |
| **2. Quyền riêng tư công việc vs. Giám sát rủi ro** | Ngại bị Team Lead đọc từng dòng ghi chú riêng tư hoặc soi từng cuộc gọi thất bại. | Cần phát hiện sớm KH sắp quá hạn chưa được nhắc và Lead bị bỏ quên (`Stale Lead`). | Bảo vệ bí mật thông tin tài chính cá nhân theo nguyên tắc tối thiểu (`REG-01`, `REG-02`). | **Team Lead** chỉ xem **chỉ số tổng hợp, trạng thái xử lý (`Đã nhắc / Chưa nhắc`) và danh sách cảnh báo rủi ro (DPD, TSĐB `T-7`, Lead quá hạn)**; không mặc định mở xem Mức lương/Thu nhập chi tiết của KH thuộc RM khác nếu không có Audit Log. |
| **3. Tác nghiệp nhanh ngoài hiện trường vs. Bảo mật màn hình** | Muốn nhìn nhanh tên khách, bấm gọi và nhắn Zalo ngay tại quán cà phê/showroom. | Yêu cầu tuân thủ nghiêm bảo mật dữ liệu ngân hàng, tránh lộ thông tin KH. | Tuyệt đối không để lộ `CIF`, SĐT, thu nhập, dư nợ trước người thứ ba (`REG-01`, `REG-03`). | Thực thi chuẩn **`REG-INT-03`**: ẩn hoàn toàn `CIF` & SĐT ở Dashboard/Danh sách nhưng giữ **icon Gọi nhanh + icon Zalo 1 chạm**; **Chi tiết KH** hiện đủ SĐT, che mặc định Mức lương & Dư nợ (nhấn xem ghi Audit Log + tự che sau 30 giây). |
| **4. Chỉ tiêu bán chéo/tái tục bảo hiểm vs. Quyền tự do của KH** | Áp lực KPI phí **Bảo hiểm (Bancassurance)** và tỷ lệ tái tục bảo hiểm ô tô thế chấp. | Cần đảm bảo 100% xe thế chấp còn hiệu lực bảo hiểm vật chất để giảm rủi ro TSĐB. | Không bị ép mua bảo hiểm không bắt buộc kèm khoản vay (`REG-06`). | Cho phép chọn/nhập tự do **Công ty bảo hiểm** đủ điều kiện; **Mẫu tin nhắn Zalo cá nhân** nhắc tái tục bảo hiểm TSĐB dùng ngôn từ trung lập, minh bạch quyền lựa chọn của KH. |

## 6. Bảng Gap Analysis đối chiếu `01-intake.md`

| Mảng việc / Nhu cầu thực tế | Trạng thái trong `01-intake.md` v2.4 | Mức quan trọng | Tác động nếu thiếu |
| :--- | :-: | :-: | :--- |
| **Lịch hẹn gọi lại (`Next Follow-up Date`) cho `Lead` & `KHCN`** | `Chưa có` | **Rất cao** | RM tạo Lead bằng giọng nói rất nhanh nhưng dễ quên gọi lại sau 2–3 ngày, làm rơi rụng khách nóng; Team Lead không đo được Lead bị ngâm. |
| **Cảnh báo sổ `Tiền gửi/Tiết kiệm` sắp đáo hạn (`T-7 & T-3`)** | `Chưa có` | **Cao** | Bỏ trống ~20–25% áp lực KPI huy động của RM; khách rút tiền đúng ngày đáo hạn chuyển sang ngân hàng khác vì RM không được nhắc trước. |
| **Nút chọn nhanh kết quả cuộc gọi (`Quick Tags`) & Cam kết trả nợ (`Promise-to-Pay`)** | `Làm nửa vời` | **Cao** | Popup sau gọi nếu chỉ có ô nhập text/giọng nói sẽ gây phiền khi khách không nghe máy; thiếu ngày hứa trả nợ khiến RM quên kiểm tra lại ở ngày T-0. |
| **Theo dõi đặc thù `Khoản vay mua ô tô` (Giấy đi đường & Bảo hiểm xe)** | `Over-focused` | **Trung bình – Cao** | Bản thân tính năng rất tốt, nhưng việc chỉ làm sâu cho vay ô tô mà không có mốc TSĐB cơ bản cho **Vay BĐS** (bảo hiểm cháy nổ) hoặc đáo hạn tiết kiệm khiến App bị lệch thành công cụ ngách. |
| **Trạng thái kích hoạt `Thẻ tín dụng` & Ngày đến hạn sao kê** | `Chưa có` | **Trung bình** | RM mất dấu khách đã nhận thẻ nhưng chưa kích hoạt (hụt KPI thẻ active) và bỏ lỡ cơ hội nhắc khách thanh toán tối thiểu tránh phát sinh nợ quá hạn thẻ. |
| **Cờ đánh dấu khoảng trống bán chéo (`Cross-sell Indicator`) trong 4 nhóm sản phẩm** | `Chưa có` | **Trung bình** | Đã có dữ liệu 4 nhóm sản phẩm từ Core Banking nhưng chưa biến thành gợi ý hành động (ví dụ: KH có khoản vay nhưng chưa có thẻ tín dụng/tiền gửi). |
| **Cảnh báo `Stale Lead` & tỷ lệ chưa gửi nhắc `T-3` trên Dashboard `Team Lead`** | `Làm nửa vời` | **Cao** | Team Lead chỉ thấy danh sách phẳng mà không phân biệt được RM nào đã nhắn Zalo nhắc nợ, RM nào chưa tác nghiệp để đôn đốc đúng trọng tâm. |
| **Cờ `Opt-out` từ chối nhận tin tiếp thị (`REG-02`)** | `Chưa có` | **Cao (Pháp lý)** | Dù `01c-regulations.md` (`REG-02`) yêu cầu quản lý cờ từ chối tiếp thị cho Lead/KHCN, `01-intake.md` v2.4 chưa ghi nhận rõ vào phạm vi tính năng Phase 1. |

## 7. Đề xuất Cập nhật Phạm vi theo MoSCoW (Phase 1 vs Phase 2)

Toàn bộ đề xuất dưới đây đã qua kiểm duyệt **Scope Guardrail**: đảm bảo **ngân sách 0đ**, giữ nguyên **Mobile App Phase 1 + Mock Core Banking/LOS Adapter API**, tuyệt đối **không** đưa các hạng mục Out-of-Scope (Web Portal, kết nối Core/LOS sản xuất, Zalo doanh nghiệp trả phí, phê duyệt tín dụng, tạo CIF trên App) vào Phase 1 và tuân thủ **13/13 mã `REG-01`..`REG-08` & `REG-INT-01`..`REG-INT-05`**.

### 7.1. Nên bổ sung ngay vào Phase 1 (Cập nhật `01-intake.md` — Chi phí 0đ, Tận dụng Mock API)

| Ưu tiên MoSCoW | Hạng mục bổ sung đề xuất | Lý do từ Roleplay & Gap Analysis | Tuân thủ `01c` & Scope Guardrail |
| :-: | :--- | :--- | :--- |
| **Must Have** | **1. Lịch hẹn chăm sóc (`Next Follow-up Date`) & Cảnh báo `Stale Lead` (> 5 ngày)** | Khóa lỗ hổng rơi rụng Lead ngay sau bước tạo nhanh bằng giọng nói; giúp Team Lead thấy ngay Lead bị bỏ quên. | Lưu nội bộ trên DB CRM, chi phí **0đ**; giữ nguyên `RM Data Isolation` (`REG-01`, `REG-INT-05`). |
| **Must Have** | **2. Quick Tags 1 chạm trên Popup sau gọi + Ngày cam kết trả nợ (`Promise-to-Pay`)** | Giảm thao tác sau cuộc gọi xuống **3 giây** cho các tình huống không nghe máy/hẹn gọi lại; hỗ trợ theo dõi KH hứa trả tiền tới ngày T-0. | Bổ sung UI/trường dữ liệu trên `Call Log & Post-Call Note`, không ghi âm (`REG-02`). |
| **Must Have** | **3. Cờ `Opt-out` tiếp thị cho `Lead` & `KHCN`** | Đảm bảo đồng bộ 100% với **Luật Bảo vệ dữ liệu cá nhân 91/2025/QH15 (`REG-02`)** đã phê duyệt tại `GATE 01c`. | Thêm 1 trường boolean + cảnh báo khi RM mở mẫu tin chào bán sản phẩm (không chặn nhắc nợ hợp đồng). |
| **Should Have** | **4. Cảnh báo đáo hạn `Tiền gửi/Tiết kiệm` (`T-7 & T-3`) + Mẫu tin Zalo mời tái tục** | Giải quyết mảng việc chiếm **20–25% KPI** của RM (xóa điểm mù lớn nhất), chỉ cần đọc thêm trường `maturity_date` từ **Mock Core Banking Adapter API**. | Không thêm tích hợp mới, chi phí **0đ**; mẫu tin tuân thủ chuẩn `REG-INT-02` (không lộ tổng số dư nhạy cảm). |
| **Should Have** | **5. Trạng thái kích hoạt `Thẻ tín dụng` & Cờ gợi ý bán chéo 4 nhóm sản phẩm** | Tận dụng sẵn dữ liệu **Danh mục 4 nhóm sản phẩm** từ Mock Core API để lọc nhanh KH chưa kích hoạt thẻ hoặc mới dùng 1/4 sản phẩm. | Thuần túy là bộ lọc/hiển thị trên dữ liệu Mock Core API sẵn có, chi phí **0đ**. |
| **Should Have** | **6. Thống kê trạng thái tác nghiệp (`Đã gửi nhắc / Chưa nhắc`) cho `Team Lead`** | Giúp **Team Lead** đôn đốc đúng điểm nóng quá hạn (`REG-07`) mà không bắt RM gõ báo cáo tay cuối ngày. | Đọc tổng hợp từ `ReminderLog` & `Lead` theo nhóm, không vi phạm quyền riêng tư ghi chú chi tiết. |

### 7.2. Đẩy sang Phase 2 hoặc Giữ nguyên Out-of-Scope (Không đưa vào Phase 1)

| Ưu tiên MoSCoW | Hạng mục | Lý do đẩy sang Phase 2 / Giữ Out-of-Scope |
| :-: | :--- | :--- |
| **Could Have (Phase 2)** | **Quản lý mốc tuân thủ chi tiết cho Vay BĐS** *(bảo hiểm cháy nổ, chu kỳ tái định giá TSĐB, hồ sơ công chứng)* | Quan trọng với RM đa năng, nhưng mở rộng sâu ở Phase 1 sẽ làm phình mô hình dữ liệu TSĐB; nên mở rộng khi triển khai **Website Phase 2** (nhập liệu/tra cứu hồ sơ BĐS tiện hơn trên màn hình lớn). |
| **Could Have (Phase 2)** | **Theo dõi tái tục phí năm 2+ `Bancassurance` & Dashboard KPI cá nhân hóa theo quý** | Đòi hỏi đồng bộ lịch thu phí từ đối tác bảo hiểm và bảng mục tiêu KPI ngân hàng — phù hợp hơn trên **Web Portal Phase 2**. |
| **Won't Have (Phase 1 — Out-of-Scope)** | **Kết nối Core Banking/LOS sản xuất, tra cứu CIC trực tiếp, eKYC trực tiếp, kênh Zalo doanh nghiệp trả phí, ghi âm cuộc gọi** | Vi phạm trực tiếp **ngân sách 0đ**, mục **Out-of-Scope** của `01-intake.md` v2.4 và ràng buộc bảo vệ dữ liệu (`REG-02`, `REG-INT-05`). |

### Xác nhận Phê duyệt `Gate 01d` (Locked Decision)

- **Trạng thái:** **`[APPROVED]`** — **Ngày chốt:** `2026-12-21`
- **Quyết định đã chốt:** **Phương án 1 — Chiến lược A (Trợ lý Tác nghiệp & Cảnh báo Đa sản phẩm tinh gọn — `Lightweight All-in-One RM Companion`)**.
- **Phạm vi bổ sung đã duyệt cho Phase 1 (0đ, tận dụng Mock API):**
  - **3 Must Have:** (1) Lịch hẹn `Next Follow-up Date` & cảnh báo `Stale Lead` (> 5 ngày); (2) Quick Tags 1 chạm trên Popup sau gọi + ngày cam kết trả nợ (`Promise-to-Pay`); (3) Cờ `Opt-out` tiếp thị cho `Lead` & `KHCN` (`REG-02`).
  - **3 Should Have:** (4) Cảnh báo đáo hạn `Tiền gửi/Tiết kiệm` (`T-7 & T-3`) + Mẫu tin Zalo mời tái tục; (5) Trạng thái kích hoạt `Thẻ tín dụng` & Cờ gợi ý bán chéo 4 nhóm sản phẩm; (6) Thống kê trạng thái tác nghiệp (`Đã gửi nhắc / Chưa nhắc`) cho `Team Lead`.
- **Tác động:** Nâng độ phủ công việc thực tế của **RM** từ ~45–50% lên **~75–80%**, giữ nguyên **ngân sách 0đ** và **13/13 quy định `REG-xx` / `REG-INT-xx`**.
