# Product Spec — FitTrack

> Generated from Product Brief. Last updated: 2026-04-07

---

## 1. Problem & Scope

### 1.1 Problem

Nguoi tap gym nghiep du khong co cach don gian de ghi lai bai tap va theo doi tien trinh suc khoe. Ho dung ghi chu hoac bang Excel, dan den du lieu roi rac, kho phan tich, va de bo cuoc sau 2-3 tuan.

### 1.2 Target Users

| Attribute | Description |
|-----------|-------------|
| Persona | Nam/nu 20-35 tuoi, tap gym 2-4 lan/tuan |
| Role | Nguoi tap ca nhan (khong phai PT) |
| Context | Dung app tai phong gym, giua cac set |
| Motivation | Muon thay tien bo ro rang de duy tri dong luc |
| Barriers | Luoi ghi chep, quen bai tap tuan truoc |

### 1.3 Use Cases

- **UC1**: Nguoi dung mo app tai gym → chon bai tap tu danh sach → ghi so set/rep/weight → luu workout
- **UC2**: Nguoi dung xem lich su tap → so sanh weight tuan nay vs tuan truoc → thay tien bo
- **UC3**: Nguoi dung tao routine (ngay chest, ngay leg...) → bat dau workout tu routine co san
- **UC4**: Nguoi dung dang ky tai khoan → du lieu sync giua cac thiet bi

### 1.4 MVP Scope

**In-scope:**
- Dang ky / dang nhap (email + password)
- Ghi lai workout (bai tap, so set, so rep, can nang)
- Danh sach bai tap co san
- Lich su tap voi bieu do tien trinh don gian
- Tao va dung routine

**Out-of-scope:**
- Social features (chia se, follow, leaderboard)
- AI goi y bai tap
- Tich hop wearable (Apple Watch, Fitbit)
- Nutrition tracking
- Bai tap co video huong dan
- Thanh toan / premium plan

### 1.5 Success Metrics

| Metric | Target | Measurement |
|--------|--------|-------------|
| Weekly Active Users | 200 WAU sau 4 tuan | Analytics |
| Workout logged/user/week | >= 2 workouts | DB query |
| D7 Retention | >= 30% | Cohort analysis |
| Routine creation rate | >= 40% users tao it nhat 1 routine | DB query |

---

## 2. User Flow

### 2.1 Main Flows

**Flow 1 — Ghi workout:**
1. Mo app → thay man hinh chinh
2. Bam "Bat dau tap" → chon routine co san hoac tap tu do
3. Chon bai tap tu danh sach → nhap so set/rep/can nang
4. Them bai tap tiep hoac bam "Ket thuc"
5. App luu lai, hien thi tom tat buoi tap

**Flow 2 — Xem tien trinh:**
1. Mo app → bam tab "Lich su"
2. Xem danh sach buoi tap theo ngay
3. Bam 1 bai tap → xem bieu do can nang theo thoi gian

### 2.2 Decision Points

- Da dang nhap? → Neu chua, chuyen sang man hinh dang nhap/dang ky
- Chon routine hay tap tu do? → 2 luong khac nhau
- Bai tap da co trong danh sach? → Neu khong, cho phep them ten bai tap moi

### 2.3 Edge Cases (UX)

- Nguoi dung dong app giua chung buoi tap → tu dong luu nhap, cho phep tiep tuc
- Mat mang khi dang ghi → luu tam, dong bo khi co mang
- Nguoi dung nhap can nang = 0 hoac so rep = 0 → canh bao, khong chan
- Lan dau mo app, chua co buoi tap nao → hien thi huong dan bat dau
