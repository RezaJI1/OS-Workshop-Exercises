# تمرینات جلسه هشتم

## چالش اول: معماری پروژه‌های چندفایلی

`main.c` → فایل کد اصلی برنامه به زبان C.

`helper.c` → فایل کد کمکی برنامه به زبان C.

`gcc -c main.c -o main.o` → کامپایل فایل main.c و تولید فایل آبجکت main.o بدون لینک کردن.

`gcc -c helper.c -o helper.o` → کامپایل فایل helper.c و تولید فایل آبجکت helper.o بدون لینک کردن.

`-c` → کامپایل فایل منبع و تولید فایل آبجکت بدون انجام مرحله لینک.

`main.o` و `helper.o` → فایل‌های آبجکت تولیدشده از کامپایل فایل‌های C.

`gcc main.o helper.o -o my_project` → لینک کردن دو فایل آبجکت و تولید فایل اجرایی با نام my_project.

`Makefile` → فایلی برای خودکارسازی مراحل کامپایل و لینک کردن پروژه.

---

## چالش دوم: ساخت Makefile

`all: my_project` → تعیین هدف اصلی برای ساخت فایل اجرایی پروژه.

`main.o: main.c` → مشخص کردن وابستگی فایل main.o به فایل main.c.

`helper.o: helper.c` → مشخص کردن وابستگی فایل helper.o به فایل helper.c.

`my_project: main.o helper.o` → مشخص کردن وابستگی فایل اجرایی به دو فایل آبجکت.

`gcc -c main.c -o main.o` → کامپایل فایل main.c و تولید main.o.

`gcc -c helper.c -o helper.o` → کامپایل فایل helper.c و تولید helper.o.

`gcc main.o helper.o -o my_project` → لینک کردن فایل‌های آبجکت و ساخت فایل اجرایی.

`make` → اجرای دستورات Makefile و ساخت خودکار پروژه.

`./my_project` → اجرای فایل اجرایی ساخته‌شده.