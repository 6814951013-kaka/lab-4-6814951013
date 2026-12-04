### 2. วิธีเขียน README.md และการแนบภาพหน้าจอ

ในไฟล์ `README.md` ควรมีเนื้อหาที่กระชับและแสดงภาพผลลัพธ์การทำงานอย่างชัดเจน ตัวอย่างการเขียนโค้ด Markdown:

```markdown
# ระบบตรวจสอบสถานะเซิร์ฟเวอร์ (Server Status Monitor)

ระบบสำหรับตรวจสอบสถานะการเชื่อมต่อของเซิร์ฟเวอร์แบบ Real-time

## สมาชิกผู้พัฒนา
- นายกันตพงศ์ ปู้คำแดง (รหัสนักศึกษา 681495013)

## วิธีการติดตั้งและรันระบบ
1. Clone repository นี้ไปยังเครื่องคอมพิวเตอร์ของคุณ
2. ตั้งค่าเซิร์ฟเวอร์ที่ต้องการทดสอบใน `config/servers.json`
3. รันคำสั่ง:
   ```bash
   docker-compose up -d
   ```

## ผลการทดสอบการทำงาน
### ภาพแสดงสถานะระบบตอนปกติ (Online)
<img width="1919" height="1036" alt="Screenshot 2026-12-04 113636" src="https://github.com/user-attachments/assets/a7f87a93-cc63-4d82-84a4-4135fa93c71e" />

### ภาพแสดงสถานะระบบตอนจำลองการล่ม (Offline)
<img width="1919" height="1042" alt="Screenshot 2026-12-04 113759" src="https://github.com/user-attachments/assets/24aec1be-58c9-4a7e-b5f4-616618094432" />


<img width="1919" height="1079" alt="Screenshot 2026-12-04 114541" src="https://github.com/user-attachments/assets/68f42723-ad5d-43ca-bfe3-c1e6948be802" />

<img width="1919" height="1079" alt="Screenshot 2026-12-04 114555" src="https://github.com/user-attachments/assets/7392b7b8-8b9d-4434-9c9d-03d59a130a02" />


