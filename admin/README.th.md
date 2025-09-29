# บริบทโปรเจกต์ Gemini: Spring Boot Admin Server

## ภาพรวมโปรเจกต์

โปรเจกต์นี้คือแอปพลิเคชัน **Spring Boot Admin Server** ที่สร้างและจัดการด้วย **Apache Maven** โดยมีวัตถุประสงค์หลักเพื่อให้บริการเว็บอินเทอร์เฟซสำหรับตรวจสอบและจัดการ Spring Boot microservices อื่นๆ ภายในสภาพแวดล้อมเดียวกัน

- **เทคโนโลยีหลัก:** Java 21, Spring Boot 3.5.0
- **Dependency ที่สำคัญ:** `spring-boot-admin-starter-server`
- **ระบบบิลด์:** Apache Maven
- **การกำหนดค่า:** แอปพลิเคชันถูกกำหนดให้ทำงานบนพอร์ต `8282` ตามที่ระบุใน `src/main/resources/application.properties`

จุดเริ่มต้นหลักของแอปพลิเคชันคือคลาส `AdminApplication` ซึ่งมี annotation `@EnableAdminServer` เพื่อเปิดใช้งานฟังก์ชันการทำงานของเซิร์ฟเวอร์ผู้ดูแลระบบ

## การบิลด์และการรัน

โปรเจกต์นี้ใช้ Maven Wrapper (`mvnw`) ดังนั้นจึงไม่จำเป็นต้องติดตั้ง Maven ไว้ในเครื่อง

### การบิลด์ (Build)

ในการคอมไพล์โปรเจกต์และแพ็กเกจเป็นไฟล์ JAR ให้รันคำสั่งต่อไปนี้จากไดเรกทอรีรากของโปรเจกต์:

```bash
./mvnw clean install
```

สำหรับ Windows ให้ใช้:

```bash
mvnw.cmd clean install
```

### การรัน (Run)

ในการเริ่มแอปพลิเคชัน ให้ใช้ปลั๊กอิน Spring Boot Maven:

```bash
./mvnw spring-boot:run
```

หรืออีกทางหนึ่ง หลังจากบิลด์โปรเจกต์แล้ว คุณสามารถรันไฟล์ JAR ที่แพ็กเกจแล้วได้โดยตรง:

```bash
java -jar target/admin-0.0.1-SNAPSHOT.jar
```

เมื่อเริ่มต้นแล้ว UI ของ Spring Boot Admin จะสามารถเข้าถึงได้ที่ [http://localhost:8282](http://localhost:8282)

### การทดสอบ (Test)

ในการรันชุดการทดสอบ ให้ใช้คำสั่ง:

```bash
./mvnw test
```

## ข้อตกลงในการพัฒนา (Development Conventions)

โปรเจกต์นี้ใช้โครงสร้างไดเรกทอรีมาตรฐานสำหรับโปรเจกต์ Maven

- **ซอร์สโค้ด:** `src/main/java`
- **รีซอร์ส:** `src/main/resources`
- **เทสต์:** `src/test/java`

คลาส Java ใหม่ใดๆ ควรสร้างขึ้นภายในแพ็กเกจ `com.example.admin` หรือแพ็กเกจย่อยของมัน และคุณสมบัติการกำหนดค่าควรถูกเพิ่มเข้าไปในไฟล์ `application.properties`
