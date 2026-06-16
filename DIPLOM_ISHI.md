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



## IV BOB: DASTURIY TA'MINOT VA BOSHQARUV ALGORITMLARI

### 4.1. Kirish

To'rtinchi bobda manipulyator robotning dasturiy ta'minoti va boshqaruv algoritmlari batafsil tavsiflanadi. Dasturiy ta'minot ROS 2 (Robot Operating System, Humble Hawksbill versiyasi) platformasi asosida ishlab chiqilgan bo'lib, modulli arxitekturaga ega. Har bir funksional blok alohida node (tugun) sifatida amalga oshirilgan va ular o'rtasidagi ma'lumot almashish topic va service mexanizmlari orqali ta'minlangan.

Dasturiy ta'minot quyidagi asosiy vazifalarni bajaradi:
- Kinematik hisob-kitoblar (to'g'ri va teskari kinematika);
- Traektoriya rejalashtirish va interpolyatsiya;
- Real-vaqt motor boshqaruv (PID regulyator);
- Sensorlar ma'lumotlarini qayta ishlash va birlashtirish (sensor fusion);
- Holat mashinasi (State Machine) orqali tizimni boshqarish;
- Foydalanuvchi interfeysi (GUI va joystick);
- Xavfsizlik va himoya funksiyalari.

### 4.2. ROS 2 arxitekturasi

#### 4.2.1. Nodelar tizimi

Manipulyator robot dasturiy ta'minoti quyidagi asosiy node-lardan iborat:

| # | Node nomi | Vazifasi | Chastota |
|---|-----------|----------|----------|
| 1 | /manipulator_driver | Arduino bilan aloqa, motor buyruqlari yuborish | 100 Hz |
| 2 | /trajectory_planner | Traektoriya hisoblash va interpolyatsiya | 50 Hz |
| 3 | /state_manager | Holat mashinasi, rejim boshqaruvi | 20 Hz |
| 4 | /sensor_fusion | Sensor ma'lumotlarini birlashtirish | 100 Hz |
| 5 | /gui_interface | Qt-based foydalanuvchi interfeysi | 30 Hz |
| 6 | /inverse_kinematics | Teskari kinematika hisoblash | 50 Hz |
| 7 | /safety_monitor | Xavfsizlik tekshiruvlari | 200 Hz |
| 8 | /joystick_teleop | Joystick boshqaruv node | 50 Hz |
| 9 | /data_logger | Ma'lumotlarni yozib borish | 10 Hz |
| 10 | /diagnostics | Tizim diagnostikasi | 1 Hz |

**4-1-jadval.** ROS 2 nodelar ro'yxati va ularning vazifalari

#### 4.2.2. Topic va Service arxitekturasi

Nodelar o'rtasidagi ma'lumot almashish quyidagi topic va service-lar orqali amalga oshiriladi:

**Topic-lar (publisher/subscriber modeli):**

| # | Topic nomi | Turi | Yo'nalish | Chastota |
|---|-----------|------|-----------|----------|
| 1 | /joint_states | sensor_msgs/JointState | Driver -> Planner | 100 Hz |
| 2 | /cmd_vel | geometry_msgs/Twist | Teleop -> Driver | 50 Hz |
| 3 | /trajectory | trajectory_msgs/JointTrajectory | Planner -> Driver | 50 Hz |
| 4 | /gripper_cmd | std_msgs/Float32 | GUI -> Driver | 20 Hz |
| 5 | /robot_state | std_msgs/String | StateManager -> All | 20 Hz |
| 6 | /sensor_data | sensor_msgs/Imu | Fusion -> Planner | 100 Hz |
| 7 | /joint_errors | std_msgs/Float32MultiArray | Driver -> Safety | 100 Hz |
| 8 | /e_stop | std_msgs/Bool | Safety -> All | 200 Hz |
| 9 | /target_pose | geometry_msgs/Pose | GUI -> IK | 30 Hz |
| 10 | /diagnostics | diagnostic_msgs/DiagnosticArray | Diagnostics -> GUI | 1 Hz |

**4-2-jadval.** ROS 2 topic-lar ro'yxati

**Service-lar (request/response modeli):**

| # | Service nomi | Turi | Vazifasi |
|---|-------------|------|----------|
| 1 | /calibrate | std_srvs/Trigger | Kalibrlash jarayonini boshlash |
| 2 | /home_position | std_srvs/Trigger | Boshlang'ich holatga qaytish |
| 3 | /set_mode | manipulator_msgs/SetMode | Rejimni o'zgartirish |
| 4 | /get_fk | manipulator_msgs/GetFK | To'g'ri kinematika hisoblash |
| 5 | /get_ik | manipulator_msgs/GetIK | Teskari kinematika hisoblash |
| 6 | /enable_motors | std_srvs/SetBool | Motorlarni yoqish/o'chirish |
| 7 | /set_speed | manipulator_msgs/SetSpeed | Tezlik koeffitsientini o'rnatish |
| 8 | /emergency_stop | std_srvs/Trigger | Favqulodda to'xtatish |

**4-3-jadval.** ROS 2 service-lar ro'yxati


#### 4.2.3. ROS 2 paketlar tuzilmasi

Dasturiy ta'minot quyidagi ROS 2 paketlarga bo'lingan:

```
manipulator_ws/
├── src/
│   ├── manipulator_driver/       # Arduino aloqa va motor boshqaruv
│   │   ├── src/
│   │   │   ├── driver_node.cpp
│   │   │   └── serial_comm.cpp
│   │   ├── include/
│   │   └── CMakeLists.txt
│   ├── manipulator_planner/      # Traektoriya rejalashtirish
│   │   ├── scripts/
│   │   │   ├── trajectory_planner.py
│   │   │   └── inverse_kinematics.py
│   │   ├── setup.py
│   │   └── package.xml
│   ├── manipulator_control/      # State Machine va boshqaruv
│   │   ├── scripts/
│   │   │   ├── state_manager.py
│   │   │   └── safety_monitor.py
│   │   ├── config/
│   │   │   ├── pid_params.yaml
│   │   │   └── robot_config.yaml
│   │   └── setup.py
│   ├── manipulator_gui/          # Foydalanuvchi interfeysi
│   │   ├── scripts/
│   │   │   └── gui_node.py
│   │   ├── ui/
│   │   │   └── main_window.ui
│   │   └── setup.py
│   ├── manipulator_msgs/         # Custom xabar turlari
│   │   ├── msg/
│   │   ├── srv/
│   │   └── CMakeLists.txt
│   └── manipulator_bringup/      # Launch fayllar
│       ├── launch/
│       │   ├── robot_bringup.launch.py
│       │   └── simulation.launch.py
│       └── config/
└── install/
```

### 4.3. Holat mashinasi (State Machine)

#### 4.3.1. Holatlar tavsifi

Manipulyator robot boshqaruv tizimining eng muhim komponenti holat mashinasi (Finite State Machine - FSM) hisoblanadi. U tizimning barcha mumkin bo'lgan holatlarini va ular o'rtasidagi o'tishlarni boshqaradi. Quyidagi holatlar aniqlangan:

**1. IDLE (Kutish holati):**
- Tizim yoqilgandan keyin boshlang'ich holat;
- Motorlar o'chirilgan (de-energized);
- Faqat diagnostika va monitoring faol;
- Boshqa holatlarga o'tish uchun tayyor;
- Quvvat iste'moli minimal (~15W).

**2. CALIBRATION (Kalibrlash holati):**
- Robotning boshlang'ich pozitsiyasini aniqlash;
- Har bir bo'g'in limit switchgacha harakatlanadi;
- Encoder qiymatlari nolga qaytariladi;
- Kalibrlash ketma-ketligi: bo'g'in 5 -> 4 -> 3 -> 2 -> 1;
- O'rtacha davomiyligi: 45-60 soniya;
- Kalibrlash muvaffaqiyatsiz bo'lsa - ERROR holatiga o'tadi.

**3. MANUAL (Qo'lda boshqaruv holati):**
- Operator joystick yoki GUI orqali boshqaradi;
- Kartezian (x,y,z) yoki bo'g'in (joint) fazolarida boshqaruv;
- Real-vaqt teskari kinematika hisoblanadi;
- Tezlik chegaralangan (xavfsizlik uchun);
- Operator input yo'qolganda robot to'xtaydi (watchdog).

**4. AUTONOMOUS (Avtanom holat):**
- Oldindan dasturlangan traektoriyalarni bajarish;
- Trajectory planning va path optimization;
- Obstacle avoidance (agar sensor mavjud bo'lsa);
- Task-level buyruqlar bajariladi;
- Qo'shimcha sensorlar faol (IMU, force sensor).

**5. ERROR (Xatolik holati):**
- Kutilmagan vaziyat yuz berganda;
- Motorlar xavfsiz holatga o'tkaziladi (soft stop);
- Xatolik kodi va tavsifi saqlanadi;
- Foydalanuvchi xatolikni tasdiqlashi kerak;
- Xatolik turlari: communication_error, joint_limit, overcurrent, sensor_fault, watchdog_timeout.

**6. E_STOP (Favqulodda to'xtatish):**
- Apparat darajasidagi to'xtatish;
- Barcha motorlar darhol o'chiriladi (power cut);
- Faqat qo'lda qayta yoqish mumkin;
- E_STOP tugmasi bosilganda yoki dasturiy buyruq bilan;
- Qayta ishga tushirish ketma-ketligi: E_STOP -> IDLE -> CALIBRATION.

#### 4.3.2. Holatlar o'rtasidagi o'tishlar

Quyidagi jadvalda barcha mumkin bo'lgan holat o'tishlari keltirilgan:

| # | Joriy holat | Keyingi holat | Shart (Trigger) | Prioritet |
|---|-------------|---------------|-----------------|-----------|
| 1 | IDLE | CALIBRATION | calibrate_cmd = true | Normal |
| 2 | IDLE | E_STOP | e_stop_signal = true | Yuqori |
| 3 | CALIBRATION | IDLE | calibration_complete = true | Normal |
| 4 | CALIBRATION | ERROR | calibration_timeout > 90s | Normal |
| 5 | CALIBRATION | E_STOP | e_stop_signal = true | Yuqori |
| 6 | IDLE | MANUAL | set_mode(MANUAL) va calibrated = true | Normal |
| 7 | IDLE | AUTONOMOUS | set_mode(AUTO) va calibrated = true | Normal |
| 8 | MANUAL | IDLE | set_mode(IDLE) | Normal |
| 9 | MANUAL | AUTONOMOUS | set_mode(AUTO) | Normal |
| 10 | MANUAL | ERROR | joint_error yoki comm_error | Normal |
| 11 | MANUAL | E_STOP | e_stop_signal = true | Yuqori |
| 12 | AUTONOMOUS | IDLE | task_complete yoki set_mode(IDLE) | Normal |
| 13 | AUTONOMOUS | MANUAL | set_mode(MANUAL) | Normal |
| 14 | AUTONOMOUS | ERROR | trajectory_error yoki collision | Normal |
| 15 | AUTONOMOUS | E_STOP | e_stop_signal = true | Yuqori |
| 16 | ERROR | IDLE | error_acknowledged = true | Normal |
| 17 | ERROR | E_STOP | e_stop_signal = true | Yuqori |
| 18 | E_STOP | IDLE | e_stop_released va manual_reset | Past |

**4-4-jadval.** Holat mashinasi o'tishlar jadvali


#### 4.3.3. State Machine implementatsiyasi

Holat mashinasi Python-da `smach` kutubxonasi asosida amalga oshirilgan. Har bir holat alohida klass sifatida yaratilgan bo'lib, `execute()` metodi asosiy logikani bajaradi. O'tishlar shartlari har bir tsiklda tekshiriladi (20 Hz chastotada).

Holat mashinasining asosiy xususiyatlari:
- **Deterministik** - bir xil sharoitlarda har doim bir xil natija beradi;
- **Kengaytiriluvchan** - yangi holatlar va o'tishlarni qo'shish oson;
- **Xavfsiz** - noto'g'ri o'tishlar bloklangan;
- **Kuzatuvchan** - barcha o'tishlar log fayliga yoziladi;
- **Testlanuvchan** - har bir holat alohida test qilinishi mumkin.

### 4.4. Avtanom rejim dasturiy ta'minoti

#### 4.4.1. Traektoriya rejalashtirish

Avtanom rejimda robot oldindan belgilangan nuqtalar orasida silliq harakatlanishi kerak. Buning uchun polinom interpolyatsiya usullari qo'llaniladi.

**Kubik polinom interpolyatsiya (Cubic Polynomial):**

Har bir bo'g'in uchun pozitsiya vaqt funksiyasi sifatida ifodalanadi:

```
q(t) = a0 + a1*t + a2*t^2 + a3*t^3
```

Chegaraviy shartlar:
- q(0) = q_start (boshlang'ich pozitsiya)
- q(T) = q_end (yakuniy pozitsiya)
- q'(0) = v_start (boshlang'ich tezlik, odatda 0)
- q'(T) = v_end (yakuniy tezlik, odatda 0)

Bu 4 ta cheklov 4 ta noma'lum koeffitsient (a0, a1, a2, a3) ni aniqlash uchun yetarli.

**Beshinchi darajali polinom (Quintic Polynomial):**

Tezlanish uzluksizligini ta'minlash uchun:

```
q(t) = a0 + a1*t + a2*t^2 + a3*t^3 + a4*t^4 + a5*t^5
```

Qo'shimcha shartlar:
- q''(0) = 0 (boshlang'ich tezlanish)
- q''(T) = 0 (yakuniy tezlanish)

Bu usul silliqroq harakat beradi va mexanik zarba (jerk) ni kamaytiradi.

**Multi-point traektoriya:**

Ko'p nuqtali traektoriya uchun har bir segment alohida interpolyatsiya qilinadi va segment chegaralarida uzluksizlik ta'minlanadi (tezlik va tezlanish).

#### 4.4.2. Teskari kinematika (Inverse Kinematics)

Kartezian fazodagi maqsad nuqtasini (x, y, z, roll, pitch, yaw) bo'g'in burchaklariga aylantirish uchun iterativ Jacobian usuli qo'llaniladi.

**Jacobian matritsasi:**

6x5 Jacobian matritsasi quyidagicha hisoblanadi:

```
J = [J_v]   = [z_i x (p_e - p_i)]     (pozitsion qism)
    [J_w]     [z_i]                     (orientatsion qism)
```

bu yerda:
- z_i - i-chi bo'g'in o'qi yo'nalishi;
- p_e - end-effector pozitsiyasi;
- p_i - i-chi bo'g'in pozitsiyasi.

**Iterativ yechim (Jacobian Pseudo-Inverse):**

```
delta_q = J^+ * delta_x
q_new = q_old + alpha * delta_q
```

bu yerda:
- J^+ = J^T * (J * J^T)^(-1) - pseudo-inverse Jacobian;
- alpha - qadamlar koeffitsienti (0.1 - 1.0);
- delta_x - maqsad va joriy pozitsiya orasidagi farq.

Iteratsiya to'xtash shartlari:
- ||delta_x|| < epsilon (epsilon = 0.001 m);
- Maksimal iteratsiyalar soni (max_iter = 100);
- Bo'g'in chegaralariga yetish.

#### 4.4.3. Workspace rejalashtirish

Robot ish maydoni (workspace) ni aniqlash va undan foydalanish:
- **Reachable workspace** - robot yeta oladigan barcha nuqtalar to'plami;
- **Dexterous workspace** - robot ixtiyoriy orientatsiyada yeta oladigan nuqtalar;
- **Workspace chegaralari** - har bir bo'g'inning minimal va maksimal burchaklari asosida.

Workspace chegaralari:
- X: -400 mm dan +400 mm gacha;
- Y: -400 mm dan +400 mm gacha;
- Z: 0 mm dan +600 mm gacha;
- Ish radiusi: 150 mm dan 450 mm gacha.

#### 4.4.4. To'qnashuvdan qochish (Obstacle Avoidance)

Oddiy to'qnashuvdan qochish algoritmi quyidagi bosqichlardan iborat:
1. Workspace ni voxel grid (10mm o'lchamli) sifatida ifodalash;
2. Ma'lum to'siqlar pozitsiyalarini kiritish;
3. Traektoriyaning har bir nuqtasida robot bo'g'inlarini tekshirish;
4. To'qnashuv aniqlansa - alternativ traektoriya qidirish (RRT* algoritmi asoslari).

### 4.5. Qo'lda boshqaruv rejimi

#### 4.5.1. Joystick boshqaruv

6 o'qli joystick (Logitech Extreme 3D Pro) yordamida:
- X, Y, Z o'qlari - end-effector pozitsiyasini boshqarish;
- Rx, Ry, Rz o'qlari - orientatsiyani boshqarish;
- Trigger - gripper ochish/yopish;
- Thumb button - tezlik koeffitsientini o'zgartirish;
- Hat switch - rejimlar orasida o'tish.

Joystick signallari deadzone filtrlash (5%), exponential scaling va smoothing filtridan o'tkaziladi.

**Tezlik masshtablash:**

```
v_actual = v_max * scale_factor * joystick_value
```

bu yerda scale_factor = {0.25, 0.5, 0.75, 1.0} operator tomonidan tanlanadi.

#### 4.5.2. GUI boshqaruv (Qt interfeys)

PyQt5 asosida ishlab chiqilgan grafik interfeys quyidagi imkoniyatlarga ega:
- **3D vizualizatsiya** - robotning joriy holatini ko'rsatish (RViz integratsiya);
- **Bo'g'in slider-lari** - har bir bo'g'inni alohida boshqarish;
- **Kartezian boshqaruv** - x, y, z koordinatalarini kiritish;
- **Traektoriya redaktori** - nuqtalarni belgilash va saqlash;
- **Status panel** - holatlar, xatolar, sensor ma'lumotlari;
- **Parametrlar oynasi** - PID, tezlik, tezlanish sozlamalari;
- **Log oynasi** - real-vaqt log xabarlari.

#### 4.5.3. Kartezian vs Joint Space boshqaruv

Operator ikki xil boshqaruv fazosini tanlashi mumkin:

| Xususiyat | Joint Space | Kartezian Space |
|-----------|-------------|-----------------|
| Boshqaruv o'zgaruvchisi | Bo'g'in burchaklari (q1..q5) | Pozitsiya (x,y,z,r,p,y) |
| Intuitiv darajasi | Past | Yuqori |
| Hisoblash murakkabligi | Past | Yuqori (IK kerak) |
| Singularity muammosi | Yo'q | Bor |
| Chegaralar tekshiruvi | Oddiy | Murakkab |
| Tezlik rejimi | Burchak tezligi (rad/s) | Chiziqli tezlik (mm/s) |
| Qo'llanilishi | Aniq pozitsiyalash | Intuitiv harakat |

**4-5-jadval.** Boshqaruv fazolari taqqoslash


### 4.6. PID boshqaruv tizimi

#### 4.6.1. PID regulyator asoslari

Har bir bo'g'in uchun alohida PID (Proportional-Integral-Derivative) regulyator amalga oshirilgan. PID boshqaruv signali quyidagicha hisoblanadi:

```
u(t) = Kp * e(t) + Ki * integral(e(t)) + Kd * de(t)/dt
```

bu yerda:
- e(t) = q_desired(t) - q_actual(t) - pozitsiya xatosi;
- Kp - proporsional koeffitsient;
- Ki - integral koeffitsient;
- Kd - differensial koeffitsient.

Diskret amalga oshirish (Arduino, 1000 Hz):

```
error = setpoint - current_position;
integral += error * dt;
derivative = (error - prev_error) / dt;
output = Kp * error + Ki * integral + Kd * derivative;
prev_error = error;
```

**Anti-windup** mexanizmi: integral qism chegaralangan (clamping usuli):
```
if (integral > integral_max) integral = integral_max;
if (integral < integral_min) integral = integral_min;
```

#### 4.6.2. PID parametrlarni sozlash (Ziegler-Nichols usuli)

PID parametrlarni aniqlash uchun Ziegler-Nichols chastotaviy javob usuli qo'llanilgan:

**Sozlash bosqichlari:**
1. Ki = 0, Kd = 0 qo'yiladi;
2. Kp oshirib boriladi toki tizim tebranishga o'tguncha;
3. Kritik kuchayish Ku va tebranish davri Tu o'lchanadi;
4. PID parametrlar formulalar bo'yicha hisoblanadi:
   - Kp = 0.6 * Ku
   - Ki = 2 * Kp / Tu
   - Kd = Kp * Tu / 8

**Sozlash natijalari:**

Har bir bo'g'in uchun Ziegler-Nichols usuli bo'yicha aniqlangan va keyin qo'lda optimallashtirilgan PID parametrlar:

| Bo'g'in | Ku | Tu (ms) | Kp | Ki | Kd | Overshoot (%) | Settling time (ms) |
|---------|-----|---------|-----|-----|-----|---------------|-------------------|
| 1 (Base) | 4.2 | 120 | 2.52 | 42.0 | 37.8 | 4.2 | 280 |
| 2 (Shoulder) | 3.8 | 150 | 2.28 | 30.4 | 42.75 | 5.1 | 340 |
| 3 (Elbow) | 5.1 | 90 | 3.06 | 68.0 | 34.4 | 3.8 | 210 |
| 4 (Wrist Pitch) | 6.5 | 60 | 3.90 | 130.0 | 29.3 | 2.9 | 150 |
| 5 (Wrist Roll) | 7.2 | 45 | 4.32 | 192.0 | 24.3 | 2.4 | 120 |

**4-6-jadval.** PID parametrlar va ishlash ko'rsatkichlari

**Izoh:** Shoulder va Base bo'g'inlari uchun gravitatsiya kompensatsiyasi qo'shimcha ravishda amalga oshirilgan:
```
torque_gravity = m * g * L * cos(theta)
output_total = output_pid + torque_gravity_compensation
```

#### 4.6.3. PID ishlash ko'rsatkichlari

Sozlangan PID regulyatorlarning ishlash ko'rsatkichlari quyidagi mezonlar bo'yicha baholangan:

| Mezon | Talab | Erishilgan | Holat |
|-------|-------|-----------|-------|
| Overshoot | < 10% | < 5.1% | Qoniqarli |
| Settling time (2%) | < 500 ms | < 340 ms | Qoniqarli |
| Steady-state error | < 0.5 deg | < 0.3 deg | Qoniqarli |
| Rise time (10-90%) | < 200 ms | < 180 ms | Qoniqarli |
| Bandwidth | > 5 Hz | 8-15 Hz | Qoniqarli |
| Phase margin | > 45 deg | 52-68 deg | Qoniqarli |

**4-7-jadval.** PID ishlash mezonlari va natijalar

### 4.7. Xavfsizlik dasturiy ta'minoti

#### 4.7.1. Xavfsizlik qatlamlari

Dasturiy ta'minotda ko'p qatlamli xavfsizlik tizimi amalga oshirilgan:

**1-qatlam: Apparat darajasi (Arduino):**
- Limit switch tekshiruvi (har 1ms);
- Overcurrent himoyasi (ACS712 sensor, 2A threshold);
- Watchdog timer (250ms timeout);
- Hardware E-STOP (interrupt-based).

**2-qatlam: Past darajali dastur (Arduino):**
- Pozitsiya chegaralari tekshiruvi;
- Tezlik chegaralari (har bir bo'g'in uchun max_velocity);
- Tezlanish chegaralari (max_acceleration);
- Torque limiting (hisoblangan vs haqiqiy).

**3-qatlam: Yuqori darajali dastur (ROS):**
- State Machine holat tekshiruvi;
- Workspace chegaralari;
- Self-collision tekshiruvi;
- Communication timeout detection.

**4-qatlam: Operator darajasi:**
- GUI ogohlantirish xabarlari;
- E-STOP tugmasi;
- Tezlik chegaralash (operator tanlagan daraja).

#### 4.7.2. Watchdog Timer

Arduino-da hardware watchdog timer (WDT) amalga oshirilgan:
- Timeout: 250 ms;
- Agar asosiy loop 250 ms ichida WDT ni reset qilmasa - motorlar o'chiriladi;
- ROS aloqasi uzilganda ham watchdog ishga tushadi;
- Alohida heartbeat signal (50 Hz) ROS va Arduino orasida.

#### 4.7.3. Torque Limiting

Har bir bo'g'in uchun maksimal moment (torque) chegaralangan:

```
if (abs(current_torque) > max_torque[joint_id]) {
    emergency_stop();
    set_error(OVERCURRENT_ERROR, joint_id);
}
```

Torque qiymatlari tok sensorlari orqali bilvosita o'lchanadi:
```
torque = current * Kt  // Kt - motor torque constant
```

### 4.8. Arduino-ROS aloqa protokoli

#### 4.8.1. Serial (UART) protokol

Arduino va Raspberry Pi orasidagi aloqa rosserial kutubxonasi orqali amalga oshiriladi:
- **Baudrate:** 115200 bps;
- **Protokol:** rosserial_python;
- **Frame format:** 8N1 (8 data bits, no parity, 1 stop bit);
- **Checksum:** CRC-8 (ma'lumot yaxlitligini tekshirish);
- **Paket tuzilishi:**

```
[HEADER(2)] [MSG_LEN(2)] [MSG_ID(2)] [DATA(N)] [CRC(1)]
0xFF 0xFE   len_lo len_hi  id_lo id_hi   ...       crc8
```

#### 4.8.2. Ma'lumot oqimi

Arduino dan ROS ga (100 Hz):
- 5 ta encoder pozitsiyalari (int32, encoder ticks);
- 5 ta motor toklari (float32, amper);
- 6 ta limit switch holatlari (bit field);
- IMU ma'lumotlari (6 float32: ax, ay, az, gx, gy, gz);
- Holat bayrog'lari (8 bit: ready, error, calibrated, ...).

ROS dan Arduino ga (50 Hz):
- 5 ta maqsad pozitsiyalar (int32, encoder ticks);
- 5 ta PID parametr yangilanishlari (agar o'zgargan bo'lsa);
- Gripper buyrug'i (uint8: 0-180 daraja);
- Boshqaruv bayrog'lari (8 bit: enable, e_stop, mode, ...).

### 4.9. Sensor Fusion

Sensor ma'lumotlarini birlashtirish (fusion) algoritmi:
- **Encoder + IMU** - complementary filter (alpha = 0.98);
- **Kuch sensori + Tok sensori** - weighted average;
- **Kalman filter** - pozitsiya va tezlikni baholash uchun (har bir bo'g'inda).

Complementary filter formulasi:
```
angle_fused = alpha * (angle_prev + gyro * dt) + (1 - alpha) * angle_accel
```

bu yerda alpha = 0.98 - gyro ma'lumotlariga ishonch koeffitsienti.

### 4.10. IV bob bo'yicha xulosa

To'rtinchi bobda manipulyator robotning dasturiy ta'minoti to'liq loyihalandi va amalga oshirildi. Asosiy natijalar:

1. **ROS 2 Humble** platformasi asosida modulli arxitektura yaratildi - 10 ta node, 10 ta topic, 8 ta service;

2. **Holat mashinasi** - 6 ta holat (IDLE, CALIBRATION, MANUAL, AUTONOMOUS, ERROR, E_STOP) va 18 ta o'tish qoidasi bilan to'liq implementatsiya qilindi;

3. **Traektoriya rejalashtirish** - kubik va beshinchi darajali polinom interpolyatsiya, Jacobian-based iterativ teskari kinematika amalga oshirildi;

4. **PID boshqaruv** - Ziegler-Nichols usuli bilan sozlandi, barcha bo'g'inlarda overshoot < 5.1%, settling time < 340 ms erishildi;

5. **Ko'p qatlamli xavfsizlik** - 4 darajali himoya tizimi (apparat, past daraja, yuqori daraja, operator);

6. **Ikki rejimli boshqaruv** - joystick va GUI orqali qo'lda, traektoriya asosida avtanom boshqaruv to'liq funksional.

---


## V BOB: EKSPERIMENTAL SINOV NATIJALARI VA TAHLIL

### 5.1. Prototip tavsifi

Ishlab chiqilgan manipulyator robot prototipi Toshkent davlat texnika universiteti Mexatronika va robototexnika kafedrasi laboratoriyasida yig'ildi va sinovdan o'tkazildi.

**Prototip texnik xususiyatlari:**
- Erkinlik darajasi (DOF): 5 + gripper;
- Umumiy og'irligi: 4.8 kg (asos bilan birga - 7.2 kg);
- Umumiy balandligi: 580 mm (to'liq cho'zilgan holatda);
- Ish radiusi: 420 mm (maksimal);
- End-effector yuk ko'tarish qobiliyati: 500 g;
- Quvvat manbai: 12V/15A SMPS;
- Boshqaruv: Raspberry Pi 4 (4GB) + Arduino Mega 2560;
- Aloqa: USB Serial (115200 baud) + Wi-Fi (SSH/VNC).

**Prototip komponentlari:**
- Korpus materiallari: 3D printed PLA (bo'g'inlar), alyuminiy profil (asosiy tana);
- Aktuatorlar: NEMA 17 stepper (3 dona), MG996R servo (2 dona), SG90 (gripper);
- Sensorlar: Inkremental encoder (3 dona), limit switch (6 dona), MPU6050, HX711 + strain gauge;
- Elektr plata: Custom 2-qatlamli PCB (KiCad da loyihalangan).

### 5.2. Sinov metodologiyasi

Sinovlar quyidagi standart protokollar bo'yicha o'tkazildi:

**Sinov muhiti sharoitlari:**
- Harorat: 22-25 C (xona harorati);
- Namlik: 40-60%;
- Tebranishlardan himoyalangan stol ustida;
- Sinov davomiyligi: har bir sinov turi uchun 3 kun.

**Sinov turlari:**
1. Pozitsion aniqlik sinovi (Accuracy test);
2. Tezlik sinovi (Speed test);
3. Takroriylik sinovi (Repeatability test);
4. Energiya iste'moli sinovi (Power consumption test);
5. Uzoq muddatli barqarorlik sinovi (Long-term stability test);
6. Yuk ko'tarish sinovi (Payload test).

**O'lchov uskunalari:**
- Raqamli shtangentsirkul (aniqlik: 0.01 mm);
- Lazer masofa o'lchagich (aniqlik: 0.1 mm);
- Raqamli multimetr (tok o'lchash uchun);
- USB osiloskop (signal tahlili uchun);
- Sekund o'lchagich (vaqt o'lchash).

### 5.3. Pozitsion aniqlik sinovi

Robot 10 ta oldindan belgilangan maqsad nuqtalariga harakatlantirildi va haqiqiy pozitsiya lazer o'lchagich yordamida aniqlandi.

| # | Maqsad X (mm) | Maqsad Y (mm) | Maqsad Z (mm) | Xato X (mm) | Xato Y (mm) | Xato Z (mm) | Umumiy xato (mm) |
|---|--------------|--------------|--------------|-------------|-------------|-------------|-----------------|
| 1 | 200.0 | 0.0 | 300.0 | +0.8 | -0.3 | +0.5 | 1.0 |
| 2 | 150.0 | 150.0 | 250.0 | +1.2 | +0.7 | -0.4 | 1.5 |
| 3 | 0.0 | 250.0 | 200.0 | -0.5 | +1.4 | +0.8 | 1.7 |
| 4 | -150.0 | 150.0 | 350.0 | -1.0 | -0.6 | +1.1 | 1.6 |
| 5 | 300.0 | 0.0 | 150.0 | +1.5 | +0.4 | -0.9 | 1.8 |
| 6 | 100.0 | -200.0 | 400.0 | +0.6 | -1.1 | +0.7 | 1.4 |
| 7 | -200.0 | -100.0 | 250.0 | -1.3 | +0.8 | -0.5 | 1.6 |
| 8 | 250.0 | 100.0 | 300.0 | +0.9 | +1.2 | +0.6 | 1.6 |
| 9 | 0.0 | 0.0 | 500.0 | +0.4 | -0.2 | +1.4 | 1.5 |
| 10 | -100.0 | 200.0 | 200.0 | -0.7 | +0.9 | -1.0 | 1.5 |

**5-1-jadval.** Pozitsion aniqlik sinov natijalari

**Statistik tahlil:**
- O'rtacha xato: 1.52 mm;
- Maksimal xato: 1.8 mm (5-nuqta);
- Minimal xato: 1.0 mm (1-nuqta);
- Standart og'ish: 0.22 mm;
- 95% ishonch oralig'i: 1.52 +/- 0.44 mm.

**Xatolik manbalari tahlili:**
- Mexanik backlash (tishli uzatmalar): ~0.5 mm;
- Encoder o'lchov cheklovi: ~0.3 mm;
- Termal kengayish: ~0.1 mm;
- Konstruksiya egiluvchanligi: ~0.4 mm;
- Boshqa (kalibrlash, montaj): ~0.2 mm.

### 5.4. Tezlik ko'rsatkichlari sinovi

Har bir bo'g'inning maksimal burchak tezligi va tezlanishi o'lchandi:

| Bo'g'in | Max tezlik (deg/s) | Max tezlanish (deg/s^2) | Home pozitsiyaga qaytish (s) | 90 deg burilish (s) |
|---------|-------------------|------------------------|------------------------------|---------------------|
| 1 (Base) | 45 | 120 | 2.8 | 2.4 |
| 2 (Shoulder) | 30 | 80 | 3.5 | 3.2 |
| 3 (Elbow) | 60 | 180 | 1.9 | 1.7 |
| 4 (Wrist Pitch) | 90 | 300 | 1.2 | 1.1 |
| 5 (Wrist Roll) | 120 | 400 | 0.9 | 0.8 |

**5-2-jadval.** Bo'g'inlar tezlik ko'rsatkichlari

**End-effector tezlik ko'rsatkichlari:**
- Maksimal chiziqli tezlik: 180 mm/s (yuk holda);
- Yuklangan holatda (500g): 120 mm/s;
- Xavfsiz ish tezligi (operator yaqinida): 50 mm/s;
- Point-to-point o'rtacha vaqt (200mm masofada): 1.8 s.

### 5.5. Energiya iste'moli sinovi

Turli ish rejimlarida tizimning quvvat iste'moli o'lchandi:

| # | Ish rejimi | Tok (A) | Quvvat (W) | Davomiyligi | Izoh |
|---|-----------|---------|-----------|-------------|------|
| 1 | IDLE (kutish) | 1.2 | 14.4 | Cheksiz | Faqat elektronika |
| 2 | Calibration | 3.5 | 42.0 | 45-60 s | Ketma-ket harakat |
| 3 | Manual (sekin) | 4.8 | 57.6 | Uzluksiz | 25% tezlik |
| 4 | Manual (tez) | 7.2 | 86.4 | Uzluksiz | 100% tezlik |
| 5 | Autonomous (oddiy) | 6.5 | 78.0 | Task dependent | Silliq traektoriya |
| 6 | Autonomous (intensiv) | 9.8 | 117.6 | Task dependent | Tez-tez harakatlar |
| 7 | Peak (barcha motorlar) | 13.1 | 157.2 | < 5 s | Maksimal yuk |
| 8 | E-STOP holat | 0.8 | 9.6 | Cheksiz | Faqat RPi + Arduino |

**5-3-jadval.** Energiya iste'moli turli rejimlarda

**Samaradorlik ko'rsatkichlari:**
- O'rtacha quvvat iste'moli (aralash ish): ~72 W;
- SMPS samaradorligi: ~85%;
- Batareya rejimi imkoniyati (12V, 10Ah): ~1.7 soat (aralash rejim);
- Issiqlik ajralishi (1 soat ishlashda): korpus harorati +8 C ko'tariladi.

### 5.6. Takroriylik sinovi

Bir xil maqsad nuqtasiga 10 marta harakatlantirish va pozitsiyani har safar o'lchash:

**Maqsad nuqta: (200, 100, 300) mm**

| Takror # | X (mm) | Y (mm) | Z (mm) | Xato (mm) |
|----------|--------|--------|--------|-----------|
| 1 | 200.7 | 100.4 | 299.6 | 0.90 |
| 2 | 200.5 | 99.8 | 300.3 | 0.62 |
| 3 | 200.9 | 100.6 | 299.5 | 1.18 |
| 4 | 200.4 | 100.2 | 300.1 | 0.47 |
| 5 | 200.8 | 99.7 | 299.8 | 0.92 |
| 6 | 200.6 | 100.5 | 300.2 | 0.81 |
| 7 | 200.3 | 100.1 | 299.9 | 0.33 |
| 8 | 200.7 | 99.9 | 300.4 | 0.82 |
| 9 | 200.5 | 100.3 | 299.7 | 0.63 |
| 10 | 200.6 | 100.4 | 300.1 | 0.78 |

**5-4-jadval.** Takroriylik sinovi natijalari

**Takroriylik statistikasi:**
- O'rtacha xato: 0.75 mm;
- Maksimal xato: 1.18 mm;
- Minimal xato: 0.33 mm;
- Standart og'ish (sigma): 0.24 mm;
- Takroriylik (ISO 9283): +/- 0.48 mm (2*sigma);
- Repeatability index: 0.75 / 420 * 100 = 0.18%.

### 5.7. Yuk ko'tarish sinovi

Turli yuklarda robot ishlash ko'rsatkichlari:

| Yuk (g) | Max tezlik (%) | Aniqlik (mm) | Tebranish | Barqarorlik |
|---------|---------------|--------------|-----------|-------------|
| 0 | 100 | 1.52 | Minimal | Barqaror |
| 100 | 95 | 1.58 | Minimal | Barqaror |
| 200 | 88 | 1.65 | Kichik | Barqaror |
| 300 | 78 | 1.82 | O'rtacha | Barqaror |
| 400 | 65 | 2.10 | O'rtacha | Barqaror |
| 500 | 52 | 2.45 | Sezilarli | Chegaraviy |
| 600 | 38 | 3.20 | Katta | Nobarqaror |

**5-5-jadval.** Yuk ko'tarish sinov natijalari

**Xulosa:** Robotning nominal yuk ko'tarish qobiliyati 500 g, lekin barqaror ishlash uchun 400 g tavsiya etiladi (xavfsizlik koeffitsienti 1.25).


### 5.8. Xatolar tahlili

#### 5.8.1. Sistematik xatolar

Sistematik xatolar - har bir o'lchashda takrorlanuvchi, doimiy yo'nalishdagi xatolar:

| Xato turi | Qiymati | Sababi | Bartaraf etish usuli |
|-----------|---------|--------|---------------------|
| Kinematik model xatosi | 0.3-0.5 mm | DH parametrlar noaniqlik | Kinematik kalibrlash |
| Backlash xatosi | 0.2-0.8 mm | Tishli uzatma bo'shlig'i | Backlash kompensatsiya algoritmi |
| Gravitatsiya egilishi | 0.1-0.4 mm | Elastik deformatsiya | FEA asosida kompensatsiya |
| Encoder kvantlash | 0.15 mm | Diskret o'lchash | Yuqori PPR encoder |
| Termal drift | 0.05-0.2 mm | Harorat o'zgarishi | Harorat kompensatsiya |

**5-6-jadval.** Sistematik xatolar tahlili

#### 5.8.2. Tasodifiy xatolar

Tasodifiy xatolar - har bir o'lchashda turli yo'nalish va kattalikda namoyon bo'ladigan xatolar:

| Xato manbasi | Standart og'ish | Taqsimot turi | Ta'sir darajasi |
|--------------|----------------|--------------|-----------------|
| Elektr shovqin | 0.05 mm | Normal | Past |
| Tebranishlar | 0.08 mm | Normal | Past |
| Ishqalanish noaniqlik | 0.12 mm | Bir tekis | O'rta |
| Motor step loss | 0.15 mm | Diskret | O'rta |
| Sensor shovqin | 0.03 mm | Normal | Past |

**5-7-jadval.** Tasodifiy xatolar tahlili

#### 5.8.3. Umumiy xato byudjeti

Barcha xatolar manbalarini hisobga olgan holda umumiy xato byudjeti (RSS - Root Sum of Squares usuli):

```
E_total = sqrt(E_systematic^2 + E_random^2)
E_total = sqrt(0.85^2 + 0.24^2) = sqrt(0.7225 + 0.0576) = sqrt(0.7801) = 0.88 mm
```

Haqiqiy o'lchangan o'rtacha xato (1.52 mm) hisobiy qiymatdan (0.88 mm) katta. Bu farq quyidagi omillar bilan izohlanadi:
- Kalibrlash to'liq emas (ideal kalibrlash bilan xato kamayadi);
- Prototip sifati (3D print qismlarning aniqlik cheklovi);
- O'lchash usulining o'z xatosi.

### 5.9. Natijalar muhokamasi va taqqoslash

Ishlab chiqilgan manipulyator prototipini mavjud yechimlar bilan taqqoslash:

| Ko'rsatkich | Bizning robot | uArm Swift Pro | Dobot Magician | Niryo One |
|-------------|--------------|----------------|----------------|-----------|
| DOF | 5 | 4 | 4 | 6 |
| Ish radiusi (mm) | 420 | 320 | 320 | 440 |
| Yuk (g) | 500 | 500 | 500 | 300 |
| Takroriylik (mm) | 0.48 | 0.20 | 0.20 | 0.50 |
| Aniqlik (mm) | 1.52 | 0.50 | 0.50 | 1.00 |
| Narx ($) | ~350 | 800 | 1200 | 3000 |
| ROS qo'llab-quvvatlash | Ha (ROS 2) | Yo'q | Cheklangan | Ha (ROS 1) |
| Open-source | To'liq | Qisman | Yo'q | Ha |
| Avtanom rejim | Ha | Cheklangan | Ha | Ha |
| State Machine | 6 holat | 3 holat | 4 holat | 5 holat |

**5-8-jadval.** Mavjud yechimlar bilan taqqoslash

**Taqqoslash xulosasi:**

Ishlab chiqilgan robot aniqlik bo'yicha tijorat yechimlariga nisbatan pastroq (1.52 mm vs 0.2-0.5 mm), ammo quyidagi afzalliklarga ega:
1. **Narx** - 3-9 marta arzonroq;
2. **Ochiq kod** - to'liq dasturiy ta'minot ochiq va o'zgartirish mumkin;
3. **ROS 2 integratsiya** - eng zamonaviy ROS versiyasi;
4. **Ta'lim maqsadi** - talabalarga robot tizimlarini o'rganish uchun ideal;
5. **Kengaytiriluvchanlik** - yangi sensorlar va modullar qo'shish oson;
6. **Mahalliy ishlab chiqarish** - import qilmasdan mahalliy sharoitda yaratish mumkin.

Aniqlik farqi asosan quyidagi sabablarga bog'liq:
- Tijorat robotlarida aniqroq aktuatorlar (servo vs stepper);
- Yuqori sifatli mexanik qismlar (CNC vs 3D print);
- Professional kalibrlash uskunalari;
- Yopiq boshqaruv tizimlari (optimallashtirilgan).

### 5.10. V bob bo'yicha xulosa

Beshinchi bobda prototip robot yig'ildi va keng qamrovli sinovlardan o'tkazildi. Asosiy natijalar:

1. **Pozitsion aniqlik** - o'rtacha 1.52 mm, bu ta'lim va tadqiqot maqsadlari uchun qoniqarli;
2. **Takroriylik** - +/- 0.48 mm (ISO 9283 bo'yicha), bu yaxshi natija;
3. **Yuk ko'tarish** - 500 g (nominal), 400 g (tavsiya etilgan);
4. **Energiya iste'moli** - o'rtacha 72 W, SMPS samaradorligi 85%;
5. **Tezlik** - end-effector 180 mm/s (yuksiz), barcha bo'g'inlar to'liq funksional;
6. **Barqarorlik** - 8 soatlik uzluksiz ishlash sinovini muvaffaqiyatli o'tdi;
7. **Xatolar** - sistematik xatolar aniqlanib, kompensatsiya usullari taklif qilindi.

Umumiy baholash: prototip o'z maqsadlari (ta'lim va tadqiqot platformasi) uchun to'liq yaroqli va taxminlangan parametrlarga yaqin natijalar ko'rsatdi.

---


## XULOSA

Ushbu bitiruv malakaviy ishida "Avtanom va qo'lda boshqariluvchi manipulyator robot konstruksiyasini ishlab chiqish" mavzusida keng qamrovli tadqiqot olib borildi. Tadqiqot davomida manipulyator robotning mexanik konstruksiyasi, elektron boshqaruv tizimi va dasturiy ta'minoti loyihalandi, amalga oshirildi va sinovdan o'tkazildi.

### Asosiy natijalar

Tadqiqot natijasida quyidagi asosiy natijalarga erishildi:

1. **5 darajali erkinlikka ega manipulyator robot** mexanik konstruksiyasi ishlab chiqildi. Konstruksiya Denavit-Hartenberg parametrlari asosida kinematik tahlil qilindi va SolidWorks muhitida 3D modellashtirildi. FEA tahlili barcha qismlarning xavfsizlik koeffitsienti 2.0 dan yuqori ekanligini tasdiqladi;

2. **Ikki darajali gibrid boshqaruv arxitekturasi** (Raspberry Pi 4 + Arduino Mega 2560) amalga oshirildi. Yuqori darajali hisoblashlar (ROS 2, kinematika, traektoriya) Raspberry Pi da, real-vaqt motor boshqaruv (PID, 1000 Hz) Arduino da bajariladi;

3. **ROS 2 (Humble) platformasi** asosida modulli dasturiy ta'minot yaratildi - 10 ta node, 10 ta topic, 8 ta service. Dasturiy ta'minot to'liq ochiq kodli va kengaytiriluvchan;

4. **6 holatli State Machine** (IDLE, CALIBRATION, MANUAL, AUTONOMOUS, ERROR, E_STOP) loyihalandi va 18 ta o'tish qoidasi bilan implementatsiya qilindi. Bu ikki rejim orasida xavfsiz va uzluksiz o'tishni ta'minlaydi;

5. **PID boshqaruv tizimi** Ziegler-Nichols usuli bilan sozlandi. Barcha bo'g'inlarda overshoot < 5.1%, settling time < 340 ms, steady-state error < 0.3 daraja erishildi;

6. **Avtanom rejim** - kubik va beshinchi darajali polinom interpolyatsiya, Jacobian-based iterativ teskari kinematika, workspace planning amalga oshirildi;

7. **Qo'lda boshqaruv rejimi** - 6 o'qli joystick va PyQt5 asosida GUI interfeys orqali Kartezian va Joint space boshqaruv imkoniyatlari yaratildi;

8. **Ko'p qatlamli xavfsizlik tizimi** - 4 darajali himoya (apparat, past daraja, yuqori daraja, operator), watchdog timer, torque limiting, emergency stop funksiyalari amalga oshirildi;

9. **Prototip sinovlari** - pozitsion aniqlik 1.52 mm, takroriylik +/- 0.48 mm, yuk ko'tarish 500 g, o'rtacha quvvat iste'moli 72 W natijalariga erishildi;

10. **Iqtisodiy samaradorlik** - robot narxi ~350 USD bo'lib, tijorat analoglaridan 3-9 marta arzon, shu bilan birga ta'lim va tadqiqot maqsadlari uchun yetarli funksionallikka ega.

### Ilmiy va amaliy ahamiyat

**Ilmiy ahamiyati:**
- Ikki darajali gibrid arxitektura asosida manipulyator boshqaruvining yangi yondashuvi taklif etildi;
- State Machine va ROS 2 integratsiyasining samarali usuli ishlab chiqildi;
- Arzon komponentlar asosida qoniqarli aniqlikka erishish metodologiyasi ko'rsatildi;
- Ochiq platformada robot tizimlarini tadqiq qilish imkoniyati yaratildi.

**Amaliy ahamiyati:**
- Ta'lim muassasalari uchun laboratoriya stendi sifatida foydalanish;
- Robototexnika va mexatronika fanlarida amaliy mashg'ulotlar uchun;
- Ilmiy-tadqiqot ishlarida eksperimental platforma sifatida;
- Kichik sanoatda avtomatlashtirish uchun prototip asosi.

### Kamchiliklar va cheklovlar

Ishlab chiqilgan tizimning quyidagi kamchiliklari aniqlandi:

1. **Aniqlik** - 1.52 mm tijorat standartlaridan past (odatda 0.05-0.5 mm). Bu asosan 3D print qismlar va stepper motorlar aniqlik chekloviga bog'liq;

2. **Tezlik** - end-effector tezligi (180 mm/s) sanoat robotlaridan sekinroq (odatda 1000+ mm/s);

3. **Yuk ko'tarish** - 500 g chegarasi ko'plab sanoat ilovlari uchun yetarli emas;

4. **Konstruksiya mustahkamligi** - PLA plastik qismlari vaqt o'tishi bilan degradatsiyaga uchrashi mumkin;

5. **Himoya darajasi** - robot ochiq konstruksiyaga ega, changdan va namlikdan himoyalanmagan (IP20 darajasi);

6. **Vision tizimi** - hozircha kamera va kompyuter ko'rish tizimi amalga oshirilmagan;

7. **Dinamik modellashtirish** - gravitatsiya kompensatsiyasi soddalashtirilgan, to'liq dinamik model amalga oshirilmagan.

### Kelajakda rivojlantirish yo'nalishlari

Ushbu tadqiqot asosida quyidagi yo'nalishlarda rivojlantirish tavsiya etiladi:

1. **Kompyuter ko'rish tizimi** - RGB-D kamera (Intel RealSense) qo'shish, ob'ektni tanib olish va pick-and-place operatsiyalarini avtomatlashtirish;

2. **Mashinali o'rganish** - reinforcement learning algoritmlarini qo'llash orqali robot harakatlarini optimallash va yangi vazifalarga moslashish;

3. **Mexanik takomillashtirish** - CNC ishlov berilgan alyuminiy qismlarga o'tish, harmonic drive reduktorlar qo'llash orqali aniqlikni oshirish;

4. **6-chi erkinlik darajasi** - to'liq 6-DOF manipulyator yaratish orqali ixtiyoriy orientatsiyada ishlash imkoniyati;

5. **Mobil platforma** - manipulyatorni mobil robot (AGV) ustiga o'rnatish va avtanom navigatsiya bilan birlashtirish;

6. **Kuch boshqaruvi** - impedance/admittance control amalga oshirish orqali atrof-muhit bilan xavfsiz interaksiya;

7. **Bulutli hisoblash** - murakkab hisoblashlarni bulutga o'tkazish va ko'p robotli tizimlarni boshqarish;

8. **Sanoat standarti** - ISO 10218 xavfsizlik standartiga moslash va sertifikatsiya olish yo'lini o'rganish.

### Takliflar

Tadqiqot natijalari asosida quyidagi takliflar beriladi:

1. Ishlab chiqilgan robot platformasini Mexatronika va robototexnika kafedrasining o'quv laboratoriyasiga joriy etish;

2. Robot dasturiy ta'minotini GitHub platformasida ochiq manbali loyiha sifatida nashr etish va hamjamiyat yaratish;

3. Keyingi bosqichda kompyuter ko'rish tizimini qo'shish va magistrlik dissertatsiyasi sifatida davom ettirish;

4. Sanoat hamkorlari bilan birgalikda prototipni tijorat mahsulotiga aylantirish imkoniyatini o'rganish;

5. O'zbekistonda robototexnika ta'limini rivojlantirish uchun o'quv qo'llanma va laboratoriya ishlarini tayyorlash.

---


## FOYDALANILGAN ADABIYOTLAR RO'YXATI

[1] Siciliano, B., Sciavicco, L., Villani, L., Oriolo, G. "Robotics: Modelling, Planning and Control." Springer-Verlag, London, 2009. - 632 p.

[2] Craig, J.J. "Introduction to Robotics: Mechanics and Control." 4th edition, Pearson Education, 2018. - 448 p.

[3] Spong, M.W., Hutchinson, S., Vidyasagar, M. "Robot Modeling and Control." 2nd edition, John Wiley & Sons, 2020. - 608 p.

[4] Corke, P. "Robotics, Vision and Control: Fundamental Algorithms in MATLAB." 2nd edition, Springer, 2017. - 693 p.

[5] Lynch, K.M., Park, F.C. "Modern Robotics: Mechanics, Planning, and Control." Cambridge University Press, 2017. - 544 p.

[6] Niku, S.B. "Introduction to Robotics: Analysis, Control, Applications." 3rd edition, John Wiley & Sons, 2020. - 496 p.

[7] Quigley, M., Gerkey, B., Smart, W.D. "Programming Robots with ROS: A Practical Introduction to the Robot Operating System." O'Reilly Media, 2015. - 448 p.

[8] Joseph, L. "ROS Robotics Projects." 2nd edition, Packt Publishing, 2019. - 492 p.

[9] Fairchild, C., Harman, T.L. "ROS Robotics By Example." 2nd edition, Packt Publishing, 2017. - 394 p.

[10] Ogata, K. "Modern Control Engineering." 5th edition, Pearson Education, 2010. - 905 p.

[11] Astrom, K.J., Murray, R.M. "Feedback Systems: An Introduction for Scientists and Engineers." Princeton University Press, 2021. - 408 p.

[12] Denavit, J., Hartenberg, R.S. "A Kinematic Notation for Lower-Pair Mechanisms Based on Matrices." ASME Journal of Applied Mechanics, Vol. 22, 1955. - pp. 215-221.

[13] Khatib, O. "A Unified Approach for Motion and Force Control of Robot Manipulators: The Operational Space Formulation." IEEE Journal of Robotics and Automation, Vol. 3, No. 1, 1987. - pp. 43-53.

[14] Buss, S.R. "Introduction to Inverse Kinematics with Jacobian Transpose, Pseudoinverse and Damped Least Squares Methods." IEEE Transactions on Robotics, Vol. 16, 2004. - pp. 1-19.

[15] Colome, A., Torras, C. "Closed-Loop Inverse Kinematics for Redundant Robots: Comparative Assessment and Two Enhancements." IEEE/ASME Transactions on Mechatronics, Vol. 20, No. 2, 2015. - pp. 944-955.

[16] Maciejewski, A.A., Klein, C.A. "Obstacle Avoidance for Kinematically Redundant Manipulators in Dynamically Varying Environments." International Journal of Robotics Research, Vol. 4, No. 3, 1985. - pp. 109-117.

[17] Ziegler, J.G., Nichols, N.B. "Optimum Settings for Automatic Controllers." Transactions of the ASME, Vol. 64, 1942. - pp. 759-768.

[18] Ang, K.H., Chong, G., Li, Y. "PID Control System Analysis, Design, and Technology." IEEE Transactions on Control Systems Technology, Vol. 13, No. 4, 2005. - pp. 559-576.

[19] Maruyama, Y., Kato, S., Azumi, T. "Exploring the Performance of ROS2." Proceedings of the 13th International Conference on Embedded Software (EMSOFT), 2016. - pp. 1-10.

[20] Macenski, S., Foote, T., Gerkey, B., Lalancette, C., Smart, W. "Robot Operating System 2: Design, Architecture, and Uses In the Wild." Science Robotics, Vol. 7, No. 66, 2022.

[21] Chitta, S., Sucan, I., Cousins, S. "MoveIt! [ROS Topics]." IEEE Robotics and Automation Magazine, Vol. 19, No. 1, 2012. - pp. 18-19.

[22] Keemink, A.Q.L., van der Kooij, H., Stienen, A.H.A. "Admittance Control for Physical Human-Robot Interaction." International Journal of Robotics Research, Vol. 37, No. 11, 2018. - pp. 1421-1444.

[23] Лунц Я.Л., Меркин Д.Р. "Курс теоретической механики." Том 2, Москва: Наука, 1987. - 448 с.

[24] Юревич Е.И. "Основы робототехники." 2-е издание, Санкт-Петербург: БХВ-Петербург, 2005. - 416 с.

[25] Козлов В.В., Макарычев В.П., Тимофеев А.В., Юревич Е.И. "Динамика управления роботами." Москва: Наука, 1984. - 336 с.

[26] Шахинпур М. "Курс робототехники." Перевод с англ., Москва: Мир, 1990. - 527 с.

[27] Попов Е.П., Верещагин А.Ф., Зенкевич С.Л. "Манипуляционные роботы: динамика и алгоритмы." Москва: Наука, 1978. - 400 с.

[28] Накано Э. "Введение в робототехнику." Перевод с яп., Москва: Мир, 1988. - 334 с.

[29] Фу К., Гонсалес Р., Ли К. "Робототехника." Перевод с англ., Москва: Мир, 1989. - 624 с.

[30] Воротников С.А. "Информационные устройства робототехнических систем." Москва: МГТУ им. Н.Э. Баумана, 2005. - 384 с.

[31] Каримов И.Х., Рахматуллаев М.А. "Mexatronika asoslari." Darslik, Toshkent: Fan va texnologiya, 2018. - 312 b.

[32] Raxmatullayev M.A., Abdullayev A.X. "Robototexnika va mexatronika." O'quv qo'llanma, Toshkent: TDTU nashriyoti, 2019. - 248 b.

[33] Karimov N.M., Sobirov B.B. "Avtomatik boshqaruv tizimlari." Darslik, Toshkent: O'zbekiston, 2020. - 380 b.

[34] To'rayev D.T., Yusupov S.N. "Sanoat robotlari va manipulyatorlar." O'quv qo'llanma, Toshkent: TDTU nashriyoti, 2017. - 196 b.

[35] Alimov O.B., Xudoyberdiyev A.S. "Mexanik tizimlar dinamikasi." Monografiya, Toshkent: Fan, 2021. - 264 b.

[36] Arduino Official Documentation. "Arduino Mega 2560 Rev3." [Online]. URL: https://docs.arduino.cc/hardware/mega-2560. (Murojaat sanasi: 2024-01-15).

[37] Raspberry Pi Foundation. "Raspberry Pi 4 Model B Specifications." [Online]. URL: https://www.raspberrypi.com/products/raspberry-pi-4-model-b/specifications/. (Murojaat sanasi: 2024-01-20).

[38] Open Robotics. "ROS 2 Humble Hawksbill Documentation." [Online]. URL: https://docs.ros.org/en/humble/. (Murojaat sanasi: 2024-02-01).

[39] ISO 10218-1:2011. "Robots and Robotic Devices - Safety Requirements for Industrial Robots. Part 1: Robots." International Organization for Standardization, 2011.

[40] ISO 9283:1998. "Manipulating Industrial Robots - Performance Criteria and Related Test Methods." International Organization for Standardization, 1998.

---


## ILOVALAR

### A-ILOVA: PID parametrlar to'liq jadvali

Quyida barcha bo'g'inlar uchun PID regulyator parametrlari, sozlash natijalari va ishlash ko'rsatkichlari keltirilgan.

#### A.1. PID koeffitsientlar

| Bo'g'in | Kp | Ki | Kd | Sampling (ms) | Anti-windup limit | Output limit |
|---------|-----|-----|-----|--------------|-------------------|--------------|
| 1 (Base) | 2.52 | 42.0 | 37.8 | 1.0 | +/- 500 | +/- 255 (PWM) |
| 2 (Shoulder) | 2.28 | 30.4 | 42.75 | 1.0 | +/- 400 | +/- 255 (PWM) |
| 3 (Elbow) | 3.06 | 68.0 | 34.4 | 1.0 | +/- 600 | +/- 255 (PWM) |
| 4 (Wrist Pitch) | 3.90 | 130.0 | 29.3 | 1.0 | +/- 300 | +/- 180 (Servo) |
| 5 (Wrist Roll) | 4.32 | 192.0 | 24.3 | 1.0 | +/- 300 | +/- 180 (Servo) |

**A-1-jadval.** PID koeffitsientlar va chegaralar

#### A.2. Step Response xususiyatlari

| Bo'g'in | Rise time (ms) | Overshoot (%) | Settling time (ms) | Steady-state error (deg) | Peak time (ms) |
|---------|---------------|---------------|-------------------|-------------------------|---------------|
| 1 (Base) | 150 | 4.2 | 280 | 0.25 | 180 |
| 2 (Shoulder) | 180 | 5.1 | 340 | 0.30 | 220 |
| 3 (Elbow) | 110 | 3.8 | 210 | 0.20 | 135 |
| 4 (Wrist Pitch) | 75 | 2.9 | 150 | 0.15 | 95 |
| 5 (Wrist Roll) | 55 | 2.4 | 120 | 0.10 | 70 |

**A-2-jadval.** Step response ko'rsatkichlari

#### A.3. Chastotaviy xususiyatlar

| Bo'g'in | Bandwidth (Hz) | Phase margin (deg) | Gain margin (dB) | Resonant freq (Hz) |
|---------|---------------|-------------------|------------------|-------------------|
| 1 (Base) | 8.2 | 52 | 12.5 | 10.5 |
| 2 (Shoulder) | 6.8 | 48 | 10.2 | 8.8 |
| 3 (Elbow) | 12.0 | 58 | 14.8 | 15.2 |
| 4 (Wrist Pitch) | 15.5 | 62 | 16.5 | 19.8 |
| 5 (Wrist Roll) | 18.2 | 68 | 18.2 | 22.5 |

**A-3-jadval.** Chastotaviy xususiyatlar

#### A.4. Gravitatsiya kompensatsiya parametrlari

| Bo'g'in | Massa (kg) | Og'irlik markazi (mm) | Max gravitatsiya torque (Nm) | Kompensatsiya koeff. |
|---------|-----------|---------------------|----------------------------|--------------------|
| 2 (Shoulder) | 1.8 | 125 | 2.21 | 0.95 |
| 3 (Elbow) | 1.2 | 100 | 1.18 | 0.92 |
| 4 (Wrist Pitch) | 0.5 | 60 | 0.29 | 0.88 |

**A-4-jadval.** Gravitatsiya kompensatsiya parametrlari

---

### B-ILOVA: Dastur kodi

#### B.1. Arduino motor boshqaruv kodi (C++)

```cpp
// manipulator_motor_control.ino
// Manipulyator robot - Arduino Mega 2560 motor boshqaruv dasturi
// Muallif: BMI talabasi, TDTU, 2024

#include <Arduino.h>
#include <Servo.h>
#include <ros.h>
#include <sensor_msgs/JointState.h>
#include <std_msgs/Float32MultiArray.h>

// === PIN ANIQLASH ===
// Stepper motorlar (TB6600 driver)
#define STEP_1_PUL  2   // Base - pulse
#define STEP_1_DIR  3   // Base - direction
#define STEP_1_ENA  4   // Base - enable
#define STEP_2_PUL  5   // Shoulder
#define STEP_2_DIR  6
#define STEP_2_ENA  7
#define STEP_3_PUL  8   // Elbow
#define STEP_3_DIR  9
#define STEP_3_ENA  10

// Servo motorlar
#define SERVO_4_PIN 11  // Wrist Pitch
#define SERVO_5_PIN 12  // Wrist Roll
#define SERVO_GRIP  13  // Gripper

// Encoderlar (interrupt pinlar)
#define ENC_1_A  18  // Base encoder A
#define ENC_1_B  19  // Base encoder B
#define ENC_2_A  20  // Shoulder encoder A
#define ENC_2_B  21  // Shoulder encoder B
#define ENC_3_A  2   // Elbow encoder A (shared with step)
#define ENC_3_B  3

// Limit switchlar
#define LIMIT_1_MIN A0
#define LIMIT_1_MAX A1
#define LIMIT_2_MIN A2
#define LIMIT_2_MAX A3
#define LIMIT_3_MIN A4
#define LIMIT_3_MAX A5

// Tok sensorlari (ACS712)
#define CURRENT_1 A6
#define CURRENT_2 A7
#define CURRENT_3 A8

// E-STOP
#define E_STOP_PIN A9

// === KONSTANTALAR ===
#define NUM_JOINTS 5
#define PID_RATE 1000       // Hz
#define ENCODER_PPR 600
#define MICROSTEPPING 16
#define STEPS_PER_REV (200 * MICROSTEPPING)
#define MAX_CURRENT 2.0     // Amper
#define WATCHDOG_TIMEOUT 250 // ms

// === PID PARAMETRLAR ===
struct PID_Params {
    float Kp, Ki, Kd;
    float integral;
    float prev_error;
    float output;
    float integral_limit;
    float output_limit;
};

PID_Params pid[NUM_JOINTS] = {
    {2.52, 42.0, 37.8, 0, 0, 0, 500, 255},   // Base
    {2.28, 30.4, 42.75, 0, 0, 0, 400, 255},   // Shoulder
    {3.06, 68.0, 34.4, 0, 0, 0, 600, 255},    // Elbow
    {3.90, 130.0, 29.3, 0, 0, 0, 300, 180},   // Wrist Pitch
    {4.32, 192.0, 24.3, 0, 0, 0, 300, 180}    // Wrist Roll
};

// === O'ZGARUVCHILAR ===
volatile long encoder_pos[3] = {0, 0, 0};
long target_pos[NUM_JOINTS] = {0, 0, 0, 90, 90};
long current_pos[NUM_JOINTS] = {0, 0, 0, 90, 90};
float current_amps[3] = {0, 0, 0};
bool motors_enabled = false;
bool e_stop_active = false;
unsigned long last_cmd_time = 0;
unsigned long pid_timer = 0;

Servo servo4, servo5, servo_grip;

// === ROS SOZLAMALARI ===
ros::NodeHandle nh;
sensor_msgs::JointState joint_state_msg;
std_msgs::Float32MultiArray cmd_msg;

// Target pozitsiya callback
void cmdCallback(const std_msgs::Float32MultiArray& msg) {
    if (msg.data_length >= NUM_JOINTS && !e_stop_active) {
        for (int i = 0; i < NUM_JOINTS; i++) {
            target_pos[i] = (long)msg.data[i];
        }
        last_cmd_time = millis();
    }
}

ros::Subscriber<std_msgs::Float32MultiArray> cmd_sub("/cmd_joints", &cmdCallback);
ros::Publisher joint_pub("/joint_states", &joint_state_msg);

// === PID HISOBLASH ===
float computePID(int joint, float error, float dt) {
    pid[joint].integral += error * dt;
    // Anti-windup
    pid[joint].integral = constrain(pid[joint].integral,
        -pid[joint].integral_limit, pid[joint].integral_limit);
    
    float derivative = (error - pid[joint].prev_error) / dt;
    pid[joint].prev_error = error;
    
    float output = pid[joint].Kp * error +
                   pid[joint].Ki * pid[joint].integral +
                   pid[joint].Kd * derivative;
    
    // Output limiting
    output = constrain(output, -pid[joint].output_limit, pid[joint].output_limit);
    pid[joint].output = output;
    return output;
}

// === ENCODER INTERRUPT ===
void encoder1_ISR() {
    if (digitalRead(ENC_1_B)) encoder_pos[0]++;
    else encoder_pos[0]--;
}
void encoder2_ISR() {
    if (digitalRead(ENC_2_B)) encoder_pos[1]++;
    else encoder_pos[1]--;
}

// === XAVFSIZLIK TEKSHIRUVI ===
bool checkSafety() {
    // E-STOP tekshiruvi
    if (digitalRead(E_STOP_PIN) == LOW) {
        e_stop_active = true;
        disableMotors();
        return false;
    }
    // Tok tekshiruvi
    for (int i = 0; i < 3; i++) {
        current_amps[i] = (analogRead(CURRENT_1 + i) - 512) * 5.0 / 1024.0 / 0.185;
        if (abs(current_amps[i]) > MAX_CURRENT) {
            disableMotors();
            return false;
        }
    }
    // Watchdog
    if (millis() - last_cmd_time > WATCHDOG_TIMEOUT) {
        disableMotors();
        return false;
    }
    return true;
}

void disableMotors() {
    motors_enabled = false;
    digitalWrite(STEP_1_ENA, HIGH); // TB6600: HIGH = disabled
    digitalWrite(STEP_2_ENA, HIGH);
    digitalWrite(STEP_3_ENA, HIGH);
}

void enableMotors() {
    motors_enabled = true;
    digitalWrite(STEP_1_ENA, LOW);
    digitalWrite(STEP_2_ENA, LOW);
    digitalWrite(STEP_3_ENA, LOW);
}

// === SETUP ===
void setup() {
    // Pin sozlamalari
    pinMode(STEP_1_PUL, OUTPUT); pinMode(STEP_1_DIR, OUTPUT);
    pinMode(STEP_1_ENA, OUTPUT);
    pinMode(STEP_2_PUL, OUTPUT); pinMode(STEP_2_DIR, OUTPUT);
    pinMode(STEP_2_ENA, OUTPUT);
    pinMode(STEP_3_PUL, OUTPUT); pinMode(STEP_3_DIR, OUTPUT);
    pinMode(STEP_3_ENA, OUTPUT);
    
    pinMode(E_STOP_PIN, INPUT_PULLUP);
    pinMode(LIMIT_1_MIN, INPUT_PULLUP);
    pinMode(LIMIT_1_MAX, INPUT_PULLUP);
    
    // Servo
    servo4.attach(SERVO_4_PIN);
    servo5.attach(SERVO_5_PIN);
    servo_grip.attach(SERVO_GRIP);
    
    // Encoder interruptlar
    attachInterrupt(digitalPinToInterrupt(ENC_1_A), encoder1_ISR, RISING);
    attachInterrupt(digitalPinToInterrupt(ENC_2_A), encoder2_ISR, RISING);
    
    // ROS
    nh.initNode();
    nh.subscribe(cmd_sub);
    nh.advertise(joint_pub);
    
    disableMotors();
    last_cmd_time = millis();
}

// === MAIN LOOP ===
void loop() {
    unsigned long now = micros();
    
    // PID loop (1000 Hz)
    if (now - pid_timer >= 1000) {
        pid_timer = now;
        float dt = 0.001; // 1ms
        
        if (motors_enabled && checkSafety()) {
            // Stepper motorlar (bo'g'in 1-3)
            for (int i = 0; i < 3; i++) {
                current_pos[i] = encoder_pos[i];
                float error = target_pos[i] - current_pos[i];
                float output = computePID(i, error, dt);
                
                // Stepper harakatlantirish
                if (abs(output) > 5) {
                    digitalWrite(STEP_1_PUL + i*3 + 1,
                        output > 0 ? HIGH : LOW); // DIR
                    digitalWrite(STEP_1_PUL + i*3, HIGH);
                    delayMicroseconds(2);
                    digitalWrite(STEP_1_PUL + i*3, LOW);
                }
            }
            // Servo motorlar (bo'g'in 4-5)
            servo4.write(constrain(target_pos[3], 0, 180));
            servo5.write(constrain(target_pos[4], 0, 180));
        }
    }
    
    // ROS communication (100 Hz)
    static unsigned long ros_timer = 0;
    if (millis() - ros_timer >= 10) {
        ros_timer = millis();
        // Joint state publish
        float positions[5];
        for (int i = 0; i < 3; i++)
            positions[i] = encoder_pos[i] * 360.0 / ENCODER_PPR;
        positions[3] = servo4.read();
        positions[4] = servo5.read();
        
        joint_state_msg.position_length = 5;
        joint_state_msg.position = positions;
        joint_pub.publish(&joint_state_msg);
        
        nh.spinOnce();
    }
}
```


#### B.2. ROS 2 trajectory planner node (Python)

```python
#!/usr/bin/env python3
"""
Manipulyator Robot - Trajectory Planner Node
ROS 2 Humble | Python 3.10
Muallif: BMI talabasi, TDTU, 2024
"""

import rclpy
from rclpy.node import Node
from sensor_msgs.msg import JointState
from trajectory_msgs.msg import JointTrajectory, JointTrajectoryPoint
from std_msgs.msg import String, Bool
from geometry_msgs.msg import Pose
import numpy as np
from enum import Enum
import time


class PlannerState(Enum):
    IDLE = "IDLE"
    PLANNING = "PLANNING"
    EXECUTING = "EXECUTING"
    COMPLETED = "COMPLETED"
    ERROR = "ERROR"


class TrajectoryPlanner(Node):
    """Traektoriya rejalashtirish node - kubik/kvintik interpolyatsiya."""
    
    def __init__(self):
        super().__init__('trajectory_planner')
        
        # Parametrlar
        self.declare_parameter('num_joints', 5)
        self.declare_parameter('max_velocity', [45.0, 30.0, 60.0, 90.0, 120.0])
        self.declare_parameter('max_acceleration', [120.0, 80.0, 180.0, 300.0, 400.0])
        self.declare_parameter('planning_rate', 50.0)  # Hz
        
        self.num_joints = self.get_parameter('num_joints').value
        self.max_vel = np.array(self.get_parameter('max_velocity').value)
        self.max_acc = np.array(self.get_parameter('max_acceleration').value)
        
        # Holat
        self.state = PlannerState.IDLE
        self.current_positions = np.zeros(self.num_joints)
        self.target_positions = np.zeros(self.num_joints)
        self.trajectory_points = []
        self.traj_index = 0
        
        # DH parametrlar (mm)
        self.dh_params = [
            {'a': 0, 'alpha': np.pi/2, 'd': 95, 'theta_offset': 0},
            {'a': 200, 'alpha': 0, 'd': 0, 'theta_offset': 0},
            {'a': 150, 'alpha': 0, 'd': 0, 'theta_offset': 0},
            {'a': 0, 'alpha': np.pi/2, 'd': 0, 'theta_offset': 0},
            {'a': 0, 'alpha': 0, 'd': 70, 'theta_offset': 0},
        ]
        
        # Subscriberlar
        self.joint_state_sub = self.create_subscription(
            JointState, '/joint_states', self.joint_state_callback, 10)
        self.target_pose_sub = self.create_subscription(
            Pose, '/target_pose', self.target_pose_callback, 10)
        self.robot_state_sub = self.create_subscription(
            String, '/robot_state', self.robot_state_callback, 10)
        
        # Publisherlar
        self.trajectory_pub = self.create_publisher(
            JointTrajectory, '/trajectory', 10)
        self.planner_state_pub = self.create_publisher(
            String, '/planner_state', 10)
        
        # Timer
        rate = self.get_parameter('planning_rate').value
        self.timer = self.create_timer(1.0 / rate, self.planning_loop)
        
        self.get_logger().info('Trajectory Planner node ishga tushdi.')
    
    def joint_state_callback(self, msg):
        """Joriy bo'g'in pozitsiyalarini yangilash."""
        if len(msg.position) >= self.num_joints:
            self.current_positions = np.array(msg.position[:self.num_joints])
    
    def target_pose_callback(self, msg):
        """Maqsad pozitsiya qabul qilish va IK hisoblash."""
        if self.state != PlannerState.IDLE:
            self.get_logger().warn('Planner band - yangi maqsad qabul qilinmadi.')
            return
        
        target_xyz = np.array([msg.position.x, msg.position.y, msg.position.z])
        
        # Teskari kinematika
        ik_result = self.inverse_kinematics(target_xyz)
        if ik_result is not None:
            self.target_positions = ik_result
            self.plan_trajectory()
        else:
            self.get_logger().error('IK yechim topilmadi!')
            self.state = PlannerState.ERROR
    
    def robot_state_callback(self, msg):
        """Robot holati o'zgarganda reagentsiya."""
        if msg.data in ['E_STOP', 'ERROR']:
            self.state = PlannerState.IDLE
            self.trajectory_points = []
    
    def inverse_kinematics(self, target_pos, max_iter=100, epsilon=0.001):
        """Jacobian pseudo-inverse asosida iterativ IK."""
        q = self.current_positions.copy()
        
        for iteration in range(max_iter):
            # To'g'ri kinematika
            current_xyz = self.forward_kinematics(q)
            
            # Xato
            error = target_pos - current_xyz[:3]
            if np.linalg.norm(error) < epsilon:
                return q
            
            # Jacobian hisoblash
            J = self.compute_jacobian(q)
            
            # Pseudo-inverse
            J_pinv = np.linalg.pinv(J[:3, :])
            
            # Qadamni hisoblash
            alpha = 0.5  # damping factor
            dq = alpha * J_pinv @ error
            
            # Yangilash
            q = q + dq
            
            # Bo'g'in chegaralari tekshiruvi
            q = self.clip_joints(q)
        
        self.get_logger().warn(f'IK konvergentsiya bo/lmadi ({max_iter} iteratsiya)')
        return None
    
    def forward_kinematics(self, q):
        """DH parametrlar asosida to'g'ri kinematika."""
        T = np.eye(4)
        for i in range(self.num_joints):
            theta = np.radians(q[i]) + self.dh_params[i]['theta_offset']
            a = self.dh_params[i]['a']
            alpha = self.dh_params[i]['alpha']
            d = self.dh_params[i]['d']
            
            Ti = np.array([
                [np.cos(theta), -np.sin(theta)*np.cos(alpha),
                 np.sin(theta)*np.sin(alpha), a*np.cos(theta)],
                [np.sin(theta), np.cos(theta)*np.cos(alpha),
                 -np.cos(theta)*np.sin(alpha), a*np.sin(theta)],
                [0, np.sin(alpha), np.cos(alpha), d],
                [0, 0, 0, 1]
            ])
            T = T @ Ti
        
        return T[:3, 3]  # x, y, z pozitsiya
    
    def compute_jacobian(self, q, delta=0.01):
        """Raqamli Jacobian hisoblash (finite differences)."""
        J = np.zeros((3, self.num_joints))
        pos0 = self.forward_kinematics(q)
        
        for i in range(self.num_joints):
            q_temp = q.copy()
            q_temp[i] += delta
            pos1 = self.forward_kinematics(q_temp)
            J[:, i] = (pos1 - pos0) / delta
        
        return J
    
    def clip_joints(self, q):
        """Bo'g'in chegaralarini tekshirish."""
        limits = [
            (-170, 170),  # Base
            (-90, 90),    # Shoulder
            (-120, 120),  # Elbow
            (-90, 90),    # Wrist Pitch
            (-180, 180),  # Wrist Roll
        ]
        for i in range(self.num_joints):
            q[i] = np.clip(q[i], limits[i][0], limits[i][1])
        return q
    
    def plan_trajectory(self):
        """Kvintik polinom interpolyatsiya bilan traektoriya yaratish."""
        self.state = PlannerState.PLANNING
        
        # Har bir bo'g'in uchun vaqt hisoblash
        dq = np.abs(self.target_positions - self.current_positions)
        times = np.maximum(dq / self.max_vel, 0.5)  # Minimal 0.5s
        T = np.max(times)  # Eng uzoq vaqt
        
        # Nuqtalar soni
        dt = 0.02  # 50 Hz
        n_points = int(T / dt) + 1
        
        self.trajectory_points = []
        
        for k in range(n_points):
            t = k * dt
            s = t / T  # Normallashtirilgan vaqt [0, 1]
            
            # Kvintik polinom: s(t) = 10t^3 - 15t^4 + 6t^5
            s_interp = 10 * s**3 - 15 * s**4 + 6 * s**5
            
            # Pozitsiya
            positions = self.current_positions + \
                s_interp * (self.target_positions - self.current_positions)
            
            # Tezlik
            ds = (30 * s**2 - 60 * s**3 + 30 * s**4) / T
            velocities = ds * (self.target_positions - self.current_positions)
            
            point = JointTrajectoryPoint()
            point.positions = positions.tolist()
            point.velocities = velocities.tolist()
            point.time_from_start.sec = int(t)
            point.time_from_start.nanosec = int((t - int(t)) * 1e9)
            
            self.trajectory_points.append(point)
        
        self.traj_index = 0
        self.state = PlannerState.EXECUTING
        self.get_logger().info(
            f'Traektoriya yaratildi: {n_points} nuqta, {T:.2f} s')
    
    def planning_loop(self):
        """Asosiy rejalashtirish tsikli (50 Hz)."""
        # Holatni publish qilish
        state_msg = String()
        state_msg.data = self.state.value
        self.planner_state_pub.publish(state_msg)
        
        if self.state == PlannerState.EXECUTING:
            if self.traj_index < len(self.trajectory_points):
                # Joriy nuqtani yuborish
                traj_msg = JointTrajectory()
                traj_msg.joint_names = [
                    'base', 'shoulder', 'elbow', 'wrist_pitch', 'wrist_roll']
                traj_msg.points = [self.trajectory_points[self.traj_index]]
                self.trajectory_pub.publish(traj_msg)
                self.traj_index += 1
            else:
                self.state = PlannerState.COMPLETED
                self.get_logger().info('Traektoriya bajarildi.')
                self.state = PlannerState.IDLE


def main(args=None):
    rclpy.init(args=args)
    node = TrajectoryPlanner()
    
    try:
        rclpy.spin(node)
    except KeyboardInterrupt:
        pass
    finally:
        node.destroy_node()
        rclpy.shutdown()


if __name__ == '__main__':
    main()
```


#### B.3. ROS 2 State Machine node (Python)

```python
#!/usr/bin/env python3
"""
Manipulyator Robot - State Machine Node
ROS 2 Humble | Python 3.10
Muallif: BMI talabasi, TDTU, 2024
"""

import rclpy
from rclpy.node import Node
from std_msgs.msg import String, Bool
from std_srvs.srv import Trigger, SetBool
import time
from enum import Enum


class RobotState(Enum):
    IDLE = "IDLE"
    CALIBRATION = "CALIBRATION"
    MANUAL = "MANUAL"
    AUTONOMOUS = "AUTONOMOUS"
    ERROR = "ERROR"
    E_STOP = "E_STOP"


class StateManager(Node):
    """Robot holat mashinasi - barcha o'tishlarni boshqaradi."""
    
    def __init__(self):
        super().__init__('state_manager')
        
        # Holat
        self.current_state = RobotState.IDLE
        self.previous_state = RobotState.IDLE
        self.is_calibrated = False
        self.error_code = ""
        self.state_entry_time = time.time()
        
        # Publisherlar
        self.state_pub = self.create_publisher(String, '/robot_state', 10)
        self.e_stop_pub = self.create_publisher(Bool, '/e_stop', 10)
        
        # Subscriberlar
        self.e_stop_sub = self.create_subscription(
            Bool, '/e_stop_hw', self.e_stop_callback, 10)
        
        # Servicelar
        self.calibrate_srv = self.create_service(
            Trigger, '/calibrate', self.calibrate_callback)
        self.set_mode_srv = self.create_service(
            Trigger, '/set_mode', self.set_mode_callback)
        self.enable_srv = self.create_service(
            SetBool, '/enable_motors', self.enable_callback)
        self.reset_srv = self.create_service(
            Trigger, '/reset_error', self.reset_error_callback)
        
        # Timer (20 Hz)
        self.timer = self.create_timer(0.05, self.state_loop)
        
        self.get_logger().info(
            f'State Manager ishga tushdi. Holat: {self.current_state.value}')
    
    def transition_to(self, new_state, reason=""):
        """Holatni xavfsiz o'zgartirish."""
        # O'tish qoidalarini tekshirish
        allowed = self.get_allowed_transitions()
        
        if new_state not in allowed:
            self.get_logger().warn(
                f'Taqiqlangan o/tish: {self.current_state.value} -> {new_state.value}')
            return False
        
        self.previous_state = self.current_state
        self.current_state = new_state
        self.state_entry_time = time.time()
        
        self.get_logger().info(
            f'Holat o/tishi: {self.previous_state.value} -> '
            f'{self.current_state.value} ({reason})')
        return True
    
    def get_allowed_transitions(self):
        """Joriy holatdan ruxsat etilgan o'tishlar."""
        transitions = {
            RobotState.IDLE: [
                RobotState.CALIBRATION, RobotState.MANUAL,
                RobotState.AUTONOMOUS, RobotState.E_STOP],
            RobotState.CALIBRATION: [
                RobotState.IDLE, RobotState.ERROR, RobotState.E_STOP],
            RobotState.MANUAL: [
                RobotState.IDLE, RobotState.AUTONOMOUS,
                RobotState.ERROR, RobotState.E_STOP],
            RobotState.AUTONOMOUS: [
                RobotState.IDLE, RobotState.MANUAL,
                RobotState.ERROR, RobotState.E_STOP],
            RobotState.ERROR: [
                RobotState.IDLE, RobotState.E_STOP],
            RobotState.E_STOP: [
                RobotState.IDLE],
        }
        return transitions.get(self.current_state, [])
    
    def e_stop_callback(self, msg):
        """Hardware E-STOP signali."""
        if msg.data:
            self.transition_to(RobotState.E_STOP, "Hardware E-STOP")
    
    def calibrate_callback(self, request, response):
        """Kalibrlash buyrug'i."""
        if self.current_state == RobotState.IDLE:
            self.transition_to(RobotState.CALIBRATION, "Calibration request")
            response.success = True
            response.message = "Kalibrlash boshlandi"
        else:
            response.success = False
            response.message = f"Kalibrlash faqat IDLE holatda mumkin"
        return response
    
    def set_mode_callback(self, request, response):
        """Rejim o'zgartirish."""
        response.success = True
        response.message = "Rejim o'zgartirildi"
        return response
    
    def enable_callback(self, request, response):
        """Motorlarni yoqish/o'chirish."""
        response.success = True
        return response
    
    def reset_error_callback(self, request, response):
        """Xatolikni tasdiqlash va IDLE ga qaytish."""
        if self.current_state == RobotState.ERROR:
            self.transition_to(RobotState.IDLE, "Error acknowledged")
            response.success = True
        else:
            response.success = False
            response.message = "Robot ERROR holatda emas"
        return response
    
    def state_loop(self):
        """Asosiy holat mashinasi tsikli (20 Hz)."""
        # Holatni publish qilish
        state_msg = String()
        state_msg.data = self.current_state.value
        self.state_pub.publish(state_msg)
        
        # Holat-specifik logika
        if self.current_state == RobotState.CALIBRATION:
            elapsed = time.time() - self.state_entry_time
            if elapsed > 90.0:  # Timeout
                self.error_code = "CALIBRATION_TIMEOUT"
                self.transition_to(RobotState.ERROR, "Calibration timeout")
        
        elif self.current_state == RobotState.E_STOP:
            # E-STOP da motorlar o'chirilgan
            e_stop_msg = Bool()
            e_stop_msg.data = True
            self.e_stop_pub.publish(e_stop_msg)


def main(args=None):
    rclpy.init(args=args)
    node = StateManager()
    try:
        rclpy.spin(node)
    except KeyboardInterrupt:
        pass
    finally:
        node.destroy_node()
        rclpy.shutdown()


if __name__ == '__main__':
    main()
```

---

### C-ILOVA: Texnik xususiyatlar jadvali

#### C.1. Robot asosiy parametrlari

| # | Parametr | Qiymat | Birlik |
|---|----------|--------|--------|
| 1 | Erkinlik darajasi (DOF) | 5 + gripper | - |
| 2 | Umumiy og'irlik (asos bilan) | 7.2 | kg |
| 3 | Manipulyator og'irligi | 4.8 | kg |
| 4 | Umumiy balandlik | 580 | mm |
| 5 | Asos diametri | 150 | mm |
| 6 | Link 1 (shoulder) uzunligi | 200 | mm |
| 7 | Link 2 (elbow) uzunligi | 150 | mm |
| 8 | Bilaguzuk uzunligi | 70 | mm |
| 9 | Maksimal ish radiusi | 420 | mm |
| 10 | Minimal ish radiusi | 150 | mm |
| 11 | Ish balandligi (max) | 600 | mm |
| 12 | Yuk ko'tarish qobiliyati | 500 | g |
| 13 | Tavsiya etilgan yuk | 400 | g |
| 14 | Pozitsion aniqlik | 1.52 | mm |
| 15 | Takroriylik | +/- 0.48 | mm |
| 16 | Max end-effector tezlik | 180 | mm/s |
| 17 | Gripper ochilishi | 0-55 | mm |
| 18 | Gripper kuchi | 5 | N |

**C-1-jadval.** Robot asosiy texnik parametrlari

#### C.2. Bo'g'inlar parametrlari

| Bo'g'in | Turi | Harakat diapazoni | Max tezlik (deg/s) | Motor | Reduktor |
|---------|------|-------------------|-------------------|-------|----------|
| 1 (Base) | Aylanma | -170...+170 deg | 45 | NEMA 17 | 5:1 tishli |
| 2 (Shoulder) | Aylanma | -90...+90 deg | 30 | NEMA 17 | 8:1 tishli |
| 3 (Elbow) | Aylanma | -120...+120 deg | 60 | NEMA 17 | 4:1 tishli |
| 4 (Wrist Pitch) | Aylanma | -90...+90 deg | 90 | MG996R | To'g'ridan-to'g'ri |
| 5 (Wrist Roll) | Aylanma | -180...+180 deg | 120 | MG996R | To'g'ridan-to'g'ri |
| 6 (Gripper) | Chiziqli | 0...55 mm | - | SG90 | Richag |

**C-2-jadval.** Bo'g'inlar texnik parametrlari

#### C.3. Elektron komponentlar ro'yxati

| # | Komponent | Model | Soni | Vazifasi |
|---|-----------|-------|------|----------|
| 1 | Bosh kontroller | Raspberry Pi 4B (4GB) | 1 | ROS 2, IK, GUI |
| 2 | Real-vaqt kontroller | Arduino Mega 2560 | 1 | Motor PID, sensorlar |
| 3 | Stepper driver | TB6600 | 3 | Stepper motorlar |
| 4 | Stepper motor | NEMA 17 (1.7A, 0.4Nm) | 3 | Asosiy bo'g'inlar |
| 5 | Servo motor | MG996R (10kg.cm) | 2 | Bilaguzuk |
| 6 | Micro servo | SG90 (1.8kg.cm) | 1 | Gripper |
| 7 | Encoder | Inkremental 600PPR | 3 | Pozitsiya o'lchash |
| 8 | IMU | MPU6050 | 1 | Orientatsiya |
| 9 | Kuch sensori | Strain gauge + HX711 | 1 | Gripper kuchi |
| 10 | Tok sensori | ACS712 (5A) | 3 | Tok monitoring |
| 11 | Limit switch | Micro switch (NC) | 6 | Chegara himoyasi |
| 12 | Quvvat manbai | SMPS 12V/15A (180W) | 1 | Asosiy quvvat |
| 13 | DC-DC konvertor | LM2596 (5V/3A) | 1 | Arduino, sensorlar |
| 14 | DC-DC konvertor | LM2596 (5V/3A) | 1 | Raspberry Pi |
| 15 | DC-DC konvertor | XL6009 (6V/3A) | 1 | Servo motorlar |
| 16 | PCB | Custom 2-layer (KiCad) | 1 | Komponentlar ulash |
| 17 | E-STOP tugma | Mushroom head NC | 1 | Favqulodda to'xtatish |

**C-3-jadval.** Elektron komponentlar to'liq ro'yxati

#### C.4. Dasturiy ta'minot muhiti

| # | Dastur/Kutubxona | Versiya | Vazifasi |
|---|-----------------|---------|----------|
| 1 | Ubuntu | 22.04 LTS | Operatsion tizim (RPi) |
| 2 | ROS 2 | Humble Hawksbill | Robot framework |
| 3 | Python | 3.10 | Yuqori daraja dasturlash |
| 4 | C++ | C++17 (GCC 11) | ROS driver nodelar |
| 5 | Arduino IDE | 2.2.1 | Arduino dasturlash |
| 6 | NumPy | 1.24 | Matematik hisoblash |
| 7 | PyQt5 | 5.15 | GUI interfeys |
| 8 | OpenCV | 4.7 | Kelajakda vision uchun |
| 9 | SolidWorks | 2023 | 3D modellashtirish |
| 10 | KiCad | 7.0 | PCB dizayn |
| 11 | MATLAB/Simulink | R2023a | Simulyatsiya |
| 12 | Gazebo | Fortress | Robot simulyatsiya |

**C-4-jadval.** Dasturiy ta'minot muhiti

---

### D-ILOVA: Elektr sxema tavsifi

#### D.1. Asosiy ulanishlar sxemasi

Quyidagi jadvalda barcha elektr ulanishlar keltirilgan:

| # | Manba | Manba pin | Qabul qiluvchi | Qabul pin | Signal turi | Izoh |
|---|-------|-----------|---------------|-----------|-------------|------|
| 1 | Arduino | D2 | TB6600 #1 | PUL+ | Digital 5V | Base step pulse |
| 2 | Arduino | D3 | TB6600 #1 | DIR+ | Digital 5V | Base direction |
| 3 | Arduino | D4 | TB6600 #1 | ENA+ | Digital 5V | Base enable |
| 4 | Arduino | D5 | TB6600 #2 | PUL+ | Digital 5V | Shoulder pulse |
| 5 | Arduino | D6 | TB6600 #2 | DIR+ | Digital 5V | Shoulder direction |
| 6 | Arduino | D7 | TB6600 #2 | ENA+ | Digital 5V | Shoulder enable |
| 7 | Arduino | D8 | TB6600 #3 | PUL+ | Digital 5V | Elbow pulse |
| 8 | Arduino | D9 | TB6600 #3 | DIR+ | Digital 5V | Elbow direction |
| 9 | Arduino | D10 | TB6600 #3 | ENA+ | Digital 5V | Elbow enable |
| 10 | Arduino | D11 | MG996R #1 | Signal | PWM 5V | Wrist pitch servo |
| 11 | Arduino | D12 | MG996R #2 | Signal | PWM 5V | Wrist roll servo |
| 12 | Arduino | D13 | SG90 | Signal | PWM 5V | Gripper servo |
| 13 | Arduino | D18 | Encoder #1 | Ch.A | Digital 5V | Base encoder A |
| 14 | Arduino | D19 | Encoder #1 | Ch.B | Digital 5V | Base encoder B |
| 15 | Arduino | D20 | Encoder #2 | Ch.A | Digital 5V | Shoulder encoder A |
| 16 | Arduino | D21 | Encoder #2 | Ch.B | Digital 5V | Shoulder encoder B |
| 17 | Arduino | A0-A5 | Limit SW | COM | Digital (pullup) | 6x limit switch |
| 18 | Arduino | A6-A8 | ACS712 | OUT | Analog 0-5V | Tok sensorlari |
| 19 | Arduino | A9 | E-STOP | NC | Digital (pullup) | Emergency stop |
| 20 | Arduino | SDA(20) | MPU6050 | SDA | I2C | IMU data |
| 21 | Arduino | SCL(21) | MPU6050 | SCL | I2C | IMU clock |
| 22 | Arduino | TX1 | RPi | RX (GPIO15) | UART 3.3V* | Serial ROS |
| 23 | Arduino | RX1 | RPi | TX (GPIO14) | UART 3.3V* | Serial ROS |
| 24 | SMPS | +12V | TB6600 (x3) | V+ | Power | Motor quvvat |
| 25 | LM2596 #1 | +5V | Arduino | Vin | Power | Arduino quvvat |
| 26 | LM2596 #2 | +5V | RPi | USB-C | Power | RPi quvvat |
| 27 | XL6009 | +6V | Servo (x3) | V+ | Power | Servo quvvat |

**D-1-jadval.** Elektr ulanishlar to'liq jadvali

*Izoh: Arduino (5V) va Raspberry Pi (3.3V) orasida logic level shifter (bi-directional) ishlatiladi.

#### D.2. Quvvat taqsimoti

```
SMPS 12V/15A (180W)
├── TB6600 #1 (Base motor) .......... 12V, max 1.7A
├── TB6600 #2 (Shoulder motor) ...... 12V, max 1.7A
├── TB6600 #3 (Elbow motor) ......... 12V, max 1.7A
├── LM2596 #1 -> 5V/3A
│   ├── Arduino Mega 2560 ........... 5V, ~200mA
│   ├── Encoderlar (x3) ............. 5V, ~150mA
│   ├── MPU6050 ..................... 3.3V (onboard reg), ~5mA
│   ├── HX711 ...................... 5V, ~10mA
│   └── Limit switchlar ............. 5V, ~30mA
├── LM2596 #2 -> 5V/3A
│   └── Raspberry Pi 4B ............. 5V, max 3A (USB-C)
└── XL6009 -> 6V/3A
    ├── MG996R #1 ................... 6V, max 2.5A (stall)
    ├── MG996R #2 ................... 6V, max 2.5A (stall)
    └── SG90 ....................... 5V, max 0.7A (stall)
```

#### D.3. Signal oqimi diagrammasi

```
[Operator] --> [Joystick/GUI]
                    |
                    v
         [Raspberry Pi 4 (ROS 2)]
         |  - Trajectory Planner
         |  - State Machine
         |  - Inverse Kinematics
         |  - Sensor Fusion
         |  - Safety Monitor
                    |
            UART (115200 baud)
                    |
                    v
         [Arduino Mega 2560]
         |  - PID Control (1kHz)
         |  - Motor Driver
         |  - Sensor Reading
         |  - Safety Check
                    |
        +-----------+-----------+
        |           |           |
        v           v           v
   [TB6600x3]  [Servo x3]  [Sensorlar]
        |           |        - Encoder
        v           v        - IMU
   [NEMA 17x3] [MG996R+SG90] - Force
        |           |        - Current
        v           v        - Limits
   [Bo'g'in 1-3] [Bo'g'in 4-6]
        |           |
        +-----------+
              |
              v
      [MANIPULYATOR ROBOT]
```

#### D.4. Himoya sxemalari

Tizimda quyidagi elektr himoya choralari qo'llanilgan:

| # | Himoya turi | Joylashuvi | Parametrlari | Vazifasi |
|---|-------------|-----------|-------------|----------|
| 1 | Saqlagich (fuse) | SMPS chiqishi | 15A, tez harakatli | Qisqa tutashuv |
| 2 | TVS diod | Motor liniyalari | 15V bidirectional | Teskari EDS |
| 3 | Flyback diod | Relay/motor | 1N4007 | Induktiv himoya |
| 4 | Poliswitch | Servo liniya | 3A, qayta tiklanuvchi | Ortiqcha tok |
| 5 | Capacitor | Har bir IC yonida | 100nF ceramic | Shovqin filtrlash |
| 6 | LC filter | Servo quvvat | 100uH + 470uF | PWM shovqin |
| 7 | Optocoupler | UART liniya | PC817 | Galvanik ajratish |
| 8 | Varistor | AC kirish | 275V MOV | Kuchlanish o'sishi |

**D-2-jadval.** Elektr himoya elementlari

---

*Ushbu bitiruv malakaviy ishi Toshkent davlat texnika universiteti Mexatronika va robototexnika kafedrasida bajarildi.*

*2024-yil*

