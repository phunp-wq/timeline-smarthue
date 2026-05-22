# Roadmap Tool — CDG (3 tháng) · Handoff

## Tổng quan
Tool quản lý roadmap nội bộ cho team CDG. Gồm 2 tab chính: sắp xếp task theo phase và timeline theo tuần.

---

## Stack
- HTML + CSS + Vanilla JS (single file)
- Font: **Be Vietnam Pro** (Google Fonts)
- Không dùng framework, không dependency ngoài font

---

## Tính năng đã hoàn thiện

### Tab 1 — Đầu việc
- Danh sách 19 task chia theo 5 nhóm: Tracking, Onboarding, Product & UX, Engineering, Strategy
- Kéo thả 2 chiều: kéo task từ list vào **4 phase zone** (Phase 1–4), kéo trả lại bình thường
- Card kéo đi được đánh dấu viền xanh (in-prio), kéo trả về sáng lại hoàn toàn
- Filter theo tag: Tracking / UX / Tech / Growth / Research
- Stats bar realtime: Tổng / Đã vào phase / Trên timeline / Chưa xếp

### Tab 2 — Timeline
- Grid 12 tuần (Tháng 5 → Tháng 7, T1–T4 mỗi tháng)
- **Phase bar** trên mỗi nhóm tuần — kéo cạnh trái/phải để co giãn tự do (mouse resize)
- Kéo task từ panel "Chưa lên lịch" vào ô tuần × nhóm
- Chip màu theo phase tương ứng
- Bấm ✕ trên chip để xóa khỏi timeline
- Panel trái: pool task chưa lên lịch + tóm tắt số lượng mỗi phase

---

## Design Tokens

```css
/* Backgrounds */
--bg: #f5f4f0
--card: #fff
--card-hover: #f9f8f5
--border: #ddd9ce
--border-light: #ede9e0

/* Text */
--text-primary: #1a1a18
--text-secondary: #888780
--text-muted: #b4b2a9

/* Phases */
--ph1: #534AB7   bg: #eeedfe   border: #c8c4f0
--ph2: #0F6E56   bg: #e1f5ee   border: #9fe1cb
--ph3: #993C1D   bg: #faece7   border: #f0997b
--ph4: #854F0B   bg: #faeeda   border: #fac775

/* Tags */
--tracking: bg #f0efe8 / color #5f5e5a
--tech:     bg #e6f0fb / color #1a5fa8
--ux:       bg #eeedfe / color #4a42b0
--research: bg #e0f5ec / color #0d6b4f
--growth:   bg #eaf3de / color #3a6d10
```

---

## Data

### 19 Tasks
```js
[
  {id:'t1', label:'Define & sắp xếp lại tracking',       grp:'Tracking',     tags:['tracking']},
  {id:'t2', label:'Thêm tracking thời gian kết nối',     grp:'Tracking',     tags:['tracking']},
  {id:'t3', label:'Log fail state Blue & Bridge',        grp:'Tracking',     tags:['tracking','tech']},
  {id:'t4', label:'Nghiên cứu BigQuery cho DA',          grp:'Tracking',     tags:['tracking','research']},
  {id:'o1', label:'Onboarding mới — màn đơn + kết nối', grp:'Onboarding',   tags:['ux']},
  {id:'o2', label:'Breakdown journey connect',           grp:'Onboarding',   tags:['ux','research']},
  {id:'o3', label:'UT cho sản phẩm (định tính)',         grp:'Onboarding',   tags:['research','ux']},
  {id:'p1', label:'Tối ưu Paywall',                      grp:'Product & UX', tags:['ux','growth']},
  {id:'p2', label:'Update Clean UI',                     grp:'Product & UX', tags:['ux']},
  {id:'p3', label:'Quick Mode (HuePro)',                 grp:'Product & UX', tags:['ux']},
  {id:'p4', label:'CSAT + Survey InApp',                 grp:'Product & UX', tags:['ux','growth']},
  {id:'p5', label:'Suggest màu cho User',                grp:'Product & UX', tags:['ux']},
  {id:'e1', label:'Tách prod & staging',                 grp:'Engineering',  tags:['tech']},
  {id:'e2', label:'Tối ưu BLE với Bridge',               grp:'Engineering',  tags:['tech','research']},
  {id:'e3', label:'Widget + Live Activity',              grp:'Engineering',  tags:['tech']},
  {id:'e4', label:'Thêm các đèn mới',                   grp:'Engineering',  tags:['tech']},
  {id:'e5', label:'Lưu trạng thái đèn BLE',             grp:'Engineering',  tags:['tech']},
  {id:'s1', label:'Phase Plan → metrics → benchmark',   grp:'Strategy',     tags:['growth','research']},
  {id:'s2', label:'Define lỗi Blue & Bridge',           grp:'Strategy',     tags:['growth','tracking']},
]
```

### 4 Phases (default week range)
```js
[
  {id:'ph1', label:'Phase 1', color:'#534AB7', bg:'#eeedfe', start:0,  end:2},
  {id:'ph2', label:'Phase 2', color:'#0F6E56', bg:'#e1f5ee', start:3,  end:5},
  {id:'ph3', label:'Phase 3', color:'#993C1D', bg:'#faece7', start:6,  end:8},
  {id:'ph4', label:'Phase 4', color:'#854F0B', bg:'#faeeda', start:9,  end:11},
]
```

### 12 Tuần
```js
// wi = week index (0–11)
[
  {wi:0,  m:'Tháng 5', label:'T1 28/4–4/5'},
  {wi:1,  m:'Tháng 5', label:'T2 5–11/5'},
  {wi:2,  m:'Tháng 5', label:'T3 12–18/5'},
  {wi:3,  m:'Tháng 5', label:'T4 19–25/5'},
  {wi:4,  m:'Tháng 6', label:'T1 26/5–1/6'},
  {wi:5,  m:'Tháng 6', label:'T2 2–8/6'},
  {wi:6,  m:'Tháng 6', label:'T3 9–15/6'},
  {wi:7,  m:'Tháng 6', label:'T4 16–22/6'},
  {wi:8,  m:'Tháng 7', label:'T1 23–29/6'},
  {wi:9,  m:'Tháng 7', label:'T2 30/6–6/7'},
  {wi:10, m:'Tháng 7', label:'T3 7–13/7'},
  {wi:11, m:'Tháng 7', label:'T4 14–20/7'},
]
```

---

## State Model
```js
prioMap = {}  // { [taskId]: { pcard: HTMLElement, phase: 'ph1'|'ph2'|'ph3'|'ph4' } }
tlMap   = {}  // { [taskId]: { wi: number } }
phases  = []  // mutable copy of PHASE_CFG, start/end thay đổi khi resize
```

---

## Việc cần làm tiếp

| # | Tính năng | Ghi chú |
|---|-----------|---------|
| 1 | **Lưu state** | localStorage hoặc JSON export/import |
| 2 | **Thêm / sửa / xóa task** | Modal hoặc inline edit |
| 3 | **Milestone marker** | Cắm mốc trên timeline theo tuần |
| 4 | **Deadline per task** | Hiển thị trên chip |
| 5 | **Export** | PDF hoặc share link |
| 6 | **Responsive mobile** | Hiện tại chỉ tối ưu cho desktop |
| 7 | **Assignee** | Gán người cho từng task |
| 8 | **Drag trong timeline** | Di chuyển chip giữa các ô tuần |
