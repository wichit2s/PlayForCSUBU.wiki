# Play Framework for Java
# การพัฒนาเว็บด้วย Play Framework โดยใช้ภาษาจาวา

## แนะนำ
เอกสารชุดนี้สำหรับ Play 2.5 
> Play เป็น framework สำหรับพัฒนาเว็บแอพพลิเคชันที่ทันสมัยโดยรวมองค์ประกอบที่สำคัญและแยกส่วน model view controller อย่างชัดเจน
มี API ใช้งานไว้อย่างครบครัน และรองรับ เทคโนโลยีใหม่ๆ เช่น WebSockets, Comet, HTTP Streaming, JSON, XML, JDBC, JPA, ORM, Web Service, OpenID, OAuth เป็นต้น 

## การใช้งานเบื้องต้น
### การติดตั้ง
Gigie	Installing Play https://www.playframework.com/documentation/2.5.x/Installing

### การสร้างเว็บแอพพลิเคชันใหม่
Nueng	Creating a new application https://www.playframework.com/documentation/2.5.x/NewApplication

### การใช้คำสั่งใน Play console
Got	Using the Play console https://www.playframework.com/documentation/2.5.x/PlayConsole

### การพัฒนาโดยใช้ IDE 
Paded	Setting-up your preferred IDE https://www.playframework.com/documentation/2.5.x/IDE

### โครงสร้างไฟล์ของเว็บแอพพลิเคชัน
Bank	Anatomy of a Play application https://www.playframework.com/documentation/2.5.x/Anatomy

### ตัวอย่างการสร้างเว็บแอพพลิเคชัน
Nok Play Tutorials https://www.playframework.com/documentation/2.5.x/Tutorials

## แนวคิดในการพัฒนาเว็บแอพพลิเคชันโดยใช้ภาษาจาวา
### Action, Controller และ Result
Bazz	Java Actions https://www.playframework.com/documentation/2.5.x/JavaActions

### Routing - การกำหนดการเรียกใช้งาน controller
Songsak	Java Routing https://www.playframework.com/documentation/2.5.x/JavaRouting

### Response - การกำหนดข้อมูลส่งกลับ
Tang	Java Response https://www.playframework.com/documentation/2.5.x/JavaResponse
  * Manipulating the response : การจัดการกับการตอบสนอง
  * Changing the default Content-Type : การเปลี่ยนค่าเริ่มต้น Content-Type
   ผลที่ได้จาก Content Type คือ การอนุมานค่าจาวาที่คุณระบุโดยอัตโนมัติ
   จากตัวอย่าง :
```java
Result textResult = ok("Hello World!");
```
จะตั้งค่าส่วนหัว Content-Type ให้เป็น text/plain, ขณะที่
```java
JsonNode json = Json.toJson(object);
Result jsonResult = ok(json);
```
จะตั้งส่วนหัว Content-Type เป็น application/json.
สิ่งนี้เป็นประโยชน์แต่บางครั้งหากคุณต้องการเปลี่ยนจะต้องใช้เมธอด as(newContentType)เกี่ยวกับผลการสร้างผลลัพธ์ที่คล้ายคลึงกันใหม่ด้วยส่วนหัว Content-Type ที่แตกต่างกัน ดังนี้
```java
Result htmlResult = ok("<h1>Hello World!</h1>").as("text/html");

  * Setting HTTP response headers : การตั้งค่าส่วนหัวการตอบสนอง HTTP

```java
public Result index() {
   response().setHeader(CACHE_CONTROL, "max-age=3600");
   response().setHeader(ETAG, "xxx");
   return ok("<h1>Hello World!</h1>").as("text/html");
}
```
   Note : โปรดทราบว่าการตั้งค่าส่วนหัว HTTP จะยกเลิกค่าก่อนหน้านี้โดยอัตโนมัติ

  * Setting and discarding cookies : การตั้งค่าและการทิ้งคุกกี้
คุกกี้เป็นเพียงส่วนหัว HTTP แบบพิเศษ แต่ Play มีชุดของผู้ช่วยเพื่อให้ใช้ง่ายขึ้น
คุณสามารถเพิ่ม Cookie เพื่อตอบสนอง HTTP ดังนี้
```java
response().setCookie("theme", "blue");
```
หากคุณต้องการตั้งค่ารายละเอียดเพิ่มเติมรวมถึง path, domain, expiry, ไม่ว่าจะเป็นการรักษาความปลอดภัย และการตั้งค่า HTTPonly flag คุณสามารถทำสิ่งนี้ได้ด้วย overloaded methods ดังนี้
```java
response().setCookie(
        "theme",        // name
        "blue",         // value
        3600,           // maximum age
        "/some/path",   // path
        ".example.com", // domain
        false,          // secure
        true            // http only
);
```
หากต้องการยกเลิกคุกกี้ที่จัดเก็บไว้ก่อนหน้านี้บนเว็บเบราเซอร์ ดังนี้
response().discardCookie("theme");
หากคุณกำหนด path หรือ domain เมื่อตั้งค่าคุกกี้ให้ตรวจสอบว่าคุณได้กำหนด path หรือ domain เดียวกัน เมื่อทิ้งคุกกี้เป็นเบราเซอร์มันจะทิ้งชื่อการจับคู่ domain และ path

Specifying the character encoding for text results : ระบุการเข้ารหัสอักขระสำหรับผลลัพธ์ของข้อความ

สำหรับการตอบสนอง HTTP แบบข้อความเป็นสิ่งสำคัญมากในการจัดการการเข้ารหัสอักขระได้อย่างถูกต้อง Play จัดการกับมันและใช้ utf-8 ตามค่าเริ่มต้น การเข้ารหัสจะใช้เพื่อแปลงข้อความตอบกลับไบต์ที่เกี่ยวข้องเพื่อส่งผ่านซ็อกเก็ตเครือข่ายและเพิ่มส่วนขยายที่เหมาะสม charset = xxx ลงในส่วนหัวของ Content-Type
การเข้ารหัสสามารถระบุได้เมื่อคุณสร้างค่าผลลัพธ์ ดังนี้
```java
public Result index() {
    return ok("<h1>Hello World!</h1>", "iso-8859-1").as("text/html; charset=iso-8859-1");
}
```
