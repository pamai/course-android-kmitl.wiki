### **Unit Test**
***
* ใช้ Jacocoในการทำunite test
* Unit testไม่ต้องเปิดemulatorขึ้นมาเหมือนUI Test
* เพิ่มcodeใน build.gradle : app เพื่อใช้Jacocoและให้androidเก็บผลต่างๆ
* `jacoco { toolVersion = "0.7.4+" }` ใช้ระบุเวอร์ชั่น เลือกให้เข้ากันไม่งั้นพัง
* `debug { testCoverageEnabled true }` ใช้บันทึกผลCoverage
* `task fullCoverageReport(type: JacocoReport)` ใช้สร้างCoverage Report
* ใช้ `gradlew fullCoverageReport` ในTerminal เมื่อจะทำผลCoverage report
* ใช้ `gradlew testDebugUnitTest` ในTermainal เมื่อจะทำUnit test