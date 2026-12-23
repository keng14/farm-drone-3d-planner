# Smart Farm 3D IoT

เว็บแอปสองภาษาสำหรับจำลองการใส่ปุ๋ยด้วยโดรนและคำนวณต้นทุนรายแปลง  
A bilingual 3D drone fertilization planner and field cost ledger.

## Quick start / เริ่มใช้งาน

1. Open `index.html` in a modern browser. / เปิด `index.html` ด้วยเบราว์เซอร์รุ่นปัจจุบัน
2. Choose Thai or English and follow the quick guide. / เลือกภาษาแล้วอ่านคู่มือสั้น
3. Choose a plot, set the fertilizer dose, and start the simulation. / เลือกแปลง ตั้งอัตราปุ๋ย แล้วเริ่มจำลอง

## Features / ฟีเจอร์

- Three.js simulation with a drone-follow camera, flight timeline, and full-screen view. / จำลอง 3D พร้อมกล้องติดตาม แถบเลื่อนช่วงบิน และมุมมองเต็มจอ
- Set grams per plant, grams per row, or separate rates for small, medium, and large plants. / ตั้งกรัมต่อต้น กรัมต่อแถว หรือแยกอัตราตามกลุ่มต้นเล็ก กลาง และใหญ่
- Estimate fertilizer use and budget, then export plans as CSV or GeoJSON. / ประเมินปริมาณและงบ แล้วส่งออกแผนเป็น CSV หรือ GeoJSON
- Import actual flight reports using the CSV template and calculate cost per kilogram of harvest. / นำเข้ารายงานบินจริงตามแม่แบบ CSV และคำนวณต้นทุนต่อกิโลกรัมผลผลิต

## Project notes / ข้อมูลโครงการ

- This app is a standalone HTML file with Three.js bundled. Plot and ledger data are stored in the browser. / แอปเป็นไฟล์ HTML พร้อม Three.js ในตัว ข้อมูลแปลงและบัญชีจัดเก็บในเบราว์เซอร์
- Plans use sample coordinates and rates by default. Direct DJI SmartFarm import is unverified. / ค่าเริ่มต้นเป็นพิกัดและอัตราตัวอย่าง การนำเข้าโดยตรงใน DJI SmartFarm ยังไม่ได้ยืนยัน
