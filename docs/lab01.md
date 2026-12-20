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

BleepingComputer – Microsoft says months-old bug caused outage

## 4. ข้อบกพร่องหลุดจากขั้นไหนของ V-Model
จากการวิเคราะห์เหตุการณ์ Microsoft 365 Outage โดยใช้หลักการ V-Model พบว่าข้อบกพร่องมีความเกี่ยวข้องกับขั้น Low Level Design เป็นหลัก เนื่องจากปัญหาเกิดจากการจัดการ Lock และทรัพยากรภายในซอฟต์แวร์ ซึ่งสามารถวิเคราะห์ตามขั้นตอนของ V-Model ได้ดังนี้

1. Low Level Design (การออกแบบรายละเอียด)
ข้อบกพร่องเกี่ยวข้องกับการจัดการ Lock ภายในกระบวนการของ Windows ที่ไม่สามารถรองรับการทำงานพร้อมกันภายใต้โหลดสูงได้ ส่งผลให้เกิดปัญหา Lock Contention และทำให้ CPU และ Memory ถูกใช้งานจนหมด

2. Unit Testing (การทดสอบระดับหน่วย)
ตามหลัก V-Model ขั้น Unit Testing สัมพันธ์กับ Low Level Design จึงควรมีการทดสอบการทำงานของส่วนประกอบที่จัดการ Lock และทรัพยากรภายในซอฟต์แวร์ โดยจำลองการทำงานพร้อมกันหลายคำขอ เพื่อค้นหาปัญหาการแย่งใช้ทรัพยากรก่อนนำส่วนประกอบไปทำงานร่วมกับระบบอื่น

3. High Level Design (การออกแบบระบบโดยรวม)
ระบบกระจาย Traffic และระบบสำรองไม่สามารถจำกัดวงความเสียหายได้อย่างเพียงพอ เมื่อเซิร์ฟเวอร์บางส่วนเกิดปัญหา Traffic ถูกส่งต่อไปยังเซิร์ฟเวอร์ที่เหลือ ทำให้เซิร์ฟเวอร์เหล่านั้นรับภาระเพิ่มขึ้นและเกิดความล้มเหลวต่อเนื่อง (Cascading Failure)

4. Integration Testing (การทดสอบการทำงานร่วมกัน)
ตามหลัก V-Model ขั้น Integration Testing สัมพันธ์กับ High Level Design จึงควรทดสอบการทำงานร่วมกันระหว่าง Gateway, Exchange Online และระบบกระจาย Traffic โดยจำลองสถานการณ์ที่เซิร์ฟเวอร์บางส่วนไม่สามารถให้บริการได้ เพื่อทดสอบว่าระบบสามารถกระจายภาระงานและป้องกันความล้มเหลวต่อเนื่องได้หรือไม่

สรุปการวิเคราะห์: กลุ่มเห็นว่าข้อบกพร่องหลักเกี่ยวข้องกับขั้น Low Level Design และควรตรวจพบในขั้น Unit Testing ส่วนปัญหาการกระจาย Traffic และความล้มเหลวต่อเนื่องเกี่ยวข้องกับ High Level Design และควรตรวจพบในขั้น Integration Testing ทั้งนี้ Microsoft มีการทำ Load Testing แล้ว แต่รูปแบบ Traffic และ Server SKU ที่ใช้ทดสอบไม่ครอบคลุมสภาพแวดล้อมจริง จึงทำให้ไม่สามารถตรวจพบปัญหาก่อนนำระบบไปใช้งานได้

## แหล่งอ้างอิง
- BleepingComputer – Microsoft says months-old bug caused outage
- Microsoft (2026). Post Incident Report for Microsoft 365, November 20, 2026.
- Microsoft (2026). Preliminary Post Incident Report for Microsoft 365, November 15, 2026.

- CrowdStrike. (2024). External Technical Root Cause Analysis - Channel File 291.

## การใช้ AI

ใช้ AI ช่วยค้นหาชื่อรายงานต้นทาง และช่วยอธิบายศัพท์ out-of-bounds read ...
