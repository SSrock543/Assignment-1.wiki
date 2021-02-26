# ขั้นตอนการติดตั้ง Jenkins
  
1.Download jenkins จาก [jenkins.io](https://www.jenkins.io/)และติดตั้ง  
[[https://github.com/SSrock543/Assignment-1/blob/main/image_jenkins/1.png | width=500px]]  
  
2.เลื่อกที่ติดตั้ง  
[[https://github.com/SSrock543/Assignment-1/blob/main/image_jenkins/2.PNG | width=500px]]  
  
3.เลือก Run service as LocalSystem แล้ว กด Next  
[[https://github.com/SSrock543/Assignment-1/blob/main/image_jenkins/3.PNG | width=500px]]  
  
4.เมื่อติดตั้งเสร็จจะมีหน้านี้ขึ้น ให้เราไปตามที่อยู่สีแดงละนำรหัสมาใส่  
[[https://github.com/SSrock543/Assignment-1/blob/main/image_jenkins/4.PNG | width=500px]]  
[[https://github.com/SSrock543/Assignment-1/blob/main/image_jenkins/5.PNG | width=500px]]  
  
5.เลือก Install suggested plugin และรอติดตั้งจนเสร็จ  
[[https://github.com/SSrock543/Assignment-1/blob/main/image_jenkins/6.PNG | width=500px]]  
[[https://github.com/SSrock543/Assignment-1/blob/main/image_jenkins/7.PNG | width=500px]]  
[[https://github.com/SSrock543/Assignment-1/blob/main/image_jenkins/8.PNG | width=500px]]  
[[https://github.com/SSrock543/Assignment-1/blob/main/image_jenkins/9.PNG | width=500px]]  
  
# ขั้นตอนการ Pull code จาก GitHub ด้วย jenkins  
  
1.ที่หน้า Dashboard ไปหน้า manage Plugin เพื่อ Download Github pull request builder  
[[https://github.com/SSrock543/Assignment-1/blob/main/image_jenkins/Git-1.PNG | width=500px]]  
[[https://github.com/SSrock543/Assignment-1/blob/main/image_jenkins/Git-2.PNG | width=500px]]  
  
2.ไปที่ configure ที่หน้า Dashboard และไปเพื่ม credential  
[[https://github.com/SSrock543/Assignment-1/blob/main/image_jenkins/Git-3.PNG | width=500px]]  
กรอก username และ password ของ Github  
[[https://github.com/SSrock543/Assignment-1/blob/main/image_jenkins/Git-4.PNG | width=500px]]  
  
3.จากนั้น กลับมาที่ Job ที่สร้างและไปที่ configure โดยใน general ให้เลือก github project และ เพื่ม url github ของเรา
[[https://github.com/SSrock543/Assignment-1/blob/main/image_jenkins/Git-7.PNG | width=500px]]  
  
4.ใน Source Code Manager ให้เลือก git และ เพื่ม url .git ของเรา จากนั้นเลื่อก credentialของตัวเอง  
[[https://github.com/SSrock543/Assignment-1/blob/main/image_jenkins/Git-8.PNG | width=500px]]  
  
5.ใน Build Triggers ให้เลือก Github pull request builder  
[[https://github.com/SSrock543/Assignment-1/blob/main/image_jenkins/Git-9.PNG | width=500px]]  
  
จากนั้นมือทำทาก Build Jenkins จะ Pull repo เรามาให้  
   
# วิธี Compile code ที่เขียนด้วยภาษาต่างๆ เช่น ภาษา Python ได้โดยอัตโนมัติ
1.Download Plugin Python  
[[https://github.com/SSrock543/Assignment-1/blob/main/image_jenkins/python.PNG | width=500px]]  

2.เมื่อ download แล้วไปที่ Build แล้วเลื่อก python  
[[https://github.com/SSrock543/Assignment-1/blob/main/image_jenkins/robot-2.PNG | width=500px]]  

# วิธีทำให้ Jenkins ทำงานร่วมกับ Robotframework เพื่อทำการทดสอบระดับ UAT บน Web application  
  
1.Download Plugin Robotframework  
[[https://github.com/SSrock543/Assignment-1/blob/main/image_jenkins/robot-1.PNG | width=500px]]  

2.เมื่อ download แล้วไปที่ Build แล้วเลื่อก python  
[[https://github.com/SSrock543/Assignment-1/blob/main/image_jenkins/robot-2.PNG | width=500px]]  
  