# CP Axtra — Bakery Stock Management System

ระบบจัดการสต็อกเบเกอรี่ สำหรับ CP Axtra ทุกสาขา พร้อม Firebase Realtime Database

---

## 🚀 วิธีติดตั้งบน GitHub Pages (5 ขั้นตอน)

### 1. Fork / Upload Repository
```bash
git clone https://github.com/YOUR_USERNAME/bakery-stock.git
cd bakery-stock
```

### 2. อัพโหลดไฟล์ทั้งหมด
```
bakery-stock/
├── index.html          ← หน้าหลัก (Login + App)
├── data/
│   ├── stores.json     ← ข้อมูลสาขาทั้งหมด 208 สาขา
│   └── items.json      ← ข้อมูลสินค้า 155,855 รายการ (สำหรับ VLookup)
└── README.md
```

### 3. เปิด GitHub Pages
- ไปที่ **Settings → Pages**
- Source: **Deploy from branch → main → / (root)**
- กด **Save**

### 4. Firebase Setup
1. เปิด [Firebase Console](https://console.firebase.google.com)
2. เลือก Project: `makro-4706d`
3. ไปที่ **Realtime Database → Rules** → ตั้งค่า:
```json
{
  "rules": {
    ".read": true,
    ".write": true
  }
}
```

### 5. เข้าใช้งาน
```
URL: https://YOUR_USERNAME.github.io/bakery-stock/
```

---

## 🔐 ข้อมูล Login แต่ละสาขา

| Username | Password | สาขา |
|----------|----------|------|
| `store001` | `bk001@2024` | ลาดพร้าว 1 |
| `store007` | `bk007@2024` | นครราชสีมา 7 |
| `store011` | `bk011@2024` | พิษณุโลก 11 |
| `store119` | `bk119@2024` | พิจิตร 119 |
| `admin` | `cpaxtra@admin2024` | ผู้ดูแลระบบ (ดูได้ทุกสาขา) |

> **รูปแบบ:** Username = `store` + รหัสสาขา 3 หลัก | Password = `bk` + รหัสสาขา 3 หลัก + `@2024`

---

## 📋 ฟีเจอร์ระบบ

- ✅ Login แยกตามสาขา — ข้อมูลของใครของมัน
- ✅ Firebase Realtime Database — sync ทันที
- ✅ เพิ่ม / แก้ไข / ลบ รายการทุก Sheet
- ✅ VLookup จากฐานข้อมูล 155,855 รายการ
- ✅ Auto-calculate Trading Report (P&L Summary)
- ✅ เลือกเดือน/ปีที่ต้องการบันทึก
- ✅ Export Excel (ทุก Sheet พร้อมกัน)
- ✅ รองรับทุก Device (Responsive)
