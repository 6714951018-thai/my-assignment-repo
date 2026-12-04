# ระบบตรวจสอบสถานะเซิร์ฟเวอร์ (Server Status Monitor)

ระบบสำหรับตรวจสอบสถานะการเชื่อมต่อของเซิร์ฟเวอร์แบบ Real-time

## สมาชิกผู้พัฒนา
- นางสาวธัญรัตน์ พูนทอง (รหัสนักศึกษา 6714951018)

## วิธีการติดตั้งและรันระบบ
1. Clone repository นี้ไปยังเครื่องคอมพิวเตอร์ของคุณ
2. ตั้งค่าเซิร์ฟเวอร์ที่ต้องการทดสอบใน `config/servers.json`
3. รันคำสั่ง:
   ```bash
   docker-compose up -d

ผลการทดสอบการทำงาน
ภาพแสดงสถานะระบบตอนปกติ (Online)
<img width="1917" height="1017" alt="dashboard-online" src="https://github.com/user-attachments/assets/0eb10071-9954-4ac5-ae24-8d74dfcede2c" />
ภาพแสดงสถานะระบบตอนจำลองการล่ม (Offline)
<img width="1917" height="1015" alt="dashboard-offline" src="https://github.com/user-attachments/assets/efe8967f-8064-4042-9cdc-d47f2c9cbb4b" />

