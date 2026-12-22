# IVB Cobalt Liquid Glass — Diagram Theme Presets

Đồng bộ 1:1 với **IVB Cobalt Liquid Glass Design System (Chế độ Sáng duy nhất)** và chuẩn chữ sơ đồ bắt buộc **12px**.

## 1. Mermaid Init Block (Copy-Paste)

```mermaid
%%{init: {
  'theme': 'base',
  'flowchart': {
    'htmlLabels': true,
    'curve': 'basis',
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
```

## 2. PlantUML Skinparam Block (Copy-Paste)

```plantuml
skinparam backgroundColor #f8fbff
skinparam defaultFontName "Plus Jakarta Sans"
skinparam defaultFontSize 12
skinparam defaultFontColor #0f172a
skinparam ArrowColor #334155
skinparam ArrowThickness 1.5
skinparam ActivityBackgroundColor #ffffff
skinparam ActivityBorderColor #0e70b8
skinparam ActivityDiamondBackgroundColor #eff8ff
skinparam ActivityDiamondBorderColor #0e70b8
skinparam SequenceParticipantBackgroundColor #dbeeff
skinparam SequenceParticipantBorderColor #0e70b8
skinparam SequenceLifeLineBorderColor #334155
skinparam ActorBorderColor #073a5f
skinparam ActorBackgroundColor #ffffff
skinparam NoteBackgroundColor #fefce8
skinparam NoteBorderColor #facc15
```

## 3. Canonical Status Legend (BA Diagrams & Tables)

| Trạng thái | Nền (Fill) | Viền / Chữ (Stroke / Text) | Ứng dụng chuẩn |
|---|---|---|---|
| **Start / Active / Approved** | `#ecfdf5` | `#047857` | BPMN Start Event, Đã chốt, Hoàn tất |
| **Pending / Intermediate / Warning** | `#fef9c3` | `#b45309` | BPMN Intermediate, Nhắc hạn BH T-7, Hẹn gọi lại |
| **Urgent / End / Rejected** | `#fff1f2` | `#e11d48` | BPMN End Event (3.5px), Đáo hạn T-3, Từ chối |
| **Primary / System Node** | `#eef7ff` | `#0e70b8` | Khối dịch vụ, Cổng Gateway, Thực thể ERD |
| **Note / Highlight (Solar)** | `#fefce8` | `#facc15` | Ghi chú sơ đồ, Điểm nhấn IVB Solar |
