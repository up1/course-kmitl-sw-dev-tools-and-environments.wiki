## List of tasks
* Update pipeline in http://128.199.188.21:8080/
  * Frontend (naming = team-`number`-frontend)
  * Backend (naming = team-`number`-backend)
  * แก้ไขให้ job ผ่านทั้งหมด และแก้ไข comment ต่าง ๆ จาก task ให้ครบ
  * เพิ่มขั้นตอนต่าง ๆ เหล่านี้ใน job
    * Test report ของ unit testing
    * Test report ของ component testing
    * Coverage test report ของ unit testing
    * Coverage test report ของ component testing

* สรุปจำนวนครั้งในการ build แบบอัตโนมัติของทุกวันในสัปดาห์นี้ (2022/03/28 - 2022/04/03)

ตัวอย่าง

| Date | Build| Build success| Build failure |
| ------ | ------ | ------ | ------ |
| 2022/03/28 | 100 | 50 | 50

* ในแต่ละทีมให้เพิ่ม Dockerfile เข้าไปใน Git repository ทั้ง frontend และ backend (ยังไม่ต้องใส่การ build docker ใน Jenkins)
  * สร้าง Dockerfile
  * ทำการ build และ push Docker image ของทั้ง frontend และ backend ไปยัง Docker Hub โดยส่ง link ของ image มาด้วย โดยมีรูปแบบดังนี้
    * https://hub.docker.com/r/ชื่อ user/team-หมายเลขทีม-frontend:1.0
    * https://hub.docker.com/r/ชื่อ user/team-หมายเลขทีม-backend:1.0
  * สรุปการสร้าง Dockerfile
  * สรุปเอกสารเรื่อง Best practices for writing Dockerfiles และสรุปด้วยว่าในการสร้าง Dockerfile ของทีมใช้ข้อไหนบ้าง อย่างไร ?
    * https://docs.docker.com/develop/develop-images/dockerfile_best-practices/

* ข้อมูลของ stat จาก wiki และ code
  * ยังมีบางคนในบางกลุ่มที่ยังไม่เขียน code ต้องเขียนด้วย !!

  
