# Android-Operating-System
Android operating system architecture and study notes

Quyidagini to‘g‘ridan-to‘g‘ri `README.md` ichiga qo‘yishingiz mumkin. Faqat rasmlarda yozilgan ma’lumotlarni tartiblab berdim.

# Android

Android — bu mobil operatsion tizim bo‘lib, u 2003-yil oktabrda AQShning Kaliforniya shtatida Android Inc. kompaniyasi tashkil etgan.

**Asoschisi:** Andy Rubin

2008-yil 23-sentabrda Android 1.0 rasmiy chiqarilgan.

**Birinchi smartfon:** HTC Dream

Android — smartfonning ishlashini boshqaradigan operatsion tizim.

## Android operatsion tizimi qatlamlari

Android operatsion tizimi 5 ta asosiy qatlamga bo‘linadi:

1. **Linux Kernel** — eng pastki qatlam. Telefon protsessori, xotira, kamera, Wi-Fi bilan ishlaydi.
2. **HAL** — Android bilan telefonning apparat qismlari o‘rtasida ko‘prik bo‘lib ishlaydi.
3. **Native Libraries + Android Runtime** — ilovalar ishlashi uchun kutubxonalar.
4. **Application Framework** — ilovalarga kamera, bildirishnoma, boshqa kerakli xizmatlarni beradi.
5. **Applications** — eng yuqori qatlam. Masalan: Telegram, YouTube, kamera, sozlamalar.

# Application qatlami

Application qatlami — bu foydalanuvchi bevosita ko‘radigan va ishlatadigan eng yuqori qatlam.

Masalan:

* Telegram
* Instagram
* YouTube
* Kamera
* va hokazo

Application qatlami — foydalanuvchi bilan Android tizimi o‘rtasidagi birinchi aloqa nuqtasi.

## Misol

Telegramda kamerani bostik. Telegram pastki qatlamga, ya’ni Linux Kernelga:

**“Menga kamerani ochib ber”**

degan so‘rov yuboradi.

```text
Application
↓
Framework
↓
Libraries / ART
↓
HAL
↓
Linux Kernel
```

Kamera ishga tushadi va natija yana tepaga qaytib Telegramda ko‘rinadi.

Qisqa qilib aytganda, Application qatlami foydalanuvchining buyrug‘ini qabul qiladi va kerakli ishni bajarish uchun pastki qatlamlarga yuboradi.

# Application Framework

Application Framework — bu ilovalar bilan Android tizimi orasidagi boshqaruvchi tizim.

Application Framework — ilovalarga Android imkoniyatlaridan foydalanish uchun tayyor xizmatlar va qoidalarni beradigan qatlam.

Application Framework ichida bir nechta muhim boshqaruvchilar bor:

* **Activity Manager** — qaysi ilova yoki oyna ochiq ekanini boshqaradi.
* **Window Manager** — ekrandagi oynalarni boshqaradi.
* **Package Manager** — telefonda qaysi ilovalar o‘rnatilganini biladi.
* **Notification Manager** — bildirishnomalarni chiqaradi.
* **Location Manager** — GPS va joylashuv bilan ishlaydi.
* **Camera xizmatlari** — ilovalarga kamera bilan ishlashga yordam beradi.

## Misol

Yana kamerani bostik.

Telegram:

**“Menga kamerani ochib ber”**

Bu so‘rov avval Application Frameworkga keladi va tekshiradi:

* Telegramga kameraga ruxsat bormi?
* Qaysi kamera ishlatiladi?
* Kamera hozir band emasmi?
* Qaysi tizim xizmatini chaqirish kerak?

Keyin xizmatni bajaradi, so‘rovni pastki qatlamga yuboradi.

# Native Libraries + ART

## ART

**ART (Android Runtime)** — Android ilovalarining kodini ishlatib turadigan muhit.

Dasturchi kodni Kotlin yoki Java’da yozadi. Keyin u kod `.dex` bayt-kodga aylantiriladi.

ART shu `.dex` kodni protsessor bajara oladigan ko‘rinishda ishlatadi.

## Misol

Telegramda **“Xabar yuborish”** tugmasi bosilganda Telegramning kodi ishlashi kerak.

Shu kodning ishlashida ART qatnashadi.

# Native Libraries

Native Libraries — Android ichidagi oldindan tayyorlangan kuchli funksiyalar to‘plami.

Ular odatda C/C++ kabi past darajali tillarda yozilgan bo‘ladi va telefonning muhim ishlarini bajarishga yordam beradi.

Masalan:

* rasmni chizish;
* video va audioni ishlatish;
* SQLite bazasi bilan ishlash;
* internet va SSL/TLS bilan ishlash;
* grafikani ekranga chiqarish.

## Misol

Telegramda video ochmoqchimiz.

Telegram hamma video ochish kodini boshidan yozmaydi. Androiddagi tayyor Native Library’dan foydalanadi.

## SQLite

SQLite — bu telefonda ma’lumotlarni saqlash uchun ishlatiladigan kichik ma’lumotlar bazasi.

Ilova ichida:

* foydalanuvchi ma’lumotlari;
* sozlamalar;
* xabarlar;
* tarix;

va boshqa ma’lumotlarni saqlashi mumkin.

## SSL/TLS

SSL/TLS — internet orqali yuborilayotgan ma’lumotni shifrlab, himoya qilib yuboradigan texnologiya.

# HAL

**HAL (Hardware Abstraction Layer)** — bu Android bilan telefonning temir qismlari orasidagi vositachi.

HAL — Android umumiy buyrug‘ini telefonning aynan o‘sha qurilmasiga mos qilib yetkazadi.

Bu bizga Androidda turli telefonlarning hardware qismlari bilan bir xil usulda ishlashga yordam beradigan qatlam.

## Misol

Telegram kamerani ochmoqchi bo‘lsa, Telegram to‘g‘ridan-to‘g‘ri buyruq bermaydi.

```text
Telegram
↓
Framework
↓
HAL
↓
Kamera tizimi
```

# Linux Kernel

Linux Kernel — bu Androidning eng pastki va eng muhim qatlamlaridan biri.

Linux Kernel telefonning temir qismlarini boshqaradi.

Masalan:

* protsessor;
* RAM;
* kamera;
* mikrofon;
* Wi-Fi;
* va hokazo.

Android yuqoridan buyruq beradi, Kernel esa shu buyruqni qurilmaga yetkazib ishlatadi.

Kernel xotira va protsessor resurslarini ham boshqaradi.

Masalan, qaysi ilovaga qancha RAM va protsessor vaqti berilishini nazorat qiladi.

Linux Kernel — Android bilan telefonning haqiqiy hardware qismlarini boshqaradigan asosiy yadro.

## Misol

Telegramda kamerani ochdik.

```text
Telegram
↓
Framework
↓
HAL
↓
Kernel
↓
Kamera
```

Bu yerda Kernel kameraning driveri orqali haqiqiy kamerani ishga tushiradi.
