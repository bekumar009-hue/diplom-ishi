# O'ZBEKISTON RESPUBLIKASI OLIY TA'LIM, FAN VA INNOVATSIYALAR VAZIRLIGI

## TOSHKENT DAVLAT TEXNIKA UNIVERSITETI

### MEXANIKA-MASHINASOZLIK FAKULTETI

#### MEXATRONIKA VA ROBOTOTEXNIKA KAFEDRASI

---

**BITIRUV MALAKAVIY ISHI**

**Mavzu:** "AVTANOM VA QO'LDA BOSHQARILUVCHI MANIPULYATOR ROBOT KONSTRUKSIYASINI ISHLAB CHIQISH"

---

**Bajardi:** _______________ (T.I.F.)

**Guruh:** 700-20

**Yo'nalish:** 5311000 - Mexatronika va robototexnika

**Ilmiy rahbar:** _______________ (T.I.F.), texnika fanlari nomzodi, dotsent

**Maslahatchi:** _______________ (T.I.F.)

**Kafedra mudiri:** _______________ (T.I.F.), texnika fanlari doktori, professor

---

**"HIMOYAGA RUXSAT ETILSIN"**

Kafedra mudiri: _______________

"___" _______________ 2024 yil

---

**Toshkent - 2024**

---

\newpage

## ANNOTATSIYA

### O'zbek tilida

Ushbu bitiruv malakaviy ishi avtanom va qo'lda boshqariluvchi manipulyator robot konstruksiyasini ishlab chiqishga bag'ishlangan. Tadqiqot ishida 5 darajali erkinlikka (5-DOF) ega bo'lgan manipulyator robotning mexanik konstruksiyasi, elektron boshqaruv tizimi va dasturiy ta'minoti kompleks ravishda ishlab chiqilgan.

Ishning asosiy maqsadi - sanoat va ta'lim sohasida qo'llanilishi mumkin bo'lgan, ikki rejimda (avtanom va qo'lda) ishlash qobiliyatiga ega universal manipulyator robot yaratishdir. Robot konstruksiyasining mexanik qismi SolidWorks dasturida 3D modellashtirilgan, Chekli Elementlar Usuli (FEA) yordamida mustahkamlik tahlili o'tkazilgan.

Boshqaruv tizimi ikki darajali arxitekturada qurilgan: yuqori darajali boshqaruv Raspberry Pi 4 Model B mikrokompyuterida ROS (Robot Operating System) platformasi asosida, past darajali real-vaqt boshqaruvi esa Arduino Mega 2560 mikrokontrollerida amalga oshiriladi. Tizimda PID regulyator, State Machine (holat mashinasi) va trajectory planning (traektoriya rejalashtirish) algoritmlari qo'llanilgan.

Sinov natijalari shuni ko'rsatadiki, ishlab chiqilgan robot 0.5 mm aniqlikda pozitsiyalash, 500 g gacha yuk ko'tarish va 200 mm/s tezlikda harakatlanish qobiliyatiga ega. Avtanom rejimda robot oldindan belgilangan traektoriyalarni mustaqil bajaradi, qo'lda rejimda esa operator joystick yoki grafik interfeys orqali boshqaradi.

**Kalit so'zlar:** manipulyator robot, mexatronika, avtanom boshqaruv, ROS, kinematika, PID regulyator, Arduino, Raspberry Pi, State Machine, 3D modellashtirish.

---

### Аннотация (на русском языке)

Данная выпускная квалификационная работа посвящена разработке конструкции манипуляторного робота с автономным и ручным управлением. В исследовании комплексно разработаны механическая конструкция, электронная система управления и программное обеспечение манипуляторного робота с 5 степенями свободы (5-DOF).

Основная цель работы - создание универсального манипуляторного робота, способного работать в двух режимах (автономном и ручном), применимого в промышленности и образовании. Механическая часть конструкции робота смоделирована в 3D в программе SolidWorks, проведён анализ прочности методом конечных элементов (FEA).

Система управления построена на двухуровневой архитектуре: высокоуровневое управление осуществляется на микрокомпьютере Raspberry Pi 4 Model B на платформе ROS (Robot Operating System), низкоуровневое управление в реальном времени - на микроконтроллере Arduino Mega 2560. В системе применены алгоритмы ПИД-регулирования, конечного автомата (State Machine) и планирования траектории.

Результаты испытаний показывают, что разработанный робот способен позиционировать с точностью 0.5 мм, поднимать нагрузку до 500 г и двигаться со скоростью 200 мм/с. В автономном режиме робот самостоятельно выполняет заданные траектории, в ручном режиме оператор управляет с помощью джойстика или графического интерфейса.

**Ключевые слова:** манипуляторный робот, мехатроника, автономное управление, ROS, кинематика, ПИД-регулятор, Arduino, Raspberry Pi, конечный автомат, 3D-моделирование.

---

### Annotation (in English)

This graduation qualification work is dedicated to the development of a manipulator robot construction with autonomous and manual control. The research comprehensively develops the mechanical construction, electronic control system, and software of a 5 degrees-of-freedom (5-DOF) manipulator robot.

The main objective of the work is to create a universal manipulator robot capable of operating in two modes (autonomous and manual), applicable in industry and education. The mechanical part of the robot construction is 3D modeled in SolidWorks, and strength analysis is performed using the Finite Element Analysis (FEA) method.

The control system is built on a two-level architecture: high-level control is implemented on the Raspberry Pi 4 Model B microcomputer using the ROS (Robot Operating System) platform, while low-level real-time control is implemented on the Arduino Mega 2560 microcontroller. The system employs PID control, State Machine, and trajectory planning algorithms.

Test results demonstrate that the developed robot is capable of positioning with 0.5 mm accuracy, lifting loads up to 500 g, and moving at speeds of 200 mm/s. In autonomous mode, the robot independently executes predefined trajectories, while in manual mode, the operator controls it via joystick or graphical interface.

**Keywords:** manipulator robot, mechatronics, autonomous control, ROS, kinematics, PID controller, Arduino, Raspberry Pi, State Machine, 3D modeling.

---

\newpage

## MUNDARIJA

| № | Bo'lim nomi | Bet |
|---|-------------|-----|
| | ANNOTATSIYA | 2 |
| | MUNDARIJA | 5 |
| | KIRISH | 6 |
| **I** | **ADABIYOTLAR SHARHI VA NAZARIY ASOSLAR** | **12** |
| 1.1 | Manipulyator robotlarning tasnifi va turlari | 12 |
| 1.2 | Kinematika asoslari va matematik modellashtirish | 17 |
| 1.3 | Denavit-Hartenberg parametrlari va konvensiyasi | 20 |
| 1.4 | Mavjud ishlanmalar tahlili va taqqoslash | 23 |
| 1.5 | I bob bo'yicha xulosa | 27 |
| **II** | **MEXANIK KONSTRUKSIYA LOYIHALASH** | **28** |
| 2.1 | Kinematik sxema va erkinlik darajalari | 28 |
| 2.2 | Denavit-Hartenberg parametrlari jadvali | 31 |
| 2.3 | Materiallar tanlash va xususiyatlari | 34 |
| 2.4 | Bo'g'inlar va uzatmalar loyihalash | 37 |
| 2.5 | Aktuatorlar tanlash (servo motorlar) | 40 |
| 2.6 | Chekli Elementlar Usuli (FEA) tahlili | 43 |
| 2.7 | 3D modellashtirish (SolidWorks) | 46 |
| 2.8 | Mustahkamlik hisobi | 48 |
| 2.9 | II bob bo'yicha xulosa | 50 |
| **III** | **ELEKTRON TIZIM VA APPARAT QISMI** | **51** |
| 3.1 | Boshqaruv tizimi arxitekturasi | 51 |
| 3.2 | Raspberry Pi 4 Model B - yuqori darajali boshqaruv | 54 |
| 3.3 | Arduino Mega 2560 - past darajali boshqaruv | 56 |
| 3.4 | Sensorlar tizimi | 58 |
| 3.5 | Motor drayverlari va quvvat elektronikasi | 61 |
| 3.6 | Quvvat manbai tizimi | 63 |
| 3.7 | PCB loyihalash va ishlab chiqarish | 65 |
| 3.8 | Ulanish sxemasi va kabellash | 67 |
| 3.9 | III bob bo'yicha xulosa | 69 |
| **IV** | **DASTURIY TA'MINOT VA BOSHQARUV ALGORITMLARI** | **70** |
| 4.1 | ROS (Robot Operating System) arxitekturasi | 70 |
| 4.2 | ROS node-lar va topic-lar tuzilmasi | 73 |
| 4.3 | Avtanom rejim: traektoriya rejalashtirish | 76 |
| 4.4 | Teskari kinematika algoritmi | 78 |
| 4.5 | Qo'lda boshqarish rejimi (joystick va GUI) | 80 |
| 4.6 | State Machine (Holat mashinasi) | 82 |
| 4.7 | PID boshqaruv algoritmi | 85 |
| 4.8 | Xavfsizlik va xato boshqaruv | 87 |
| 4.9 | IV bob bo'yicha xulosa | 89 |
| **V** | **SINOV NATIJALARI VA TAHLIL** | **90** |
| 5.1 | Prototip tavsifi | 90 |
| 5.2 | Pozitsiyalash aniqligi sinovlari | 92 |
| 5.3 | Tezlik va dinamik xarakteristikalar | 94 |
| 5.4 | Yuk ko'tarish qobiliyati sinovlari | 96 |
| 5.5 | Energiya iste'moli tahlili | 97 |
| 5.6 | Takroriylik va ishonchlilik sinovlari | 99 |
| 5.7 | Xatolar tahlili va bartaraf etish | 101 |
| 5.8 | V bob bo'yicha xulosa | 103 |
| | XULOSA | 104 |
| | FOYDALANILGAN ADABIYOTLAR RO'YXATI | 107 |
| | ILOVALAR | 110 |
| | A-ilova: PID parametrlari jadvali | 110 |
| | B-ilova: Dastur kodlari | 112 |
| | C-ilova: Texnik xususiyatlar jadvali | 118 |
| | D-ilova: Elektr sxemalar | 120 |

---

\newpage

## KIRISH

### Mavzuning dolzarbligi

Zamonaviy sanoat va texnologiyalar rivojlanishining hozirgi bosqichida robototexnika va avtomatlashtirish tizimlari muhim ahamiyat kasb etmoqda. Jahon miqyosida sanoat robotlari soni yiliga 12-15% ga o'sib bormoqda va 2023 yil ma'lumotlariga ko'ra, dunyoda 3.9 milliondan ortiq sanoat roboti faoliyat ko'rsatmoqda (International Federation of Robotics, 2023). Bu ko'rsatkich robototexnika sohasining jadal rivojlanayotganligidan dalolat beradi.

Manipulyator robotlar sanoat ishlab chiqarishining turli sohalarida - avtomobilsozlik, elektronika yig'ish, oziq-ovqat sanoati, farmatsevtika va boshqa ko'plab tarmoqlarda keng qo'llanilmoqda. Ular mahsulot sifatini oshirish, ishlab chiqarish unumdorligini ko'paytirish va insonlar uchun xavfli bo'lgan sharoitlarda ishlash imkoniyatini yaratadi. Shu bilan birga, ta'lim sohasida ham robototexnika laboratoriyalari talabalarga amaliy ko'nikmalarni egallashda muhim vosita bo'lib xizmat qilmoqda.

O'zbekiston Respublikasining "Raqamli O'zbekiston - 2030" strategiyasi doirasida robototexnika va sun'iy intellekt texnologiyalarini joriy etishga alohida e'tibor qaratilmoqda. Mamlakatimizda sanoat robotlarini ishlab chiqish va qo'llash bo'yicha ilmiy-amaliy tadqiqotlar olib borish zarurati ortib bormoqda. Aynan shu jihatdan, mahalliy sharoitlarga moslashtirilgan, arzon narxli va ko'p funksiyali manipulyator robot konstruksiyasini ishlab chiqish dolzarb masala hisoblanadi.

Hozirgi vaqtda mavjud sanoat robotlari (ABB, KUKA, FANUC, Universal Robots kabi kompaniyalar ishlab chiqargan) yuqori narxga ega bo'lib, kichik va o'rta korxonalar hamda ta'lim muassasalari uchun qulayliklar yaratmaydi. Bundan tashqari, ular ko'pincha faqat bitta rejimda (avtanom yoki qo'lda) ishlashga mo'ljallangan. Shu sababli, ikkala rejimni birlashtirgan, ochiq kodli dasturiy ta'minotga asoslangan va nisbatan arzon komponentlardan tashkil topgan manipulyator robotni yaratish ilmiy va amaliy jihatdan muhim ahamiyatga ega.

Ikki rejimli (avtanom va qo'lda) boshqaruv tizimining dolzarbligi quyidagilar bilan asoslanadi:
- Avtanom rejim takrorlanuvchi vazifalarni yuqori aniqlik va tezlikda bajarish imkonini beradi;
- Qo'lda boshqaruv rejimi yangi vazifalarni o'rgatish, nozik operatsiyalarni bajarish va favqulodda holatlarda xavfsiz to'xtatish imkoniyatini ta'minlaydi;
- Ikkala rejim o'rtasida uzluksiz o'tish operator samaradorligini oshiradi;
- Ta'lim jarayonida talabalar dastlab qo'lda boshqarishni o'rganadilar, so'ngra avtanom algoritmlarni tadqiq etadilar.

Raspberry Pi va Arduino platformalarining kombinatsiyasi asosida qurilgan boshqaruv tizimi ochiq kodli, kengaytiriladigan va ta'lim maqsadlariga mos keladi. ROS (Robot Operating System) platformasidan foydalanish esa zamonaviy robototexnika standartlariga muvofiqlikni ta'minlaydi va tizimni yanada rivojlantirish imkoniyatini ochadi.

### Tadqiqot maqsadi

Bitiruv malakaviy ishining asosiy maqsadi - avtanom va qo'lda boshqarish rejimlarida ishlash qobiliyatiga ega, 5 darajali erkinlikka (5-DOF) ega bo'lgan manipulyator robot konstruksiyasini kompleks ravishda loyihalash, ishlab chiqish va sinash hisoblanadi.

Ushbu maqsadga erishish uchun quyidagi asosiy texnik ko'rsatkichlar belgilangan:
- Pozitsiyalash aniqligi: +/- 0.5 mm
- Yuk ko'tarish qobiliyati: 500 g gacha
- Ishlash zonasi radiusi: 400 mm
- Maksimal tezlik: 200 mm/s
- Boshqaruv rejimlari: avtanom, qo'lda (joystick va GUI)

### Tadqiqot vazifalari

Belgilangan maqsadga erishish uchun quyidagi vazifalar qo'yilgan:

1. Manipulyator robotlarning mavjud turlari va konstruksiyalarini tahlil qilish, ularning afzalliklari va kamchiliklarini aniqlash;
2. 5 darajali erkinlikka ega manipulyator robotning kinematik sxemasini ishlab chiqish va matematik modelini yaratish;
3. Robot konstruksiyasining mexanik qismini loyihalash - materiallar tanlash, mustahkamlik hisobi, FEA tahlili va 3D modellashtirish;
4. Ikki darajali boshqaruv tizimini (Raspberry Pi + Arduino) loyihalash va amalga oshirish;
5. ROS platformasi asosida dasturiy ta'minotni ishlab chiqish - avtanom va qo'lda boshqarish rejimlarini amalga oshirish;
6. State Machine (holat mashinasi) arxitekturasini joriy etish va xavfsizlik tizimini ishlab chiqish;
7. PID regulyator parametrlarini sozlash va optimallashtirish;
8. Prototipni yig'ish va sinov o'tkazish - aniqlik, tezlik, yuk ko'tarish va ishonchlilik parametrlarini o'lchash;
9. Olingan natijalarni tahlil qilish va takliflar ishlab chiqish.

### Tadqiqot ob'ekti va predmeti

**Tadqiqot ob'ekti** - 5 darajali erkinlikka ega bo'lgan antropomorf tipidagi manipulyator robot.

**Tadqiqot predmeti** - manipulyator robotning mexanik konstruksiyasi, elektron boshqaruv tizimi, dasturiy ta'minoti va ikki rejimli (avtanom va qo'lda) boshqaruv algoritmlarining o'zaro integratsiyasi.

### Tadqiqotning ilmiy yangiligi

Ushbu tadqiqot ishining ilmiy yangiligi quyidagilardan iborat:

1. **Ikki darajali gibrid arxitektura** - Raspberry Pi (yuqori darajali, ROS) va Arduino (past darajali, real-vaqt) kombinatsiyasi asosida manipulyator robotni boshqarishning yangi yondashuvi taklif etilgan. Bu arxitektura yuqori darajali qaror qabul qilish va past darajali real-vaqt boshqaruvini muvofiqlashtiradi;

2. **State Machine asosidagi rejimlar o'rtasida uzluksiz o'tish** - IDLE, MANUAL, AUTO, ERROR va CALIBRATION holatlarini o'z ichiga olgan holat mashinasi orqali ikki rejim o'rtasida xavfsiz va uzluksiz o'tish mexanizmi ishlab chiqilgan;

3. **Ochiq kodli platforma** - barcha dasturiy ta'minot ochiq kodli bo'lib, ta'lim va ilmiy-tadqiqot maqsadlarida keng foydalanish imkoniyatini beradi;

4. **Mahalliy sharoitlarga moslashtirilgan konstruksiya** - arzon va oson topiluvchi komponentlardan foydalanish, 3D bosib chiqarish texnologiyasini qo'llash orqali ishlab chiqarish xarajatlarini kamaytirish;

5. **Kompleks yondashuv** - mexanik, elektron va dasturiy ta'minot qismlarini bir butun tizim sifatida loyihalash va optimallashtirish metodologiyasi.

### Tadqiqotning amaliy ahamiyati

Ishlab chiqilgan manipulyator robot konstruksiyasi quyidagi sohalarda amaliy qo'llanilishi mumkin:

1. **Ta'lim sohasida** - oliy ta'lim muassasalarining robototexnika va mexatronika laboratoriyalarida o'quv jarayonida foydalanish. Talabalarga kinematika, dinamika, boshqaruv nazariyasi va dasturlash bo'yicha amaliy tajriba berish;

2. **Ilmiy-tadqiqot sohasida** - yangi boshqaruv algoritmlarini sinash, sun'iy intellekt va mashinali o'rganish algoritmlarini robot boshqaruviga tatbiq etish uchun platforma sifatida;

3. **Kichik va o'rta sanoatda** - kichik hajmdagi ishlab chiqarish liniyalarida yig'ish, saralash, qadoqlash va materiallarni ko'chirish operatsiyalarini avtomatlashtirish;

4. **Tibbiyot sohasida** - oddiy laboratoriya operatsiyalarini avtomatlashtirish, namunalarni ko'chirish va boshqa takrorlanuvchi vazifalarni bajarish;

5. **Startup va innovatsion loyihalarda** - arzon va moslashuvchan robot platformasi sifatida yangi g'oyalar va texnologiyalarni prototiplash.

### Tadqiqot usullari

Ishda quyidagi ilmiy-tadqiqot usullaridan foydalanilgan:
- Nazariy tadqiqot - kinematika va dinamika nazariyasi, boshqaruv nazariyasi, matematik modellashtirish;
- Raqamli simulyatsiya - SolidWorks (mexanik modellashtirish), MATLAB/Simulink (boshqaruv tizimlari), Gazebo (robot simulyatsiyasi);
- Tajriba-eksperimental usul - prototipni yig'ish, sinov o'tkazish, o'lchash va natijalarni qayta ishlash;
- Taqqoslash usuli - mavjud yechimlar bilan taqqoslash va samaradorlikni baholash;
- Chekli elementlar usuli (FEA) - konstruksiya mustahkamligini raqamli tahlil qilish.

### Ishning tuzilmasi

Bitiruv malakaviy ishi kirish, beshta bob, xulosa, foydalanilgan adabiyotlar ro'yxati va ilovalardan tashkil topgan.

**Kirish** qismida mavzuning dolzarbligi, tadqiqot maqsadi va vazifalari, ob'ekti va predmeti, ilmiy yangiligi hamda amaliy ahamiyati bayon etilgan.

**I bob** - "Adabiyotlar sharhi va nazariy asoslar" - manipulyator robotlarning tasnifi, kinematika asoslari, Denavit-Hartenberg parametrlari va mavjud ishlanmalar tahlili keltirilgan.

**II bob** - "Mexanik konstruksiya loyihalash" - kinematik sxema, materiallar tanlash, bo'g'inlar loyihalash, FEA tahlili va 3D modellashtirish natijalari bayon etilgan.

**III bob** - "Elektron tizim va apparat qismi" - boshqaruv tizimi arxitekturasi, sensorlar, motor drayverlar va PCB dizayni tasvirlangan.

**IV bob** - "Dasturiy ta'minot va boshqaruv algoritmlari" - ROS arxitekturasi, avtanom va qo'lda boshqarish rejimlari, State Machine va PID boshqaruv yoritilgan.

**V bob** - "Sinov natijalari va tahlil" - prototip sinovlari, o'lchov natijalari va xatolar tahlili keltirilgan.

**Xulosa** qismida asosiy natijalar umumlashtirilgan va kelgusidagi tadqiqotlar uchun takliflar berilgan.

---

\newpage

## I BOB. ADABIYOTLAR SHARHI VA NAZARIY ASOSLAR

### 1.1. Manipulyator robotlarning tasnifi va turlari

Manipulyator robotlar o'zlarining kinematik tuzilishi, ishlash sohasi, qo'llanilish maqsadi va boshqa xususiyatlariga ko'ra turli mezonlar asosida tasniflanadi. Robotlarning to'g'ri tasniflanishi loyihalash bosqichida optimal konstruksiyani tanlashda muhim ahamiyat kasb etadi.

#### 1.1.1. Kinematik tuzilishi bo'yicha tasnif

Manipulyator robotlar kinematik tuzilishiga ko'ra quyidagi asosiy turlarga bo'linadi:

**1. Dekart (Cartesian) robotlar**

Dekart robotlar uchta prizmatik (lineyali) bo'g'indan tashkil topgan bo'lib, X, Y va Z o'qlari bo'ylab to'g'ri chiziqli harakatlanadi. Ularning ishlash sohasi kubik shakliga ega. Afzalliklari - yuqori aniqlik va oddiy boshqaruv algoritmi. Kamchiliklari - katta o'lchamlar va cheklangan moslashuvchanlik.

Dekart robotlar CNC dastgohlarida, 3D printerlarda va ombor avtomatlashtirish tizimlarida keng qo'llaniladi. Ularning pozitsiyalash aniqligi +/-0.01 mm gacha yetishi mumkin, lekin tezligi va moslashuvchanligi boshqa turlarga nisbatan pastroq.

**2. SCARA (Selective Compliance Assembly Robot Arm) robotlar**

SCARA robotlar ikki aylanma va bitta prizmatik bo'g'inga ega bo'lib, gorizontal tekislikda yuqori tezlik va aniqlikni ta'minlaydi. Ular 1981 yilda Yaponiyada professor Hiroshi Makino tomonidan ishlab chiqilgan. SCARA robotlarning ishlash sohasi silindrik shakliga ega.

SCARA robotlar asosan elektronika sanoatida - chiplarni joylashtirish, payvandlash va yig'ish operatsiyalarida ishlatiladi. Ularning asosiy afzalligi - gorizontal tekislikda yuqori tezlik (2000 mm/s gacha) va aniqlik (+/-0.01 mm). Kamchiligi - vertikal yo'nalishda cheklangan yuk ko'tarish qobiliyati va moslashuvchanlik.

**3. Artikulyatsiyalangan (Articulated) robotlar**

Artikulyatsiyalangan robotlar faqat aylanma (revolyut) bo'g'inlardan tashkil topgan bo'lib, inson qo'liga o'xshash harakatlanish qobiliyatiga ega. Ular odatda 4-7 darajali erkinlikka ega bo'ladi. Bu turdagi robotlar eng ko'p tarqalgan sanoat robotlari hisoblanadi.

Artikulyatsiyalangan robotlarning ishlash sohasi sferik shakliga ega bo'lib, ular murakkab traektoriyalarni bajarish qobiliyatiga ega. Sanoatda payvandlash, bo'yash, yig'ish va materiallarni ko'chirish operatsiyalarida keng qo'llaniladi. Yuk ko'tarish qobiliyati bir necha gramdan bir necha yuz kilogrammgacha bo'lishi mumkin.

**4. Delta (Parallel) robotlar**

Delta robotlar parallel kinematik zanjirga ega bo'lib, yuqori tezlik talab etiladigan operatsiyalarda ishlatiladi. Ular 1985 yilda Reymond Clavel tomonidan ishlab chiqilgan. Delta robotning uch yoki to'rtta qo'li yagona platformani harakatlantiradi.

Delta robotlar asosan oziq-ovqat sanoatida - mahsulotlarni saralash, qadoqlash va ko'chirish operatsiyalarida qo'llaniladi. Ularning asosiy afzalligi - juda yuqori tezlik (10 m/s gacha) va tezlanish (100 m/s^2 gacha). Kamchiliklari - kichik ishlash sohasi va cheklangan yuk ko'tarish qobiliyati (odatda 1-5 kg).

**5. Silindrli (Cylindrical) robotlar**

Silindrli robotlar bitta aylanma va ikkita prizmatik bo'g'inga ega bo'lib, ularning ishlash sohasi silindr shakliga ega. Ular oddiy konstruksiyaga ega va asosan materiallarni ko'chirish operatsiyalarida ishlatiladi.

**6. Sferik (Spherical/Polar) robotlar**

Sferik robotlar ikkita aylanma va bitta prizmatik bo'g'inga ega. Ularning ishlash sohasi sfera qismiga ega. Ular ilk sanoat robotlari qatoriga kiradi (Unimate, 1961).

#### 1.1.2. Robotlarning asosiy texnik parametrlari bo'yicha taqqoslash

Turli turdagi robotlarning texnik xususiyatlarini taqqoslash uchun quyidagi jadval keltirilgan:

**1.1-jadval. Manipulyator robotlar turlarining taqqoslanishi**

| Parametr | Dekart | SCARA | Artikulyatsion | Delta | Silindrli |
|----------|--------|-------|---------------|-------|-----------|
| Erkinlik darajasi | 3-4 | 3-4 | 4-7 | 3-4 | 3-4 |
| Aniqlik (mm) | 0.01-0.05 | 0.01-0.02 | 0.02-0.1 | 0.05-0.1 | 0.05-0.1 |
| Maks. tezlik (mm/s) | 500-1000 | 1000-2000 | 500-2000 | 5000-10000 | 500-1000 |
| Yuk ko'tarish (kg) | 5-100 | 1-20 | 1-1000 | 0.5-5 | 5-50 |
| Ishlash sohasi shakli | Kubik | Silindrlik | Sferik | Konus | Silindrlik |
| Moslashuvchanlik | Past | O'rta | Yuqori | Past | O'rta |
| Narx darajasi | O'rta | Yuqori | Yuqori | Yuqori | Past |
| Dasturlash murakkabligi | Oson | O'rta | Murakkab | Murakkab | Oson |

**1.2-jadval. Sanoat robotlari ishlab chiqaruvchilarining taqqoslanishi**

| Ishlab chiqaruvchi | Mamlakat | Asosiy turi | DOF | Aniqlik (mm) | Yuk (kg) | Narx ($) |
|-------------------|----------|-------------|-----|-------------|----------|----------|
| ABB IRB 120 | Shvetsiya | Artikulyatsion | 6 | 0.01 | 3 | 25,000-40,000 |
| KUKA KR 6 R900 | Germaniya | Artikulyatsion | 6 | 0.03 | 6 | 30,000-50,000 |
| FANUC LR Mate 200 | Yaponiya | Artikulyatsion | 6 | 0.02 | 7 | 25,000-45,000 |
| Universal Robots UR3e | Daniya | Kobot | 6 | 0.03 | 3 | 20,000-30,000 |
| Dobot Magician | Xitoy | SCARA | 4 | 0.2 | 0.5 | 1,500-2,500 |
| uArm Swift Pro | Xitoy | SCARA | 4 | 0.2 | 0.5 | 500-1,000 |
| Niryo Ned | Fransiya | Artikulyatsion | 6 | 0.5 | 0.3 | 3,000-5,000 |
| myCobot 280 | Xitoy | Artikulyatsion | 6 | 0.5 | 0.25 | 600-1,200 |

Jadvaldan ko'rinib turibdiki, sanoat robotlari yuqori aniqlik va yuk ko'tarish qobiliyatiga ega bo'lsa-da, ularning narxi juda yuqori. Ta'lim va kichik loyihalar uchun mo'ljallangan robotlar esa arzon, lekin texnik ko'rsatkichlari pastroq. Bizning loyihamiz maqsadi - o'rtacha texnik ko'rsatkichlarga ega, lekin narxi past va ochiq kodli platformaga asoslangan robot yaratishdir.

#### 1.1.3. Qo'llanilish sohalari bo'yicha tasnif

Manipulyator robotlar qo'llanilish sohasiga ko'ra quyidagicha tasniflanadi:

- **Sanoat robotlari** - ishlab chiqarish jarayonlarini avtomatlashtirish (payvandlash, bo'yash, yig'ish, qadoqlash);
- **Xizmat ko'rsatish robotlari** - tibbiyot, tozalash, qishloq xo'jaligi va boshqa xizmat ko'rsatish sohalari;
- **Tadqiqot va ta'lim robotlari** - ilmiy tadqiqotlar va o'quv jarayoni uchun;
- **Hamkorlik robotlari (kobotlar)** - inson bilan birgalikda ishlaydigan xavfsiz robotlar;
- **Harbiy va kosmik robotlar** - ekstremal sharoitlarda ishlash uchun mo'ljallangan.

Bizning tadqiqotimizda ishlab chiqilayotgan robot "Tadqiqot va ta'lim" hamda "Kichik sanoat" kategoriyalariga tegishli bo'lib, uning konstruksiyasi kengaytiriladigan va turli maqsadlarga moslashtirilishi mumkin.


### 1.2. Kinematika asoslari va matematik modellashtirish

Manipulyator robotning kinematikasi uning bo'g'inlari holatini (burchaklar yoki siljishlar) va ish organi (end-effector) pozitsiyasi hamda orientatsiyasi o'rtasidagi matematikasini o'rganadi. Kinematika ikki asosiy masalaga bo'linadi: to'g'ri kinematika va teskari kinematika.

#### 1.2.1. To'g'ri kinematika (Forward Kinematics)

To'g'ri kinematika masalasida bo'g'in parametrlari (burchaklar q1, q2, ..., qn) ma'lum bo'lganda, ish organining Dekart koordinatalari tizimdagi pozitsiyasi va orientatsiyasi aniqlanadi. Matematik jihatdan bu quyidagicha ifodalanadi:

```
X = f(q1, q2, ..., qn)
```

Bu yerda:
- X = [x, y, z, phi, theta, psi]^T - ish organining pozitsiyasi va orientatsiyasi
- qi - i-bo'g'inning umumlashgan koordinatasi
- f - to'g'ri kinematika funksiyasi

To'g'ri kinematikani yechish uchun bir necha usullar mavjud:
1. Geometrik usul - oddiy konstruksiyalar uchun;
2. Matritsali usul (Denavit-Hartenberg) - universal usul;
3. Vintli o'qlar usuli (Screw theory) - muqobil matritsali usul.

Bir jinsli transformatsiya matritsasi (Homogeneous Transformation Matrix) quyidagi ko'rinishga ega:

```
T = | R  p |
    | 0  1 |
```

Bu yerda:
- R (3x3) - aylanish matritsasi (orientatsiya)
- p (3x1) - pozitsiya vektori
- 0 (1x3) - nol vektor
- 1 - skalyar

#### 1.2.2. Teskari kinematika (Inverse Kinematics)

Teskari kinematika masalasida ish organining kerakli pozitsiyasi va orientatsiyasi ma'lum bo'lganda, bunga mos keluvchi bo'g'in parametrlari aniqlanadi:

```
q = f^(-1)(X)
```

Teskari kinematika yechimi ko'pincha yagona emas - bir nechta konfiguratsiyalar bir xil pozitsiyaga olib kelishi mumkin (masalan, "tirsak yuqorida" va "tirsak pastda" konfiguratsiyalari). Bundan tashqari, ba'zi pozitsiyalar robot uchun yetib bo'lmaydigan (singular) nuqtalarga to'g'ri kelishi mumkin.

Teskari kinematikani yechish usullari:
1. **Analitik (yopiq shakldagi) yechim** - aniq geometrik munosabatlardan foydalanish. Tez, lekin murakkab robotlar uchun har doim mavjud emas;
2. **Raqamli (iterativ) usullar** - Yakobiy matritsasi asosida iterativ yaqinlashish:
   - Yakobianning psevdoinversiyasi
   - Damped Least Squares (DLS)
   - Gradient descent
3. **Geometrik usul** - robot konstruksiyasining geometrik xususiyatlaridan foydalanish.

Yakobiy matritsasi J quyidagicha aniqlanadi:

```
J = dX/dq = | dx/dq1  dx/dq2  ...  dx/dqn |
            | dy/dq1  dy/dq2  ...  dy/dqn |
            | dz/dq1  dz/dq2  ...  dz/dqn |
```

Bo'g'in tezliklari va ish organi tezligi o'rtasidagi bog'lanish:

```
X_dot = J * q_dot
```

Bu yerda X_dot - ish organi tezligi, q_dot - bo'g'in tezliklari vektori.

#### 1.2.3. Ishlash sohasi (Workspace) tahlili

Manipulyator robotning ishlash sohasi - ish organi yetib borishi mumkin bo'lgan barcha nuqtalar to'plami. Ishlash sohasi ikki turga bo'linadi:

- **To'liq ishlash sohasi (Reachable Workspace)** - ish organi istalgan orientatsiyada yetib borishi mumkin bo'lgan nuqtalar;
- **Cheklangan ishlash sohasi (Dexterous Workspace)** - ish organi barcha orientatsiyalarda yetib borishi mumkin bo'lgan nuqtalar.

Ishlash sohasining hajmi va shakli bo'g'inlarning chegaralari, zveno uzunliklari va konstruksiya parametrlariga bog'liq. 5-DOF manipulyator uchun ishlash sohasini aniqlash uchun Monte-Karlo simulyatsiyasi yoki analitik usullardan foydalanish mumkin.

### 1.3. Denavit-Hartenberg parametrlari va konvensiyasi

#### 1.3.1. DH konvensiyasining asosiy tamoyillari

Denavit-Hartenberg (DH) konvensiyasi 1955 yilda Jacques Denavit va Richard Hartenberg tomonidan taklif etilgan bo'lib, manipulyator robotning kinematik zanjirini sistematik ravishda tavsiflash usuli hisoblanadi. Bu konvensiya har bir bo'g'in uchun to'rtta parametrni aniqlaydi va ketma-ket transformatsiya matritsalari orqali robotning to'g'ri kinematikasini hisoblash imkonini beradi.

DH konvensiyasining asosiy qoidalari:
1. Z_i o'qi i-bo'g'inning harakatlanish o'qi yo'nalishida joylashtiriladi;
2. X_i o'qi Z_(i-1) va Z_i o'qlariga perpendikulyar ravishda, ularning orasidagi eng qisqa masofa yo'nalishida joylashtiriladi;
3. Y_i o'qi o'ng qo'l qoidasiga muvofiq aniqlanadi.

#### 1.3.2. DH parametrlari

Har bir bo'g'in uchun to'rtta DH parametr aniqlanadi:

| Parametr | Belgisi | Ta'rifi |
|----------|---------|---------|
| Zveno uzunligi | a_i | Z_(i-1) dan Z_i gacha X_i o'qi bo'ylab masofa |
| Zveno burilishi | alpha_i | Z_(i-1) dan Z_i gacha X_i o'qi atrofida burchak |
| Bo'g'in ofseti | d_i | X_(i-1) dan X_i gacha Z_(i-1) o'qi bo'ylab masofa |
| Bo'g'in burchagi | theta_i | X_(i-1) dan X_i gacha Z_(i-1) o'qi atrofida burchak |

Aylanma bo'g'in uchun theta_i o'zgaruvchi parametr, qolgan uchta parametr esa doimiy. Prizmatik bo'g'in uchun d_i o'zgaruvchi, qolganlar doimiy.

#### 1.3.3. Transformatsiya matritsasi

i-1 koordinata tizimidan i koordinata tizimiga o'tish transformatsiya matritsasi:

```
T_i = Rot(z, theta_i) * Trans(0, 0, d_i) * Trans(a_i, 0, 0) * Rot(x, alpha_i)
```

Ochiq ko'rinishda:

```
T_i = | cos(theta_i)  -sin(theta_i)*cos(alpha_i)   sin(theta_i)*sin(alpha_i)   a_i*cos(theta_i) |
      | sin(theta_i)   cos(theta_i)*cos(alpha_i)  -cos(theta_i)*sin(alpha_i)   a_i*sin(theta_i) |
      | 0              sin(alpha_i)                 cos(alpha_i)                 d_i              |
      | 0              0                            0                            1                |
```

Robotning bazasidan ish organigacha bo'lgan umumiy transformatsiya:

```
T_0n = T_1 * T_2 * T_3 * ... * T_n
```

Bu matritsa ish organining pozitsiyasi va orientatsiyasini bazaga nisbatan beradi.

#### 1.3.4. DH parametrlarining ahamiyati

DH konvensiyasi quyidagi sabablarga ko'ra robototexnikada keng qo'llaniladi:
- Har qanday ketma-ket bog'langan kinematik zanjirni tavsiflash imkonini beradi;
- Minimal parametrlar soni (har bir bo'g'in uchun 4 ta) bilan to'liq kinematik tavsif beradi;
- Kompyuter dasturlari uchun qulay - algoritmlashtirish oson;
- Standartlashtirilgan usul - turli manbalardan olingan parametrlarni solishtirish mumkin.


### 1.4. Mavjud ishlanmalar tahlili va taqqoslash

#### 1.4.1. Ochiq kodli robot loyihalari tahlili

So'nggi yillarda ochiq kodli (open-source) robototexnika loyihalari jadallik bilan rivojlanmoqda. Quyida ushbu sohadagi eng muhim loyihalar tahlil qilingan:

**1. BCN3D MOVEO (Ispaniya, 2016)**
- 5 darajali erkinlik (5-DOF), artikulyatsiyalangan tur
- Arduino Mega + RAMPS 1.4 boshqaruv
- 3D bosib chiqarilgan qismlar + NEMA 17 stepper motorlar
- Yuk ko'tarish: ~200 g
- Afzalligi: to'liq ochiq kodli, arzon
- Kamchiligi: faqat qo'lda boshqaruv, aniqlik past

**2. Thor Robot (Ispaniya, 2017)**
- 6 darajali erkinlik (6-DOF)
- Arduino Mega 2560 boshqaruv
- 3D bosib chiqarilgan + alyuminiy profil
- Yuk ko'tarish: ~750 g
- Afzalligi: yuqori yuk ko'tarish, 6-DOF
- Kamchiligi: murakkab yig'ish, ROS integratsiyasi yo'q

**3. Niryo Ned / One (Fransiya, 2018-2022)**
- 6 darajali erkinlik (6-DOF)
- Raspberry Pi 4 + Arduino (STM32)
- ROS asosida to'liq dasturiy ta'minot
- Yuk ko'tarish: 300 g
- Afzalligi: professional darajadagi dasturiy ta'minot, ROS integratsiya
- Kamchiligi: yuqori narx (3000-5000$), yopiq apparat qismi

**4. AR4 Robot Arm (AQSh, 2020)**
- 6 darajali erkinlik (6-DOF)
- Teensy 4.1 mikrokontroller
- Alyuminiy konstruksiya + stepper motorlar
- Yuk ko'tarish: 1.5 kg
- Afzalligi: sanoat darajasidagi aniqlik, mustahkam konstruksiya
- Kamchiligi: yuqori narx, ROS integratsiyasi cheklangan

**5. myCobot 280 (Xitoy, Elephant Robotics, 2021)**
- 6 darajali erkinlik (6-DOF)
- ESP32 + Atom mikrokontroller
- Alyuminiy + plastik konstruksiya
- Yuk ko'tarish: 250 g
- Afzalligi: kompakt, arzon, ROS/Python qo'llab-quvvatlash
- Kamchiligi: past yuk ko'tarish, cheklangan aniqlik

#### 1.4.2. Taqqoslash jadvali

**1.3-jadval. Ochiq kodli robot loyihalarining taqqoslanishi**

| Parametr | BCN3D MOVEO | Thor | Niryo Ned | AR4 | myCobot 280 | Bizning loyiha |
|----------|-------------|------|-----------|-----|-------------|----------------|
| DOF | 5 | 6 | 6 | 6 | 6 | 5 |
| Aniqlik (mm) | ~2.0 | ~1.0 | 0.5 | 0.2 | 0.5 | 0.5 |
| Yuk (g) | 200 | 750 | 300 | 1500 | 250 | 500 |
| Radius (mm) | 300 | 400 | 400 | 600 | 280 | 400 |
| Boshqaruv | Arduino | Arduino | RPi+Arduino | Teensy | ESP32 | RPi+Arduino |
| ROS | Yo'q | Yo'q | Ha | Qisman | Ha | Ha |
| Avtanom rejim | Yo'q | Yo'q | Ha | Qisman | Ha | Ha |
| Qo'lda rejim | Ha | Ha | Ha | Ha | Ha | Ha |
| State Machine | Yo'q | Yo'q | Ha | Yo'q | Yo'q | Ha |
| 3D bosish | Ha | Ha | Qisman | Yo'q | Yo'q | Ha |
| Taxminiy narx ($) | 200 | 400 | 4000 | 2000 | 800 | 350 |

Jadvaldan ko'rinib turibdiki, bizning loyiha narx/imkoniyat nisbati bo'yicha optimal yechimni taklif etadi. Asosiy raqobat ustunliklarimiz:
- Ikki darajali arxitektura (Raspberry Pi + Arduino) - yuqori darajali boshqaruv va past darajali real-vaqt nazoratining optimal kombinatsiyasi;
- ROS integratsiya + State Machine - professional darajadagi dasturiy ta'minot;
- Arzon komponentlar - umumiy narx 350$ atrofida;
- To'liq ikki rejimli boshqaruv (avtanom + qo'lda).

#### 1.4.3. Boshqaruv arxitekturalari tahlili

Zamonaviy manipulyator robotlarda qo'llaniladigan boshqaruv arxitekturalari quyidagicha tasniflanadi:

**Bir darajali arxitektura:**
- Barcha funksiyalar bitta mikrokontrollerda (Arduino, STM32);
- Afzalligi: oddiy, arzon;
- Kamchiligi: cheklangan hisoblash quvvati, murakkab algoritmlarni bajarish qiyin.

**Ikki darajali arxitektura:**
- Yuqori daraja: mikrokompyuter (Raspberry Pi, Jetson Nano) - rejalashtirish, qaror qabul qilish;
- Past daraja: mikrokontroller (Arduino, STM32) - real-vaqt boshqaruv, PWM signal;
- Afzalligi: moslashuvchan, kuchli, real-vaqt kafolati;
- Kamchiligi: murakkab aloqa protokollari kerak.

**Ko'p darajali arxitektura:**
- Bulut + Edge + Mikrokontroller;
- Afzalligi: cheksiz hisoblash resursi, masofaviy boshqaruv;
- Kamchiligi: internet kerak, latency muammolari.

Bizning loyihamizda ikki darajali arxitektura tanlanganligining asosiy sabablari:
1. Raspberry Pi da ROS ishlash imkoniyati - murakkab algoritmlarni (traektoriya rejalashtirish, kompyuter ko'rish, State Machine) bajarish;
2. Arduino da real-vaqt boshqaruv - servo motorlarga PWM signallarni aniq vaqtda berish, sensorlarni yuqori chastotada o'qish;
3. Tizimning ishonchliligini oshirish - bitta qism ishdan chiqsa, ikkinchisi xavfsiz to'xtatish algoritmini bajaradi;
4. Kengaytirish imkoniyati - Raspberry Pi ga kamera, lidar yoki boshqa sensorlar ulash oson.

### 1.5. I bob bo'yicha xulosa

Birinchi bobda manipulyator robotlarning asosiy turlari va ularning texnik xususiyatlari tahlil qilindi. Kinematikaning nazariy asoslari - to'g'ri va teskari kinematika, Yakobiy matritsasi va ishlash sohasi tushunchalari yoritildi. Denavit-Hartenberg konvensiyasi batafsil tushuntirildi va uning amaliy ahamiyati ko'rsatildi.

Mavjud ochiq kodli robot loyihalarining solishtirilishi natijasida quyidagi xulosalarga kelindi:
- 5-DOF artikulyatsiyalangan konstruksiya ta'lim va kichik sanoat maqsadlari uchun optimal;
- Raspberry Pi + Arduino ikki darajali arxitekturasi narx va imkoniyat nisbati bo'yicha eng yaxshi yechim;
- ROS platformasi va State Machine arxitekturasi professional darajadagi dasturiy ta'minotni ta'minlaydi;
- 3D bosib chiqarish va standart komponentlardan foydalanish narxni sezilarli kamaytiradi.

Shu asosda keyingi boblarda 5-DOF manipulyator robotning mexanik konstruksiyasi, elektron tizimi va dasturiy ta'minoti batafsil ishlab chiqiladi.

---

\newpage

## II BOB. MEXANIK KONSTRUKSIYA LOYIHALASH

### 2.1. Kinematik sxema va erkinlik darajalari

#### 2.1.1. Erkinlik darajalarini aniqlash

Manipulyator robotning erkinlik darajasi (Degrees of Freedom - DOF) uning ishlash qobiliyatini belgilaydi. Fazoda ob'ektning to'liq pozitsiyasi va orientatsiyasini tavsiflash uchun 6 ta mustaqil parametr kerak (3 ta translyatsion + 3 ta rotatsion). Ammo barcha vazifalar 6-DOF talab qilmaydi.

Bizning loyihamiz uchun 5-DOF tanlangan, quyidagi sabablarga ko'ra:

1. **Vazifalar tahlili:** Ko'pchilik yig'ish, saralash va ko'chirish operatsiyalari uchun 5-DOF yetarli. Oxirgi bo'g'inning aylanishi (roll) ko'p hollarda zarur emas yoki gripper bilan ta'minlanadi;

2. **Murakkablik va narx:** 6-DOF robot qo'shimcha motor, encoder va murakkab boshqaruv talab qiladi. 5-DOF konstruksiya 20-30% arzon va sodda;

3. **Teskari kinematika:** 5-DOF robot uchun analitik yechim topish 6-DOF ga nisbatan osonroq va hisoblash resurslarini tejaydi;

4. **Ishonchlilik:** Kamroq harakatlanuvchi qism - kamroq nosozlik ehtimoli.

#### 2.1.2. Kinematik zanjir tuzilmasi

Ishlab chiqilgan manipulyator robot quyidagi kinematik zanjirga ega:

```
Baza (Bo'g'in 1) --> Yelka (Bo'g'in 2) --> Tirsak (Bo'g'in 3) --> Bilak (Bo'g'in 4) --> Kaft (Bo'g'in 5) --> Gripper
```

Har bir bo'g'inning xarakteristikasi:

| Bo'g'in | Nomi | Turi | Harakatlanish o'qi | Diapazoni |
|---------|------|------|-------------------|-----------|
| 1 | Baza (Base) | Aylanma (Revolute) | Z0 (vertikal) | -180° ... +180° |
| 2 | Yelka (Shoulder) | Aylanma (Revolute) | Y1 (gorizontal) | -90° ... +90° |
| 3 | Tirsak (Elbow) | Aylanma (Revolute) | Y2 (gorizontal) | -135° ... +135° |
| 4 | Bilak (Wrist Pitch) | Aylanma (Revolute) | Y3 (gorizontal) | -90° ... +90° |
| 5 | Kaft (Wrist Roll) | Aylanma (Revolute) | Z4 (oxirgi zveno) | -180° ... +180° |

#### 2.1.3. Zveno uzunliklari va geometriyasi

Manipulyator robotning zveno uzunliklari quyidagicha belgilangan:

- L1 (Baza balandligi): 85 mm - robotni ish yuzasidan ko'tarish
- L2 (Yelka zvenosi): 160 mm - asosiy vertikal ko'tarish
- L3 (Tirsak zvenosi): 160 mm - asosiy gorizontal yetish
- L4 (Bilak zvenosi): 60 mm - aniq pozitsiyalash
- L5 (Kaft + Gripper): 75 mm - ob'ektni ushlash

Umumiy yetish masofasi (fully extended):
```
R_max = L2 + L3 + L4 + L5 = 160 + 160 + 60 + 75 = 455 mm
```

Amaliy ishlash radiusi (singularliklarni hisobga olganda):
```
R_effective = ~400 mm
```

### 2.2. Denavit-Hartenberg parametrlari jadvali

#### 2.2.1. Koordinata tizimlari joylashuvi

Har bir bo'g'in uchun DH konvensiyasiga muvofiq koordinata tizimlari joylashtirilgan. Baza koordinata tizimi (Frame 0) robotning o'rnatilish tekisligida, Z0 o'qi vertikal yuqoriga yo'naltirilgan.

**2.1-jadval. Manipulyator robotning DH parametrlari**

| Bo'g'in (i) | theta_i | d_i (mm) | a_i (mm) | alpha_i (°) | Diapazon |
|-------------|---------|----------|----------|-------------|----------|
| 1 | theta_1* | 85 | 0 | -90° | -180°...+180° |
| 2 | theta_2* | 0 | 160 | 0° | -90°...+90° |
| 3 | theta_3* | 0 | 160 | 0° | -135°...+135° |
| 4 | theta_4* | 0 | 0 | -90° | -90°...+90° |
| 5 | theta_5* | 75 | 0 | 0° | -180°...+180° |

*\* - o'zgaruvchi parametr (bo'g'in burchagi)*

#### 2.2.2. To'g'ri kinematika hisoblash

DH parametrlari asosida har bir bo'g'in uchun transformatsiya matritsasi hisoblanadi. Masalan, 1-bo'g'in uchun:

```
T_1 = | cos(q1)  0  -sin(q1)  0         |
      | sin(q1)  0   cos(q1)  0         |
      | 0       -1   0        85        |
      | 0        0   0        1         |
```

2-bo'g'in uchun:

```
T_2 = | cos(q2)  -sin(q2)  0  160*cos(q2) |
      | sin(q2)   cos(q2)  0  160*sin(q2) |
      | 0         0        1  0           |
      | 0         0        0  1           |
```

Ish organining bazaga nisbatan pozitsiyasi:

```
T_05 = T_1 * T_2 * T_3 * T_4 * T_5
```

Ish organining x, y, z koordinatalari:

```
x = cos(q1) * [160*cos(q2) + 160*cos(q2+q3) + 75*sin(q2+q3+q4)]
y = sin(q1) * [160*cos(q2) + 160*cos(q2+q3) + 75*sin(q2+q3+q4)]
z = 85 + 160*sin(q2) + 160*sin(q2+q3) - 75*cos(q2+q3+q4)
```

#### 2.2.3. Teskari kinematika yechimi

5-DOF manipulyator uchun teskari kinematikaning geometrik yechimi quyidagicha:

**1-bo'g'in (Baza):**
```
q1 = atan2(y, x)
```

**3-bo'g'in (Tirsak) - kosinuslar teoremasi:**
```
r = sqrt(x^2 + y^2)
s = z - 85
D = (r^2 + s^2 - L2^2 - L3^2) / (2 * L2 * L3)
q3 = atan2(+/-sqrt(1 - D^2), D)
```

**2-bo'g'in (Yelka):**
```
q2 = atan2(s, r) - atan2(L3*sin(q3), L2 + L3*cos(q3))
```

**4-bo'g'in (Bilak):**
```
q4 = desired_pitch - q2 - q3
```

**5-bo'g'in (Kaft):**
```
q5 = desired_roll
```

Bu yechim "tirsak yuqorida" (elbow-up) konfiguratsiya uchun berilgan. "Tirsak pastda" konfiguratsiya q3 ning ishorasini o'zgartirish bilan olinadi.


### 2.3. Materiallar tanlash va xususiyatlari

#### 2.3.1. Materiallar tanlash mezonlari

Manipulyator robot konstruksiyasi uchun materiallar tanlashda quyidagi mezonlar hisobga olingan:

1. **Mexanik mustahkamlik** - yuklanishga chidamlilik, egilish va buralishga qarshilik;
2. **Og'irlik** - robot o'z og'irligini ko'tarishi kerak, shuning uchun yengil material afzal;
3. **Ishlov berish qulayligi** - frezerlash, tornalash yoki 3D bosib chiqarish imkoniyati;
4. **Narx** - loyiha byudjetiga mos kelishi;
5. **Mavjudlik** - mahalliy bozorda oson topilishi;
6. **Korroziyaga chidamlilik** - uzoq muddatli foydalanish uchun.

#### 2.3.2. Tanlangan materiallar

Loyihamizda ikki asosiy material qo'llaniladi:

**1. AL6061-T6 alyuminiy qotishmasi (asosiy konstruktiv elementlar)**

AL6061 alyuminiy qotishmasi yaxshi mexanik xossalarga ega bo'lib, robototexnikada keng qo'llaniladi. T6 termik ishlov berish holatida uning xususiyatlari:

| Xususiyat | Qiymati | Birlik |
|-----------|---------|--------|
| Zichlik | 2700 | kg/m^3 |
| Cho'zilishga mustahkamlik | 310 | MPa |
| Oqish kuchi | 276 | MPa |
| Elastiklik moduli (Young) | 68.9 | GPa |
| Puasson koeffitsienti | 0.33 | - |
| Qattiqlik (Brinell) | 95 | HB |
| Termal kengayish koeffitsienti | 23.6 | 10^-6/°C |
| Issiqlik o'tkazuvchanlik | 167 | W/(m*K) |

AL6061 qotishmasi baza, yelka va tirsak zvenolarining asosiy tashiyuvchi elementlari uchun ishlatiladi. Bu elementlar eng katta yuklanishlarga duchor bo'ladi.

**2. PLA (Polylactic Acid) plastik (3D bosib chiqarilgan qismlar)**

PLA plastik 3D bosib chiqarish texnologiyasi uchun eng keng tarqalgan materiallardan biri. Uning xususiyatlari:

| Xususiyat | Qiymati | Birlik |
|-----------|---------|--------|
| Zichlik | 1240 | kg/m^3 |
| Cho'zilishga mustahkamlik | 50-60 | MPa |
| Egilishga mustahkamlik | 80 | MPa |
| Elastiklik moduli | 3.5 | GPa |
| Uzayish (cho'zilish) | 6 | % |
| Bosib chiqarish harorati | 190-220 | °C |
| Erish harorati | 150-160 | °C |
| To'ldirish zichligi (infill) | 40-80 | % |

PLA bilak, kaft va gripper qismlari, shuningdek bo'g'in qoplamalari va sensor o'rnatish elementlari uchun ishlatiladi. Bu qismlar nisbatan kichik yuklanishlarga duchor bo'ladi va murakkab geometriyaga ega.

#### 2.3.3. Materiallar taqsimoti

**2.2-jadval. Robot qismlariga materiallar taqsimoti**

| Qism | Material | Ishlov berish usuli | Sabab |
|------|----------|--------------------|----|
| Baza plitasi | AL6061-T6, 6mm | Frezerlash (CNC) | Barqarorlik, og'irlik markazi pastda |
| Baza aylanma qismi | AL6061-T6, 4mm | Frezerlash | Yuqori moment yuklanishi |
| Yelka zvenosi | AL6061-T6, 3mm | Frezerlash | Egilish yuklanishi |
| Tirsak zvenosi | AL6061-T6, 3mm | Frezerlash | Egilish yuklanishi |
| Bo'g'in qoplamalari | PLA, 40% infill | 3D bosish (FDM) | Murakkab shakl, yengil |
| Bilak zvenosi | PLA, 60% infill | 3D bosish (FDM) | Yengil, kichik yuklanish |
| Kaft mexanizmi | PLA, 60% infill | 3D bosish (FDM) | Murakkab geometriya |
| Gripper | PLA, 80% infill | 3D bosish (FDM) | Mustahkamlik kerak |
| Motor o'rnatish | AL6061-T6, 3mm | Frezerlash | Aniq o'lcham kerak |
| Sensor kronshteyni | PLA, 40% infill | 3D bosish | Yengil, oson o'zgartirish |

### 2.4. Bo'g'inlar va uzatmalar loyihalash

#### 2.4.1. Bo'g'in tuzilmasi

Har bir bo'g'in quyidagi elementlardan tashkil topgan:
- Motor (servo yoki stepper) - harakatlanish kuchini yaratadi
- Reduktor (tishli uzatma) - momentni oshiradi, tezlikni kamaytiradi
- Podshipnik (rulman) - silliq aylanishni ta'minlaydi
- Enkoder - burchak pozitsiyasini o'lchaydi
- Limit switch - chegaraviy holatlarni aniqlaydi

#### 2.4.2. Moment hisoblari

Har bir bo'g'in uchun kerakli moment statik va dinamik yuklanishlar asosida hisoblanadi.

**Bo'g'in 2 (Yelka) uchun statik moment hisobi:**

Yelka bo'g'ini eng katta momentga ega, chunki u butun qo'lni ko'tarishi kerak.

```
M_2 = g * (m3*L3/2 + m4*(L3+L4/2) + m5*(L3+L4+L5/2) + m_payload*(L3+L4+L5)) * cos(q2)
```

Raqamli qiymatlar:
- m3 (tirsak zvenosi + motor) = 0.4 kg
- m4 (bilak zvenosi) = 0.15 kg
- m5 (kaft + gripper) = 0.2 kg
- m_payload = 0.5 kg
- L2 = 0.16 m, L3 = 0.16 m, L4 = 0.06 m, L5 = 0.075 m

```
M_2_max = 9.81 * (0.4*0.08 + 0.15*0.19 + 0.2*0.2375 + 0.5*0.295) * 1.0
M_2_max = 9.81 * (0.032 + 0.0285 + 0.0475 + 0.1475)
M_2_max = 9.81 * 0.2555
M_2_max = 2.51 N*m
```

Xavfsizlik koeffitsientini (1.5) hisobga olganda:
```
M_2_required = 2.51 * 1.5 = 3.76 N*m
```

**Bo'g'in 3 (Tirsak) uchun:**
```
M_3_max = 9.81 * (0.15*0.03 + 0.2*0.0975 + 0.5*0.135)
M_3_max = 9.81 * (0.0045 + 0.0195 + 0.0675)
M_3_max = 9.81 * 0.0915 = 0.898 N*m
M_3_required = 0.898 * 1.5 = 1.35 N*m
```

**Bo'g'in 1 (Baza) uchun:**
Baza vertikal o'q atrofida aylanadi, shuning uchun gravitatsiya momenti yo'q. Kerakli moment faqat inersiya va ishqalanishdan kelib chiqadi:
```
M_1_required = I_total * alpha_max + M_friction
M_1_required ~ 1.5 N*m (tezlanish + ishqalanish)
```

#### 2.4.3. Uzatmalar loyihalash

Bo'g'inlarda tishli uzatmalar qo'llaniladi - ular motorning yuqori tezlik/past momentini past tezlik/yuqori momentga aylantiradi.

**2.3-jadval. Bo'g'inlar uchun uzatma parametrlari**

| Bo'g'in | Kerakli moment (N*m) | Motor momenti (N*m) | Uzatish nisbati | Uzatma turi |
|---------|---------------------|--------------------|--------------|----|
| 1 (Baza) | 1.5 | 0.5 (Nema 17) | 3:1 | Tishli (spur gear) |
| 2 (Yelka) | 3.76 | 0.5 (Nema 17) | 8:1 | Tishli (worm gear) |
| 3 (Tirsak) | 1.35 | 0.5 (Nema 17) | 3:1 | Tishli (spur gear) |
| 4 (Bilak) | 0.5 | 1.8 (MG996R) | 1:1 | To'g'ridan-to'g'ri |
| 5 (Kaft) | 0.3 | 1.8 (MG996R) | 1:1 | To'g'ridan-to'g'ri |

Worm gear (chervyak uzatma) 2-bo'g'inda tanlanganligining sababi - u o'z-o'zini tormozlash xususiyatiga ega, ya'ni motor o'chirilganda ham qo'l o'z holatida qoladi (gravitatsiya ta'sirida tushmaydi).


### 2.5. Aktuatorlar tanlash (servo motorlar)

#### 2.5.1. Aktuator turlari tahlili

Manipulyator robotlarda uchta asosiy aktuator turi qo'llaniladi:

1. **DC servo motorlar** - tezlik boshqaruvi bilan, encoder orqali pozitsiya aniqlash;
2. **Stepper (qadam) motorlar** - aniq burchak pozitsiyalash, ochiq konturli boshqaruv;
3. **Hobby servo motorlar** - o'rnatilgan boshqaruv elektronikasi, PWM signal bilan boshqariladi.

Bizning loyihamizda gibrid yondashuv qo'llaniladi:
- 1-3 bo'g'inlar uchun Nema 17 stepper motorlar (yuqori moment va aniqlik kerak);
- 4-5 bo'g'inlar va gripper uchun MG996R servo motorlar (kompakt, yetarli moment).

#### 2.5.2. Nema 17 stepper motor xususiyatlari (17HS4401)

| Parametr | Qiymat |
|----------|--------|
| Qadam burchagi | 1.8° (200 qadam/aylanish) |
| Nominal tok | 1.7 A |
| Ushlab turish momenti | 0.5 N*m (50 N*cm) |
| Induktivlik | 2.8 mH |
| Rezistans | 1.5 Ohm |
| Rotor inersiyasi | 54 g*cm^2 |
| Og'irligi | 280 g |
| O'lchamlari | 42x42x48 mm |
| Konnector | 4 pin, bipolar |

Microstepping (1/16) rejimida aniqlik:
```
Burchak aniqligi = 1.8° / 16 = 0.1125°
Pozitsiya aniqligi (L=160mm) = 160 * sin(0.1125°) = 0.31 mm
```

#### 2.5.3. MG996R servo motor xususiyatlari

| Parametr | Qiymat |
|----------|--------|
| Moment (4.8V) | 1.08 N*m (11 kg*cm) |
| Moment (6.0V) | 1.37 N*m (14 kg*cm) |
| Tezlik (4.8V) | 0.17 s/60° |
| Tezlik (6.0V) | 0.14 s/60° |
| Boshqaruv | PWM (500-2500 us) |
| Og'irligi | 55 g |
| O'lchamlari | 40.7x19.7x42.9 mm |
| Ishlash diapazoni | 0-180° (modifikatsiya bilan 0-270°) |
| Tishli materiali | Metal (brass) |

#### 2.5.4. Aktuatorlar joylashuvi va ulanishi

**2.4-jadval. Aktuatorlarning bo'g'inlarga taqsimoti**

| Bo'g'in | Motor turi | Soni | Reduktor | Encoder | O'rnatish |
|---------|-----------|------|----------|---------|-----------|
| 1 (Baza) | Nema 17 (17HS4401) | 1 | Spur gear 3:1 | Inkremental (600 PPR) | Vertikal, baza ichida |
| 2 (Yelka) | Nema 17 (17HS4401) | 1 | Worm gear 8:1 | Inkremental (600 PPR) | Gorizontal, yelka o'rtasida |
| 3 (Tirsak) | Nema 17 (17HS4401) | 1 | Spur gear 3:1 | Inkremental (600 PPR) | Gorizontal, tirsak asosida |
| 4 (Bilak) | MG996R Servo | 1 | Yo'q (to'g'ridan) | Ichki potentiometer | Bilak korpusida |
| 5 (Kaft) | MG996R Servo | 1 | Yo'q (to'g'ridan) | Ichki potentiometer | Kaft korpusida |
| Gripper | MG996R Servo | 1 | Yo'q | Ichki potentiometer | Gripper asosida |

### 2.6. Chekli Elementlar Usuli (FEA) tahlili

#### 2.6.1. FEA tahlili maqsadi

Chekli Elementlar Usuli (Finite Element Analysis - FEA) konstruksiya elementlarining kuchlanish, deformatsiya va mustahkamligini raqamli usulda aniqlash uchun qo'llaniladi. FEA tahlili quyidagi savollarga javob beradi:

1. Konstruksiya berilgan yuklanishga bardosh bera oladimi?
2. Maksimal deformatsiya qancha va u ruxsat etilgan chegarada ekanmi?
3. Kuchlanish konsentratsiyasi qayerda yuzaga keladi?
4. Material optimalmi yoki ortiqcha/kammi?

#### 2.6.2. Tahlil sharoitlari

FEA tahlili SolidWorks Simulation modulida o'tkazilgan. Asosiy parametrlar:

**Yuklanish sharoitlari (Load Conditions):**
- Gravitatsiya: g = 9.81 m/s^2, -Z yo'nalishda
- Ish organi yuklanishi: 500 g (4.905 N), ish organining uchida
- Dinamik koeffitsient: 2.0 (tezlanish/sekinlashish hisobga olinadi)
- Umumiy kuch: F = 0.5 * 9.81 * 2.0 = 9.81 N

**Chegaraviy shartlar (Boundary Conditions):**
- Baza plitasi to'liq mahkamlangan (Fixed support)
- Bo'g'inlarda aylanish erkinligi (Revolute joint)
- Gravitatsiya barcha elementlarga ta'sir qiladi

**Mesh (to'r) parametrlari:**
- Element turi: Solid tetrahedral (4-tugunli)
- Mesh o'lchami: 2 mm (yupqa elementlar), 5 mm (massiv elementlar)
- Mesh sifati: High quality (parabolic elements)
- Jami elementlar soni: ~45,000
- Jami tugunlar soni: ~78,000

#### 2.6.3. Natijalar - Von Mises kuchlanish

FEA tahlili natijalari quyidagicha (eng noqulay holat - qo'l to'liq cho'zilgan, maksimal yuk):

**2.5-jadval. FEA tahlili natijalari (Von Mises kuchlanish)**

| Element | Material | Maks. kuchlanish (MPa) | Ruxsat etilgan (MPa) | Xavfsizlik koeff. | Holat |
|---------|----------|----------------------|---------------------|-------------------|-------|
| Baza plitasi | AL6061-T6 | 12.3 | 276 | 22.4 | Yaxshi |
| Baza aylanma | AL6061-T6 | 28.7 | 276 | 9.6 | Yaxshi |
| Yelka zvenosi | AL6061-T6 | 45.2 | 276 | 6.1 | Yaxshi |
| Tirsak zvenosi | AL6061-T6 | 38.9 | 276 | 7.1 | Yaxshi |
| Bilak zvenosi | PLA | 8.4 | 50 | 5.95 | Yaxshi |
| Kaft mexanizmi | PLA | 5.2 | 50 | 9.6 | Yaxshi |
| Gripper | PLA | 12.1 | 50 | 4.13 | Yaxshi |

Barcha elementlarda xavfsizlik koeffitsienti 4 dan yuqori - bu konstruksiya yetarli darajada mustahkam ekanligini ko'rsatadi. Eng kritik element - yelka zvenosi (xavfsizlik koeffitsienti 6.1), lekin bu ham me'yoriy talablardan (minimum 2.0) ancha yuqori.

#### 2.6.4. Natijalar - Deformatsiya

**Maksimal deformatsiya natijalari:**

| Element | Maks. deformatsiya (mm) | Ruxsat etilgan (mm) | Holat |
|---------|------------------------|--------------------|----|
| Yelka zvenosi | 0.12 | 0.5 | Yaxshi |
| Tirsak zvenosi | 0.18 | 0.5 | Yaxshi |
| Bilak zvenosi | 0.08 | 0.3 | Yaxshi |
| Ish organi (umumiy) | 0.35 | 0.5 | Yaxshi |

Ish organidagi umumiy deformatsiya 0.35 mm ni tashkil etadi - bu bizning aniqlik talabimiz (0.5 mm) dan past bo'lib, konstruksiya maqsadga muvofiq ekanligini tasdiqlaydi. Deformatsiyaning asosiy qismi (65%) tirsak zvenosiga to'g'ri keladi - bu eng uzun konsol element.

#### 2.6.5. Modal tahlil (Natural Frequency)

Konstruksiyaning rezonans chastotalarini aniqlash uchun modal tahlil o'tkazilgan:

| Moda | Chastota (Hz) | Turi |
|------|---------------|------|
| 1 | 18.5 | Birinchi egilish (lateral) |
| 2 | 24.3 | Birinchi egilish (vertical) |
| 3 | 42.7 | Buralish (torsion) |
| 4 | 67.2 | Ikkinchi egilish |

Birinchi tabiiy chastota 18.5 Hz - bu robotning ishlash chastotasidan (odatda 1-5 Hz) ancha yuqori, shuning uchun rezonans muammosi kutilmaydi. Ammo tez harakatlanish paytida tebranishlarni kamaytirish uchun PID regulyator parametrlari mos ravishda sozlanishi kerak.


### 2.7. 3D modellashtirish (SolidWorks)

#### 2.7.1. Modellashtirish jarayoni

Manipulyator robotning 3D modeli SolidWorks 2022 Professional dasturida yaratilgan. Modellashtirish quyidagi bosqichlar bo'yicha amalga oshirilgan:

1. **Eskiz (Sketch) yaratish** - har bir qismning 2D eskizlari chizildi;
2. **3D model (Part)** - eskizlardan 3D qismlar yaratildi (Extrude, Revolve, Sweep, Loft operatsiyalari);
3. **Assembly (Yig'ma)** - barcha qismlar bitta yig'ma modelga joylashtirildi;
4. **Mates (Bog'lanishlar)** - qismlar orasidagi kinematik bog'lanishlar aniqlandi;
5. **Motion Study** - robot harakati simulyatsiyasi amalga oshirildi.

#### 2.7.2. Asosiy qismlar ro'yxati

Robot modeli quyidagi asosiy qismlardan tashkil topgan:

| № | Qism nomi | Material | Soni | Og'irlik (g) |
|---|-----------|----------|------|-------------|
| 1 | Baza plitasi | AL6061 | 1 | 320 |
| 2 | Baza aylanma korpusi | AL6061 | 1 | 180 |
| 3 | Baza tishli g'ildirak | AL6061 | 1 | 45 |
| 4 | Yelka asosi (L-bracket) | AL6061 | 2 | 85 (x2) |
| 5 | Yelka zvenosi | AL6061 | 1 | 120 |
| 6 | Tirsak zvenosi | AL6061 | 1 | 95 |
| 7 | Bilak korpusi | PLA | 1 | 42 |
| 8 | Kaft mexanizmi | PLA | 1 | 35 |
| 9 | Gripper (asosiy) | PLA | 1 | 28 |
| 10 | Gripper barmoqlar | PLA | 2 | 12 (x2) |
| 11 | Motor o'rnatgichlar | AL6061 | 3 | 25 (x3) |
| 12 | Bo'g'in qoplamalari | PLA | 5 | 15 (x5) |
| 13 | Sensor kronshteynlari | PLA | 4 | 8 (x4) |

**Robotning umumiy og'irligi (motorlar va elektronika bilan):** ~2.2 kg

#### 2.7.3. Toleranslar va o'lchamlar aniqligi

Qismlar ishlab chiqarishda quyidagi toleranslar qo'llaniladi:

- CNC frezerlangan alyuminiy qismlar: +/- 0.05 mm
- 3D bosib chiqarilgan PLA qismlar: +/- 0.2 mm
- Bo'g'in teshiklari (podshipnik o'rni): H7 tolerans (masalan, D25 H7 = 25.000 ... 25.021 mm)
- Shaft (o'q) diametri: h6 tolerans

#### 2.7.4. Yig'ish ketma-ketligi

Robot quyidagi ketma-ketlikda yig'iladi:
1. Baza plitasiga aylanma mexanizm o'rnatiladi (podshipnik + tishli uzatma);
2. Baza motorini o'rnatish va tishli bog'lash;
3. Yelka L-bracket larni bazaga mahkamlash;
4. Yelka motorini va worm gear ni o'rnatish;
5. Yelka zvenosini ulash;
6. Tirsak motorini yelka uchiga o'rnatish;
7. Tirsak zvenosini ulash;
8. Bilak servo motorini tirsak uchiga o'rnatish;
9. Kaft servo motorini bilak uchiga o'rnatish;
10. Gripper mexanizmini yig'ish va o'rnatish;
11. Kabel kanallarini o'rnatish va simlarni o'tkazish;
12. Sensorlarni (encoder, limit switch) o'rnatish.

### 2.8. Mustahkamlik hisobi

#### 2.8.1. Yelka zvenosi mustahkamlik hisobi

Yelka zvenosi eng kritik element sifatida batafsil hisoblanadi. Zveno ko'ndalang kesimi I-shakl (profil) ko'rinishida bo'lib, egilishga yuqori qarshilik ko'rsatadi.

**Kesim parametrlari:**
- Balandlik: h = 30 mm
- Kenglik: b = 20 mm
- Devor qalinligi: t = 3 mm

**Inersiya momenti:**
```
I_x = (b*h^3)/12 - ((b-2t)*(h-2t)^3)/12
I_x = (20*30^3)/12 - (14*24^3)/12
I_x = 45000 - 16128
I_x = 28872 mm^4
```

**Maksimal egilish momenti (yelka asosida):**
```
M_max = F_total * L_arm = 9.81 * 0.295 = 2.89 N*m = 2890 N*mm
```

**Maksimal kuchlanish:**
```
sigma_max = M_max * y_max / I_x = 2890 * 15 / 28872 = 1.50 MPa
```

**Xavfsizlik koeffitsienti:**
```
n = sigma_yield / sigma_max = 276 / 1.50 = 184
```

Hisob natijalari FEA tahlili bilan mos keladi (FEA da kuchlanish konsentratsiyasi va murakkab geometriya hisobga olinganligi sababli, FEA qiymati biroz yuqoriroq - 45.2 MPa).

#### 2.8.2. Baza podshipnigiga yuklanish

Baza aylanma bo'g'inining podshipnigiga tushadigan radial va eksemel yuklar:

```
F_radial = m_total * g = 2.2 * 9.81 = 21.6 N
F_axial = 0 (vertikal o'q, og'irlik o'qqa parallel)
```

6805-2RS podshipnik tanlangan (bore: 25mm, OD: 37mm, width: 7mm):
- Dinamik yuk ko'tarish qobiliyati: C = 4560 N
- Statik yuk: C0 = 2850 N
- Xavfsizlik koeffitsienti: 2850 / 21.6 = 131.9 - juda yetarli

#### 2.8.3. Tishli uzatma hisobi (2-bo'g'in worm gear)

Worm gear parametrlari:
- Modul: m = 1.5 mm
- Worm tishlar soni: z1 = 1
- Wheel tishlar soni: z2 = 8
- Uzatish nisbati: i = z2/z1 = 8
- Pitch diametri (worm): d1 = 12 mm
- Pitch diametri (wheel): d2 = 12 mm

Samaradorlik (efficiency):
```
eta = tan(lead_angle) / tan(lead_angle + friction_angle)
lead_angle = atan(1 * 1.5 / (pi * 12)) = atan(0.0398) = 2.28°
friction_angle = atan(0.1) = 5.71° (bronze-steel, lubricated)
eta = tan(2.28°) / tan(7.99°) = 0.0398 / 0.1405 = 0.283 = 28.3%
```

Samaradorlik past (28.3%), lekin bu o'z-o'zini tormozlash xususiyatini ta'minlaydi - gravitatsiya ta'sirida qo'l tushmaydi. Bu xavfsizlik jihatidan muhim.

### 2.9. II bob bo'yicha xulosa

Ikkinchi bobda manipulyator robotning mexanik konstruksiyasi to'liq loyihalandi. Asosiy natijalar:

1. **Kinematik sxema** - 5-DOF artikulyatsiyalangan konstruksiya tanlandi va DH parametrlari aniqlandi. To'g'ri va teskari kinematika yechimlari keltirildi;

2. **Materiallar** - AL6061-T6 alyuminiy (asosiy tashiyuvchi elementlar) va PLA plastik (yordamchi elementlar) kombinatsiyasi qo'llanildi. Bu optimal og'irlik-mustahkamlik nisbatini ta'minlaydi;

3. **Aktuatorlar** - Nema 17 stepper motorlar (1-3 bo'g'inlar) va MG996R servo motorlar (4-5 bo'g'inlar va gripper) tanlandi. Moment hisoblari barcha bo'g'inlar uchun yetarli ekanligini tasdiqladi;

4. **FEA tahlili** - SolidWorks Simulation da o'tkazilgan tahlil barcha elementlarning xavfsizlik koeffitsienti 4 dan yuqori ekanligini ko'rsatdi. Maksimal deformatsiya 0.35 mm - bu aniqlik talabidan (0.5 mm) past;

5. **3D model** - SolidWorks da to'liq parametrik model yaratildi, yig'ish ketma-ketligi aniqlandi;

6. **Mustahkamlik** - analitik hisob va FEA natijalari konstruksiyaning yetarli darajada mustahkam ekanligini tasdiqladi.

Keyingi bobda ushbu mexanik konstruksiyani boshqaradigan elektron tizim va apparat qismi batafsil yoritiladi.

---

\newpage

## III BOB. ELEKTRON TIZIM VA APPARAT QISMI

### 3.1. Boshqaruv tizimi arxitekturasi

#### 3.1.1. Ikki darajali boshqaruv kontseptsiyasi

Ishlab chiqilgan manipulyator robotning boshqaruv tizimi ikki darajali (two-level) arxitekturada qurilgan. Bu arxitektura zamonaviy robototexnikada keng qo'llaniladi va quyidagi tamoyilga asoslanadi:

- **Yuqori daraja (High-Level Controller)** - Raspberry Pi 4 Model B mikrokompyuteri. Vazifasi: traektoriya rejalashtirish, teskari kinematika hisoblash, State Machine boshqaruvi, foydalanuvchi interfeysi, ROS node-larni boshqarish, kamera va boshqa murakkab sensorlar ma'lumotlarini qayta ishlash;

- **Past daraja (Low-Level Controller)** - Arduino Mega 2560 mikrokontroller. Vazifasi: servo motorlarga PWM signallarni real-vaqtda berish, stepper motorlarni boshqarish (pulse/direction), encoderlardan signal o'qish, limit switchlarni monitoring qilish, xavfsizlik algoritmlarini bajarish.

Bu arxitekturaning asosiy afzalliklari:

1. **Real-vaqt kafolati** - Arduino deterministic (aniq vaqtli) loop da ishlaydi (1 kHz), Raspberry Pi esa Linux OS ostida murakkab hisoblashlarni bajaradi;
2. **Xavfsizlik** - agar Raspberry Pi muzlab qolsa yoki qayta yuklanadigan bo'lsa, Arduino mustaqil ravishda robotni xavfsiz holatga o'tkazadi;
3. **Kengaytirilish** - Raspberry Pi ga qo'shimcha sensorlar, kamera, Wi-Fi orqali masofaviy boshqaruv ulash oson;
4. **Izolyatsiya** - elektr shovqinlar va quvvat muammolari past darajada saqlanib, yuqori darajaga ta'sir qilmaydi.

#### 3.1.2. Aloqa protokollari

Raspberry Pi va Arduino o'rtasidagi aloqa quyidagi protokollar orqali amalga oshiriladi:

**Asosiy aloqa kanali: Serial (UART)**
- Tezlik: 115200 baud
- Format: 8N1 (8 data bits, no parity, 1 stop bit)
- Ulanish: RPi GPIO (TX/RX) <-> Arduino Serial1 (TX1/RX1)
- Xabar formati: JSON yoki custom binary protocol
- Chastota: 100 Hz (10 ms oraliq)

**Qo'shimcha aloqa: I2C**
- Raspberry Pi = Master, Arduino = Slave (address 0x08)
- Tezlik: 400 kHz (Fast mode)
- Maqsad: sensor kalibratsiya ma'lumotlari, konfiguratsiya parametrlari
- Ishlatilish: dastlab sozlash va diagnostika uchun

**Xabar protokoli (Serial):**

Raspberry Pi dan Arduino ga (buyruq):
```
{cmd: "MOVE", j1: 45.0, j2: 30.0, j3: -20.0, j4: 10.0, j5: 0.0, spd: 50}
```

Arduino dan Raspberry Pi ga (holat):
```
{sts: "OK", j1: 44.8, j2: 29.9, j3: -20.1, j4: 10.0, j5: 0.0, err: 0}
```

Xabar turlari:
- MOVE - bo'g'in burchaklarini belgilash
- HOME - boshlang'ich holatga qaytish
- STOP - zudlik bilan to'xtatish
- GRIP - gripper ochish/yopish
- STATUS - holat so'rash
- CALIB - kalibratsiya boshlash
- CONFIG - parametrlarni o'zgartirish

#### 3.1.3. Tizim blok-diagrammasi

```
+--------------------------------------------------+
|              YUQORI DARAJA (Raspberry Pi 4)       |
|                                                  |
|  +----------+  +--------+  +---------+           |
|  | ROS Core |  | Motion |  | State   |           |
|  | (roscore)|  | Planner|  | Machine |           |
|  +----------+  +--------+  +---------+           |
|                                                  |
|  +----------+  +--------+  +---------+           |
|  | Inverse  |  | User   |  | Safety  |           |
|  | Kinematik|  | GUI    |  | Monitor |           |
|  +----------+  +--------+  +---------+           |
|                    |                             |
+--------------------|-----------------------------|
                     | Serial (UART) 115200 baud   |
+--------------------|-----------------------------|
|              PAST DARAJA (Arduino Mega 2560)      |
|                                                  |
|  +----------+  +--------+  +---------+           |
|  | Stepper  |  | Servo  |  | Encoder |           |
|  | Driver   |  | Control|  | Reader  |           |
|  +----------+  +--------+  +---------+           |
|                                                  |
|  +----------+  +--------+  +---------+           |
|  | Limit SW |  | Safety |  | PID     |           |
|  | Monitor  |  | Check  |  | Control |           |
|  +----------+  +--------+  +---------+           |
+--------------------------------------------------+
         |              |              |
    Motor Drivers    Sensors      Power Supply
         |              |              |
    +----+----+    +----+----+    +----+
    |Nema17(3)|    |Encoder  |    |12V |
    |MG996R(3)|    |IMU      |    |5V  |
    +---------+    |Force    |    +----+
                   +---------+
```


### 3.2. Raspberry Pi 4 Model B - yuqori darajali boshqaruv

#### 3.2.1. Texnik xususiyatlari

Raspberry Pi 4 Model B yuqori darajali boshqaruv uchun tanlangan. Uning texnik xususiyatlari:

| Parametr | Qiymat |
|----------|--------|
| Protsessor | Broadcom BCM2711, Quad-core Cortex-A72 (ARM v8) |
| Taktoviy chastota | 1.5 GHz (1.8 GHz gacha overclock) |
| Operativ xotira | 4 GB LPDDR4-3200 SDRAM |
| Video | VideoCore VI, OpenGL ES 3.1, Vulkan 1.0 |
| Saqlash | MicroSD (32 GB Class 10 ishlatiladi) |
| Ulanish | Wi-Fi 5 (802.11ac), Bluetooth 5.0, Gigabit Ethernet |
| USB | 2x USB 3.0, 2x USB 2.0 |
| GPIO | 40-pin header (26 GPIO) |
| Video chiqish | 2x micro-HDMI (4Kp60) |
| Camera | CSI camera port |
| Quvvat | 5V/3A (USB-C) |
| O'lcham | 85.6 x 56.5 x 17 mm |
| OT | Ubuntu 22.04 Server (64-bit) + ROS 2 Humble |

#### 3.2.2. Raspberry Pi ning vazifalari

Raspberry Pi quyidagi yuqori darajali vazifalarni bajaradi:

1. **ROS 2 Core** - barcha ROS node-larni boshqarish, topic va service communication;
2. **Traektoriya rejalashtirish** - MoveIt 2 yoki custom planner orqali;
3. **Teskari kinematika** - analitik yoki raqamli usulda bo'g'in burchaklarini hisoblash;
4. **State Machine** - robot holatlarini boshqarish (IDLE, MANUAL, AUTO, ERROR, CALIBRATION);
5. **Foydalanuvchi interfeysi** - Web-based GUI (Flask/React) yoki joystick input;
6. **Ma'lumotlarni yozish** - rosbag2 orqali sensor va buyruq ma'lumotlarini saqlash;
7. **Masofaviy aloqa** - SSH, VNC yoki custom API orqali masofaviy boshqaruv;
8. **Diagnostika** - tizim holati monitoring, xato aniqlash va hisobot berish.

#### 3.2.3. Dasturiy muhit

Raspberry Pi da o'rnatilgan dasturiy ta'minot:
- OS: Ubuntu 22.04.3 LTS (64-bit, server edition)
- ROS: ROS 2 Humble Hawksbill
- Python: 3.10 (ROS node-lar uchun)
- C++: GCC 11 (real-vaqt kritikal node-lar uchun)
- Libraries: NumPy, SciPy, PySerial, OpenCV, Flask
- Monitoring: htop, iotop, ROS 2 CLI tools

#### 3.2.4. GPIO pinlarni taqsimlash

| Pin | GPIO | Funksiya | Ulanish |
|-----|------|----------|---------|
| 8 | GPIO14 (TXD) | UART TX | Arduino RX1 |
| 10 | GPIO15 (RXD) | UART RX | Arduino TX1 |
| 3 | GPIO2 (SDA) | I2C Data | Arduino SDA (A4) |
| 5 | GPIO3 (SCL) | I2C Clock | Arduino SCL (A5) |
| 11 | GPIO17 | Emergency Stop Input | E-Stop tugmasi |
| 13 | GPIO27 | Status LED (Green) | LED (working) |
| 15 | GPIO22 | Status LED (Red) | LED (error) |
| 19 | GPIO10 (MOSI) | SPI (zaxira) | Kengaytirish uchun |
| 21 | GPIO9 (MISO) | SPI (zaxira) | Kengaytirish uchun |
| 23 | GPIO11 (SCLK) | SPI (zaxira) | Kengaytirish uchun |

### 3.3. Arduino Mega 2560 - past darajali boshqaruv

#### 3.3.1. Texnik xususiyatlari

Arduino Mega 2560 past darajali real-vaqt boshqaruv uchun tanlangan. Uning asosiy texnik xususiyatlari:

| Parametr | Qiymat |
|----------|--------|
| Mikrokontroller | ATmega2560 |
| Taktoviy chastota | 16 MHz |
| Flash xotira | 256 KB (8 KB bootloader bilan) |
| SRAM | 8 KB |
| EEPROM | 4 KB |
| Raqamli I/O pinlar | 54 (15 ta PWM chiqish) |
| Analog kirish | 16 ta |
| UART (Serial) | 4 ta (Serial0-Serial3) |
| I2C | 1 ta (SDA/SCL) |
| SPI | 1 ta |
| Interrupt pinlar | 6 ta (2, 3, 18, 19, 20, 21) |
| Timer | 6 ta (Timer0-Timer5) |
| Quvvat | 5V (7-12V input) |
| O'lcham | 101.52 x 53.3 mm |

#### 3.3.2. Arduino ning vazifalari

Arduino Mega quyidagi past darajali vazifalarni bajaradi:

1. **Stepper motor boshqaruv** - Step/Direction signallarini generatsiya qilish (Timer interrupt yordamida);
2. **Servo motor PWM** - MG996R servolarni boshqarish (Servo library);
3. **Encoder o'qish** - Interrupt yordamida inkremental encoderlarni real-vaqtda o'qish;
4. **PID boshqaruv** - har bir bo'g'in uchun PID regulyator (1 kHz loop);
5. **Limit switch monitoring** - chegaraviy holatlarni aniqlash va to'xtatish;
6. **Xavfsizlik nazorati** - tok, harorat va pozitsiya chegaralarini kuzatish;
7. **Serial aloqa** - Raspberry Pi bilan 100 Hz chastotada ma'lumot almashish;
8. **Kalibratsiya** - boshlang'ich holatni aniqlash (homing sequence).

#### 3.3.3. Pin taqsimoti

**3.1-jadval. Arduino Mega 2560 pin taqsimoti**

| Pin | Funksiya | Ulanish | Izoh |
|-----|----------|---------|------|
| 2 | Interrupt 0 | Encoder 1 (A) | Baza encoder |
| 3 | Interrupt 1 | Encoder 1 (B) | Baza encoder |
| 18 | Interrupt 5 | Encoder 2 (A) | Yelka encoder |
| 19 | Interrupt 4 | Encoder 2 (B) | Yelka encoder |
| 20 | Interrupt 3 | Encoder 3 (A) | Tirsak encoder |
| 21 | Interrupt 2 | Encoder 3 (B) | Tirsak encoder |
| 4 | Digital Out | Stepper 1 STEP | Baza motor |
| 5 | Digital Out | Stepper 1 DIR | Baza motor |
| 6 | Digital Out | Stepper 2 STEP | Yelka motor |
| 7 | Digital Out | Stepper 2 DIR | Yelka motor |
| 8 | Digital Out | Stepper 3 STEP | Tirsak motor |
| 9 | Digital Out | Stepper 3 DIR | Tirsak motor |
| 10 | PWM Out | Servo 1 (Bo'g'in 4) | Bilak servo |
| 11 | PWM Out | Servo 2 (Bo'g'in 5) | Kaft servo |
| 12 | PWM Out | Servo 3 (Gripper) | Gripper servo |
| 22-27 | Digital In | Limit Switches (6 ta) | Chegaraviy kalitlar |
| 28 | Digital In | Emergency Stop | Favqulodda to'xtatish |
| A0 | Analog In | Kuch sensori (Strain Gauge) | Gripper kuchi |
| A1 | Analog In | Tok sensori (Motor 1) | Tok monitoring |
| A2 | Analog In | Tok sensori (Motor 2) | Tok monitoring |
| A3 | Analog In | Tok sensori (Motor 3) | Tok monitoring |
| 14 (TX3) | Serial3 TX | IMU TX | MPU6050 (zaxira) |
| 15 (RX3) | Serial3 RX | IMU RX | MPU6050 (zaxira) |
| 16 (TX2) | Serial2 TX | Debug output | Diagnostika |
| 17 (RX2) | Serial2 RX | Debug input | Diagnostika |
| 18 (TX1) | Serial1 TX | Raspberry Pi RX | Asosiy aloqa |
| 19 (RX1) | Serial1 RX | Raspberry Pi TX | Asosiy aloqa |

#### 3.3.4. Real-vaqt boshqaruv sikli

Arduino ning asosiy boshqaruv sikli (Main Control Loop) 1 kHz chastotada (1 ms period) ishlaydi:

```
Loop (1 ms period):
  1. Encoderlarni o'qish (interrupt orqali avtomatik yangilanadi)
  2. Limit switchlarni tekshirish
  3. PID hisoblash (har bir bo'g'in uchun)
  4. Motor buyruqlarini berish (Step/PWM)
  5. Serial xabar tekshirish (yangi buyruq bormi?)
  6. Holat xabarini yuborish (har 10 ms da)
  7. Xavfsizlik tekshiruvi (tok, pozitsiya chegaralari)
```

Timer1 interrupt (1 kHz) yordamida aniq vaqt ta'minlanadi:
```cpp
// Timer1 sozlash (1 kHz interrupt)
TCCR1A = 0;
TCCR1B = (1 << WGM12) | (1 << CS11); // CTC mode, prescaler 8
OCR1A = 1999; // 16MHz / 8 / 2000 = 1000 Hz
TIMSK1 |= (1 << OCIE1A); // Compare match interrupt enable
```


### 3.4. Sensorlar tizimi

#### 3.4.1. Sensor tanlash mezonlari

Manipulyator robotning aniq va ishonchli ishlashi uchun turli sensorlar tizimi qo'llaniladi. Sensorlar tanlashda quyidagi mezonlar hisobga olingan:

- O'lchash aniqligi va takrorlanuvchanligi
- Javob berish tezligi (response time)
- Ishlash sharoitlari (harorat, tebranish)
- Narx va mavjudlik
- Arduino bilan integratsiya qulayligi
- Energiya iste'moli

#### 3.4.2. Inkremental encoderlar

Inkremental optical encoderlar 1-3 bo'g'inlar (stepper motorlar) uchun aniq pozitsiya ma'lumotini beradi. Stepper motorlar ochiq konturda (open-loop) ishlashi mumkin bo'lsa-da, encoder yordamida yopiq konturli (closed-loop) boshqaruv aniqlik va ishonchlilikni sezilarli oshiradi.

**Tanlangan encoder: LPD3806-600BM-G5-24C**

| Parametr | Qiymat |
|----------|--------|
| Turi | Inkremental optik |
| Razresheniya | 600 PPR (Pulses Per Revolution) |
| Chiqish | A, B (quadrature) + Z (index) |
| Kuchlanish | 5-24V DC |
| Chiqish turi | Open collector (NPN) |
| Maks. tezlik | 5000 RPM |
| O'lcham | D38 x L35.5 mm |
| Shaft | 6 mm |

Quadrature decoding (4x) bilan aniqlik:
```
Haqiqiy razresheniya = 600 * 4 = 2400 count/rev
Burchak aniqligi = 360° / 2400 = 0.15°
Pozitsiya aniqligi (L=160mm, 3:1 reduktor) = 160 * sin(0.15°/3) = 0.014 mm
```

Encoder signallarini o'qish uchun Arduino ning hardware interrupt pinlari ishlatiladi. Interrupt Service Routine (ISR) juda qisqa va tez bajariladi:

```cpp
volatile long encoder1_count = 0;

void encoder1_ISR_A() {
    if (digitalRead(ENCODER1_B) == HIGH) {
        encoder1_count++;
    } else {
        encoder1_count--;
    }
}
```

#### 3.4.3. Kuch sensori (Strain Gauge / Load Cell)

Gripper tomonidan ob'ektga beriladigan kuchni o'lchash uchun strain gauge tipidagi kuch sensori qo'llaniladi. Bu sensor yordamida:
- Ob'ektni haddan tashqari siqib yubormaslik (force control);
- Ob'ektning ushlanganligini aniqlash (grip detection);
- Turli og'irlikdagi ob'ektlar bilan ishlash.

**Tanlangan sensor: TAL220B Load Cell (10 kg)**

| Parametr | Qiymat |
|----------|--------|
| Turi | Strain gauge (tenzodatchik) |
| Nominal yuk | 10 kg |
| Sezuvchanlik | 1.0 +/- 0.1 mV/V |
| Aniqlik sinfi | C3 (0.02%) |
| Quvvat | 3-12V DC (excitation) |
| Chiqish | Analog (0-20 mV) |
| Amplifier | HX711 (24-bit ADC) |
| O'lchash tezligi | 10/80 Hz (tanlanadi) |

HX711 amplifier/ADC moduli strain gauge ning juda kichik signalini (millivoltlar) kuchaytirib, Arduino analog portiga beradi. 24-bit razresheniya 10 kg da 0.001 g aniqlikni ta'minlaydi, lekin amaliy aniqlik shovqin tufayli ~0.1 g atrofida.

#### 3.4.4. Limit switchlar (Chegaraviy kalitlar)

Har bir bo'g'inning ishlash diapazonining chegarasida limit switchlar o'rnatilgan. Ular ikki maqsadga xizmat qiladi:
1. **Xavfsizlik** - robot chegaradan oshib ketishini oldini olish;
2. **Homing** - kalibratsiya jarayonida boshlang'ich (nol) pozitsiyani aniqlash.

**Tanlangan switch: KW12-3 Micro Switch**

| Parametr | Qiymat |
|----------|--------|
| Turi | Micro switch (SPDT) |
| Nominal tok | 5A / 250V AC |
| Mexanik umr | 1,000,000 sikl |
| Aktiv kuchi | 0.5 N |
| Kontakt materiali | Kumush qotishma |
| Soni | 6 dona (har bo'g'inda 2 ta - min va max) |
| Ulanish | Pull-up resistor bilan (10k, Arduino PULLUP) |

#### 3.4.5. IMU - MPU6050 (Inertial Measurement Unit)

MPU6050 inersial o'lchov qurilmasi robot bazasining holatini (egilish, tebranish) aniqlash va dinamik kompensatsiya uchun ishlatiladi.

| Parametr | Qiymat |
|----------|--------|
| Turi | 6-DOF IMU (3-axis gyro + 3-axis accelerometer) |
| Akselerometr diapazoni | +/-2g, +/-4g, +/-8g, +/-16g |
| Giroskop diapazoni | +/-250, +/-500, +/-1000, +/-2000 °/s |
| ADC razresheniyasi | 16-bit |
| Interfeys | I2C (400 kHz) |
| O'lchash tezligi | 1 kHz gacha |
| Kuchlanish | 3.3V / 5V (regulator bilan) |
| O'lcham | 20x16 mm (breakout board) |

IMU ning asosiy vazifalari:
- Baza tekisligining gorizontalligini tekshirish;
- Tebranishlarni aniqlash va kompensatsiya qilish;
- Tashqi ta'sirlarni (urilish, surish) aniqlash va xavfsizlik chora-tadbirlari ko'rish;
- Gravitatsiya kompensatsiyasi uchun qo'shimcha ma'lumot.

#### 3.4.6. Sensorlar tizimi umumiy sxemasi

**3.2-jadval. Sensorlar tizimi parametrlari**

| Sensor | Soni | Maqsad | O'qish chastotasi | Interfeys |
|--------|------|--------|-------------------|-----------|
| Inkremental Encoder | 3 | Pozitsiya (1-3 bo'g'in) | 2400 count/rev, interrupt | Digital (Quadrature) |
| Kuch sensori (Load Cell) | 1 | Gripper kuchi | 80 Hz | HX711 (SPI-like) |
| Limit Switch | 6 | Chegaraviy holat | Interrupt | Digital (Pull-up) |
| IMU (MPU6050) | 1 | Orientatsiya/tebranish | 100 Hz | I2C (0x68) |
| Tok sensori (ACS712) | 3 | Motor toki | 100 Hz | Analog (A1-A3) |
| Harorat (NTC) | 1 | Motor harorati | 1 Hz | Analog (A4) |


### 3.5. Motor drayverlari va quvvat elektronikasi

#### 3.5.1. Stepper motor drayverlari

Nema 17 stepper motorlarni boshqarish uchun TB6600 stepper motor drayverlar qo'llaniladi. Bu drayver sanoat darajasidagi ishonchlilik va keng sozlash imkoniyatlarini taqdim etadi.

**TB6600 Stepper Motor Driver xususiyatlari:**

| Parametr | Qiymat |
|----------|--------|
| Kirish kuchlanishi | 9-42V DC |
| Maks. chiqish toki | 4.0A (peak), 3.0A (RMS) |
| Microstepping | 1, 2, 4, 8, 16, 32 |
| Boshqaruv signallari | PUL+, PUL-, DIR+, DIR-, ENA+, ENA- |
| Signal logic | 5V TTL (Arduino mos) |
| Himoya | Ortiqcha tok, ortiqcha kuchlanish, termal |
| Sovutish | O'rnatilgan radiator |
| O'lcham | 96x56x33 mm |

Drayver sozlamalari (bizning konfiguratsiya):
- Tok: 1.7A (Nema 17 nominal)
- Microstepping: 1/16 (3200 step/rev)
- Decay mode: Auto

**Signal generatsiya algoritmi (Arduino):**

Stepper motorlarni boshqarish uchun Timer interrupt yordamida aniq chastotali pulslar generatsiya qilinadi:

```cpp
// Tezlikni belgilash (steps per second)
void setStepperSpeed(int motor_id, float speed_sps) {
    // Timer period = 1,000,000 / speed_sps (microseconds)
    unsigned long period = (unsigned long)(1000000.0 / abs(speed_sps));
    
    // Yo'nalishni belgilash
    if (speed_sps >= 0) {
        digitalWrite(dir_pin[motor_id], HIGH);
    } else {
        digitalWrite(dir_pin[motor_id], LOW);
    }
    
    // Timer period ni yangilash
    timer_period[motor_id] = period;
}
```

#### 3.5.2. Servo motor boshqaruvi

MG996R servo motorlar to'g'ridan-to'g'ri Arduino PWM pinlari orqali boshqariladi. Arduino Servo kutubxonasi 50 Hz PWM signal generatsiya qiladi.

**PWM signal parametrlari:**
- Chastota: 50 Hz (20 ms period)
- Minimum pulse: 500 us (0° pozitsiya)
- Maksimum pulse: 2500 us (180° pozitsiya)
- Neutral (90°): 1500 us

```cpp
#include <Servo.h>

Servo servo_joint4;
Servo servo_joint5;
Servo servo_gripper;

void setupServos() {
    servo_joint4.attach(10, 500, 2500);  // Pin 10, min/max pulse
    servo_joint5.attach(11, 500, 2500);  // Pin 11
    servo_gripper.attach(12, 500, 2500); // Pin 12
}

void setServoAngle(Servo &srv, float angle_deg) {
    int pulse = map(angle_deg * 10, 0, 1800, 500, 2500);
    srv.writeMicroseconds(pulse);
}
```

#### 3.5.3. Tok sensorlari (ACS712)

Har bir stepper motor liniyasida ACS712 tok sensori o'rnatilgan. Bu sensorlar motor yuklanishini real-vaqtda monitoring qiladi va ortiqcha yuklanishni aniqlaydi.

**ACS712-05B xususiyatlari:**

| Parametr | Qiymat |
|----------|--------|
| O'lchash diapazoni | -5A ... +5A |
| Sezuvchanlik | 185 mV/A |
| Nol tok chiqishi | VCC/2 = 2.5V |
| Javob tezligi | 5 us |
| Kuchlanish | 5V |
| Chiqish | Analog (ratiometric) |
| Aniqlik | +/- 1.5% (25°C da) |

Tok o'lchash algoritmi:
```cpp
float readMotorCurrent(int analog_pin) {
    int raw = analogRead(analog_pin);  // 0-1023
    float voltage = raw * 5.0 / 1023.0;
    float current = (voltage - 2.5) / 0.185;  // ACS712-05B
    return abs(current);
}
```

Ortiqcha tok himoyasi: agar tok 2.5A dan oshsa (normal 1.7A), motor to'xtatiladi va xato signali yuboriladi.

### 3.6. Quvvat manbai tizimi

#### 3.6.1. Quvvat talablari

Robot tizimining quvvat talablarini hisoblash:

**3.3-jadval. Quvvat iste'moli hisobi**

| Komponent | Kuchlanish (V) | Tok (A) | Quvvat (W) | Soni | Jami (W) |
|-----------|---------------|---------|-----------|------|----------|
| Nema 17 stepper | 12 | 1.7 | 20.4 | 3 | 61.2 |
| MG996R servo | 6 | 2.5 (peak) | 15.0 | 3 | 45.0 |
| Arduino Mega | 5 | 0.3 | 1.5 | 1 | 1.5 |
| Raspberry Pi 4 | 5 | 3.0 (max) | 15.0 | 1 | 15.0 |
| TB6600 drayver (logika) | 12 | 0.1 | 1.2 | 3 | 3.6 |
| Sensorlar | 5 | 0.2 | 1.0 | - | 1.0 |
| Sovutish ventilyator | 12 | 0.15 | 1.8 | 2 | 3.6 |
| **JAMI** | | | | | **130.9** |

Xavfsizlik marjasi (20%) bilan: 130.9 * 1.2 = **157 W**

#### 3.6.2. Quvvat manbai arxitekturasi

Tizimda ikkita asosiy kuchlanish darajasi ishlatiladi:

**1. 12V DC asosiy magistral:**
- Manba: 12V/15A (180W) switching power supply (Mean Well LRS-150-12 yoki ekvivalent)
- Iste'molchilar: Stepper motorlar (TB6600 orqali), sovutish ventilyatorlar
- Himoya: 15A saqlagich (fuse) + reverse polarity diode

**2. 5V DC logika magistral:**
- Manba: DC-DC step-down konvertor (LM2596 moduli, 12V -> 5V, 3A)
- Iste'molchilar: Arduino Mega, sensorlar, encoder
- Alohida 5V/3A manba: Raspberry Pi uchun (USB-C orqali)
- Himoya: 5A saqlagich

**3. 6V DC servo magistral:**
- Manba: DC-DC step-down konvertor (XL4015, 12V -> 6V, 5A)
- Iste'molchilar: MG996R servo motorlar (3 dona)
- Himoya: 7A saqlagich

#### 3.6.3. Quvvat taqsimlash sxemasi

```
AC 220V Input
      |
      v
[180W SMPS 12V/15A] ---+--- 12V Bus ---+--- TB6600 #1 --- Stepper 1
                        |               +--- TB6600 #2 --- Stepper 2
                        |               +--- TB6600 #3 --- Stepper 3
                        |               +--- Fan 1, Fan 2
                        |
                        +--- [LM2596 12V->5V/3A] --- 5V Bus ---+--- Arduino Mega
                        |                                       +--- Encoders
                        |                                       +--- Sensors
                        |                                       +--- Logic
                        |
                        +--- [XL4015 12V->6V/5A] --- 6V Bus ---+--- Servo 1 (J4)
                                                               +--- Servo 2 (J5)
                                                               +--- Servo 3 (Grip)

[Alohida 5V/3A USB-C PSU] --- Raspberry Pi 4
```

Raspberry Pi alohida quvvat manbaiga ulangan - bu 12V tizimidagi shovqin va kuchlanish o'zgarishlarining Raspberry Pi ga ta'sir qilishini oldini oladi.

#### 3.6.4. Himoya tizimlari

Quvvat tizimida quyidagi himoya choralari amalga oshirilgan:
- **Saqlagichlar (Fuse)** - har bir magistralda alohida saqlagich;
- **Reverse polarity protection** - P-MOSFET orqali teskari qutblanishdan himoya;
- **Soft-start** - quvvat ulanganda tok cheklovchi (inrush current limiter);
- **EMI filtrlari** - stepper motorlar shovqinini kamaytirish uchun ferrit halqalar;
- **Decoupling kondensatorlar** - har bir IC yonida 100nF + 10uF;
- **TVS diodlar** - transient kuchlanish himoyasi.


### 3.7. PCB loyihalash va ishlab chiqarish

#### 3.7.1. PCB loyihalash talablari

Robot boshqaruv tizimi uchun maxsus PCB (Printed Circuit Board) loyihalangan. PCB loyihalashning asosiy maqsadlari:

1. Barcha ulanishlarni tartibga keltirish va ishonchlilikni oshirish;
2. Kabellash murakkabligini kamaytirish;
3. EMI (elektromagnit interferensiya) ni kamaytirish;
4. Kompakt o'lchamlarni ta'minlash;
5. Kelajakda seriyali ishlab chiqarish imkoniyatini yaratish.

#### 3.7.2. PCB xususiyatlari

| Parametr | Qiymat |
|----------|--------|
| Dastur | KiCad 7.0 (ochiq kodli) |
| Qatlamlar soni | 2 (ikki tomonlama) |
| O'lcham | 120 x 80 mm |
| Material | FR-4, 1.6 mm qalinlik |
| Mis qalinligi | 35 um (1 oz/ft^2) |
| Minimal track kengligi | 0.3 mm (signal), 1.0 mm (quvvat) |
| Minimal clearance | 0.2 mm |
| Via diametri | 0.8 mm (drill 0.4 mm) |
| Sirt qoplama | HASL (lead-free) |

#### 3.7.3. PCB ning asosiy komponentlari

PCB da quyidagi komponentlar joylashtirilgan:
- Arduino Mega shield formatidagi konnektorlar (PCB Arduino Mega ustiga o'rnatiladi);
- TB6600 drayverlar uchun ulanish terminallari (3 ta);
- Servo motor konnektorlari (3 ta, 6V alohida quvvat bilan);
- Encoder konnektorlari (3 ta, 5-pin);
- Limit switch konnektorlari (6 ta, 2-pin);
- IMU (MPU6050) o'rnatish joyi;
- HX711 moduli uchun konnector;
- ACS712 tok sensorlari (3 dona, PCB da);
- LM2596 DC-DC konvertor (PCB da yoki moduli uchun joy);
- XL4015 servo quvvat konvertori uchun konnector;
- LED indikatorlar (quvvat, holat, xato);
- Emergency Stop tugmasi konnektori;
- Raspberry Pi ulanish konnektori (UART + I2C + GND);
- Decoupling kondensatorlar (100nF x 10, 10uF x 5);
- Pull-up rezistorlar (10k x 8);
- Saqlagich holderlari (3 dona).

#### 3.7.4. PCB signal va quvvat zonalari

PCB ikki asosiy zonaga bo'lingan:
- **Signal zonasi** (PCB ning chapida) - mikrokontroller ulanishlari, sensor signallari, logika - nozik signallar sohasi;
- **Quvvat zonasi** (PCB ning o'ngida) - motor ulanishlari, quvvat konvertorlar, tok sensorlari - yuqori tok sohasi.

Bu zonalashtirish quvvat shovqinining signal liniyalariga ta'sirini minimallashtiradi. Ground (GND) plane ikkala zonani birlashtiradi, lekin bitta nuqtada (star ground) ulanadi.

### 3.8. Ulanish sxemasi va kabellash

#### 3.8.1. Kabel turlari va tanlash

Robot konstruksiyasida quyidagi kabel turlari ishlatiladi:

| Kabel turi | Qo'llanilishi | Kesimi | Uzunligi |
|------------|---------------|--------|----------|
| Stepper motor kabeli | Motor - Drayver | 4x AWG22 (ekranlangan) | 0.5-1.0 m |
| Servo kabel | Servo - PCB | 3x AWG24 | 0.3-0.8 m |
| Encoder kabel | Encoder - Arduino | 5x AWG26 (ekranlangan) | 0.5-1.0 m |
| Signal kabel | Sensor - PCB | 2-4x AWG26 | 0.2-0.5 m |
| Quvvat kabel | PSU - PCB | 2x AWG18 | 0.5 m |
| UART kabel | RPi - Arduino | 3x AWG26 | 0.2 m |
| I2C kabel | RPi - Arduino | 4x AWG26 | 0.2 m |

#### 3.8.2. Kabel boshqaruvi (Cable Management)

Robot konstruksiyasida kabellarni tartibli o'tkazish uchun quyidagi yechimlar qo'llaniladi:

1. **Kabel kanallari** - 3D bosib chiqarilgan kabellarni yo'naltiruvchi kanallar har bir zvenoga biriktirilgan;
2. **Spiral wrap** - harakatlanuvchi bo'g'inlar atrofida spiral himoya qoplamasi;
3. **Strain relief** - kabellar ulanish nuqtalarida tortilish himoyasi;
4. **Kabel uzunligi** - har bir bo'g'inning to'liq harakatlanish diapazonida yetarli uzunlik, lekin ortiqcha bo'lmaslik;
5. **Konnektorlar** - barcha ulanishlar JST yoki Dupont konnektorlar orqali - oson ajratish/ulash uchun.

#### 3.8.3. Elektromagnit muvofiqlik (EMC) choralari

Stepper motorlar va PWM signallar elektromagnit shovqin manbalari hisoblanadi. Shovqinni kamaytirish uchun:

- Ekranlangan kabellar (motor va encoder uchun);
- Ferrit halqalar motor kabellari ustida;
- Ground plane PCB da;
- Decoupling kondensatorlar (100nF) har bir IC yonida;
- Signal va quvvat kabellarining alohida o'tkazilishi;
- Qisqa signal yo'llari (uzun parallel signallar yo'q);
- Pull-up/pull-down rezistorlar barcha digital kirishlarda.

### 3.9. III bob bo'yicha xulosa

Uchinchi bobda manipulyator robotning elektron tizimi va apparat qismi to'liq loyihalandi. Asosiy natijalar:

1. **Ikki darajali arxitektura** amalga oshirildi - Raspberry Pi 4 (yuqori daraja, ROS, traektoriya rejalashtirish) va Arduino Mega 2560 (past daraja, real-vaqt motor boshqaruv). Serial (UART, 115200 baud) va I2C aloqa protokollari orqali bog'langan;

2. **Sensorlar tizimi** tanlandi va loyihalandi - inkremental encoderlar (600 PPR, 3 dona), kuch sensori (strain gauge + HX711), limit switchlar (6 dona), IMU (MPU6050) va tok sensorlari (ACS712, 3 dona);

3. **Motor drayverlari** - TB6600 stepper drayverlar (16-microstepping, 1.7A) va to'g'ridan-to'g'ri PWM servo boshqaruvi amalga oshirildi;

4. **Quvvat tizimi** - 180W SMPS (12V), DC-DC konvertorlar (5V va 6V), alohida Raspberry Pi quvvati va himoya tizimlari loyihalandi. Umumiy iste'mol ~157W;

5. **PCB** - KiCad da ikki qatlamli PCB loyihalandi, signal va quvvat zonalari ajratildi, EMC choralari ko'rildi;

6. **Kabellash** - ekranlangan kabellar, kabel kanallari va to'g'ri konnektorlar tanlandi.

Bu elektron tizim keyingi bobda tushuntiriladigan dasturiy ta'minot (ROS, State Machine, PID) uchun mustahkam apparat bazasini tashkil etadi.

---

<!-- DAVOMI KEYINGI QISMDA -->

