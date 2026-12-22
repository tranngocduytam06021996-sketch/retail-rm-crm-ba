---
project: Retail RM CRM
slug: retail-rm-crm
phase: 03-problem-definition
artifact: 03-problem-definition.md
version: 1.2
status: approved
date: 2026-12-21
doc_language: vi
output_format: md
pipeline_mode: enterprise
drive_folder_id: 1-HBTnEv5UjUlJG8G4h63-vResTl9U3zZ
ssot_refs:
  - 01-intake.md (v2.7, approved)
  - 01c-glossary.md (v1.4, approved — 30 terms / 90 banned)
  - 01c-regulations.md (v1.4, approved — 13/13 Active Verified)
  - 02-research-report.md (v1.1, approved — Q-01:A, Q-02:A, Q-03:A)
  - ivb-cobalt-diagram-theme.md (IVB Cobalt Liquid Glass)
---

# Định nghĩa Vấn đề (Problem Definition): Retail RM CRM

- **Dự án:** Retail RM CRM (`retail-rm-crm`) | **Chế độ:** Mode 2 — Enterprise / Banking (BABOK v3)
- **Đơn vị mô phỏng:** Khối Khách hàng Cá nhân (Retail Banking — Ngân hàng TNHH Indovina / IVB) | **Ngân sách:** 0đ (Dự án cá nhân học tập)
- **Cơ sở SSOT tham chiếu:** `01-intake.md` v2.7, `01c-glossary.md` v1.4 (30 thuật ngữ chuẩn / 90 từ cấm), `01c-regulations.md` v1.4 (13/13 quy định Active `[Verified]`) và `02-research-report.md` v1.1 (`Q-01: A` Flutter/Dart, `Q-02: A` Supabase Free-tier RLS + FCM + Cron 08:00, `Q-03: A` Popup xác nhận 1 chạm Zalo)
- **Ngày lập:** 2026-12-20 *(Cập nhật đồng bộ v1.2 ngày 2026-12-21)* | **Trạng thái:** `[APPROVED]` *(Phê duyệt tại Gate 03 ngày 2026-12-20)*

## 1. Tuyên bố Vấn đề (Problem Statement — Chuẩn IEEE 29148)

### 1.1 Tuyên bố Cấu trúc 4 Thành phần (IEEE 29148)

- **Vấn đề của** sự phân mảnh dữ liệu, thao tác tác nghiệp thủ công và thiếu công cụ di động chuyên biệt xuyên suốt **Hành trình khách hàng 3 giai đoạn** — từ ghi nhận **Khách hàng tiềm năng (`Lead`)** ngoài hiện trường thiếu **Ghi chú giọng nói (`Voice-to-Text Note`)**, theo dõi **Hồ sơ sau tạo CIF** và **Danh mục 4 nhóm sản phẩm** trên Core Banking, cho tới giám sát **Hồ sơ năng lực tài chính & pháp lý (LOS)**, **Lịch trả nợ**, mốc gia hạn **Giấy biên nhận thế chấp (Giấy đi đường)** (chu kỳ 6 tháng) và **Bảo hiểm vật chất ô tô thế chấp** của **Khoản vay mua ô tô**, cũng như quy trình nhắc nợ thủ công thiếu **Nhắc nợ tự động T-3** và thiếu cơ chế bảo mật dữ liệu trên thiết bị di động (`REG-01`–`REG-04`, `REG-INT-03`)
- **Ảnh hưởng đến** đội ngũ **Chuyên viên QHKH cá nhân (`RM`)** tác nghiệp hàng ngày ngoài hiện trường, **Quản lý nhóm QHKH (`Team Lead`)** cần giám sát tiến độ danh mục nhóm, và gián tiếp ảnh hưởng đến trải nghiệm cùng quyền riêng tư của **Khách hàng cá nhân (`KHCN`)** và **`Lead`** tại Khối Bán lẻ IVB
- **Tác động là** làm rơi rụng `Lead` tiềm năng và đứt gãy lịch sử chăm sóc khi chuyển đổi sang **Mã định danh khách hàng (`CIF`)**; tiêu tốn nhiều thời gian rà soát thủ công và soạn tin nhắn Zalo dẫn đến nhắc nợ trễ, gia tăng nguy cơ phát sinh **Nợ quá hạn & Nhóm nợ (1–5)** (`REG-07`); gây rủi ro pháp lý cho khách hàng khi quá hạn **Giấy đi đường** (`REG-05`) hoặc gián đoạn **Bảo hiểm vật chất ô tô thế chấp**; đồng thời tạo lỗ hổng nghiêm trọng về lộ lọt thông tin định danh, thu nhập và dư nợ khi `RM` lưu dữ liệu khách hàng trên sổ tay, Excel và tin nhắn cá nhân (`REG-01`, `REG-02`, `REG-03`, `REG-04`)
- **Một giải pháp thành công sẽ** cung cấp ứng dụng **Mobile CRM (Phase 1 — Flutter Cross-platform iOS & Android)** ngân sách 0đ vận hành theo **Kiến trúc trực tuyến ưu tiên (`Online-first`)** trên nền tảng **Supabase PostgreSQL (RLS) + FCM + Cron 08:00**, hợp nhất trọn vẹn **Hành trình khách hàng 3 giai đoạn** (tạo `Lead` < 30 giây bằng **Ghi chú giọng nói** không lưu tệp âm thanh → đồng bộ **`Mock Core Banking Adapter API`** → đồng bộ **`Mock LOS Adapter API`**), tự động hóa **Nhắc nợ tự động T-3** (kèm **Mẫu tin nhắn Zalo cá nhân** 1 chạm và popup xác nhận `ReminderLog`) cùng **Cảnh báo mốc TSĐB ô tô (T-30 & T-7)**, đồng thời thực thi nghiêm ngặt **Phân quyền dữ liệu theo RM (`RM Data Isolation`)**, **Ẩn dữ liệu theo màn hình & Che số liệu tài chính (`REG-INT-03`)** và **Khóa ứng dụng (PIN / Sinh trắc học)** để giảm ≥ 50% thời gian rà soát nhắc nợ và đạt 100% tỷ lệ cảnh báo đúng hạn TSĐB ô tô.

### 1.2 Tổng hợp Liên kết 6 Điểm đau Hiện trạng (`PP-01`–`PP-06`)

| Mã điểm đau | Phạm vi trong Tuyên bố Vấn đề | Giai đoạn vòng đời | Quy định liên quan |
| :-: | :--- | :--- | :--- |
| **PP-01** | Ghi nhận `Lead` và ghi chú ngoài hiện trường rời rạc, khó gõ tay khi di chuyển, dễ sót nhu cầu và **quên Lịch hẹn gọi lại (`Next Follow-up Date`) gây `Stale Lead`**. | GĐ1 — `Lead` | `REG-02`, `REG-INT-05` |
| **PP-02** | Không lưu vết **Lịch sử cuộc gọi & Ghi chú sau gọi**, dễ quên cam kết thanh toán hoặc bổ sung hồ sơ của `KHCN`. | GĐ1 → GĐ3 | `REG-INT-03`, `REG-INT-05` |
| **PP-03** | Dữ liệu chia cắt giữa Core Banking (sản phẩm sau mở `CIF`) và LOS (lương, pháp lý, tài chính, dư nợ, **Lịch trả nợ**). | GĐ2 → GĐ3 | `REG-08`, `REG-INT-05` |
| **PP-04** | Rà soát danh sách đến hạn và soạn tin nhắn Zalo nhắc nợ thủ công tốn thời gian, dễ trễ hạn hoặc sai số liệu; **dễ bỏ sót sổ Tiền gửi/Tiết kiệm sắp đáo hạn (`T-7`/`T-3`) và Thẻ tín dụng chưa kích hoạt** *(bổ sung từ `01d`)*. | GĐ2–GĐ3 | `REG-07`, `REG-INT-01`, `REG-INT-02` |
| **PP-05** | Bỏ sót mốc gia hạn **Giấy đi đường** (6 tháng/lần) và tái tục **Bảo hiểm vật chất ô tô thế chấp**. | GĐ3 — **Khoản vay mua ô tô** | `REG-05`, `REG-06`, `REG-INT-01`, `REG-INT-04` |
| **PP-06** | Rủi ro lộ lọt thông tin `CIF`, SĐT, thu nhập, dư nợ khi lưu trên Excel/Note cá nhân thiếu khóa và phân quyền. | Toàn bộ GĐ1–GĐ3 | `REG-01`, `REG-02`, `REG-03`, `REG-04`, `REG-INT-03` |

## 2. Phân tích Nguyên nhân Gốc (Root Cause Analysis — 5 Whys)

### 2.1 Chuỗi 5 Whys Tổng thể (Systemic Root Cause Chain)

| Tầng | Câu hỏi | Phân tích trả lời |
| :---: | :--- | :--- |
| **Vấn đề** | — | Đội ngũ `RM` tốn nhiều thời gian tác nghiệp thủ công, rơi rụng `Lead`, dễ bỏ sót hạn trả nợ (`T-3`) và hạn TSĐB **Khoản vay mua ô tô** (`T-30`/`T-7`), đồng thời tiềm ẩn rủi ro lộ lọt thông tin `KHCN` trên thiết bị di động cá nhân (`PP-01`–`PP-06`). |
| **Why 1** | Tại sao hiện tượng này xảy ra? | Vì `RM` phải quản lý danh mục 150–300 `KHCN` và hàng chục `Lead` bằng 4–5 công cụ rời rạc (sổ tay, danh bạ điện thoại, file Excel cá nhân, tin nhắn Zalo cá nhân và tra cứu máy tính tại chi nhánh) mà không có cơ chế cảnh báo chủ động hay nhật ký tập trung. |
| **Why 2** | Tại sao `RM` lại phải dùng 4–5 công cụ rời rạc như vậy? | Vì dữ liệu khách hàng hiện bị chia cắt theo từng giai đoạn và hệ thống nguồn: thông tin `Lead` nằm trên ghi chú cá nhân, **Danh mục 4 nhóm sản phẩm** nằm ở Core Banking, còn **Hồ sơ năng lực tài chính & pháp lý (LOS)** và **Lịch trả nợ** nằm ở hệ thống LOS; chưa có điểm truy cập di động hợp nhất. |
| **Why 3** | Tại sao chưa có điểm truy cập di động hợp nhất và tự động nhắc lịch cho `RM`? | Vì các hệ thống ngân hàng lõi (Core Banking, LOS) được thiết kế phục vụ hạch toán và phê duyệt tại quầy trên máy tính bàn, không có lớp tích hợp nhẹ hướng tác vụ di động (tạo `Lead` bằng giọng nói, gọi/Zalo 1 chạm, job quét `T-3` & `T-30`/`T-7`), trong khi các nền tảng Enterprise CRM thương mại có chi phí quá cao và không khớp nghiệp vụ đặc thù Việt Nam. |
| **Why 4** | Tại sao việc tự xây dựng công cụ di động hỗ trợ `RM` vẫn gặp rào cản về vận hành và tuân thủ? | Vì một ứng dụng CRM di động trong ngân hàng phải đồng thời giải quyết ba bài toán xung đột: (1) tốc độ thao tác cực nhanh ngoài hiện trường trên giới hạn của iOS/Android và Zalo cá nhân, (2) bảo mật nghiêm ngặt dữ liệu nhạy cảm (`REG-01`–`REG-04`, `REG-INT-03`) chống lộ lọt trên màn hình/thiết bị cá nhân, và (3) kiến trúc mở tách lớp để không phụ thuộc cứng vào hạ tầng lõi hay tốn phí bản quyền. |
| **Nguyên nhân gốc (Why 5)** | Tại sao ba bài toán trên chưa được giải quyết đồng bộ? | **Nguyên nhân gốc:** Thiếu một **kiến trúc Mobile CRM tinh gọn, chuẩn hóa theo vòng đời 3 giai đoạn (`Lead → CIF → LOS`)** được thiết kế ngay từ đầu theo nguyên tắc *Adapter Pattern* (tách biệt lớp giao diện di động khỏi Core Banking/LOS), *Event-driven Alert* (job quét tự động 08:00), và *Privacy-by-Design* (**`Online-first`**, **`RM Data Isolation`**, **Ẩn dữ liệu theo màn hình & Che số liệu tài chính**, **`App Lock`**). |

**Tóm tắt Nguyên nhân Gốc:** Thiếu một nền tảng Mobile CRM hợp nhất theo **Hành trình khách hàng 3 giai đoạn** tích hợp sẵn cơ chế cảnh báo tự động (`T-3`, `T-30`/`T-7`), lớp giả lập chuẩn Adapter API và kiến trúc bảo mật *Privacy-by-Design* khiến `RM` buộc phải tác nghiệp phân mảnh trên công cụ cá nhân, trực tiếp sinh ra toàn bộ 6 điểm đau `PP-01`–`PP-06`.

### 2.2 Truy vết Nhánh Nguyên nhân Gốc cho 6 Điểm đau (`PP-01`–`PP-06`)

| Mã | Biểu hiện bề mặt | Nhánh nguyên nhân trung gian (Why 1 → Why 4) | Nguyên nhân gốc cụ thể (Level 5) |
| :-: | :--- | :--- | :--- |
| **PP-01** | Ghi chú `Lead` rời rạc, khó gõ tay ngoài hiện trường. | Không có biểu mẫu di động gọn → không tận dụng Speech-to-Text native → thiếu quy tắc chuẩn hóa dữ liệu `Lead` không lưu âm thanh (`REG-02`). | Chưa chuẩn hóa thực thể `STAGE_1_LEAD` gắn **Ghi chú giọng nói** dạng văn bản thuần trong vòng đời thống nhất (`REG-INT-05`). |
| **PP-02** | Mất dấu lịch sử gọi và quên ghi chú sau cuộc gọi. | Gọi từ danh bạ ngoài App → iOS chặn đọc Call Log gốc → không bắt sự kiện quay lại ứng dụng để nhắc ghi chú. | Thiếu luồng gọi qua `tel:` URI tích hợp bắt sự kiện `AppLifecycleState.resumed` để bật **Popup Ghi chú sau gọi**. |
| **PP-03** | Thiếu góc nhìn 360° giữa Core Banking và LOS. | Hai hệ thống lõi độc lập → chỉ tra cứu trên máy tính bàn tại chi nhánh → không có khóa liên kết thống nhất từ `Lead` sang `CIF` và LOS. | Thiếu lớp trừu tượng hóa **`Mock Core Banking Adapter API`** & **`Mock LOS Adapter API`** đồng bộ chỉ đọc vào một hồ sơ `Customer` duy nhất. |
| **PP-04** | Nhắc nợ Zalo thủ công tốn thời gian, dễ nhắc trễ/sai số. | Tự lọc lịch trả nợ trên Excel → tự gõ tay tin nhắn Zalo → không có job quét `T-3` và không có log xác nhận đã gửi. | Thiếu động cơ quét lịch 08:00 (`REG-INT-01`) gắn **Mẫu tin nhắn Zalo cá nhân** biến động + popup xác nhận `ReminderLog` (`Q-03: A`). |
| **PP-05** | Sót hạn **Giấy đi đường** (6 tháng) & **Bảo hiểm ô tô**. | Theo dõi thủ công trên bảng tính cá nhân → dễ sai công thức cộng chu kỳ 6 tháng/ngoại lệ → không có cảnh báo đa tầng `T-30` & `T-7`. | Thiếu mô hình dữ liệu TSĐB ô tô tính hạn tự động (`REG-INT-04`), kiểm soát ngôn từ không ép bán bảo hiểm (`REG-06`) và đẩy FCM `T-30`/`T-7`. |
| **PP-06** | Rủi ro lộ dữ liệu `KHCN` trên điện thoại cá nhân. | Lưu file Excel/ảnh chụp chứa `CIF`, SĐT, lương, dư nợ trên máy → hiển thị trần ở nơi công cộng → không khóa App hay thu hồi phiên khi mất máy. | Thiếu thiết kế bảo mật *Privacy-by-Design*: **`Online-first`**, **`RM Data Isolation`** (RLS), **Ẩn dữ liệu theo màn hình & Che số liệu tài chính** (`REG-INT-03`), **`App Lock`** & **Audit Log** (`REG-01`–`REG-04`). |

## 3. Sơ đồ Xương cá (Fishbone Diagram — Khung 6M)

### 3.1 Sơ đồ Nhân – Quả 6M (Mermaid — IVB Cobalt Liquid Glass Theme)

```mermaid
%%{init: {
  'theme': 'base',
  'flowchart': {
    'htmlLabels': true,
    'curve': 'basis',
    'nodeSpacing': 24,
    'rankSpacing': 36,
    'padding': 14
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
    'fontFamily': 'Segoe UI, Arial, sans-serif',
    'fontSize': '12px'
  }
}}%%
flowchart TB
    subgraph G1["Nhóm Nguyên nhân Nội tại & Vận hành"]
        M1["1. CON NGƯỜI<br/>- RM quản lý 150-300 KHCN<br/>- Dùng sổ tay, Excel rời rạc<br/>- Khó gõ tay khi di chuyển"]
        M2["2. QUY TRÌNH<br/>- Đứt gãy Lead - CIF - Vay<br/>- Nhắc nợ T-3 & TSĐB tay<br/>- Team Lead gom Excel tay"]
        M3["3. DỮ LIỆU<br/>- Thiếu hồ sơ 360° theo CIF<br/>- Mất lịch sử gọi & ghi chú<br/>- Thiếu tính hạn Giấy đi đường"]
    end

    subgraph G2["Nhóm Công nghệ, Pháp lý & Bên ngoài"]
        M4["4. CÔNG NGHỆ<br/>- Core & LOS tách rời trên PC<br/>- Thiếu App & job quét 08:00<br/>- CRM ngoại vượt ngân sách 0đ"]
        M5["5. CHÍNH SÁCH & PHÁP LÝ<br/>- Bảo mật KH (REG-01, 02)<br/>- Khóa App & Log (REG-03, 04)<br/>- Cấm ép BH & 5 nhóm nợ"]
        M6["6. YẾU TỐ BÊN NGOÀI<br/>- iOS chặn đọc Call Log gốc<br/>- Zalo không hỗ trợ prefill<br/>- Voice-to-Text tối đa ~60s"]
    end

    PROBLEM(["VẤN ĐỀ CỐT LÕI (PP-01..PP-06)<br/>Tác nghiệp RM phân mảnh qua 3 giai đoạn,<br/>trễ nhắc nợ T-3, sót mốc TSĐB ô tô & rủi ro lộ dữ liệu KHCN"])

    M1 --> PROBLEM
    M2 --> PROBLEM
    M3 --> PROBLEM
    M4 --> PROBLEM
    M5 --> PROBLEM
    M6 --> PROBLEM

    style G1 fill:#f0f7ff,stroke:#93c5fd,stroke-width:1.5px,color:#073a5f
    style G2 fill:#f8fafc,stroke:#94a3b8,stroke-width:1.5px,color:#073a5f
    style PROBLEM fill:#fff1f2,stroke:#e11d48,stroke-width:2.5px,color:#881337
    style M1 fill:#ffffff,stroke:#0e70b8,stroke-width:1.5px,color:#0f172a
    style M2 fill:#ffffff,stroke:#0e70b8,stroke-width:1.5px,color:#0f172a
    style M3 fill:#ffffff,stroke:#0e70b8,stroke-width:1.5px,color:#0f172a
    style M4 fill:#eef7ff,stroke:#0e70b8,stroke-width:1.5px,color:#0f172a
    style M5 fill:#fef9c3,stroke:#b45309,stroke-width:1.5px,color:#78350f
    style M6 fill:#fefce8,stroke:#facc15,stroke-width:1.5px,color:#713f12
```

### 3.2 Diễn giải Chi tiết 6 Nhóm Nguyên nhân (6M)

| Nhóm 6M | Nguyên nhân góp phần chính | Điểm đau trực tiếp | Hàm ý giải pháp cần xử lý |
| :--- | :--- | :---: | :--- |
| **1. Con người** | Khối lượng 150–300 `KHCN`/RM; thói quen ghi chép thủ công; bất tiện khi nhập liệu dài bằng bàn phím điện thoại ngoài thị trường. | `PP-01`, `PP-02`, `PP-04` | Tối ưu UX thao tác < 30 giây, tích hợp **Ghi chú giọng nói** và thẻ chọn nhanh (Quick Tags). |
| **2. Quy trình** | Thiếu luồng chuẩn nối liền `Lead` → `CIF` → Khoản vay; kiểm tra hạn nợ/TSĐB thủ công; `Team Lead` không có bảng điều khiển giám sát thời gian thực. | `PP-01`, `PP-04`, `PP-05` | Chuẩn hóa **Hành trình khách hàng 3 giai đoạn** (`REG-INT-05`) và job quét tự động 08:00 (`REG-INT-01`). |
| **3. Công nghệ** | Core Banking và LOS vận hành tách biệt trên máy tính bàn; thiếu ứng dụng Mobile chuyên dụng; giải pháp thương mại vượt xa ngân sách 0đ. | `PP-03`, `PP-04`, `PP-06` | Dùng **Flutter (`Q-01: A`)** + **Supabase RLS + FCM + Cron 08:00 (`Q-02: A`)** + cặp **Adapter API giả lập**. |
| **4. Dữ liệu** | Thiếu thực thể `Customer` duy nhất bảo toàn lịch sử từ `Lead` sang `CIF`; không có bảng `CallLog`/`ReminderLog` và trường tính hạn **Giấy đi đường** / bảo hiểm xe. | `PP-02`, `PP-03`, `PP-05` | Mô hình hóa dữ liệu tập trung trên PostgreSQL, đồng bộ `Read-only` từ Core/LOS và tính hạn tự động (`REG-INT-04`). |
| **5. Chính sách & Pháp lý** | Yêu cầu chặt chẽ về bảo mật bí mật ngân hàng (`REG-01`), dữ liệu cá nhân nhạy cảm (`REG-02`), an toàn CNTT (`REG-03`, `REG-04`), giao thông (`REG-05`), cấm ép bảo hiểm (`REG-06`), 5 nhóm nợ (`REG-07`) và thẩm định sau vay (`REG-08`). | `PP-05`, `PP-06` | Nhúng sẵn 13/13 `REG-xx`/`REG-INT-xx` vào thiết kế UI, DB RLS, Secure Storage và mẫu tin nhắn Zalo. |
| **6. Yếu tố bên ngoài** | Rào cản hệ điều hành iOS/Android với Call Log; Zalo cá nhân chặn prefill nội dung tin nhắn; giới hạn 60 giây và độ nhiễu môi trường của Speech-to-Text native. | `PP-01`, `PP-02`, `PP-04` | Dùng `tel:` + `AppLifecycleState.resumed`, luồng Copy + `zalo.me/{sdt}` kèm popup xác nhận 1 chạm (`Q-03: A`), và ô sửa văn bản sau nhận dạng giọng nói (`RSK-03`). |

## 4. Phân tích SWOT (Bối cảnh Hiện trạng & Dự án Cá nhân Ngân sách 0đ)

### 4.1 Ma trận SWOT (BABOK v3)

| Khía cạnh | Yếu tố Thuận lợi (Helpful) | Yếu tố Bất lợi (Harmful) |
| :--- | :--- | :--- |
| **Nội tại (Internal)** | **Điểm mạnh (Strengths)**<br>**S1:** Phạm vi dự án cực kỳ sắc nét và đã chốt `0 TBD` (`01-intake.md` v2.4), tập trung đúng 8 nhóm tính năng giá trị cao nhất cho `RM` bán lẻ IVB.<br>**S2:** Đã khóa hoàn chỉnh nền tảng **SSOT `01c`** (25 thuật ngữ chuẩn, 13/13 quy định Active `[Verified]`) và bộ token **IVB Cobalt Liquid Glass Design System** (Light-only) sẵn sàng áp dụng 1:1.<br>**S3:** Đã chốt sớm 3 quyết định kiến trúc tối ưu ngân sách 0đ (`Q-01: A` Flutter/Dart, `Q-02: A` Supabase RLS + FCM + Cron 08:00, `Q-03: A` Popup xác nhận Zalo 1 chạm).<br>**S4:** Chủ dự án kiêm nhiệm vai trò PO/BA/Builder có am hiểu thực tế nghiệp vụ bán lẻ ngân hàng Việt Nam (vay ô tô, giấy đi đường, nhóm nợ), giúp ra quyết định nhanh không qua tầng trung gian.<br>**S5:** Kiến trúc tách lớp qua **`Mock Core Banking Adapter API`** và **`Mock LOS Adapter API`** chuẩn OpenAPI 3.0 cho phép dùng chung Backend cho Phase 2 Web và dễ thay bằng hệ thống lõi thật khi mở rộng. | **Điểm yếu (Weaknesses)**<br>**W1:** Ngân sách 0đ buộc phải vận hành trên hạ tầng miễn phí (Supabase Free-tier tự tạm dừng sau 7 ngày không truy cập — `RSK-02`, giới hạn băng thông/dung lượng 500 MB).<br>**W2:** Nguồn lực thực hiện là cá nhân học tập (1 người), tiềm ẩn áp lực tiến độ trong khung 4–6 tuần cho cả tài liệu Pre-Dev và Phase 1 Mobile App.<br>**W3:** Không có quyền truy cập hệ thống Core Banking, LOS sản xuất và chưa có văn bản quy chế nội bộ chính thức của IVB (`REG-INT-01`–`REG-INT-05` ở trạng thái khung quy tắc giả lập).<br>**W4:** Không có công cụ nhắn tin tự động doanh nghiệp (ZNS/SMS có phí), nên vẫn cần thao tác dán và bấm gửi thủ công trên Zalo cá nhân (rủi ro `RM` quên xác nhận `ReminderLog` — `RSK-01`). |
| **Bên ngoài (External)** | **Cơ hội (Opportunities)**<br>**O1:** Nhu cầu số hóa công cụ di động cho `RM` khối bán lẻ tại Việt Nam đang tăng mạnh, tạo giá trị thực tiễn cao cho hồ sơ năng lực (portfolio) BA/Product chuyên sâu ngành Ngân hàng.<br>**O2:** Hệ sinh thái mã nguồn mở và miễn phí năm 2026 (Flutter Impeller, Supabase PostgreSQL RLS, FCM HTTP v1, Speech-to-Text native iOS/Android) đủ chín muồi để xây sản phẩm chất lượng cao với chi phí 0đ.<br>**O3:** Khung pháp lý mới (**Luật 91/2025/QH15**, **Thông tư 50/2024/TT-NHNN**, **Thông tư 31/2024/TT-NHNN**, **Luật 36/2024/QH15**) tạo chuẩn mực rõ ràng để thiết kế sản phẩm *Compliance-by-Design* vượt trội so với các công cụ quản lý thủ công.<br>**O4:** Có thể mở rộng tự nhiên sang **Phase 2 Web Portal** cho `Team Lead` và tích hợp thêm phân hệ bán chéo hoặc AI tóm tắt lịch sử chăm sóc từ kho dữ liệu chuẩn hóa sẵn. | **Thách thức (Threats)**<br>**T1:** Chính sách kiểm duyệt ngày càng siết chặt của Apple App Store và Google Play đối với quyền gọi điện, micro và bảo mật dữ liệu tài chính.<br>**T2:** Thay đổi hành vi hoặc giới hạn kỹ thuật từ ứng dụng bên thứ 3 (**Zalo cá nhân** có thể thay đổi cơ chế `zalo.me/{sdt}` hoặc OS thay đổi chính sách bảo vệ Clipboard — `RSK-04`).<br>**T3:** Độ chính xác nhận dạng **Ghi chú giọng nói** tiếng Việt trong môi trường ồn tại showroom ô tô có thể bị giảm với thuật ngữ viết tắt (`CIF`, `LOS`, `TSĐB` — `RSK-03`).<br>**T4:** Rủi ro mất đồng bộ thói quen người dùng: nếu ứng dụng mới có số chạm phức tạp hơn sổ tay/Excel, `RM` trong thực tế dễ quay lại cách làm thủ công cũ. |

### 4.2 Hàm ý Chiến lược (SO / WO / ST / WT) cho Pha Đề xuất Giải pháp (`04`)

- **Chiến lược SO (Tận dụng S1, S2, S3 + O2, O3):** Xây dựng ứng dụng **Flutter** theo đúng bộ token **IVB Cobalt Liquid Glass** trên **Supabase RLS + FCM**, biến việc tuân thủ 13/13 `REG-xx`/`REG-INT-xx` và tốc độ thao tác (< 30 giây) thành lợi thế cốt lõi so với quản lý thủ công.
- **Chiến lược WO (Khắc phục W1, W2, W4 + O2):** Thiết lập job health-check nhẹ tránh Supabase tự tạm dừng (`RSK-02`), ưu tiên phạm vi MVP Phase 1 tinh gọn (8 nhóm tính năng), và kích hoạt popup xác nhận 1 chạm (`Q-03: A`) để bù đắp việc không dùng ZNS trả phí.
- **Chiến lược ST (Dùng S1, S3 + đối phó T1, T2, T3, T4):** Tuyệt đối không xin quyền đọc Call Log hệ thống để tránh bị Store từ chối; cung cấp cả 2 nút **Copy & Mở Zalo** và **Share Sheet** làm phương án dự phòng; luôn cho phép `RM` sửa văn bản sau nhận dạng giọng nói và dùng Quick Tags.
- **Chiến lược WT (Giảm thiểu W3, W4 + T2, T4):** Tách sạch lớp `Mock Adapter API` để mô phỏng sát thực tế nhất mà không cần chạm dữ liệu sản xuất, đồng thời khóa chặt mẫu tin nhắn Zalo không chứa PII nhạy cảm để giảm rủi ro Clipboard (`RSK-04`).

## 5. Ma trận Phân tích Tác động (Impact Analysis Matrix)

### 5.1 Đánh giá Tác động trên 5 Khía cạnh Nghiệp vụ (Khi Chưa Giải quyết Vấn đề)

| Khía cạnh Tác động | Mô tả tác động cụ thể nếu duy trì hiện trạng AS-IS | Mức độ Nghiêm trọng | Khả năng Xảy ra | Mức Ưu tiên |
| :--- | :--- | :---: | :---: | :---: |
| **1. Vận hành nghiệp vụ (Business Operations)** | Quy trình tác nghiệp đứt gãy qua 3 giai đoạn (`Lead` → `CIF` → LOS); `RM` phải đối chiếu thủ công 4–5 công cụ; `Team Lead` không có báo cáo tức thời về danh sách đến hạn và tiến độ xử lý hồ sơ (`PP-01`, `PP-03`, `PP-05`). | **Cao (H)** | **Cao (H)** | **Rất cao (P1)** |
| **2. Trải nghiệm Khách hàng cá nhân (`KHCN`) & `Lead`** | `Lead` bị chăm sóc chậm hoặc phải nhắc lại nhu cầu nhiều lần; `KHCN` vay mua ô tô đối mặt rủi ro bị xử phạt giao thông nếu **Giấy đi đường** hết hạn mà không được nhắc (`REG-05`), hoặc nhận tin nhắn nhắc nợ thiếu chuẩn mực/sai thông tin (`PP-01`, `PP-02`, `PP-05`). | **Cao (H)** | **Trung bình (M)** | **Cao (P2)** |
| **3. Doanh thu / Chi phí & Rủi ro nợ quá hạn** | Nhắc nợ trễ hoặc bỏ sót khách hàng đến hạn kỳ này dẫn đến phát sinh **Nợ quá hạn & Nhóm nợ (1–5)**, kích hoạt nguyên tắc kéo nhóm nợ cao nhất cho toàn bộ dư nợ (`REG-07`), làm tăng chi phí trích lập dự phòng; bỏ lỡ cơ hội bán chéo trong **Danh mục 4 nhóm sản phẩm** từ dữ liệu thu nhập LOS (`PP-03`, `PP-04`). | **Cao (H)** | **Cao (H)** | **Rất cao (P1)** |
| **4. Tuân thủ pháp lý & Bảo mật (`REG-01`–`REG-08` & `REG-INT-01`–`REG-INT-05`)** | Lưu dữ liệu `CIF`, SĐT, mức lương, dư nợ trên Excel/Note cá nhân thiếu khóa App, thiếu phân quyền và không có Audit Log gây nguy cơ vi phạm nghiêm trọng `REG-01`, `REG-02`, `REG-03`, `REG-04` và `REG-INT-03`; rủi ro ngôn từ nhắc tái tục bảo hiểm vi phạm `REG-06` (`PP-05`, `PP-06`). | **Cao (H)** | **Cao (H)** | **Rất cao (P1)** |
| **5. Hiệu suất đội ngũ `RM` & `Team Lead`** | `RM` mất nhiều giờ mỗi tuần để lọc ngày đến hạn, gõ tin nhắn Zalo thủ công và lục lại ghi chú cũ thay vì tập trung tư vấn bán hàng; `Team Lead` tốn thời gian tổng hợp báo cáo nhóm thủ công và khó phát hiện sớm điểm nghẽn thu hồi nợ (`PP-01`, `PP-02`, `PP-04`). | **Trung bình (M)** | **Cao (H)** | **Cao (P2)** |

### 5.2 Ma trận Kiểm soát Độ phủ Tuân thủ (13/13 Active `REG-xx` & `REG-INT-xx`)

Để bảo đảm giai đoạn định nghĩa vấn đề không bỏ sót bất kỳ nghĩa vụ tuân thủ nào đã khóa tại `01c-regulations.md` v1.3, toàn bộ **13/13 quy định Active `[Verified]`** được ánh xạ vào khía cạnh tác động và phạm vi kiểm soát như sau:

| Mã REG | Khía cạnh tác động chính | Rủi ro nếu không xử lý trong Phạm vi Vấn đề | Yêu cầu khung giải quyết bắt buộc |
| :-: | :--- | :--- | :--- |
| **`REG-01`** | Tuân thủ & Bảo mật | Tiết lộ bí mật thông tin `KHCN`, dữ liệu Core Banking & LOS. | **`RM Data Isolation`**, ẩn `CIF`/SĐT màn hình tổng quan, che mặc định Lương/Dư nợ, **Audit Log**. |
| **`REG-02`** | Tuân thủ & Trải nghiệm KH | Xâm phạm dữ liệu cá nhân nhạy cảm (Luật `91/2025/QH15`, NĐ `356/2025/NĐ-CP`), lưu thừa file ghi âm, nhắn tin khi KH đã phản đối. | **`Online-first`** + TLS 1.3; **Ghi chú giọng nói** chỉ lưu văn bản (không lưu tệp âm thanh); tối thiểu hóa PII trong tin Zalo; cờ **`Opt-out`**. |
| **`REG-03`** | Tuân thủ & Vận hành | Lộ dữ liệu CRM khi thất lạc điện thoại cá nhân, thiếu nhật ký truy cập (TT `09/2020/TT-NHNN`). | **`App Lock`** (PIN 6 số / Sinh trắc học), Session Timeout 5 phút, **`Remote Session Revoke`**, **Audit Log**. |
| **`REG-04`** | Tuân thủ & Công nghệ | Lộ token/PIN lưu trữ không mã hóa, gọi API thiếu kiểm soát quyền (TT `50/2024/TT-NHNN`, SĐBS `77/2025/TT-NHNN`). | **Secure Storage (`Keychain`/`Keystore`)**, JWT + RBAC trên toàn bộ API, không cache dữ liệu KH ở tầng public/CDN. |
| **`REG-05`** | Trải nghiệm KH & Tuân thủ | Khách hàng vay ô tô hết hạn **Giấy đi đường** khi lưu thông (Luật `36/2024/QH15` Điều 56, NĐ `21/2021/NĐ-CP`). | Theo dõi bắt buộc `Ngày cấp`, `Chu kỳ` (mặc định 6 tháng), `Ngày hết hạn` và cảnh báo tự động `T-30` & `T-7`. |
| **`REG-06`** | Tuân thủ & Trải nghiệm KH | Vi phạm lệnh cấm gắn bán bảo hiểm không bắt buộc (Luật `32/2024/QH15` Điều 15 khoản 5). | Trường **Công ty bảo hiểm** cho phép chọn/nhập nhiều nhà cung cấp; mẫu tin nhắc tái tục không ép mua qua ngân hàng. |
| **`REG-07`** | Rủi ro nợ quá hạn & Doanh thu | Chậm phát hiện quá hạn gây chuyển nhóm nợ và kéo nhóm nợ cao nhất (TT `31/2024/TT-NHNN`). | Hiển thị rõ **Nhóm nợ (1–5)** và **DPD**, ưu tiên sắp xếp danh sách **Nhắc nợ tự động T-3** và gắn cờ nguy cơ chuyển nhóm. |
| **`REG-08`** | Vận hành & Rủi ro tín dụng | `RM` không nắm được năng lực pháp lý & tài chính sau vay để giám sát khoản vay (TT `39/2016`, `06/2023`, `12/2024/TT-NHNN`). | Đồng bộ chỉ đọc (`Read-only`) **Hồ sơ năng lực tài chính & pháp lý (LOS)** ở Giai đoạn 3 qua **`Mock LOS Adapter API`**. |
| **`REG-INT-01`** | Vận hành & Hiệu suất | Bỏ sót hạn trả nợ `T-3` và mốc TSĐB ô tô `T-30`/`T-7` do thiếu tự động hóa. | Job quét định kỳ **08:00** hàng ngày + Push Notification (FCM) + badge số lượng cho `RM` và tổng hợp cho `Team Lead`. |
| **`REG-INT-02`** | Trải nghiệm KH & Tuân thủ | Tin nhắn Zalo không nhất quán, lộ PII thừa, không lưu vết đã nhắc nợ. | Bộ **Mẫu tin nhắn Zalo cá nhân** cố định có biến động, cấm chèn CCCD/full STK/Lương/Tổng dư nợ, lưu `ReminderLog` qua popup 1 chạm (`Q-03: A`). |
| **`REG-INT-03`** | Tuân thủ & Hiệu suất `RM` | Lộ `CIF`/SĐT ở nơi công cộng, rủi ro Export dữ liệu hoặc lộ ảnh chụp màn hình App Switcher. | Ẩn hoàn toàn `CIF` & `SĐT` ở Dashboard/Danh sách (giữ **icon Gọi + icon Zalo**); **trong Chi tiết KH che mặc định 5 trường nhạy cảm (`SĐT`, `CIF`, `Mức lương/Thu nhập`, `Dư nợ`, `Số tiền kỳ trả nợ`) kèm `1-Tap Unmask`**, **Audit Log bất biến** và tự che lại sau 30 giây; **chặn Export cho `RM`**; **App Lock** 5 phút, **App Switcher `Privacy Blur`** & **Context-Preserving Re-Auth**; RBAC 2 vai trò (`01c` v1.4, chốt `CHG-06`). |
| **`REG-INT-04`** | Vận hành & Trải nghiệm KH | Sai sót ngày hết hạn **Giấy đi đường** khi có chu kỳ ngoại lệ (3 hoặc 12 tháng). | Trường `chu_ky_giay_di_duong_thang` mặc định `6` (chỉnh `1–12`), tự tính `ngay_het_han = ngay_cap + chu_ky`, lưu lịch sử gia hạn. |
| **`REG-INT-05`** | Vận hành & Dữ liệu | Đứt gãy lịch sử chăm sóc khi `Lead` mở `CIF` và giải ngân vay; rủi ro lưu file âm thanh. | Thực thể `Customer` nâng cấp liên tục `STAGE_1_LEAD` → `STAGE_2_CIF_CORE` → `STAGE_3_IVB_LOAN_LOS` không trùng lặp; Speech-to-Text chỉ lưu text; dữ liệu Core/LOS `Read-only`. |

## 6. Phạm vi Vấn đề (Problem Scope)

### 6.1 Ranh giới Vấn đề (Problem Boundary)

- **Điểm bắt đầu:** Thời điểm `RM` tiếp xúc và ghi nhận thông tin **Khách hàng tiềm năng (`Lead`)** lần đầu ngoài hiện trường (chưa có `CIF`), hoặc khi `RM`/`Team Lead` bắt đầu ca làm việc lúc 08:00 nhận danh sách cảnh báo hằng ngày.
- **Điểm kết thúc:** Thời điểm `RM` hoàn tất thao tác chăm sóc/nhắc nợ trên **Mobile App Phase 1** (gọi điện kèm ghi chú sau gọi, sao chép và gửi **Mẫu tin nhắn Zalo cá nhân** có xác nhận `ReminderLog`, cập nhật mốc gia hạn **Giấy đi đường** / **Bảo hiểm vật chất ô tô thế chấp**) và `Team Lead` theo dõi được trạng thái tổng hợp của cả nhóm theo thời gian thực.
- **Không gian hệ thống:** Nằm trọn trong ứng dụng **Mobile CRM Phase 1 (Flutter — iOS & Android)**, tầng Backend REST API dùng chung (OpenAPI 3.0), cơ sở dữ liệu **Supabase PostgreSQL (RLS)**, dịch vụ thông báo **FCM + Cron 08:00**, và hai lớp **`Mock Core Banking Adapter API`** & **`Mock LOS Adapter API`**.

### 6.2 Trong Phạm vi Giải quyết (In Scope — Phase 1 Mobile App)

1. **Quản lý `Lead` & Ghi chú giọng nói (GĐ1):** Tạo nhanh `Lead` (Tên, SĐT, Sản phẩm quan tâm, Trạng thái tiếp cận/tư vấn), ghi chú nhanh bằng Speech-to-Text native (≤ 60 giây, chỉ lưu văn bản, không lưu tệp âm thanh).
2. **Hồ sơ khách hàng 360° & Ghi chú tập trung:** Quản lý xuyên suốt **Hành trình khách hàng 3 giai đoạn** trên một bản ghi thống nhất (`STAGE_1_LEAD` → `STAGE_2_CIF_CORE` → `STAGE_3_IVB_LOAN_LOS`) không làm mất lịch sử tương tác cũ.
3. **Lịch sử cuộc gọi & Ghi chú sau gọi:** Bấm **icon Gọi nhanh (`tel:`)** trực tiếp từ Dashboard/Danh sách hoặc Chi tiết KH, tự động lưu vết cuộc gọi và bật popup ghi chú nhanh khi `RM` quay lại App.
4. **Theo dõi `Hồ sơ sau tạo CIF` & Đồng bộ `Mock Core Banking Adapter API` (GĐ2):** Hiển thị tiến độ hồ sơ sau mở `CIF` và **Danh mục 4 nhóm sản phẩm** (Khoản vay, Thẻ tín dụng, Tiền gửi/Tiết kiệm, Bảo hiểm Bancassurance) ở chế độ chỉ đọc.
5. **Đồng bộ `Mock LOS Adapter API` & Theo dõi `Lịch trả nợ` (GĐ3):** Hiển thị chỉ đọc **Hồ sơ năng lực tài chính & pháp lý (LOS)** (Mức lương/thu nhập, Tình trạng pháp lý, Tình trạng tài chính, Dư nợ, **Nhóm nợ (1–5)**, **DPD**) và **Lịch trả nợ** chi tiết từng kỳ tại IVB.
6. **Kiểm soát đặc thù `Khoản vay mua ô tô`:** Theo dõi **Giấy biên nhận thế chấp (Giấy đi đường)** (chu kỳ mặc định 6 tháng, cho phép chỉnh 1–12 tháng, lưu lịch sử gia hạn) và **Bảo hiểm vật chất ô tô thế chấp** (cho phép chọn/nhập nhiều công ty bảo hiểm theo `REG-06`), kích hoạt **Cảnh báo mốc TSĐB ô tô (T-30 & T-7)**.
7. **Nhắc nợ tự động T-3 & `Mẫu tin nhắn Zalo cá nhân`:** Job quét hằng ngày lúc **08:00** đẩy FCM + badge số lượng và danh sách KH đến hạn kỳ này; sinh mẫu tin chuẩn hóa không chứa PII thừa (`REG-INT-02`), hỗ trợ 1 chạm Copy & mở Zalo / Share Sheet và tự bật popup xác nhận 1 chạm để ghi `ReminderLog` (`Q-03: A`).
8. **Bảo mật, Phân quyền & Giám sát (`Team Lead`):** Thực thi **`Online-first`**, **Secure Storage**, **`App Lock`** (PIN 6 số / Sinh trắc học, timeout 5 phút), **`Remote Session Revoke`**, **Audit Log**, **Ẩn dữ liệu theo màn hình & Che số liệu tài chính (`REG-INT-03`)**, và **RBAC 2 vai trò** (**`RM Data Isolation`** qua PostgreSQL RLS + góc nhìn tổng hợp nhóm cho `Team Lead`).

### 6.3 Ngoài Phạm vi Giải quyết (Out of Scope — Khóa chống Scope Creep)

- **Phiên bản Website cho `RM` và `Team Lead`:** Chuyển sang **Phase 2** (chỉ thiết kế sẵn REST API dùng chung ở Phase 1).
- **Kết nối trực tiếp hệ thống Core Banking / LOS sản xuất của IVB:** Không thuộc Phase 1 (chỉ dùng **`Mock Core Banking Adapter API`** & **`Mock LOS Adapter API`** kết hợp nhập/import Excel thử nghiệm).
- **Dịch vụ nhắn tin Zalo OA/ZNS hoặc SMS có phí:** Không sử dụng do ràng buộc ngân sách 0đ.
- **Nghiệp vụ hạch toán, khởi tạo `CIF` mới, thẩm định/phê duyệt tín dụng hoặc giải ngân trên App:** App chỉ đóng vai trò CRM theo dõi và chăm sóc; dữ liệu Core Banking/LOS là chỉ đọc (`Read-only`).
- **Ghi âm cuộc gọi hay lưu trữ tệp âm thanh lên máy chủ:** Bị loại trừ tuyệt đối để tuân thủ `REG-02` và `REG-INT-05`.
- **Hạng mục Defer Phase 2 & Reject bổ sung (`01d`, `01e` `CR-07`, `01f`):** Kanban Web cho `Team Lead`, đính kèm ảnh/file chứng từ vào Ghi chú, cấu hình Workflow động & Webhook 2 chiều, bảng ngày lễ động (`Skip Non-Work Days`), Check-in GPS, quản lý mốc tuân thủ chi tiết Vay BĐS, tái tục phí năm 2+ Bancassurance & Dashboard KPI quý (Defer Phase 2); Mass Email, Customer Portal, AI Agents/AI tóm tắt cuộc gọi, đồng bộ ngoại tuyến toàn phần, tổng đài VoIP ghi âm, Household Roll-up (Reject).

### 6.4 Giả định Khung Vấn đề (Framing Assumptions)

- **ASM-01 (Thiết bị & Kết nối):** `RM` và `Team Lead` sử dụng điện thoại thông minh chạy iOS/Android có kết nối Internet ổn định (4G/5G/Wi-Fi) khi tác nghiệp và đã cài đặt ứng dụng Zalo cá nhân.
- **ASM-02 (Dữ liệu mô phỏng):** Dữ liệu từ **`Mock Core Banking Adapter API`**, **`Mock LOS Adapter API`** và bộ dữ liệu Import Excel trong môi trường học tập phản ánh đúng cấu trúc trường nghiệp vụ thực tế của Khối KHCN IVB, đồng thời toàn bộ dữ liệu mẫu đều là dữ liệu giả lập đã ẩn danh (`[Sanitized Mock Data]`), không chứa PII khách hàng thật.
- **ASM-03 (Khung quy tắc nội bộ giả lập):** Các quy định `REG-INT-01`–`REG-INT-05` đóng vai trò quy chế nội bộ chuẩn trong suốt dự án học tập và có thể điều chỉnh linh hoạt nếu áp dụng vào môi trường ngân hàng thực tế sau này.
- **ASM-04 (Xác nhận gửi Zalo):** Do Zalo cá nhân không cung cấp Webhook báo trạng thái gửi tin, độ chính xác của `ReminderLog` dựa trên hành động bấm xác nhận 1 chạm của `RM` tại popup khi quay lại App (`Q-03: A`).
- **ASM-05 (Hạ tầng miễn phí):** Khối lượng bản ghi thử nghiệm và số người dùng mô phỏng nằm gọn trong hạn mức miễn phí của Supabase Free-tier (500 MB DB) và FCM HTTP v1; job ping health-check hằng ngày trước 08:00 đảm bảo cơ sở dữ liệu không bị tự tạm dừng (`RSK-02`).

## 7. Tiêu chí Thành công (Success Criteria — Vấn đề Được Giải quyết Khi...)

Vấn đề nghiệp vụ được xác nhận giải quyết triệt để khi giải pháp đạt đồng thời **7 tiêu chí định lượng** bám sát KPI tại `01-intake.md` v2.7:

1. **SC-01 — Hoàn thiện Bộ Hồ sơ Pre-Dev Chuẩn DoR:** Đạt **100% PASS tại DoR Gate 4** (`0 Blocker`, `0/90` từ cấm theo `01c-glossary.md` v1.4, **100% ánh xạ 13/13 `REG-xx`/`REG-INT-xx`**, truy vết khép kín từ `01c` đến `11-api-spec.md` và Prototype HTML từng Module `10b`).
2. **SC-02 — Đầy đủ Phạm vi Phase 1 (`01-intake.md` v2.7):** Ứng dụng **Flutter Mobile App (iOS & Android)** vận hành thông suốt **8/8 nhóm tính năng cốt lõi** cùng `CR-01..07`, `01f` Adopt và phân tầng **`01d` Strategy A** (*Should Have*: đáo hạn tiết kiệm `T-7`/`T-3`, kích hoạt thẻ & `Cross-sell Tag`) trên **ngân sách 0đ**, kết nối thành công **`Mock Core Banking Adapter API`**, **`Mock LOS Adapter API`** và luồng nhập/import tay.
3. **SC-03 — Tốc độ Tạo `Lead` Ngoài Hiện trường:** Rút ngắn thời gian tạo mới một hồ sơ **`Lead`** kèm ghi chú nhu cầu xuống **< 30 giây** nhờ tính năng **Ghi chú giọng nói (`Voice-to-Text Note`)** (chỉ lưu văn bản, 0 tệp âm thanh được lưu trữ).
4. **SC-04 — Hiệu suất Nhắc nợ Tự động `T-3`:** Giảm **≥ 50% thời gian rà soát danh sách đến hạn và gửi tin nhắc nợ `T-3`** (mục tiêu giả lập đo trên kịch bản 20 `KHCN` đến hạn/ngày so với quy trình Excel + tự gõ Zalo), với **≥ 90% lượt mở Zalo được ghi nhận trạng thái vào `ReminderLog`** nhờ popup xác nhận 1 chạm (`Q-03: A`).
5. **SC-05 — Kiểm soát Tuyệt đối Mốc TSĐB Ô tô:** **100% `KHCN` có `Khoản vay mua ô tô`** trong bộ dữ liệu kiểm thử được hệ thống tự động tính đúng ngày hết hạn và phát **Cảnh báo mốc TSĐB ô tô (T-30 & T-7)** qua FCM vào lúc **08:00** cho cả **Giấy đi đường** (chu kỳ 6 tháng & ngoại lệ) lẫn **Bảo hiểm vật chất ô tô thế chấp**.
6. **SC-06 — Bảo toàn Dữ liệu Xuyên suốt 3 Giai đoạn:** **100% hồ sơ `Lead`** khi chuyển đổi sang có **`CIF`** (GĐ2) và có **Khoản vay IVB** (GĐ3) giữ nguyên toàn bộ lịch sử ghi chú, **Lịch sử cuộc gọi & Ghi chú sau gọi** mà không phát sinh bản ghi trùng lặp (`REG-INT-05`).
7. **SC-07 — Tuân thủ Bảo mật & Phân quyền Tuyệt đối:** Đạt **0 vi phạm** trên toàn bộ kịch bản kiểm thử bảo mật gồm: **`RM Data Isolation`** qua PostgreSQL RLS (RM A không đọc được dữ liệu RM B), **chặn Export dữ liệu cho `RM`**, ẩn 100% `CIF` & `SĐT` ở Dashboard/Danh sách, **che mặc định 5 trường nhạy cảm tại Chi tiết KH (`SĐT`, `CIF`, `Mức lương/Thu nhập`, `Dư nợ`, `Số tiền kỳ trả nợ`) kèm `1-Tap Unmask`** (**Audit Log bất biến** và tự che lại sau 30 giây), **App Switcher `Privacy Blur`**, **`Context-Preserving Re-Auth`** và **`App Lock`** tự kích hoạt đúng sau 5 phút nhàn rỗi (`REG-01`–`REG-04`, `REG-INT-03` v1.4, chốt `CHG-06`).

---
*Tạo bởi `ba-problem-definition` trong `ba-pipeline` v2.8 ngày 2026-12-20; cập nhật đồng bộ v1.2 ngày 2026-12-21 — Tuân thủ SSOT `01c-glossary.md` v1.4 & `01c-regulations.md` v1.4.*
