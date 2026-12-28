# Suthasinee E-Portfolio

เว็บไซต์ E-Portfolio แบบ Static สำหรับ GitHub Pages ใช้ HTML, CSS และ JavaScript ไม่มี Backend หรือฐานข้อมูล

## วิธีเปิดใช้งาน
1. แตกไฟล์ ZIP
2. เปิด `index.html` ด้วยเว็บเบราว์เซอร์ หรือใช้ Live Server ใน VS Code
3. แก้ไขข้อมูลใน `index.html` และปรับสี/รูปแบบใน `style.css` ได้ตามต้องการ

## วิธีเปลี่ยนรูปโปรไฟล์
นำรูปใหม่มาใส่ใน `assets/` แล้วตั้งชื่อ `profile.webp` (หรือแก้พาธ `src` ใน `index.html`)

## วิธีเผยแพร่ด้วย GitHub Pages
1. สร้าง Repository ใหม่บน GitHub
2. อัปโหลดไฟล์และโฟลเดอร์ทั้งหมด โดยให้ `index.html` อยู่ที่ root ของ Repository
3. ไปที่ **Settings → Pages**
4. เลือก **Deploy from a branch**, เลือก branch `main` และ folder `/ (root)` แล้วกด Save
5. รอ GitHub Pages เผยแพร่เว็บไซต์และเปิด URL ที่ระบบแสดง

## จุดที่ควรแก้ก่อนเผยแพร่จริง
- ตรวจสอบชื่อและข้อมูลการศึกษา
- แก้ไขข้อความตัวอย่างในส่วนผลงาน กิจกรรม และเกียรติบัตรให้เป็นข้อมูลจริง
- เปลี่ยนลิงก์ GitHub เป็น Repository ของผลงานจริง
- เปลี่ยนอีเมล `your.email@example.com` เป็นอีเมลที่ต้องการเปิดเผยต่อสาธารณะ
- ตรวจสอบสิทธิ์การเผยแพร่รูปภาพและข้อมูลทุกชิ้น

## โครงสร้างไฟล์
```text
suthasinee_eportfolio/
├── index.html
├── style.css
├── script.js
├── README.md
└── assets/
    └── profile.webp
```

หมายเหตุ: รายการผลงาน/กิจกรรมและช่องทางติดต่อบางส่วนเป็นข้อมูลตัวอย่าง ไม่ใช่ประวัติที่ยืนยันแล้ว
