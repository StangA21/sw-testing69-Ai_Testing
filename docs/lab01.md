# sw-testing69-Ai_Testing
ระบบที่เลือก: เหตุการณ์ระบบ Microsoft 365 ขัดข้องทั่วโลก (Global Microsoft 365 Outage) วันที่ 12–13 พฤศจิกายน 2026
## 1 เกิดอะไรขึ้น

วันที่ 19 กรกฎาคม 2024 เวลา 04:09 UTC บริษัท CrowdStrike ปล่อยไฟล์อัปเดตชื่อ Channel File 291 ...

## 2 ผลกระทบ

Microsoft ประเมินว่ามี Windows ได้รับผลกระทบราว 8.5 ล้านเครื่อง ...

## 3 Error, Defect และ Failure

Error	ความผิดพลาดในการตัดสินใจหรือกระบวนการพัฒนา เช่น การทดสอบที่ไม่ครอบคลุมรูปแบบ Traffic และสภาพโหลดที่อาจเกิดขึ้นจริง

Defect	ข้อบกพร่องภายในซอฟต์แวร์ที่เกี่ยวข้องกับ Lock Contention ทำให้เซิร์ฟเวอร์ใช้ทรัพยากร CPU และ Memory จนหมด

Failure	ผู้ใช้ไม่สามารถเชื่อมต่อ Outlook และ Exchange Online ได้ ทำให้ส่งและรับอีเมลไม่ได้ตามปกติ




## 5. การทดสอบระดับใดควรจับได้

• Unit Testing ทดสอบการจัดการ Lock และการใช้ทรัพยากร CPU/Memory ภายใต้การทำงานพร้อมกัน

• Integration Testing  ทดสอบการทำงานร่วมกันของ Networking Gateway กับ Exchange Online เมื่อมี Traffic จำนวนมากและเกิดการเปลี่ยนเส้นทางเครือข่าย

นอกจากนี้ควรมี System Testing เพื่อจำลองการใช้งานจริงทั่วโลก รวมถึง Load Testing และ Failover Testing เพื่อดูว่าระบบยังทำงานได้หรือไม่เมื่อเซิร์ฟเวอร์บางส่วนไม่ตอบสนอง

## แหล่งอ้างอิง
- BleepingComputer – Microsoft says months-old bug caused outage
- Microsoft (2026). Post Incident Report for Microsoft 365, November 20, 2026.
- Microsoft (2026). Preliminary Post Incident Report for Microsoft 365, November 15, 2026.
- BleepingComputer (2026). Microsoft says months-old bug caused global Microsoft 365 outage, November 16, 2026.


## การใช้ AI

ใช้ AI ช่วยค้นหาชื่อรายงานต้นทาง และช่วยอธิบายศัพท์ out-of-bounds read ...
