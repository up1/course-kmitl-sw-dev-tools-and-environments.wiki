## List of tasks
* Update pipeline in http://128.199.188.21:8080/
  * Frontend (naming = team-`number`-frontend)
  * Backend (naming = team-`number`-backend)
  * แก้ไขให้ job ผ่านทั้งหมด และแก้ไข comment ต่าง ๆ จาก task ให้ครบ
  * Versioning services ??
  * เพิ่มขั้นตอนต่าง ๆ เหล่านี้ใน job
    * Build / deploy  ใช้ docker-compose
    * Add tag ในทุก ๆ ของการ deploy
      * กำหนดการใช้งาน versioning ของ tag และ docker image ด้วยว่าเป็นแบบใด รวมทั้งการ implement ที่จะทำงานใน Jenkins pipeline
      * อธิบายข้อดีและข้อเสียของการจัดการ verioning ที่เลือกใช้ และจะปรับปรุงข้อไม่ดีอย่างไรบ้าง
    * ทำการ deploy ไปยังเครื่อง server ด้วย Docker หรือ Docker compose ที่กำหนดให้
      * Frontend `159.65.12.177`
      * Backend `159.223.45.216`

* สรุปจำนวนครั้งในการ build แบบอัตโนมัติของทุกวันในสัปดาห์นี้ (2022/03/04 - 2022/04/12)

ตัวอย่าง

| Date | Build| Build success| Build failure |
| ------ | ------ | ------ | ------ |
| 2022/03/04 | 100 | 50 | 50

* ข้อมูลของ stat จาก wiki และ code

## Optional

* เพิ่ม feature ใหม่เข้ามาอีก 1 feature

  
