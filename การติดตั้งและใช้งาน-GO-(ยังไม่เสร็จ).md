-เข้าเวป golang
- กดที่แทบ Documents
- กดที่ getting start
- กดที่ Download GO
- เลือกโหลดโปรแกรมตาม OS ที่ใช้ 
- ติดตั้งโปรแกรมที่โหลดมา

สร้างโฟลเดอร์
- สมมติชื่อ day04

เปิด CMD ในโฟลเดอร์ day04
- พิมพ์คำว่า go เพื่อเช็ค
- พิมพ์คำว่า git ซึ่งมันไม่เจอ
- เซ็ต path ของ git พิมพ์ set path=.;C:\Program Files (x86)\Git\bin;%path% (ตำแหน่งgitในเครื่อง)
- พิมพ์ go get github.com/matryer/silk  มันจะหา gopath ไม่เจอ
- เลยต้องเซตให้มัน พิมพ์ set gopath=D:\soa\day04 (ตำแหน่งโฟลเดอร์ในเครื่อง)
- พิมพ์ go get github.com/matryer/silk จะได้โปรแกรม silk อยู่ในโฟลเดอร์ day04
- วิธีรันไฟล bin\silk -silk.url=”http://localhost:8882/” get_user.md
