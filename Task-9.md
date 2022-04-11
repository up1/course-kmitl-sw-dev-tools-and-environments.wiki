## List of tasks
* Update pipeline in http://128.199.188.21:8080/
  * Frontend (naming = team-`number`-frontend)
  * Backend (naming = team-`number`-backend)
  * แก้ไขให้ job ผ่านทั้งหมด และแก้ไข comment ต่าง ๆ จาก task ให้ครบ
  * เพิ่มขั้นตอนต่าง ๆ เหล่านี้ใน job
    * Build / deploy  ใช้ docker-compose
    * ทำการ deploy ไปยังเครื่อง server ด้วย Docker หรือ Docker compose ที่กำหนดให้
      * Frontend `159.65.12.177`
      * Backend `159.223.45.216`

* เพิ่ม feature ใหม่เข้ามาอีกอย่างน้อย 1 feature
  * เป้าหมายให้คนที่มีส่วนร่วมใน code น้อย ได้ลงมือเขียน code ถ้าไม่ยอมทำ คะแนนใน task นี้เป็น 0
  * ให้สรุปตัวเลขการมีส่วนร่วมกับ code ก่อนและหลังการเพิ่ม feature ด้วย
  * เพิ่มการทดสอบใน level ต่าง ๆ ของ feature ใหม่ และสรุปสิ่งที่เพิ่มเข้ามา

* สรุปเรื่องของ
  * [Top 10 :: Docker security จาก OWASP](https://owasp.org/www-project-docker-top-10/) และใช้ตัวอย่างจาก docker image/container ของแต่ละทีม
  * 12-factor with Docker
    * [สรุปเรื่องของ 12-factor](https://12factor.net/)
    * [สรุปเรื่องของ 12-factor with docker](https://github.com/docker/labs/blob/master/12factor/README.md) และยกตัวอย่างจาก docker image/container ของแต่ละทีม

### ข้อมูลการทำงานของทีม

* สรุปจำนวนครั้งในการ build แบบอัตโนมัติของทุกวันในสัปดาห์นี้ (2022/04/11 - 2022/04/17)

ตัวอย่าง

| Date | Build| Build success| Build failure |
| ------ | ------ | ------ | ------ |
| 2022/03/04 | 100 | 50 | 50

* ข้อมูลของ stat จาก wiki และ code


  
