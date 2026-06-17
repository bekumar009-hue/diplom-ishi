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

Ushbu bitiruv malakaviy ishi avtanom va qo'lda boshqariluvchi manipulyator robot konstruksiyasini ishlab chiqishga bag'ishlangan. Bitiruv malakaviy ishida 5 darajali erkinlikka (5-DOF) ega bo'lgan manipulyator robotning mexanik konstruksiyasi loyihalandi, uning boshqaruv tizimi tashkil etildi va ishlaydigan prototip yig'ildi.

Ishning asosiy maqsadi - sanoat va ta'lim sohasida qo'llanilishi mumkin bo'lgan, ikki rejimda (avtanom va qo'lda) ishlash qobiliyatiga ega manipulyator robot konstruksiyasini ishlab chiqishdir. Robot konstruksiyasining mexanik qismi SolidWorks dasturida 3D modellashtirilgan, bo'g'inlarning mustahkamligi tekshirilgan. Boshqaruv tizimi Raspberry Pi 4 mikrokompyuteri va Arduino Mega 2560 mikrokontrolleri kombinatsiyasida qurilgan.

Yig'ilgan prototipni sinovdan o'tkazish natijalari shuni ko'rsatdiki, ishlab chiqilgan konstruksiya 500 g gacha yukni ko'tarib, taxminan 1.5 mm aniqlikda va 180 mm/s tezlikda ishlash qobiliyatiga ega. Ish yakunida dastlabki konstruksiyaga bir qator o'zgartirishlar kiritildi va konstruksiyaning yakuniy ko'rinishi shakllantirildi.

**Kalit so'zlar:** manipulyator robot, mexatronika, konstruksiya, avtanom boshqaruv, kinematika, aktuator, Arduino, Raspberry Pi, 3D modellashtirish.

---

### Аннотация (на русском языке)

Данная выпускная квалификационная работа посвящена разработке конструкции манипуляторного робота с автономным и ручным управлением. В работе спроектирована механическая конструкция манипуляторного робота с 5 степенями свободы (5-DOF), организована система управления и собран действующий прототип.

Основная цель работы - разработка конструкции манипуляторного робота, способного работать в двух режимах (автономном и ручном), применимого в промышленности и образовании. Механическая часть конструкции смоделирована в программе SolidWorks, проверена прочность звеньев. Система управления построена на сочетании микрокомпьютера Raspberry Pi 4 и микроконтроллера Arduino Mega 2560.

Результаты испытаний собранного прототипа показали, что разработанная конструкция способна поднимать груз до 500 г, работать с точностью около 1.5 мм и скоростью 180 мм/с. По итогам работы в первоначальную конструкцию был внесён ряд изменений и сформирован окончательный вид конструкции.

**Ключевые слова:** манипуляторный робот, мехатроника, конструкция, автономное управление, кинематика, привод, Arduino, Raspberry Pi, 3D-моделирование.

---

### Annotation (in English)

This graduation qualification work is dedicated to the development of a manipulator robot construction with autonomous and manual control. In this work, the mechanical construction of a 5 degrees-of-freedom (5-DOF) manipulator robot was designed, its control system was organized, and a working prototype was assembled.

The main objective of the work is to develop the construction of a manipulator robot capable of operating in two modes (autonomous and manual), applicable in industry and education. The mechanical part of the construction was 3D modeled in SolidWorks, and the strength of the links was verified. The control system is built on a combination of a Raspberry Pi 4 microcomputer and an Arduino Mega 2560 microcontroller.

The test results of the assembled prototype showed that the developed construction is capable of lifting loads up to 500 g and operating with an accuracy of about 1.5 mm and a speed of 180 mm/s. As a result of the work, a number of changes were made to the initial construction, and the final form of the construction was shaped.

**Keywords:** manipulator robot, mechatronics, construction, autonomous control, kinematics, actuator, Arduino, Raspberry Pi, 3D modeling.

---

\newpage

## MUNDARIJA

| № | Bo'lim nomi | Bet |
|---|-------------|-----|
| | ANNOTATSIYA | 2 |
| | MUNDARIJA | 5 |
| | KIRISH | 6 |
| **I** | **TAHLILIY QISM** | **11** |
| 1.1 | Manipulyator robotlar haqida umumiy ma'lumot va qo'llanilish sohalari | 11 |
| 1.2 | Mavjud manipulyator robot konstruksiyalari va ularning tahlili | 16 |
| 1.3 | Loyihaga qo'yilgan talablar va tanlangan yo'nalish | 23 |
| **II** | **MANIPULYATOR ROBOT KONSTRUKSIYASINI ISHLAB CHIQISH** | **27** |
| 2.1 | Konstruksiyaning umumiy tuzilishi va kinematik sxema | 27 |
| 2.2 | Bo'g'inlar va zveno o'lchamlarini loyihalash | 32 |
| 2.3 | Konstruktiv materiallarni tanlash | 37 |
| 2.4 | Aktuatorlar va uzatmalarni tanlash | 41 |
| 2.5 | Bo'g'inlar mustahkamligini tekshirish | 46 |
| 2.6 | 3D modellashtirish va yig'ish ketma-ketligi | 50 |
| 2.7 | Boshqaruv tizimini tashkil etish | 54 |
| **III** | **NATIJALAR VA YAKUNIY KONSTRUKSIYA** | **59** |
| 3.1 | Yig'ilgan prototip tavsifi | 59 |
| 3.2 | Sinov natijalari | 62 |
| 3.3 | Konstruksiyada kiritilgan o'zgarishlar va yakuniy ko'rinish | 66 |
| | XULOSA | 70 |
| | FOYDALANILGAN ADABIYOTLAR RO'YXATI | 72 |
| | ILOVALAR | 75 |

---

\newpage

## KIRISH

### Mavzuning dolzarbligi

Zamonaviy sanoat va texnologiyalar rivojlanishining hozirgi bosqichida robototexnika va avtomatlashtirish tizimlari muhim ahamiyat kasb etmoqda. Jahon miqyosida sanoat robotlari soni yildan-yilga barqaror o'sib bormoqda va Xalqaro Robototexnika Federatsiyasi (IFR) ma'lumotlariga ko'ra, dunyoda faoliyat ko'rsatayotgan sanoat robotlari soni millionlab donaga yetdi. Bu ko'rsatkich robototexnika sohasining jadal rivojlanayotganligidan dalolat beradi va kelajakda bu yo'nalishga bo'lgan ehtiyoj yanada ortishini ko'rsatadi.

Manipulyator robotlar sanoat ishlab chiqarishining turli sohalarida - avtomobilsozlik, elektronika yig'ish, oziq-ovqat sanoati, farmatsevtika va boshqa ko'plab tarmoqlarda keng qo'llanilmoqda. Ular mahsulot sifatini oshirish, ishlab chiqarish unumdorligini ko'paytirish va insonlar uchun xavfli yoki bir xil takrorlanadigan operatsiyalarni bajarishda muhim o'rin tutadi. Shu bilan birga, ta'lim sohasida ham robototexnika laboratoriyalari talabalarga amaliy ko'nikmalarni egallashda zarur vosita bo'lib xizmat qilmoqda.

O'zbekiston Respublikasining "Raqamli O'zbekiston - 2030" strategiyasi doirasida robototexnika va sun'iy intellekt texnologiyalarini joriy etishga alohida e'tibor qaratilmoqda. Mamlakatimizda sanoat robotlarini ishlab chiqish va qo'llash bo'yicha amaliy ishlarni olib borish zarurati ortib bormoqda. Aynan shu jihatdan, mahalliy sharoitlarga moslashtirilgan, arzon narxli va ko'p funksiyali manipulyator robot konstruksiyasini ishlab chiqish dolzarb masala hisoblanadi.

Hozirgi vaqtda mavjud sanoat robotlari (ABB, KUKA, FANUC, Universal Robots kabi kompaniyalar ishlab chiqargan) yuqori narxga ega bo'lib, kichik va o'rta korxonalar hamda ta'lim muassasalari uchun qulay emas. Bundan tashqari, ular ko'pincha faqat bitta rejimda (avtanom yoki qo'lda) ishlashga mo'ljallangan. Shu sababli, ikkala rejimni birlashtirgan, nisbatan arzon va oson topiladigan komponentlardan tashkil topgan manipulyator robot konstruksiyasini ishlab chiqish amaliy jihatdan muhim ahamiyatga ega.

Ikki rejimli (avtanom va qo'lda) boshqaruvning dolzarbligi quyidagilar bilan asoslanadi: avtanom rejim takrorlanuvchi vazifalarni yuqori aniqlik va tezlikda bajarish imkonini beradi; qo'lda boshqaruv rejimi esa yangi vazifalarni o'rgatish, nozik operatsiyalarni bajarish va favqulodda holatlarda xavfsiz to'xtatish imkoniyatini ta'minlaydi. Ikkala rejim o'rtasidagi uzluksiz o'tish operator samaradorligini oshiradi va konstruksiyaning qo'llanish doirasini kengaytiradi.

### Ishning maqsadi

Bitiruv malakaviy ishining asosiy maqsadi - avtanom va qo'lda boshqarish rejimlarida ishlash qobiliyatiga ega, 5 darajali erkinlikka (5-DOF) ega bo'lgan manipulyator robot konstruksiyasini loyihalash, ishlab chiqish va uning ishlaydigan prototipini yig'ishdan iborat.

Ushbu maqsadga erishish uchun quyidagi asosiy texnik ko'rsatkichlar belgilab olindi: pozitsiyalash aniqligi taxminan 0,5 mm darajasida; yuk ko'tarish qobiliyati 500 g gacha; ishlash zonasi radiusi 400 mm; maksimal harakatlanish tezligi 200 mm/s; ikki boshqaruv rejimi - avtanom va qo'lda (joystick va grafik interfeys orqali).

### Ishning vazifalari

Belgilangan maqsadga erishish uchun quyidagi vazifalar qo'yildi:

1. Manipulyator robotlarning mavjud turlari va konstruksiyalarini o'rganib chiqish, ilgari amalga oshirilgan shunga o'xshash ishlarni tahlil qilish, ularning afzalliklari va kamchiliklarini aniqlash;
2. 5 darajali erkinlikka ega manipulyator robotning kinematik sxemasini ishlab chiqish va konstruksiyaning umumiy tuzilishini belgilash;
3. Robot konstruksiyasining mexanik qismini loyihalash - bo'g'in o'lchamlarini aniqlash, konstruktiv materiallarni tanlash va bo'g'inlarning mustahkamligini tekshirish;
4. Bo'g'inlar uchun mos aktuatorlar va uzatmalarni tanlash;
5. Robot konstruksiyasining 3D modelini yaratish va yig'ish ketma-ketligini ishlab chiqish;
6. Ikki darajali boshqaruv tizimini (Raspberry Pi va Arduino) tashkil etish hamda avtanom va qo'lda boshqarish rejimlarini amalga oshirish;
7. Prototipni yig'ish, sinovdan o'tkazish va olingan natijalarni tahlil qilish;
8. Ish jarayonida konstruksiyaga kiritilgan o'zgarishlarni umumlashtirib, yakuniy konstruksiyani shakllantirish.

### Ishning ob'ekti va predmeti

**Ishning ob'ekti** - 5 darajali erkinlikka ega bo'lgan artikulyatsiyalangan (bo'g'inli) tipdagi manipulyator robot.

**Ishning predmeti** - manipulyator robotning mexanik konstruksiyasini loyihalash jarayoni, bo'g'inlar, materiallar va aktuatorlarni tanlash hamda boshqaruv tizimi bilan birgalikda yakuniy konstruksiyani shakllantirish masalalari.

### Ishning amaliy ahamiyati va yangiligi

Ishlab chiqilgan manipulyator robot konstruksiyasi quyidagi sohalarda amaliy qo'llanilishi mumkin: oliy ta'lim muassasalarining robototexnika va mexatronika laboratoriyalarida o'quv vositasi sifatida; kichik hajmdagi ishlab chiqarish liniyalarida yig'ish, saralash va materiallarni ko'chirish operatsiyalarini avtomatlashtirishda; yangi g'oyalarni amalda sinab ko'rish uchun arzon va moslashuvchan platforma sifatida.

Ishning yangiligi shundaki, mahalliy sharoitda oson topiladigan komponentlar va 3D bosib chiqarish texnologiyasi asosida, avtanom hamda qo'lda boshqarish rejimlarini birlashtirgan, arzon narxli manipulyator robot konstruksiyasi ishlab chiqildi. Konstruksiyada alyuminiy qotishma va plastik elementlar oqilona uyg'unlashtirilib, og'irlik va mustahkamlik o'rtasida maqbul nisbatga erishildi.

### Ishda qo'llanilgan usullar

Ishda quyidagi usullardan foydalanildi: nazariy yondashuv (kinematika asoslari va konstruksiyalash usullari); kompyuterli modellashtirish (SolidWorks dasturida 3D model yaratish va bo'g'inlar mustahkamligini tekshirish); amaliy-eksperimental usul (prototipni yig'ish, sinovdan o'tkazish va o'lchash); taqqoslash usuli (mavjud konstruksiyalar bilan solishtirib baholash).

### Ishning tuzilmasi

Bitiruv malakaviy ishi kirish, uchta bob, xulosa, foydalanilgan adabiyotlar ro'yxati va ilovalardan tashkil topgan.

**Kirish** qismida mavzuning dolzarbligi, ishning maqsadi va vazifalari, ob'ekti va predmeti, amaliy ahamiyati hamda qo'llanilgan usullar bayon etilgan.

**I bob** - "Tahliliy qism" - manipulyator robotlar haqida umumiy ma'lumot, ilgari amalga oshirilgan shunga o'xshash ishlar va mavjud konstruksiyalarning tahlili hamda loyihaga qo'yilgan talablar keltirilgan.

**II bob** - "Manipulyator robot konstruksiyasini ishlab chiqish" - konstruksiyaning umumiy tuzilishi, bo'g'inlar, materiallar va aktuatorlarni tanlash, mustahkamlikni tekshirish, 3D modellashtirish va boshqaruv tizimini tashkil etish yoritilgan.

**III bob** - "Natijalar va yakuniy konstruksiya" - yig'ilgan prototip, sinov natijalari hamda ish jarayonida konstruksiyaga kiritilgan o'zgarishlar va yakuniy ko'rinish bayon etilgan.

**Xulosa** qismida ish bo'yicha asosiy natijalar umumlashtirilgan va takliflar berilgan.

---

\newpage

## I BOB. TAHLILIY QISM

### 1.1. Manipulyator robotlar haqida umumiy ma'lumot va qo'llanilish sohalari

Manipulyator robot - bu inson qo'lining harakatlarini eslatuvchi, ketma-ket ulangan bo'g'inlardan tashkil topgan mexanik tizim bo'lib, fazoda turli ob'ektlarni ushlash, ko'chirish va kerakli holatga keltirish uchun mo'ljallangan. Uning tuzilishi odatda asos (baza), ketma-ket ulangan harakatlanuvchi zvenolar va ularning uchidagi ishchi organ - gripper yoki maxsus asbobdan iborat bo'ladi. Har bir bo'g'in alohida aktuator (motor) yordamida harakatga keltiriladi va shu tariqa robot o'z ishchi organini kerakli nuqtaga olib bora oladi.

Manipulyatorning eng muhim tavsiflaridan biri uning erkinlik darajasi (Degrees of Freedom - DOF) hisoblanadi. Erkinlik darajasi - bu robotning mustaqil harakatlana oladigan o'qlari soni. Fazoda biror ob'ektning to'liq holatini (uch o'qdagi joylashuvi va uch o'qdagi orientatsiyasini) tavsiflash uchun olti darajali erkinlik kerak bo'ladi. Biroq ko'pgina amaliy vazifalar uchun to'rt yoki besh darajali erkinlik ham yetarli bo'lib, bu konstruksiyani soddalashtiradi va arzonlashtiradi.

Konstruktiv tuzilishiga ko'ra manipulyator robotlar bir necha asosiy turga ajratiladi. Dekart (kartezian) tipidagi robotlar uch o'zaro perpendikulyar chiziqli o'q bo'ylab harakatlanadi va yuqori aniqlikka ega bo'ladi, ammo ishlash zonasi cheklangan. Silindrik va sferik tipdagi robotlar aylanma va chiziqli harakatlarni birlashtiradi. SCARA tipidagi robotlar yig'ish operatsiyalari uchun qulay bo'lib, gorizontal tekislikda tez harakatlanadi. Eng keng tarqalgan tur - artikulyatsiyalangan (bo'g'inli) robotlar bo'lib, ular faqat aylanma bo'g'inlardan tashkil topgan va inson qo'liga eng yaqin harakat imkoniyatini beradi. Aynan shu tur eng katta moslashuvchanlikni ta'minlagani uchun sanoatda keng qo'llaniladi.

Manipulyator robotlarning qo'llanilish sohalari nihoyatda keng. Avtomobilsozlik sanoatida ular payvandlash, bo'yash va detallarni yig'ish ishlarini bajaradi. Elektronika ishlab chiqarishda mayda detallarni yuqori aniqlik bilan joylashtirishda foydalaniladi. Oziq-ovqat va farmatsevtika sanoatida mahsulotlarni saralash va qadoqlash uchun qo'llaniladi. Omborxonalarda yuklarni ko'chirish va saralash vazifalarini bajaradi. Bularning barchasida manipulyator robotning asosiy afzalligi - charchamasdan, bir xil aniqlik bilan, tez va uzoq vaqt davomida ishlay olishidir.

So'nggi yillarda manipulyator robotlarning ta'lim va ilmiy maqsadlardagi ahamiyati ham sezilarli darajada oshdi. Universitetlar va texnik kollejlarda talabalar manipulyator robotlar yordamida kinematika, boshqaruv nazariyasi, sensorlar va dasturlash asoslarini amaliy o'rganadilar. Bunday maqsadlar uchun qimmat sanoat robotlarini sotib olish har doim ham mumkin emas, shuning uchun arzon, ochiq va oson moslashtiriladigan konstruksiyalarga ehtiyoj katta. Ushbu bitiruv malakaviy ishida aynan shunday - ta'lim va kichik amaliy vazifalar uchun mos, arzon manipulyator robot konstruksiyasini ishlab chiqish ko'zda tutilgan.

Manipulyator robot konstruksiyasini ishlab chiqishda bir necha asosiy talab hisobga olinadi. Birinchidan, konstruksiya o'z og'irligini va ko'tariladigan yukni bardosh bera oladigan darajada mustahkam bo'lishi kerak. Ikkinchidan, u imkon qadar yengil bo'lishi lozim, chunki ortiqcha og'irlik kuchliroq va qimmatroq motorlarni talab qiladi. Uchinchidan, bo'g'inlardagi harakat aniq va takrorlanuvchan bo'lishi shart. Ushbu uchta talab ko'pincha bir-biriga zid bo'lib, konstruktor ularning o'rtasida maqbul yechim topishi kerak bo'ladi. Aynan shu muvozanatni topish konstruksiyani ishlab chiqishning eng muhim vazifasidir.

### 1.2. Mavjud manipulyator robot konstruksiyalari va ularning tahlili

Manipulyator robot konstruksiyasini ishlab chiqishdan oldin, bu sohada ilgari amalga oshirilgan ishlarni va mavjud yechimlarni o'rganib chiqish muhim ahamiyatga ega. Bu, bir tomondan, mavjud konstruksiyalarning kuchli tomonlaridan foydalanish, ikkinchi tomondan esa ularning kamchiliklarini takrorlamaslik imkonini beradi. Quyida sanoat va ta'lim sohasidagi eng mashhur manipulyator robot konstruksiyalari hamda ularning o'ziga xos jihatlari ko'rib chiqiladi.

Yetakchi sanoat robotlari orasida ABB, KUKA va FANUC kompaniyalarining mahsulotlari alohida o'rin tutadi. Bu kompaniyalar ishlab chiqaradigan artikulyatsiyalangan robotlar olti darajali erkinlikka ega bo'lib, yuqori aniqlik (ko'pincha 0,1 mm dan yaxshiroq) va katta yuk ko'tarish qobiliyati bilan ajralib turadi. Ularning konstruksiyasi quyma alyuminiy va po'lat korpuslardan tashkil topgan, harakat esa kuchli servomotorlar va aniq reduktorlar (masalan, harmonik uzatmalar) orqali amalga oshiriladi. Ushbu robotlar nihoyatda ishonchli va uzoq muddat ishlaydi, biroq narxi o'n minglab dollarni tashkil etadi va yopiq, ya'ni foydalanuvchi tomonidan o'zgartirib bo'lmaydigan dasturiy ta'minotga ega. Bu esa ularni ta'lim muassasalari va kichik korxonalar uchun amalda yaroqsiz qiladi. Ushbu konstruksiyalardan asosiy o'rganiladigan jihat - bu zvenolarning mustahkam va aniq tayyorlanishi hamda o'z-o'zini tormozlaydigan uzatmalardan foydalanishdir.

Universal Robots kompaniyasining hamkor (kollaborativ) robotlari boshqacha yondashuvni namoyish etadi. Ular inson bilan yonma-yon, xavfsiz ishlash uchun mo'ljallangan bo'lib, nisbatan yengil va xavfsiz konstruksiyaga ega. Biroq ular ham qimmat va asosan sanoatga yo'naltirilgan. Bu konstruksiyalardan og'irlikni kamaytirish va xavfsizlikni ta'minlash bo'yicha foydali yechimlarni o'rganish mumkin.

Ta'lim va havaskorlik sohasida bir qator arzon manipulyator konstruksiyalari mavjud bo'lib, ushbu ish uchun ular ayniqsa qiziqarli. uArm Swift Pro - kompakt, to'rt darajali erkinlikka ega stol usti roboti bo'lib, yig'ish va oddiy ko'chirish vazifalari uchun mo'ljallangan. U arzon va foydalanish oson, biroq erkinlik darajasi cheklangan va yuk ko'tarish qobiliyati past. Dobot Magician ham shunga o'xshash to'rt darajali stol usti roboti bo'lib, ta'lim sohasida keng tarqalgan; uning konstruksiyasi mustahkam, ammo dasturiy ta'minoti to'liq ochiq emas. Niryo One esa olti darajali, to'liq ochiq kodli va 3D bosib chiqarilgan qismlardan tashkil topgan ta'lim roboti hisoblanadi; u moslashuvchan, lekin yuk ko'tarish qobiliyati cheklangan va narxi ancha yuqori.

Yuqorida sanab o'tilgan konstruksiyalarni tahlil qilish shuni ko'rsatadiki, ta'lim va kichik amaliy vazifalar uchun mo'ljallangan robotlarda ko'pincha ikki muammo kuzatiladi. Birinchisi - erkinlik darajasining cheklanganligi (ko'pchilik arzon robotlar atigi to'rt o'qqa ega), bu esa robot bajara oladigan vazifalar doirasini toraytiradi. Ikkinchisi - boshqaruv tizimining yopiqligi yoki bitta rejim bilan cheklanganligi, ya'ni ko'pchilik konstruksiyalar yoki faqat avtanom, yoki faqat qo'lda boshqarishga mo'ljallangan.

Bundan tashqari, so'nggi yillarda universitetlar va havaskorlar tomonidan 3D bosib chiqarish texnologiyasi yordamida tayyorlanadigan ochiq konstruksiyalar keng tarqaldi. Bunday loyihalarda zvenolarning katta qismi plastikdan bosib chiqariladi, harakat uchun esa arzon qadamli (stepper) yoki hobby servo motorlardan foydalaniladi. Bu yondashuvning afzalligi - juda arzonligi va istalgan vaqtda zaxira qismni qayta tayyorlash imkoniyatidir. Kamchiligi esa plastik zvenolarning mustahkamligi va aniqligi cheklangani hisoblanadi. Ushbu ishda aynan shu yondashuv asos qilib olindi, biroq eng ko'p yuklanadigan zvenolar plastik o'rniga alyuminiy qotishmadan tayyorlanishi ko'zda tutildi - bu mustahkamlikni oshirishga xizmat qiladi.

Mavjud konstruksiyalarni o'rganish natijasida quyidagi xulosalarga kelindi. Sanoat robotlari yuqori sifat va aniqlikni ta'minlaydi, ammo qimmat va yopiq. Arzon ta'lim robotlari esa qulay va ochiq, biroq ko'pincha erkinlik darajasi yetarli emas va faqat bitta boshqaruv rejimiga ega. Demak, ushbu ishda ishlab chiqiladigan konstruksiya quyidagi bo'shliqni to'ldirishi kerak: u arzon va ochiq bo'lib qolgan holda, beshta erkinlik darajasiga ega bo'lishi, alyuminiy va plastik elementlarning uyg'unligi hisobiga yetarli mustahkamlikni ta'minlashi va ikki (avtanom hamda qo'lda) boshqaruv rejimini birlashtirishi lozim.

### 1.3. Loyihaga qo'yilgan talablar va tanlangan yo'nalish

Yuqoridagi tahlil natijalariga asoslanib, ishlab chiqiladigan manipulyator robot konstruksiyasiga qator aniq talablar belgilab olindi. Bu talablar konstruksiyani loyihalash jarayonida asosiy mezon vazifasini bajaradi va ish yakunida olingan natijalarni baholash uchun o'lchov bo'lib xizmat qiladi.

Funksional talablar quyidagicha belgilandi. Robot beshta erkinlik darajasiga (5-DOF) ega bo'lishi va shu tariqa ko'pchilik ko'chirish hamda saralash vazifalarini bajara olishi kerak. U ikki rejimda - avtanom (oldindan belgilangan harakatlarni mustaqil bajarish) va qo'lda (operator tomonidan joystick yoki grafik interfeys orqali boshqarish) ishlay olishi lozim. Ishchi organ sifatida ob'ektlarni ushlay oladigan gripper o'rnatilishi ko'zda tutildi.

Texnik (konstruktiv) talablar sifatida quyidagi ko'rsatkichlar qabul qilindi: yuk ko'tarish qobiliyati 500 g gacha; ishlash zonasining radiusi taxminan 400 mm; pozitsiyalash aniqligi 0,5 mm atrofida; harakatlanish tezligi 200 mm/s gacha. Konstruksiyaning umumiy og'irligi imkon qadar kichik bo'lishi, shu bilan birga bo'g'inlar belgilangan yukni xavfsiz ko'tara olishi talab etildi.

Iqtisodiy va texnologik talablar ham muhim o'rin tutdi. Konstruksiya mahalliy bozorda oson topiladigan, arzon komponentlardan tashkil topishi lozim. Murakkab va qimmat detallar o'rniga 3D bosib chiqarish texnologiyasidan keng foydalanish ko'zda tutildi. Boshqaruv tizimi ochiq platformalar (Arduino va Raspberry Pi) asosida qurilishi belgilandi, bu esa tizimni keyinchalik kengaytirish va o'zgartirish imkonini beradi.

Ushbu talablardan kelib chiqib, konstruksiyaning umumiy yo'nalishi tanlandi. Robot tipi sifatida artikulyatsiyalangan (bo'g'inli) tuzilma tanlandi, chunki u eng katta moslashuvchanlikni ta'minlaydi va inson qo'liga yaqin harakat imkoniyatini beradi. Erkinlik darajasi sifatida besh tanlandi: bu olti darajali konstruksiyaga nisbatan soddaroq va arzonroq bo'lib, ko'pchilik amaliy vazifalar uchun yetarli hisoblanadi. Materiallar sifatida eng ko'p yuklanadigan zvenolar uchun alyuminiy qotishma, kam yuklanadigan va murakkab shaklli qismlar uchun esa 3D bosib chiqariladigan plastik tanlandi. Harakatlantirgich sifatida arzon qadamli motorlar va servo motorlardan foydalanish ko'zda tutildi. Boshqaruv esa ikki darajali - yuqori darajada Raspberry Pi, past darajada esa Arduino - tarzda tashkil etilishi belgilandi.

Shunday qilib, birinchi bobda manipulyator robotlar haqida umumiy ma'lumot berildi, ilgari amalga oshirilgan ishlar va mavjud konstruksiyalar tahlil qilindi hamda ularning afzalliklari va kamchiliklari aniqlandi. Tahlil natijasida ishlab chiqiladigan konstruksiya egallashi kerak bo'lgan o'rin belgilandi va loyihaga aniq talablar qo'yildi. Keyingi bobda ushbu talablar asosida manipulyator robot konstruksiyasini ishlab chiqish jarayoni batafsil bayon etiladi.

---

\newpage

## II BOB. MANIPULYATOR ROBOT KONSTRUKSIYASINI ISHLAB CHIQISH

### 2.1. Konstruksiyaning umumiy tuzilishi va kinematik sxema

Manipulyator robot konstruksiyasini ishlab chiqish uning umumiy tuzilishini va kinematik sxemasini belgilashdan boshlanadi. Kinematik sxema - bu robotning qanday bo'g'inlardan tashkil topgani, ular bir-biriga qanday ulangani va har bir bo'g'in qaysi o'q atrofida harakatlanishini ko'rsatuvchi asosiy chizmadir. Aynan shu sxema keyingi barcha loyihalash ishlari uchun asos bo'lib xizmat qiladi.

Birinchi bobda asoslangani kabi, ushbu ishda artikulyatsiyalangan tipdagi, beshta erkinlik darajasiga ega konstruksiya tanlandi. Robotning kinematik zanjiri quyidagi ketma-ketlikdan iborat: asos (baza) - yelka - tirsak - bilak - kaft, va uning uchida ishchi organ - gripper joylashgan. Bu tuzilma inson qo'lining tuzilishini eslatadi: baza yelkaning aylanishini, yelka va tirsak asosiy yetishni, bilak va kaft esa ishchi organning aniq orientatsiyasini ta'minlaydi.

Har bir bo'g'in aylanma (revolute) turdagi bo'lib, ma'lum bir o'q atrofida burchak harakatini bajaradi. Birinchi bo'g'in - baza - vertikal o'q atrofida aylanib, butun qo'lni gorizontal tekislikda yo'naltiradi va uning aylanish diapazoni keng (taxminan -180° dan +180° gacha) qilib belgilandi. Ikkinchi bo'g'in - yelka - gorizontal o'q atrofida harakatlanib, qo'lni yuqoriga ko'taradi va tushiradi; bu bo'g'in eng katta yuklanishga duchor bo'ladi. Uchinchi bo'g'in - tirsak - yelkaga o'xshash gorizontal o'q atrofida harakatlanib, yetish masofasini ta'minlaydi. To'rtinchi bo'g'in - bilak - ishchi organning og'ish (pitch) burchagini, beshinchi bo'g'in - kaft - esa uning aylanishini (roll) boshqaradi. Beshta bo'g'inning birgalikdagi harakati ishchi organni ishlash zonasi ichidagi istalgan nuqtaga kerakli orientatsiyada olib borish imkonini beradi.

Konstruksiyaning umumiy o'lchamlari belgilangan ishlash zonasi radiusi (taxminan 400 mm) dan kelib chiqib aniqlandi. Robotning egilmasdan to'liq cho'zilgan holatdagi maksimal yetishi yelka, tirsak, bilak va kaft zvenolari uzunliklarining yig'indisiga teng bo'ladi. Amaliyotda esa robot hech qachon to'liq cho'zilgan holatda ishlatilmaydi, chunki bunday holatda bo'g'inlar maxsus (singulyar) vaziyatga tushib qoladi va aniq boshqarib bo'lmaydi. Shu sababli zveno uzunliklari to'liq cho'zilgan yetish belgilangan ishlash radiusidan biroz katta bo'ladigan qilib tanlandi, bu esa amaliy ishlash zonasida bo'g'inlar maxsus vaziyatlardan uzoqda ishlashini ta'minlaydi.

Erkinlik darajasi sonini tanlashda muhim qaror qabul qilindi. Olti darajali erkinlik fazoda istalgan holat va orientatsiyani ta'minlasa-da, qo'shimcha bo'g'in qo'shimcha motor, kuchaytirilgan konstruksiya va murakkabroq boshqaruvni talab qiladi. Beshta erkinlik darajasi ko'pchilik ko'chirish va saralash vazifalari uchun yetarli bo'lib, konstruksiyani sezilarli darajada soddalashtiradi va arzonlashtiradi. Bundan tashqari, beshta bo'g'inli konstruksiya uchun robotning ishchi organi qaysi burchakka egilishi kerakligini hisoblash (teskari kinematika masalasi) ancha sodda bo'ladi va Arduino kabi kuchsiz mikrokontrollerda ham real vaqtda hisoblanishi mumkin.

Kinematik sxema belgilangach, konstruksiyaning umumiy kompozitsiyasi ishlab chiqildi. Robotning og'irlik markazi imkon qadar pastda - baza yaqinida joylashtirildi, bu uning turg'unligini oshiradi. Eng og'ir elementlar (baza motorlari va boshqaruv elektronikasi) pastki qismga joylashtirildi, yuqoriga ko'tarilgan zvenolar esa imkon qadar yengil qilib loyihalandi. Bunday yondashuv yelka bo'g'iniga tushadigan yuklanishni kamaytiradi va kamroq quvvatli motorlardan foydalanish imkonini beradi.

### 2.2. Bo'g'inlar va zveno o'lchamlarini loyihalash

Kinematik sxema asosida har bir zvenoning aniq o'lchamlari va shakli loyihalandi. Zveno uzunliklarini tanlashda ishlash zonasi radiusi, robotning ixchamligi va og'irlik taqsimoti hisobga olindi. Yelka va tirsak zvenolari asosiy yetishni ta'minlagani uchun eng uzun (har biri taxminan 160 mm) qilib belgilandi. Baza balandligi robotni ish yuzasidan ko'tarish uchun yetarli (taxminan 85 mm), bilak va kaft zvenolari esa nisbatan qisqa (mos ravishda taxminan 60 mm va 75 mm) qilib tanlandi, chunki ular asosan orientatsiya uchun xizmat qiladi.

Har bir bo'g'in bir nechta asosiy elementdan tashkil topadi. Bularga harakatni yuzaga keltiradigan motor, momentni oshirib tezlikni kamaytiradigan uzatma (reduktor), zvenoning silliq aylanishini ta'minlaydigan podshipnik (rulman), bo'g'in burchagini o'lchaydigan datchik (enkoder) va chegaraviy holatlarni aniqlaydigan chegara o'chirgichlari (limit switch) kiradi. Ushbu elementlarning barchasi zveno korpusi ichiga ixcham joylashtirilishi konstruksiyani loyihalashning muhim vazifasi bo'ldi.

Zveno shakli mustahkamlik va og'irlik o'rtasidagi muvozanatdan kelib chiqib tanlandi. Eng ko'p yuklanadigan yelka va tirsak zvenolari uchun yopiq qutisimon (profilli) kesim tanlandi, chunki bunday kesim egilishga va buralishga yuqori qarshilik ko'rsatadi va shu bilan birga ichki bo'shliqqa simlarni o'tkazish imkonini beradi. Kam yuklanadigan bilak va kaft qismlari uchun esa murakkab, ammo yengil shakldagi korpuslar loyihalandi.

Bo'g'inlarga tushadigan yuklanishni baholash uchun har bir bo'g'inni harakatga keltirish uchun zarur bo'lgan moment hisoblab chiqildi. Eng katta moment yelka bo'g'iniga to'g'ri keladi, chunki u o'zidan keyingi barcha zvenolar, motorlar va ko'tarilayotgan yukning og'irligini bardosh berishi kerak. Statik holatda, qo'l gorizontal cho'zilgan vaziyatda yelka bo'g'iniga tushadigan moment quyidagi tarzda baholanadi:

$$M = g \cdot \sum_{i} m_i \cdot r_i$$

bu yerda $g$ - erkin tushish tezlanishi, $m_i$ - har bir elementning massasi, $r_i$ esa shu elementning og'irlik markazidan yelka bo'g'inigacha bo'lgan masofa. Zvenolar va yukning massalari hamda ularning masofalarini hisobga olgan holda, yelka bo'g'ini uchun zarur moment taxminan 2,5 N·m ni tashkil etdi. Konstruksiyaning ishonchli ishlashini ta'minlash uchun bu qiymatga xavfsizlik koeffitsienti (1,5) qo'llanildi, natijada motor va uzatma tanlashda hisobga olinadigan zarur moment taxminan 3,8 N·m ga teng bo'ldi. Shu tariqa tirsak va baza bo'g'inlari uchun ham zarur momentlar hisoblab chiqildi; ular yelkaga nisbatan ancha kichik bo'lib chiqdi, chunki bu bo'g'inlar kamroq og'irlikni ko'taradi.

Moment hisoblari konstruksiyaning kvalitativ tahlilida muhim ahamiyatga ega bo'ldi: ular qaysi bo'g'inda kuchliroq motor va uzatma kerakligini ko'rsatdi va shu asosda aktuatorlar oqilona tanlandi. Bu hisob-kitoblar shuningdek zvenolarni keraksiz darajada og'ir qilib tayyorlashning oldini olishga yordam berdi - chunki har bir ortiqcha gramm og'irlik yelka bo'g'iniga tushadigan momentni oshiradi.

### 2.3. Konstruktiv materiallarni tanlash

Manipulyator robot konstruksiyasining ishlash sifati va ishonchliligi ko'p jihatdan tanlangan materiallarga bog'liq. Material tanlashda bir necha mezon hisobga olindi: mexanik mustahkamlik (yuklanishga chidamlilik), og'irlik (yengillik), ishlov berish qulayligi, narx, mahalliy bozorda mavjudligi va korroziyaga chidamlilik. Bu mezonlar ko'pincha bir-biriga zid bo'lgani uchun, konstruksiyaning turli qismlari uchun turli materiallar tanlandi.

Eng ko'p yuklanadigan asosiy tashiyuvchi elementlar - baza, yelka va tirsak zvenolari - uchun AL6061-T6 markali alyuminiy qotishma tanlandi. Bu qotishma robototexnikada keng qo'llaniladigan, yaxshi mustahkamlik va yengillik nisbatiga ega material hisoblanadi. Uning zichligi po'latnikidan qariyb uch barobar kam bo'lsa-da, mustahkamligi konstruktiv elementlar uchun yetarli. AL6061-T6 qotishmasi yaxshi ishlov beriladi (frezerlash va boshqa mexanik ishlovga qulay), korroziyaga chidamli va mahalliy bozorda topish nisbatan oson. Bu xususiyatlar uni eng katta yuklanishlarni ko'taradigan elementlar uchun maqbul tanlovga aylantirdi.

Kam yuklanadigan va murakkab shaklga ega qismlar - bilak korpusi, kaft mexanizmi, gripper, bo'g'in qoplamalari va datchik kronshteynlari - uchun PLA (polilaktid) plastik tanlandi. PLA - 3D bosib chiqarish (FDM texnologiyasi) uchun eng keng tarqalgan materiallardan biri bo'lib, u arzon, bosib chiqarish oson va murakkab geometriyali detallarni tez tayyorlash imkonini beradi. PLA ning mustahkamligi alyuminiynikidan ancha past, biroq bu qismlarga tushadigan yuklanish kichik bo'lgani uchun bu yetarli. Bundan tashqari, 3D bosib chiqarish texnologiyasi har qanday detalni istalgan vaqtda qayta tayyorlash yoki o'zgartirish imkonini beradi, bu esa konstruksiyani takomillashtirish jarayonida juda qulay bo'ldi.

Shunday qilib, konstruksiyada ikki materialdan oqilona foydalanildi: alyuminiy qotishma kuch ko'taradigan "skelet" vazifasini bajaradi, plastik esa yengil va murakkab "to'ldiruvchi" qismlarni tashkil etadi. Bunday gibrid yondashuv konstruksiyaning umumiy og'irligini kamaytirgan holda zarur mustahkamlikni ta'minladi. Materiallarni qismlar bo'yicha taqsimlashda har bir detalga tushadigan yuklanish va uning shakl murakkabligi asosiy mezon bo'ldi: katta yuk va sodda shakl - alyuminiy, kichik yuk va murakkab shakl - plastik.

### 2.4. Aktuatorlar va uzatmalarni tanlash

Aktuatorlar - bu robot bo'g'inlarini harakatga keltiruvchi motorlar bo'lib, ular konstruksiyaning eng muhim funksional elementlaridan biridir. Aktuator tanlashda har bir bo'g'inga tushadigan moment, kerakli harakat aniqligi, og'irlik, narx va boshqarish qulayligi hisobga olindi. Manipulyator robotlarda asosan uch turdagi aktuator qo'llaniladi: doimiy tok servomotorlari, qadamli (stepper) motorlar va hobby servo motorlar. Ushbu ishda gibrid yondashuv tanlandi - turli bo'g'inlar uchun turli motor turlari ishlatildi.

Birinchi uch bo'g'in - baza, yelka va tirsak - uchun NEMA 17 turidagi qadamli motorlar tanlandi. Qadamli motorning asosiy afzalligi shundaki, u burchakni aniq qadamlar bilan aylantiradi va shu sababli qo'shimcha murakkab datchiksiz ham pozitsiyani aniq ushlab tura oladi. Bundan tashqari, mikroqadam (microstepping) rejimida ishlaganda uning aniqligi yanada oshadi. NEMA 17 motorlari keng tarqalgan, arzon va yetarli momentga ega bo'lgani uchun eng ko'p yuklanadigan bu uch bo'g'in uchun maqbul tanlov bo'ldi.

To'rtinchi va beshinchi bo'g'inlar - bilak va kaft - hamda gripper uchun MG996R turidagi servo motorlar tanlandi. Bu motorlar ixcham, yengil va o'rnatilgan boshqaruv elektronikasiga ega bo'lib, oddiy boshqaruv signali bilan boshqariladi. Ular ushbu bo'g'inlar uchun yetarli momentni ta'minlaydi va ko'p o'rin egallamaydi, bu esa robotning yuqori qismini yengil saqlash imkonini berdi. Servo motorning ichida o'rnatilgan pozitsiya datchigi bo'lgani uchun qo'shimcha enkoderga ehtiyoj qolmadi.

Motor tanlashda har bir bo'g'inga zarur moment bilan motorning beradigan momenti taqqoslandi. Ayrim bo'g'inlarda, ayniqsa yelkada, motorning bevosita beradigan momenti yetarli bo'lmagani uchun uzatma (reduktor) qo'llanildi. Uzatma motorning yuqori tezlik va past momentini past tezlik va yuqori momentga aylantiradi. Baza va tirsak bo'g'inlarida oddiy tishli uzatmalardan foydalanildi.

Yelka bo'g'inida esa alohida e'tibor bilan chervyak (worm) uzatma tanlandi. Buning sababi shundaki, chervyak uzatma o'z-o'zini tormozlash xususiyatiga ega: motor o'chirilgan holatda ham qo'l o'z holatida qoladi va gravitatsiya ta'sirida pastga tushib ketmaydi. Bu xususiyat xavfsizlik nuqtai nazaridan juda muhim, chunki elektr ta'minoti uzilganda robot kutilmaganda harakatga kelmaydi. Chervyak uzatmaning samaradorligi oddiy tishli uzatmaga nisbatan past bo'lsa-da, aynan shu o'z-o'zini tormozlash xususiyati uchun u yelka bo'g'ini uchun tanlandi.

Shunday qilib, aktuatorlar va uzatmalar bo'g'inlarning xususiyatiga qarab tanlandi: kuchli yuklanadigan bo'g'inlarda momentni oshiruvchi uzatmali qadamli motorlar, yengil bo'g'inlarda esa to'g'ridan-to'g'ri boshqariladigan servo motorlar ishlatildi. Bu yechim konstruksiyaning ham mustahkamligini, ham ixchamligini ta'minladi.

### 2.5. Bo'g'inlar mustahkamligini tekshirish

Konstruksiyaning eng muhim talablaridan biri - u o'z og'irligi va ko'tariladigan yukni xavfsiz bardosh bera olishidir. Shu sababli loyihalash jarayonida bo'g'inlar, ayniqsa eng ko'p yuklanadigan yelka va tirsak zvenolari, mustahkamlikka tekshirildi. Tekshirish ikki usulda - soddalashtirilgan analitik hisob va kompyuterli (chekli elementlar) tahlil - orqali amalga oshirildi.

Mustahkamlik tekshiruvining mohiyati shundan iboratki, zvenoga eng noqulay (eng og'ir) holatda tushadigan kuchlanish materialning ruxsat etilgan kuchlanishidan kichik bo'lishi kerak. Eng noqulay holat sifatida qo'l to'liq gorizontal cho'zilgan va ishchi organda maksimal yuk (500 g) ko'tarilgan vaziyat olindi, chunki bunday holatda zvenolarga eng katta egilish momenti ta'sir qiladi. Materialning mustahkamligi va unga tushadigan kuchlanish o'rtasidagi nisbat xavfsizlik koeffitsienti deb ataladi:

$$n = \frac{\sigma_{ruxsat}}{\sigma_{maks}}$$

bu yerda $\sigma_{ruxsat}$ - materialning ruxsat etilgan kuchlanishi, $\sigma_{maks}$ esa zvenoga tushadigan maksimal kuchlanish. Xavfsizlik koeffitsienti qancha katta bo'lsa, konstruksiya shuncha ishonchli hisoblanadi. Mexanik konstruksiyalar uchun bu koeffitsient odatda kamida 2 bo'lishi talab etiladi.

Yelka va tirsak zvenolari uchun amalga oshirilgan soddalashtirilgan hisob shuni ko'rsatdiki, profilli (qutisimon) kesim tanlangani uchun zvenolarga tushadigan kuchlanish materialning ruxsat etilgan qiymatidan ancha past. Profilli kesimning egilishga qarshiligi yuqori bo'lib, u oz miqdordagi material bilan katta mustahkamlikni ta'minlaydi.

Soddalashtirilgan hisobni tasdiqlash va kuchlanish konsentratsiyasi yuzaga keladigan joylarni aniqlash uchun SolidWorks Simulation muhitida chekli elementlar usulida tahlil o'tkazildi. Tahlilda baza mahkamlangan, gravitatsiya va maksimal yuk ta'sir qildiruvchi kuch sifatida qo'llanildi. Tahlil natijalari shuni ko'rsatdiki, barcha tashiyuvchi elementlarda xavfsizlik koeffitsienti talab etilgan minimal qiymatdan (2 dan) bir necha barobar yuqori bo'lib chiqdi. Eng katta kuchlanish, kutilganidek, yelka zvenosida kuzatildi, biroq u ham materialning chegarasidan ancha uzoq edi.

Tahlilning yana bir muhim natijasi - zvenolarning yuklanish ostidagi egilishi (deformatsiyasi) baholandi. Ishchi organ uchidagi umumiy egilish taxminan 0,35 mm ni tashkil etdi, bu esa belgilangan aniqlik talabi (0,5 mm) doirasida bo'lib, konstruksiyaning yetarli darajada qattiq ekanligini tasdiqladi. Egilishning katta qismi eng uzun konsol element bo'lgan tirsak zvenosiga to'g'ri keldi, bu esa kelajakda aniqlikni oshirish uchun aynan shu zvenoni mustahkamlash kerakligini ko'rsatdi.

Shunday qilib, mustahkamlik tekshiruvi tanlangan zveno shakllari, o'lchamlari va materiallarining to'g'ri tanlanganini tasdiqladi. Konstruksiya belgilangan yukni xavfsiz ko'tarish va talab qilingan aniqlikni ta'minlash qobiliyatiga ega ekanligi ko'rsatildi.

### 2.6. 3D modellashtirish va yig'ish ketma-ketligi

Konstruksiyaning barcha elementlari loyihalangach, robotning to'liq 3D modeli SolidWorks dasturida yaratildi. 3D modellashtirish - bu konstruksiyani amalda tayyorlashdan oldin uni kompyuterda to'liq qurib ko'rish jarayoni bo'lib, u bir qator muhim afzalliklarni beradi. Birinchidan, model orqali barcha qismlarning bir-biriga to'g'ri ulanishini va o'zaro to'qnashmasligini tekshirish mumkin. Ikkinchidan, model asosida robotning harakatini simulyatsiya qilib, ishlash zonasini va bo'g'inlarning harakat chegaralarini aniqlash mumkin. Uchinchidan, modeldan har bir detalning aniq chizmalarini olib, ularni tayyorlashga (frezerlash yoki 3D bosib chiqarishga) topshirish mumkin.

Modellashtirish bosqichma-bosqich amalga oshirildi. Avval har bir detalning alohida 3D modeli yaratildi, so'ngra bu detallar yagona yig'ma modelga birlashtirildi. Yig'ma modelda qismlar orasidagi kinematik bog'lanishlar (bo'g'inlardagi aylanish) belgilandi, bu esa robotning haqiqiy harakatini ekranda kuzatish imkonini berdi. Harakat simulyatsiyasi orqali bo'g'inlarning bir-biriga to'qnashmasligi tekshirildi va ayrim qismlarning shakli shunga qarab tuzatildi.

3D model asosida robotning umumiy og'irligi ham baholandi. Barcha detallar, motorlar va elektronika bilan birgalikda konstruksiyaning og'irligi taxminan 2,2 kg ni tashkil etdi (asos plitasisiz). Bu og'irlik moment hisoblarida foydalanilgan dastlabki taxminlarga yaqin bo'lib, motor tanlovining to'g'riligini tasdiqladi.

Detallarni tayyorlashda ularning aniqlik talablari (toleranslari) belgilandi. Frezerlanadigan alyuminiy qismlar uchun yuqori aniqlik, 3D bosib chiqariladigan plastik qismlar uchun esa nisbatan past aniqlik belgilandi, chunki 3D bosib chiqarish texnologiyasining tabiiy aniqligi cheklangan. Podshipnik va o'q o'rnatiladigan joylar uchun esa maxsus, yanada qat'iy toleranslar qo'yildi, chunki bu joylardagi nomutanosiblik bo'g'in harakatining silliqligiga ta'sir qiladi.

Konstruksiyaning yig'ilish ketma-ketligi ham oldindan rejalashtirildi. Yig'ish pastdan yuqoriga qarab amalga oshiriladi: avval baza plitasiga aylanma mexanizm va uning motori o'rnatiladi, so'ngra yelka, tirsak, bilak va kaft bo'g'inlari ketma-ket ulanadi, oxirida gripper o'rnatiladi va simlar tortiladi. Bunday tartib yig'ishni qulaylashtiradi va har bir bosqichda o'rnatilgan tugunni tekshirish imkonini beradi. Simlarni o'tkazish uchun zvenolarning ichki bo'shliqlaridan foydalanildi, bu esa konstruksiyaning tashqi ko'rinishini ozoda saqladi va simlarning harakat paytida ilashib qolishining oldini oldi.

### 2.7. Boshqaruv tizimini tashkil etish

Mexanik konstruksiya manipulyator robotning "tanasi" bo'lsa, boshqaruv tizimi uning "miyasi" hisoblanadi. Garchi ushbu ishning asosiy yo'nalishi konstruksiyani ishlab chiqish bo'lsa-da, robotning to'liq ishlashi uchun uni boshqaradigan tizim ham tashkil etilishi zarur edi. Boshqaruv tizimi ikki darajali arxitekturada qurildi, chunki bunday yondashuv har bir vazifani unga eng mos qurilmaga taqsimlash imkonini beradi.

Yuqori daraja sifatida Raspberry Pi 4 mikrokompyuteri tanlandi. Bu qurilma yetarlicha hisoblash quvvatiga ega bo'lib, murakkab vazifalarni - masalan, ishchi organni kerakli nuqtaga olib borish uchun bo'g'inlar burchaklarini hisoblash (teskari kinematika), harakat traektoriyasini rejalashtirish va operator interfeysini boshqarishni bajaradi. Raspberry Pi da robototexnikada keng tarqalgan ROS (Robot Operating System) dasturiy platformasi o'rnatildi, bu esa tizimning turli qismlari o'rtasida ma'lumot almashinuvini tartibga soladi va kelajakda yangi modullarni qo'shishni osonlashtiradi.

Past daraja sifatida Arduino Mega 2560 mikrokontrolleri tanlandi. Bu qurilma motorlarni bevosita boshqarish, datchiklardan signal o'qish va xavfsizlik chegaralarini real vaqtda nazorat qilish kabi tezkor vazifalarni bajaradi. Arduino ning afzalligi shundaki, u harakatlarni juda aniq vaqt oralig'ida, kechikishsiz bajaradi - bu motorlarni silliq boshqarish uchun zarur. Raspberry Pi va Arduino bir-biri bilan ketma-ket (serial) aloqa orqali bog'landi: Raspberry Pi yuqori darajadagi buyruqlarni (masalan, "shu nuqtaga bor") hisoblab, ularni Arduino ga uzatadi, Arduino esa bu buyruqlarni motor harakatlariga aylantiradi.

Robot ikki rejimda - avtanom va qo'lda - ishlay olishi kerak edi. Bu rejimlar o'rtasida xavfsiz o'tishni ta'minlash uchun boshqaruv dasturida holat mashinasi (state machine) yondashuvi qo'llanildi. Holat mashinasi robotning har doim aniq bir holatda - kutish, qo'lda boshqaruv, avtanom ish, kalibrlash yoki favqulodda to'xtash holatlaridan birida bo'lishini ta'minlaydi va bir holatdan ikkinchisiga faqat belgilangan, xavfsiz shartlar bajarilganda o'tishga ruxsat beradi. Bu yondashuv tasodifiy yoki xavfli harakatlarning oldini oladi.

Bo'g'inlarni aniq boshqarish uchun PID (proporsional-integral-differensial) regulyatordan foydalanildi. PID regulyatori bo'g'inning hozirgi holati bilan kerakli holati o'rtasidagi farqni doimiy o'lchab, motorga shu farqni kamaytiradigan boshqaruv signalini beradi. Bu robotning belgilangan nuqtaga silliq va aniq yetib borishini ta'minlaydi. Har bir bo'g'in uchun PID regulyatorining parametrlari tajriba yo'li bilan sozlandi.

Xavfsizlikni ta'minlash uchun tizimga bir qator himoya mexanizmlari kiritildi: chegara o'chirgichlari bo'g'inlarning ruxsat etilgan harakat chegarasidan chiqib ketishining oldini oladi, favqulodda to'xtatish (E-STOP) tugmasi esa istalgan vaqtda robotni darhol to'xtatish imkonini beradi. Shunday qilib, tashkil etilgan boshqaruv tizimi mexanik konstruksiyani jonlantirib, uni to'liq ishlaydigan robotga aylantirdi.

Ikkinchi bobda manipulyator robotning konstruksiyasi to'liq ishlab chiqildi. Kinematik sxema va umumiy tuzilish belgilandi, zvenolarning o'lchamlari va shakli loyihalandi, konstruktiv materiallar (alyuminiy qotishma va plastik) tanlandi, har bir bo'g'in uchun mos aktuator va uzatma aniqlandi, bo'g'inlar mustahkamlikka tekshirildi, to'liq 3D model yaratildi va boshqaruv tizimi tashkil etildi. Keyingi bobda yig'ilgan prototip, uning sinov natijalari hamda ish jarayonida konstruksiyaga kiritilgan o'zgarishlar bayon etiladi.

---

\newpage

## III BOB. NATIJALAR VA YAKUNIY KONSTRUKSIYA

### 3.1. Yig'ilgan prototip tavsifi

Ikkinchi bobda ishlab chiqilgan konstruksiya asosida manipulyator robotning ishlaydigan prototipi yig'ildi. Prototip Toshkent davlat texnika universiteti Mexatronika va robototexnika kafedrasi laboratoriyasida tayyorlandi va sinovdan o'tkazildi. Prototipni yig'ish konstruksiyani ishlab chiqishning eng muhim bosqichi bo'ldi, chunki aynan amaliy yig'ish jarayonida loyihaning kuchli va zaif tomonlari ochildi.

Yig'ilgan prototip beshta erkinlik darajasiga ega bo'lib, uning uchida ob'ektlarni ushlash uchun gripper o'rnatilgan. Konstruksiyaning asosiy tashiyuvchi qismlari (baza, yelka va tirsak zvenolari) alyuminiy qotishmadan, bilak, kaft, gripper va qoplamalar esa 3D bosib chiqarilgan plastikdan tayyorlandi. Robotning umumiy balandligi to'liq cho'zilgan holatda taxminan 580 mm, maksimal ishlash radiusi esa taxminan 420 mm ni tashkil etdi. Konstruksiyaning og'irligi (asos plitasi bilan birga) taxminan 7 kg bo'ldi, bunda asos plitasining og'irligi robotning turg'unligini ta'minlash uchun ataylab katta qilingan.

Robotni harakatga keltirish uchun baza, yelka va tirsak bo'g'inlarida qadamli motorlar, bilak, kaft va gripperda esa servo motorlar o'rnatildi. Bo'g'inlar holatini nazorat qilish uchun enkoderlar va chegara o'chirgichlari joylashtirildi. Boshqaruv tizimi Raspberry Pi 4 mikrokompyuteri va Arduino Mega 2560 mikrokontrolleridan iborat bo'lib, ular o'zaro ketma-ket aloqa orqali bog'landi. Tizim 12 voltli quvvat manbaidan oziqlantiriladi. Operator robot bilan ham bevosita (joystick orqali), ham masofadan (Wi-Fi orqali grafik interfeysda) ishlay oladi.

Prototipni yig'ish jarayonida konstruksiyaning amaliy tayyorlanishi bilan bog'liq bir qator masalalar yuzaga keldi. 3D bosib chiqarilgan qismlarning aniqligi kompyuter modelidagidek mukammal bo'lmadi, ayrim teshiklar va o'rnatish joylari qo'shimcha ishlov berishni talab qildi. Simlarni zvenolarning ichidan o'tkazish dastlab rejalashtirilgan tartibda har doim ham qulay bo'lmadi. Bunday amaliy muammolar konstruksiyaga keyinchalik kiritilgan o'zgartirishlarning asosini tashkil etdi.

### 3.2. Sinov natijalari

Yig'ilgan prototip o'zining belgilangan texnik ko'rsatkichlarga muvofiqligini tekshirish uchun bir qator sinovlardan o'tkazildi. Sinovlar xona haroratida, tebranishlardan himoyalangan barqaror stol ustida o'tkazildi. O'lchashlar uchun raqamli shtangentsirkul, lazerli masofa o'lchagich, multimetr va sekundomerdan foydalanildi. Asosiy sinov turlari quyidagilar bo'ldi: pozitsiyalash aniqligi, takrorlanuvchanlik, harakat tezligi, yuk ko'tarish qobiliyati va energiya iste'moli.

Pozitsiyalash aniqligi sinovida robot oldindan belgilangan o'nta nuqtaga ketma-ket yo'naltirildi va ishchi organning haqiqiy holati o'lchandi. O'lchashlar natijasida o'rtacha pozitsiyalash xatosi taxminan 1,5 mm ni tashkil etdi. Bu ko'rsatkich loyiha boshida belgilangan maqsaddan (0,5 mm) yuqori bo'lib chiqdi. Xatoning asosiy manbalari sifatida tishli uzatmalardagi bo'shliq (backlash), 3D bosib chiqarilgan qismlarning aniqlik cheklovi va konstruksiyaning yuklanish ostidagi engil egilishi aniqlandi. Shunga qaramay, bunday aniqlik ta'lim va kichik amaliy vazifalar uchun qoniqarli hisoblanadi.

Takrorlanuvchanlik sinovida robot bir xil nuqtaga o'n marta yo'naltirildi va har safargi holat o'lchandi. Takrorlanuvchanlik aniqlikka nisbatan ancha yaxshi - taxminan 0,5 mm darajasida bo'lib chiqdi. Bu shuni anglatadiki, robot bir nuqtaga doimo deyarli bir xil joyga qaytadi, garchi bu nuqta nazariy maqsaddan biroz farq qilsa ham. Bunday yaxshi takrorlanuvchanlik takrorlanuvchi vazifalarni bajaradigan robot uchun aniqlikdan ham muhimroq ko'rsatkich hisoblanadi, chunki robotni bir marta to'g'ri o'rgatib qo'yilsa, u shu harakatni ishonchli takrorlaydi.

Tezlik sinovida ishchi organning maksimal chiziqli tezligi yuksiz holatda taxminan 180 mm/s, maksimal yuk (500 g) bilan esa taxminan 120 mm/s bo'lganligi aniqlandi. Yuk ko'tarish sinovi shuni ko'rsatdiki, robot 500 g yukni nominal tarzda ko'tara oladi, biroq yuk ortishi bilan aniqlik pasayadi va tebranish kuchayadi. Shu sababli barqaror va ishonchli ishlash uchun amaliy yuk sifatida 400 g tavsiya etildi. Energiya iste'moli sinovida tizimning o'rtacha quvvat iste'moli aralash ish rejimida taxminan 70 vatt atrofida bo'lganligi qayd etildi.

Olingan natijalarni mavjud yechimlar bilan taqqoslash konstruksiyaning o'rnini aniqroq belgilash imkonini berdi. Tijorat va ta'lim robotlari (uArm, Dobot, Niryo One kabilar) bilan solishtirilganda, ishlab chiqilgan konstruksiya aniqlik bo'yicha ulardan biroz orqada qoladi, biroq bir qator muhim afzalliklarga ega. Birinchidan, uning tannarxi mavjud yechimlardan bir necha barobar arzon. Ikkinchidan, u beshta erkinlik darajasiga ega bo'lib, ko'pchilik arzon robotlardan (to'rt o'qli) ko'proq vazifalarni bajara oladi. Uchinchidan, u ikkala (avtanom va qo'lda) boshqaruv rejimini birlashtiradi va to'liq ochiq, ya'ni foydalanuvchi tomonidan erkin o'zgartiriladigan tizimga ega. Aniqlikdagi farq asosan tijorat robotlarida aniqroq aktuatorlar va yuqori sifatli (sanoat usulida tayyorlangan) mexanik qismlar ishlatilishi bilan izohlanadi.

Umuman olganda, sinov natijalari ishlab chiqilgan konstruksiya o'z maqsadiga - ta'lim va kichik amaliy vazifalar uchun arzon, ochiq va ko'p funksiyali manipulyator platformasi bo'lishga - mos kelishini tasdiqladi. Ayni paytda sinovlar aniqlikni oshirish uchun konstruksiyada qaysi joylarni takomillashtirish kerakligini ham aniq ko'rsatib berdi.

### 3.3. Konstruksiyada kiritilgan o'zgarishlar va yakuniy ko'rinish

Manipulyator robot konstruksiyasini ishlab chiqish bir martalik jarayon emas, balki dastlabki loyihani amalda sinab ko'rish va olingan natijalar asosida uni takomillashtirishdan iborat bosqichma-bosqich ish bo'ldi. Prototipni yig'ish va sinash davomida dastlabki konstruksiyaning bir qator kamchiliklari aniqlandi va ularni bartaraf etish maqsadida konstruksiyaga qator o'zgartirishlar kiritildi. Quyida ushbu o'zgartirishlar va konstruksiyaning yakuniy ko'rinishi bayon etiladi.

Birinchi va eng muhim o'zgartirish tirsak zvenosi bilan bog'liq bo'ldi. Dastlabki loyihada tirsak zvenosi nisbatan ingichka qilib loyihalangan edi, biroq sinovlar paytida aynan shu zveno yuklanish ostida eng ko'p egilishi va shu sababli umumiy aniqlikning pasayishiga asosiy sabab bo'lishi aniqlandi. Shuning uchun tirsak zvenosining kesimi kattalashtirildi va uning ichki devorlari qalinlashtirildi. Bu o'zgartirish zvenoning qattiqligini sezilarli oshirdi va yuklanish ostidagi egilishni kamaytirdi, natijada robotning aniqligi yaxshilandi. Bu o'zgartirish konstruksiyaning og'irligini biroz oshirsa-da, aniqlik muhimroq bo'lgani uchun bu murosaga borildi.

Ikkinchi o'zgartirish bo'g'inlardagi uzatmalar bilan bog'liq. Dastlab barcha bo'g'inlarda oddiy tishli uzatmalardan foydalanish ko'zda tutilgan edi. Biroq sinovlar shuni ko'rsatdiki, yelka bo'g'inida motor o'chirilgan vaqtda qo'l o'z og'irligi ostida asta-sekin pastga tushib qolar edi. Bu muammoni hal qilish uchun yelka bo'g'inidagi uzatma o'z-o'zini tormozlash xususiyatiga ega bo'lgan chervyak uzatmaga almashtirildi. Ushbu o'zgartirishdan so'ng qo'l motor o'chirilgan holatda ham o'z vaziyatida barqaror turadigan bo'ldi, bu esa xavfsizlikni va ishonchlilikni oshirdi.

Uchinchi o'zgartirish tishli uzatmalardagi bo'shliq (backlash) bilan bog'liq edi. Sinovlar paytida bu bo'shliq pozitsiyalash xatosining muhim manbai ekanligi aniqlandi. Buni kamaytirish uchun tishli g'ildiraklarning o'rnatilishi aniqlashtirildi va bo'g'inlarning konstruksiyasiga uzatmadagi bo'shliqni sozlash imkonini beruvchi elementlar kiritildi. Bundan tashqari, boshqaruv dasturiga ham bu bo'shliqni qisman qoplaydigan tuzatish kiritildi.

To'rtinchi guruh o'zgartirishlar yig'ish va ekspluatatsiya qulayligi bilan bog'liq bo'ldi. Dastlabki konstruksiyada simlarni o'tkazish kanallari yetarli darajada o'ylanmagan edi, natijada simlar harakat paytida ilashib qolishi mumkin edi. Yakuniy konstruksiyada zvenolarning ichki kabel kanallari kengaytirildi va simlar uchun maxsus mahkamlash joylari qo'shildi. Shuningdek, ayrim 3D bosib chiqarilgan qismlarning o'rnatish teshiklari va birikma joylari amaliy yig'ishdagi qiyinchiliklarni hisobga olib qayta loyihalandi - bu qismlarni almashtirish va xizmat ko'rsatishni osonlashtirdi.

Beshinchi o'zgartirish gripper (ishchi organ) konstruksiyasiga taalluqli. Dastlabki gripper konstruksiyasi ayrim ob'ektlarni ishonchli ushlay olmas edi. Shuning uchun gripper barmoqlarining shakli o'zgartirildi va ularning yuzasiga ob'ektni mahkamroq tutib turish uchun ishqalanishni oshiruvchi yumshoq qoplama qo'shildi. Bu o'zgartirish robotning turli shakl va o'lchamdagi ob'ektlar bilan ishlash qobiliyatini oshirdi.

Yuqorida sanab o'tilgan o'zgartirishlar natijasida konstruksiyaning yakuniy ko'rinishi shakllandi. Yakuniy konstruksiya quyidagi asosiy xususiyatlarga ega bo'ldi: kuchaytirilgan tirsak zvenosi tufayli yaxshilangan qattiqlik va aniqlik; yelka bo'g'inidagi o'z-o'zini tormozlaydigan chervyak uzatma tufayli oshgan xavfsizlik; uzatma bo'shlig'ini sozlash imkoniyati tufayli kamaygan pozitsiyalash xatosi; takomillashgan kabel boshqaruvi va yig'ish qulayligi; hamda ishonchli ishlaydigan yangilangan gripper. Dastlabki loyiha bilan solishtirganda, yakuniy konstruksiya mustahkamroq, ishonchliroq va amaliy foydalanishga qulayroq bo'ldi.

Bu o'zgartirishlar manipulyator robot konstruksiyasini ishlab chiqishning tabiiy va zaruriy qismi ekanligini ko'rsatadi. Hech qanday dastlabki loyiha mukammal bo'lmaydi; aynan amaliy yig'ish va sinash jarayoni konstruksiyaning haqiqiy zaif joylarini ochib beradi va uni takomillashtirish yo'nalishini ko'rsatadi. Ushbu ishda olingan eng muhim amaliy natija - nafaqat ishlaydigan manipulyator robot prototipi, balki uni loyihalashdan tortib yakuniy, takomillashtirilgan konstruksiyagacha bo'lgan to'liq ishlab chiqish tajribasidir.

Uchinchi bobda yig'ilgan prototip tavsifi berildi, uning sinov natijalari tahlil qilindi va eng muhimi - ish jarayonida konstruksiyaga kiritilgan o'zgartirishlar hamda yakuniy konstruksiyaning ko'rinishi bayon etildi. Sinov natijalari konstruksiyaning belgilangan maqsadga muvofiqligini tasdiqladi, kiritilgan o'zgartirishlar esa uni dastlabki holatga nisbatan sezilarli takomillashtirdi.

---

\newpage

## XULOSA

Ushbu bitiruv malakaviy ishida "Avtanom va qo'lda boshqariluvchi manipulyator robot konstruksiyasini ishlab chiqish" mavzusida ish olib borildi. Ish davomida manipulyator robotning mexanik konstruksiyasi loyihalandi, uning boshqaruv tizimi tashkil etildi, ishlaydigan prototip yig'ildi va sinovdan o'tkazildi hamda dastlabki konstruksiya takomillashtirilib, yakuniy ko'rinishga keltirildi.

Ish bo'yicha quyidagi asosiy natijalarga erishildi:

1. Manipulyator robotlar haqida umumiy ma'lumot o'rganildi va ilgari amalga oshirilgan shunga o'xshash ishlar tahlil qilindi. Tahlil natijasida mavjud konstruksiyalarning afzalliklari va kamchiliklari aniqlanib, ishlab chiqiladigan konstruksiya egallashi kerak bo'lgan o'rin - arzon, ochiq va besh erkinlik darajasiga ega, ikki rejimli manipulyator - belgilab olindi.

2. Beshta erkinlik darajasiga ega artikulyatsiyalangan manipulyator robotning kinematik sxemasi ishlab chiqildi va konstruksiyaning umumiy tuzilishi belgilandi. Zvenolarning o'lchamlari ishlash zonasi va og'irlik taqsimotidan kelib chiqib aniqlandi.

3. Konstruktiv materiallar oqilona tanlandi: eng ko'p yuklanadigan elementlar uchun alyuminiy qotishma, kam yuklanadigan va murakkab shaklli qismlar uchun esa 3D bosib chiqariladigan plastik ishlatildi. Bunday gibrid yondashuv og'irlik va mustahkamlik o'rtasida maqbul nisbatni ta'minladi.

4. Har bir bo'g'in uchun mos aktuator va uzatma tanlandi. Eng ko'p yuklanadigan bo'g'inlarda qadamli motorlar va momentni oshiruvchi uzatmalar, yengil bo'g'inlarda esa servo motorlar qo'llanildi. Yelka bo'g'inida o'z-o'zini tormozlaydigan chervyak uzatma ishlatildi.

5. Bo'g'inlarning mustahkamligi soddalashtirilgan hisob va chekli elementlar usulida tekshirildi. Tekshiruv barcha tashiyuvchi elementlarning xavfsizlik koeffitsienti talab etilgan qiymatdan yuqori ekanligini va konstruksiya belgilangan yukni xavfsiz ko'tarishini tasdiqladi.

6. Konstruksiyaning to'liq 3D modeli yaratildi, yig'ish ketma-ketligi ishlab chiqildi va ikki darajali (Raspberry Pi va Arduino) boshqaruv tizimi tashkil etildi. Boshqaruv tizimi avtanom va qo'lda rejimlarni, holat mashinasi va PID regulyatorni o'z ichiga oldi.

7. Ishlaydigan prototip yig'ildi va sinovdan o'tkazildi. Sinov natijalari konstruksiyaning 500 g gacha yukni ko'tarishi, taxminan 1,5 mm aniqlik va 0,5 mm takrorlanuvchanlik bilan ishlashi, taxminan 180 mm/s tezlikka erishishini ko'rsatdi.

8. Sinov natijalari asosida dastlabki konstruksiyaga bir qator o'zgartirishlar kiritildi: tirsak zvenosi kuchaytirildi, yelka bo'g'inida o'z-o'zini tormozlaydigan uzatma joriy etildi, uzatma bo'shlig'i kamaytirildi, kabel boshqaruvi va gripper takomillashtirildi. Natijada konstruksiyaning yakuniy, takomillashtirilgan ko'rinishi shakllantirildi.

Ishning amaliy ahamiyati shundan iboratki, ishlab chiqilgan konstruksiya oliy ta'lim muassasalarining laboratoriyalarida o'quv vositasi sifatida, kichik amaliy vazifalarni avtomatlashtirishda va yangi g'oyalarni sinashda foydalanilishi mumkin.

Kelajakda konstruksiyani yanada takomillashtirish bo'yicha quyidagi yo'nalishlar tavsiya etiladi: pozitsiyalash aniqligini oshirish maqsadida aniqroq aktuatorlar va uzatmalarni qo'llash; zvenolarni sanoat usulida (3D bosib chiqarish o'rniga) tayyorlash; tizimga texnik ko'rish (computer vision) imkoniyatini qo'shish; hamda ishchi organni almashtiriladigan qilib loyihalab, robotning qo'llanish doirasini kengaytirish.

---

\newpage

## FOYDALANILGAN ADABIYOTLAR RO'YXATI

[1] Siciliano, B., Sciavicco, L., Villani, L., Oriolo, G. "Robotics: Modelling, Planning and Control." Springer-Verlag, London, 2009. - 632 p.

[2] Craig, J.J. "Introduction to Robotics: Mechanics and Control." 4th edition, Pearson Education, 2018. - 448 p.

[3] Spong, M.W., Hutchinson, S., Vidyasagar, M. "Robot Modeling and Control." 2nd edition, John Wiley & Sons, 2020. - 608 p.

[4] Niku, S.B. "Introduction to Robotics: Analysis, Control, Applications." 3rd edition, John Wiley & Sons, 2020. - 496 p.

[5] Lynch, K.M., Park, F.C. "Modern Robotics: Mechanics, Planning, and Control." Cambridge University Press, 2017. - 544 p.

[6] Denavit, J., Hartenberg, R.S. "A Kinematic Notation for Lower-Pair Mechanisms Based on Matrices." ASME Journal of Applied Mechanics, Vol. 22, 1955. - pp. 215-221.

[7] Ogata, K. "Modern Control Engineering." 5th edition, Pearson Education, 2010. - 905 p.

[8] Quigley, M., Gerkey, B., Smart, W.D. "Programming Robots with ROS: A Practical Introduction to the Robot Operating System." O'Reilly Media, 2015. - 448 p.

[9] Юревич Е.И. "Основы робототехники." 2-е издание, Санкт-Петербург: БХВ-Петербург, 2005. - 416 с.

[10] Попов Е.П., Верещагин А.Ф., Зенкевич С.Л. "Манипуляционные роботы: динамика и алгоритмы." Москва: Наука, 1978. - 400 с.

[11] Фу К., Гонсалес Р., Ли К. "Робототехника." Перевод с англ., Москва: Мир, 1989. - 624 с.

[12] Каримов И.Х., Рахматуллаев М.А. "Mexatronika asoslari." Darslik, Toshkent: Fan va texnologiya, 2018. - 312 b.

[13] Raxmatullayev M.A., Abdullayev A.X. "Robototexnika va mexatronika." O'quv qo'llanma, Toshkent: TDTU nashriyoti, 2019. - 248 b.

[14] To'rayev D.T., Yusupov S.N. "Sanoat robotlari va manipulyatorlar." O'quv qo'llanma, Toshkent: TDTU nashriyoti, 2017. - 196 b.

[15] Karimov N.M., Sobirov B.B. "Avtomatik boshqaruv tizimlari." Darslik, Toshkent: O'zbekiston, 2020. - 380 b.

[16] Arduino Official Documentation. "Arduino Mega 2560 Rev3." [Online]. URL: https://docs.arduino.cc/hardware/mega-2560. (Murojaat sanasi: 2024-01-15).

[17] Raspberry Pi Foundation. "Raspberry Pi 4 Model B Specifications." [Online]. URL: https://www.raspberrypi.com/products/raspberry-pi-4-model-b/specifications/. (Murojaat sanasi: 2024-01-20).

[18] Open Robotics. "ROS 2 Humble Hawksbill Documentation." [Online]. URL: https://docs.ros.org/en/humble/. (Murojaat sanasi: 2024-02-01).

[19] ISO 9283:1998. "Manipulating Industrial Robots - Performance Criteria and Related Test Methods." International Organization for Standardization, 1998.

[20] ISO 10218-1:2011. "Robots and Robotic Devices - Safety Requirements for Industrial Robots. Part 1: Robots." International Organization for Standardization, 2011.

---

\newpage

## ILOVALAR

### A-ILOVA: Konstruksiyaning asosiy texnik ko'rsatkichlari

Quyida ishlab chiqilgan manipulyator robot konstruksiyasining yakuniy texnik ko'rsatkichlari umumlashtirilgan holda keltirilgan:

- Robot turi: artikulyatsiyalangan (bo'g'inli) manipulyator;
- Erkinlik darajasi: 5 (+ gripper);
- Maksimal ishlash radiusi: ~420 mm;
- Yuk ko'tarish qobiliyati: 500 g (nominal), 400 g (tavsiya etilgan);
- Pozitsiyalash aniqligi: ~1,5 mm;
- Takrorlanuvchanlik: ~0,5 mm;
- Maksimal tezlik: ~180 mm/s (yuksiz);
- Umumiy balandligi: ~580 mm (to'liq cho'zilgan);
- Umumiy og'irligi: ~7 kg (asos bilan);
- Asosiy materiallar: AL6061-T6 alyuminiy qotishma, PLA plastik;
- Aktuatorlar: NEMA 17 qadamli motor (3 dona), MG996R servo (3 dona);
- Boshqaruv: Raspberry Pi 4 + Arduino Mega 2560;
- Boshqaruv rejimlari: avtanom va qo'lda;
- Quvvat manbai: 12 V;
- O'rtacha quvvat iste'moli: ~70 W.

### B-ILOVA: Boshqaruv dasturining asosiy qismi (qisqacha)

Quyida bo'g'inni belgilangan burchakka aniq olib borish uchun ishlatilgan PID regulyatorining soddalashtirilgan dastur namunasi keltirilgan (Arduino muhiti uchun):

```cpp
// PID regulyator - bitta bo'g'in uchun soddalashtirilgan namuna
float Kp = 2.0, Ki = 0.5, Kd = 0.1;   // sozlangan parametrlar
float integral = 0, prevError = 0;

float computePID(float target, float current, float dt) {
    float error = target - current;          // joriy xato
    integral += error * dt;                  // xatolar yig'indisi
    float derivative = (error - prevError) / dt;
    prevError = error;
    return Kp * error + Ki * integral + Kd * derivative;
}
```

Dasturning to'liq kodi va boshqaruv tizimining boshqa modullari (holat mashinasi, ketma-ket aloqa protokoli, qo'lda boshqaruv interfeysi) loyihaning elektron ko'rinishida keltirilgan.

### C-ILOVA: Yig'ish ketma-ketligi (qisqacha)

1. Baza plitasiga aylanma mexanizm va baza motorini o'rnatish;
2. Yelka tayanchlarini bazaga mahkamlash, yelka motori va chervyak uzatmani o'rnatish;
3. Yelka zvenosini ulash;
4. Tirsak motorini va zvenosini o'rnatish;
5. Bilak va kaft servo motorlarini ketma-ket o'rnatish;
6. Gripperni yig'ish va o'rnatish;
7. Enkoder va chegara o'chirgichlarni joylashtirish;
8. Simlarni ichki kanallar orqali o'tkazish va elektronikaga ulash;
9. Boshqaruv tizimini ulash va dastlabki kalibrlashni amalga oshirish.
