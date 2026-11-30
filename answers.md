# Lab L1 · Answers

## ผลการทดลอง Hot Reload (r) กับ Hot Restart (R)
หลังจากกดปุ่ม Like ได้ `Likes: 3` แล้วลองแก้ข้อความ title บน `AppBar` และบันทึกไฟล์:
- **เมื่อกด `r`:** ข้อความ title บนหน้าจออัปเดตเป็นค่าใหม่ทันที แต่ตัวเลข `Likes` ยังคงอยู่ที่ `3` เหมือนเดิม
- **เมื่อกด `R`:** แอปถูกเริ่มทำงานใหม่ตั้งแต่จุดเริ่มต้น ทำให้ state รีเซ็ตและค่า `Likes` กลับไปเป็น `0`

---

## ตารางทดสอบ

| ประเภท | input หรือการกระทำ | ผลที่คาดหวัง | ผลจริง |
| :--- | :--- | :--- | :--- |
| Normal | เปิดแอป | title ไอคอน ชื่อ “Likes: 0” | เห็น title, ไอคอน, ชื่อ และ “Likes: 0” ตามคาด |
| Normal | กด Like หนึ่งครั้ง | "Likes: 1" | ค่าเปลี่ยนเป็น "Likes: 1" |
| Boundary | กด Like เร็ว ๆ 20 ครั้ง | “Likes: 20” ไม่มี error | ค่าเพิ่มเป็น "Likes: 20" ไม่มี error |
| Boundary | หมุนจอเป็นแนวนอน | ยังอยู่กลางจอ ไม่ overflow | ยังอยู่กลางจอ ไม่เกิด overflow |
| Reload | กด 3 ครั้ง แล้ว r แล้ว R | หลัง r ได้ 3 - หลัง R ได้ 0 | หลังกด r ได้ 3 และหลังกด R กลับเป็น 0 |
| Failure | ปิด emulator แล้ว flutter run | ข้อความว่า ไม่พบ device | แจ้งว่าไม่พบ device ที่พร้อมใช้งาน |

---

## คำถาม Q1–Q3

### Q1 - เครื่องมือ
ตอนรัน `flutter doctor` พบปัญหาในส่วน **Android toolchain** คือไม่พบ Android SDK ในตอนแรก และต่อมาพบว่าขาด `cmdline-tools` รวมถึงสถานะ Android license ยังไม่ถูกยอมรับ วิธีแก้คือติดตั้ง Android Studio และ Android SDK พร้อมติ๊กติดตั้ง **Android SDK Command-line Tools (latest)** ใน SDK Manager จากนั้นรัน `flutter doctor --android-licenses` เพื่อยอมรับ license จน `Android toolchain` ขึ้นเครื่องหมายถูก (`[✓]`)

### Q2 - Reload
เมื่อค่า `Likes` เป็น `3` อยู่:
- **กด `r` (Hot Reload):** คงค่า `Likes: 3` ไว้ เพราะ Hot Reload แทรกโค้ดใหม่และสั่งสร้าง widget tree ขึ้นมาใหม่โดยยังเก็บรักษา State object (`_HomePageState` ที่มี `_likes`) ไว้ในหน่วยความจำ
- **กด `R` (Hot Restart):** รีเซ็ตค่า `Likes` กลับเป็น `0` เพราะ Hot Restart เริ่มแอปใหม่ตั้งแต่ `main()` และสร้าง State ใหม่ทั้งหมด ทำให้ค่าเริ่มต้น `_likes = 0` กลับมาทำงานอีกครั้ง

### Q3 - โค้ด และ Git
- **ทำไม `_likes++` ต้องใช้ `setState`:** เพราะการเปลี่ยนค่าตัวแปร `_likes` เพียงอย่างเดียวไม่ได้แจ้ง Flutter framework ให้เรียกเมธอด `build()` เพื่อวาดหน้าจอใหม่ การเรียก `setState(() => _likes++)` จะอัปเดตค่าและทำเครื่องหมายว่า State เปลี่ยนแปลง เพื่อให้ Flutter rebuild widget และแสดงตัวเลขใหม่บนหน้าจอ
- **ตัวอย่าง commit และสิ่งที่เปลี่ยน:** ใน commit `"Add like counter with setState"` ได้เปลี่ยน `HomePage` จาก `StatelessWidget` เป็น `StatefulWidget` เพิ่มตัวแปร `_likes` และเมธอด `_like()` ที่เรียก `setState` พร้อมเพิ่ม `Text('Likes: $_likes')` และปุ่ม `FilledButton` (`Like`) ใน `lib/main.dart`

---

## การใช้ AI
มีการใช้ผู้ช่วย AI ช่วยแนะนำขั้นตอนการตั้งค่า Git ใน PowerShell, ช่วยแก้ปัญหา `flutter doctor` และ Android SDK/cmdline-tools, ให้คำแนะนำการรันบน Chrome รวมถึงช่วยจัดโครงสร้างคำตอบและตารางทดสอบในไฟล์นี้ โดยผู้เขียนได้ตรวจสอบ ตรวจ และทดลองรันโค้ดด้วยตัวเองจนเข้าใจการทำงานแล้ว