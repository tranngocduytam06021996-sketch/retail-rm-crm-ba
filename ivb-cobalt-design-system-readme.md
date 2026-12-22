# IVB Cobalt Liquid Glass — Brand Book & Design System Guide

**Dự án áp dụng:** IVB Retail RM CRM (Ứng dụng di động Chuyên viên QHKH Bán lẻ & Bộ Sơ đồ phân tích BA)  
**Phiên bản:** `2.0.0` — **Chính thức (Chế độ Sáng duy nhất · Light-Only)**  
**Ngày chốt:** `2026-12-20`  
**Tiêu chuẩn tuân thủ:** WCAG 2.1 Level AA (`>= 4.5:1` chữ thường, `>= 3.0:1` icon/viền/chữ lớn) · OMG UML 2.5 · OMG BPMN 2.0 · Crow's Foot ERD · ISO 5807

---

## 1. Kiến trúc Hệ thống & Thứ tự Ưu tiên Nguồn

Hệ thống thiết kế **IVB Cobalt Liquid Glass** kết hợp trải nghiệm kính mờ hiện đại kiểu iOS cho ứng dụng di động và kỷ luật hình học nghiêm ngặt cho hệ thống sơ đồ phân tích nghiệp vụ/kỹ thuật. Mọi xung đột thiết kế được giải quyết theo đúng thứ tự ưu tiên 3 tầng:

| Thứ tự | Nguồn chuẩn | Phạm vi áp dụng |
| :---: | :--- | :--- |
| **1 (Cao nhất)** | **Định hướng thương hiệu IVB Cobalt Liquid Glass** | Bảng màu Cobalt Light (`#0E70B8`, `#073A5F`, `#38BDF8`, `#FACC15`), vật liệu kính mờ phản quang (`blur(26px)`), phông `Plus Jakarta Sans` + `Space Grotesk`, bố cục tối giản ít chữ và thao tác 1 chạm cho RM. |
| **2** | **Tài sản hình ảnh & Logo IVB chính thức** | Logo IVB PNG phiên bản Sáng (`LOGO_LIGHT`) giữ nguyên tỷ lệ gốc, bộ icon nét mảnh SVG `currentColor` (`stroke-width: 2`). |
| **3 (Nền tảng)** | **Kiến trúc Token & Chuẩn Sơ đồ Quốc tế** | Token CSS `--ds-*` / `--diag-*`, tệp W3C `tokens.json`, lưới `8px`, và kỷ luật hình học chuẩn OMG UML 2.5 / BPMN 2.0 / Crow's Foot ERD (khóa chữ sơ đồ `12px`). |

---

## 2. Tính cách Thương hiệu & Nguyên tắc Vật liệu Kính mờ

- **Tinh gọn & Ít chữ nhất có thể:** Ưu tiên con số lớn (`tabular-nums`), biểu tượng rõ nghĩa, thẻ trạng thái ngắn (`T-3`, `BH T-7`, `VIP`) và thao tác 1 chạm (gọi điện, lưu ghi chú sau gọi).
- **Kính mờ Sáng phản quang (Light-Only Liquid Glass):** Không dùng chế độ tối. Các bề mặt thẻ dùng nền bán trong suốt (`rgba(255, 255, 255, 0.52)` đến `0.72`) kết hợp `backdrop-filter: blur(26px) saturate(190%)`, viền phản quang trắng trên cạnh trên (`inset 0 1.5px 1px rgba(255,255,255,0.94)`) nổi trên nền cực quang dịu Cobalt – Sky – Solar.
- **Tách bạch UI và Ký hiệu Sơ đồ:** Các bo góc mềm (`20px–32px`, `999px`) áp dụng cho giao diện ứng dụng và khung trang tài liệu, tuyệt đối không ghi đè lên hình học bắt buộc của sơ đồ (ví dụ: Lớp UML giữ góc vuông `0px`, Tác vụ BPMN bo `10px`).

---

## 3. Hướng dẫn Màu sắc & Kiểm định Tương phản WCAG 2.1 AA

> Toàn bộ tỷ lệ tương phản bên dưới được tính trực tiếp từ độ chói tương đối WCAG 2.1 trên mã HEX thực tế.

### 3.1. Bảng màu Giao diện Ứng dụng (`--ds-*`)

| Vai trò | Token | Mã HEX / Giá trị | Mục đích sử dụng |
| :--- | :--- | :--- | :--- |
| **Nền trang (Canvas)** | `--ds-surface-canvas` | `#F5F9FD` | Nền gốc toàn màn hình phía sau các khối cực quang dịu. |
| **Kính L1 (Thẻ tiêu chuẩn)** | `--ds-glass-bg` | `rgba(255,255,255,0.52)` | Thẻ khách hàng, thẻ nhắc việc, ô tìm kiếm (`blur(26px)`). |
| **Kính L2 (Nổi / Modal / Dock)** | `--ds-glass-bg-strong` | `rgba(255,255,255,0.72)` | Thanh điều hướng nổi, Bottom Sheet ghi chú sau gọi, Hồ sơ 360°. |
| **Màu Chính (IVB Cobalt)** | `--ds-color-primary` | `#0E70B8` | Nút hành động chính, tab đang chọn, viền focus, liên kết. |
| **Màu Đậm (Deep Navy)** | `--ds-color-primary-deep` | `#073A5F` | Tiêu đề thương hiệu, đầu gradient chính, viền đậm sơ đồ. |
| **Ánh sáng Sky (Ambient)** | `--ds-color-sky` | `#38BDF8` | Khối cực quang phản chiếu sau kính và dải màu phụ. |
| **Điểm nhấn Solar (IVB)** | `--ds-color-solar` | `#FACC15` | Điểm nhấn vòng KPI, ghi chú sơ đồ, ánh sáng cực quang phụ. |
| **Gọi 1 chạm (Call Green)** | `--ds-gradient-call` | `#10B981` → `#059669` | Dành riêng cho nút gọi điện tròn 1 chạm trên mọi danh sách. |
| **Chữ Chính / Phụ / Mờ** | `--ds-text-primary` / `secondary` / `muted` | `#0F172A` / `#475569` / `#64748B` | Phân cấp thông tin rõ ràng trên nền kính sáng. |

### 3.2. Bảng màu Ngữ nghĩa & Trạng thái (UI & Sơ đồ)

| Trạng thái | Nền (Fill) | Chữ / Viền | Ứng dụng UI & Sơ đồ |
| :--- | :--- | :--- | :--- |
| **Hoàn tất / Đã chốt / Start** | `#ECFDF5` | `#047857` | Trạng thái Đã chốt, BPMN Start Event (viền đơn `1.5px`). |
| **Cảnh báo / Trung gian** | `#FEF9C3` | `#B45309` | Nhắc hạn `BH T-7`, Hẹn gọi lại, BPMN Intermediate (viền kép). |
| **Khẩn cấp / Từ chối / End** | `#FFF1F2` | `#E11D48` (chữ nhỏ dùng `#9F1239`) | Đáo hạn `T-3`, BPMN End Event (viền dày `3.5px`). |
| **Thông tin / Nút hệ thống** | `#EEF7FF` | `#0E70B8` | Thẻ sản phẩm, Cổng Gateway BPMN, Khối dịch vụ/ERD. |
| **Ghi chú (Annotation)** | `#FEFCE8` | `#FACC15` (viền) / `#0F172A` (chữ) | Thẻ ghi chú UML/BPMN và điểm nhấn Solar. |

### 3.3. Bảng Kiểm định Tương phản WCAG 2.1 (Đã tính toán)

| Cặp màu kiểm định | Tỷ lệ | Mức đạt | Ghi chú kỹ thuật |
| :--- | :---: | :---: | :--- |
| `#0F172A` trên `#F5F9FD` (Chữ chính / Nền) | `16.88:1` | **AAA** | Đạt tối ưu cho toàn bộ nội dung chính. |
| `#073A5F` trên `#F5F9FD` (Navy / Nền) | `11.16:1` | **AAA** | Đạt tối ưu cho tiêu đề và tên thực thể. |
| `#475569` trên `#F5F9FD` (Chữ phụ / Nền) | `7.16:1` | **AAA** | Đạt tối ưu cho mô tả phụ & nhãn trường. |
| `#FFFFFF` trên `#073A5F` (Trắng / Deep Navy) | `11.80:1` | **AAA** | Đạt tối ưu cho nút gradient tối. |
| `#FFFFFF` trên `#0E70B8` (Trắng / Cobalt) | `5.21:1` | **AA** | Đạt chuẩn AA cho nút Primary và huy hiệu VIP. |
| `#0F172A` trên `#FACC15` (Chữ đậm / Solar) | `11.66:1` | **AAA** | Bắt buộc dùng chữ tối trên nền vàng Solar. |
| `#FFFFFF` trên `#FACC15` (Trắng / Solar) | `1.53:1` | **FAIL** | **Cấm dùng:** Không bao giờ đặt chữ trắng lên nền vàng Solar. |
| `#047857` trên `#ECFDF5` (Success Badge) | `5.21:1` | **AA** | Đạt AA cho nhãn và biểu tượng hoàn tất. |
| `#B45309` trên `#FEF9C3` (Warning Badge) | `4.68:1` | **AA** | Đạt AA cho nhãn cảnh báo `BH T-7`. |
| `#0E70B8` trên `#EEF7FF` (Cobalt / Sky Tint) | `4.81:1` | **AA** | Đạt AA cho thẻ thông tin và tiêu đề sơ đồ. |
| `#FFFFFF` trên `#059669` (Icon gọi / Call Green) | `3.77:1` | **AA-Large** | Hợp lệ cho icon gọi lớn (`>= 3.0:1`); nếu đặt chữ nhỏ lên nền xanh lá phải dùng `#047857` (`5.21:1`). |
| `#E11D48` trên `#FFF1F2` (Danger Badge) | `4.28:1` | **AA-Large** | Với nhãn chữ nhỏ `10–12px`, ưu tiên chữ `#9F1239` trên `#FFF1F2` để vượt ngưỡng `4.5:1`. |

---

## 4. Quy chuẩn Kiểu chữ (Typography)

- **Phông giao diện (`--ds-font-sans`):** `'Plus Jakarta Sans', -apple-system, BlinkMacSystemFont, 'SF Pro Display', sans-serif` — hiển thị dấu tiếng Việt tròn, hiện đại, rõ ở cỡ nhỏ.
- **Phông số liệu KPI (`--ds-font-num`):** `'Space Grotesk', 'Plus Jakarta Sans', -apple-system, sans-serif` kết hợp `font-variant-numeric: tabular-nums` để số tiền và đồng hồ gọi thẳng hàng tuyệt đối.
- **Phông mã & thuộc tính sơ đồ (`--cds-font-mono`):** `'IBM Plex Mono', Consolas, monospace` dùng cho mã CIF, khóa `PK`/`FK`/`UK`, kiểu dữ liệu, `[guard]` và stereotype `«include»`.

| Vai trò | Phông chữ | Cỡ / Dòng | Độ đậm | Phạm vi áp dụng |
| :--- | :--- | :---: | :---: | :--- |
| **KPI Hero** | `Space Grotesk` | `38px / 38px` | `700` | Tổng dư nợ, tổng huy động trên màn hình Hôm nay. |
| **KPI Thẻ cảnh báo** | `Space Grotesk` | `19px / 22px` | `700` | Giá trị khoản vay đáo hạn `4.2 tỷ`, phí bảo hiểm `48 tr`. |
| **Tiêu đề Màn hình / Sheet** | `Plus Jakarta Sans` | `16px / 22px` | `800` | Tiêu đề Bottom Sheet, Hồ sơ 360°, Khung sơ đồ ngoài cùng. |
| **Tên Khách hàng / Nút chính** | `Plus Jakarta Sans` | `13.5px / 18px` | `700` | Tên khách trên danh sách, nút hành động chính. |
| **Nhãn Sơ đồ (KHÓA CỨNG)** | `Plus Jakarta Sans` / `IBM Plex Mono` | **`12px / 16px`** | `500–700` | **Bắt buộc cho 100% nhãn nút, thuộc tính, phương thức, bản số sơ đồ.** |
| **Nhãn nhỏ / Dock / Badge** | `Plus Jakarta Sans` | `10px–11px` | `700–800` | Nhãn tab thanh điều hướng nổi, thẻ `T-3`, `VIP`. |

---

## 5. Lưới Khoảng cách, Bo góc & Kỷ luật Hình học

- **Lưới chuẩn:** `8px` (`4px`, `8px`, `12px`, `16px`, `24px`, `32px`) áp dụng cho cả khoảng đệm UI di động và bước căn tâm nút sơ đồ.
- **Bo góc UI App (Liquid Glass):** `14px` (nút nhỏ, ô nhập), `20px` (thẻ danh sách, thẻ cảnh báo), `26px` (thẻ Hero KPI), `30px` (Bottom Sheet), `999px` (Floating Pill Dock, Dynamic Island, nút tròn gọi).
- **Kỷ luật Hình học Sơ đồ (Không dùng bo góc UI):**
  - **UML 2.5:** Khối Class / Interface / System Boundary giữ góc vuông `0px`; Hành động/Trạng thái bo `12–14px`; nét đứt `6 4` cho `«include»`, `«extend»`, `Realization`, `Return`.
  - **BPMN 2.0:** Tác vụ `144×72px` (`rx=10`); Sự kiện `36px` phân biệt bằng độ dày viền (Bắt đầu `1.5px` đơn, Trung gian `1.5px` kép, Kết thúc `3.5px` dày); Cổng rẽ nhánh `44×44px`.
  - **ERD Crow's Foot:** Bảng rộng tối thiểu `208px`, ghi rõ `PK`/`FK`/`UK` và đủ ký hiệu tối thiểu–tối đa (`||`, `|o`, `|<`, `o<`).

---

## 6. Danh mục Thành phần (UI Mobile + Diagramming)

### 6.1. Thành phần Giao diện Ứng dụng Di động (`ivb-crm-glass-v2.html`)

1. **Dynamic Island Status Pill:** Hiển thị ngữ cảnh hệ thống và phản hồi toast ngắn (`Đã lưu ghi chú`, `Đã copy SĐT`) thay cho hộp thoại `alert()`.
2. **Hero Glass KPI Card:** Chuyển đổi nhanh `Dư nợ / Huy động / KPI` bằng thanh phân đoạn kính kèm vòng tiến độ gradient Cobalt → Solar.
3. **Urgent Alert Horizontal Rail:** Thẻ nhắc việc ngang (`T-3`, `BH T-7`, `Giấy xe`) tích hợp nút gọi 1 chạm và tự mờ đi khi đánh dấu hoàn tất.
4. **Priority Customer Glass Row:** Avatar gradient chữ viết tắt, nhãn `VIP`, thông tin tối giản 1 dòng, số tiền và nút gọi xanh 1 chạm.
5. **Floating iOS Pill Dock + Quick Add Orb (`+`):** Thanh điều hướng 4 tab nổi (`Hôm nay`, `Gọi`, `Khách`, `Glass DS`) tách rời khỏi mép dưới, cho phép nội dung trượt mờ phía sau.
6. **Full-Screen Glass In-Call Overlay:** Vòng sóng nhịp gọi, bộ đếm thời gian, nút kính tròn (`Tắt mic`, `Loa ngoài`, `Copy Zalo`) và nút kết thúc đỏ.
7. **Post-Call Quick Note Bottom Sheet:** Tự động bật lên ngay khi kết thúc cuộc gọi với 5 thẻ kết quả 1 chạm (`Hẹn ký hồ sơ`, `Đã chốt`, `Gửi bảng tính`, `Gọi lại sau`, `Không nghe máy`) và ô tự động đóng nhắc việc.
8. **Customer 360° & Add CIF Sheets:** Xem nhanh tổng dư nợ/huy động, danh sách sản phẩm, lịch sử gọi và thêm nhanh khách hàng mới.

### 6.2. Thành phần Sơ đồ (`ivb-cobalt-diagramming-ds.html` & `ivb-cobalt-diagram-theme.md`)

- **UML 2.5:** Use Case (6 ký hiệu), Class (10 ký hiệu), Sequence (6 ký hiệu), Activity & State Machine (7 ký hiệu).
- **BPMN 2.0:** Sự kiện (6 ký hiệu), Hoạt động & Quy trình con (4 ký hiệu), Cổng rẽ nhánh XOR/AND/OR (3 ký hiệu), Pool/Lane, Sequence/Message/Association Flow & Dữ liệu (6 ký hiệu).
- **Phân tích Dữ liệu & Kiến trúc:** ERD Crow's Foot kèm sandbox đổi bản số trực tiếp (6 ký hiệu), DFD Gane-Sarson (4 ký hiệu), Flowchart ISO 5807 (6 ký hiệu), Khối Kiến trúc Hệ thống (6 ký hiệu).
- **Tích hợp BA Pipeline:** Preset `%%{init:...}%%` cho Mermaid và `skinparam` cho PlantUML đồng bộ 1:1 với bảng màu Cobalt Light.

---

## 7. Quy tắc Tài sản Hình ảnh & Bảo mật Nghiệp vụ

- **Logo IVB:** Chỉ dùng bản PNG chính thức nền sáng (`LOGO_LIGHT`), chiều cao tiêu chuẩn `26px` trên thanh tiêu đề, giữ nguyên tỷ lệ khung hình, không tự vẽ lại bằng chữ hoặc kéo giãn.
- **Quy tắc Bảo mật Dữ liệu Khách hàng (RM CRM):**
  - Không lưu trữ bản ghi âm cuộc gọi (chỉ lưu ghi chú dạng văn bản).
  - Bật nút kiểm soát hiển thị số điện thoại/thông tin nhạy cảm theo đúng quy định bảo mật nội bộ (`REG-INT-03`) khi triển khai bản chính thức (ẩn CIF & SĐT trên danh sách tổng quan, chỉ xem đầy đủ trong chi tiết khách hàng kèm kiểm soát truy cập RM / Team Lead).

---

## 8. Quy tắc Nên / Không nên (Do / Don't)

| Hạng mục | NÊN (Đúng chuẩn) | KHÔNG NÊN (Cần tránh) |
| :--- | :--- | :--- |
| **Mật độ chữ trên Mobile** | Giới hạn mỗi hàng khách hàng tối đa 2 dòng ngắn + 1 số KPI + 1 nút gọi. | Nhồi bảng nhiều cột, đoạn mô tả dài hoặc nhiều nút phụ cạnh nhau trên màn hình `390px`. |
| **Dùng màu Solar `#FACC15`** | Dùng làm điểm nhấn vòng KPI, viền ghi chú sơ đồ, ánh sáng nền hoặc nút CTA chữ đen `#0F172A`. | Đặt chữ trắng trên nền vàng Solar (`1.53:1` — không đạt chuẩn đọc). |
| **Chế độ hiển thị** | Giữ thống nhất duy nhất chế độ **Cobalt Light**. | Tự ý thêm nút chuyển Dark Mode hoặc bảng màu tím/hồng ngoài hệ thống. |
| **Chữ & Nét trong Sơ đồ** | Giữ cứng cỡ chữ `12px` và phân biệt BPMN Start/Interm/End bằng cả độ dày viền lẫn màu sắc. | Thu nhỏ chữ sơ đồ xuống `8–10px` hoặc kéo Sequence Flow nét liền xuyên qua hai Pool BPMN khác nhau. |

---

## 9. Danh mục Tệp Đồng bộ & Checklist Bàn giao

Toàn bộ tài sản thiết kế của dự án **IVB Retail RM CRM** đã được lưu đồng bộ tại thư mục máy tính `E:\Antigravity\ba-workspace-ivb\output\projects\retail-rm-crm\` và thư mục Google Drive `BA Project - Retail RM CRM`:

| Tệp | Vai trò |
| :--- | :--- |
| `ivb-crm-lean-v1.html` | Bản mẫu v1 (Web + App nền phẳng IVB Sunlit Sky × Carbon — lưu trữ đối chiếu). |
| `ivb-crm-glass-v2.html` | **Ứng dụng Mobile RM CRM v2 chính thức** (IVB Cobalt Liquid Glass, Light-Only) kèm tab **Glass DS**. |
| `ivb-cobalt-glass-tokens.css` | Bộ biến CSS Custom Properties (`--ds-*`) chuẩn sản xuất (Light-Only). |
| `ivb-cobalt-glass-tokens.json` | Bộ token chuẩn W3C Design Tokens (Light-Only). |
| `ivb-cobalt-diagramming-ds.html` | **Hệ thống Thiết kế Sơ đồ tương tác** (60+ ký hiệu UML 2.5, BPMN 2.0, ERD, DFD, Flowchart, Kiến trúc). |
| `ivb-cobalt-diagram-theme.md` | Khối cấu hình copy-paste cho **Mermaid** & **PlantUML** và bảng chú giải trạng thái BA. |
| `ivb-cobalt-design-system-readme.md` | Tài liệu **Brand Book & Kiến trúc Design System** tổng hợp (tệp này). |

### Checklist Kiểm tra trước khi Đưa vào Phát triển (Dev Handoff)

- [ ] Kiểm tra hiển thị thực tế trên màn hình iOS (`390×844px`) và Android (`360×800px`) để đảm bảo hiệu ứng `backdrop-filter` mượt mà, không giật khung hình khi cuộn danh sách dài.
- [ ] Áp dụng `REG-INT-03` đầy đủ trên bản code thật (ẩn CIF & SĐT trên Dashboard/Danh sách, chỉ hiện trong Chi tiết khách hàng và che mặc định Thu nhập/Dư nợ LOS kèm Audit Log).
- [ ] Dùng `#9F1239` cho chữ nhãn Danger cỡ nhỏ (`10–12px`) trên nền `#FFF1F2` để đạt đủ chuẩn tương phản `>= 4.5:1`.
- [ ] Nhúng trực tiếp khối `%%{init:...}%%` hoặc `skinparam` từ `ivb-cobalt-diagram-theme.md` vào mọi tài liệu BRD, Functional Spec và UI Spec trong quy trình BA.
