# Mening CS2 Lineuplarim

Shaxsiy CS2 granata (lineup) daftari. Telefon uchun moslangan bitta sahifali ilova.

## Imkoniyatlar

- Bosqichma-bosqich tanlov: xarita → taraf (T / CT) → sayt (A / B / Mid)
- Tez lineup qo'shish: granata turi va otish turi tugma bilan, nom bo'sh qolsa o'zi qo'yiladi; turish, nishon, video va izoh "Batafsil" ichida
- Har bir lineupga ko'p rasm: turish, nishon va istalgancha qo'shimcha rasm, har biriga o'z izohi va video havolasi
- Rasm izohlarini joyida tahrirlash (✏), rasmni to'liq ekranda kattalashtirib ko'rish (ikki barmoq, ikki marta bosish)
- Bitta turish joyidan bir nechta tushish nuqtasi (“➕ Yana tushish joyi”)
- Xaritada turish va tushish nuqtalarini qo'lda belgilash
- Xaritani kattalashtirish (zoom): +/− tugmalari, ikki barmoq, sichqoncha g'ildiragi
- Xaritani burish: tanlangan tarafning spawni pastda turadi
- O'z radar rasmini va lineup skrinshotlarini qo'yish
- Har bir sayt uchun jamoa taktikasi eslatmasi
- Offline mashq serveri buyruqlari

## Saqlash

`index.html` claude.ai artifakti sifatida ishlaganda ma'lumotlar artifakt bulutida saqlanadi. Egasi tahrirlay oladi,
havola orqali ochgan boshqa odamlar faqat ko'radi (👀 Faqat ko'rish).
Boshqa joydan (masalan GitHub Pages yoki APK) ochilsa, egasining lineuplari `data/lineups.json`
va `img/` papkasidan faqat ko'rish uchun ochiladi. Tahrirlash faqat claude.ai'da.
Yangi lineuplar qo'shilganda bu fayllarni artifaktdan qayta eksport qilish kerak.

## PWA (telefonga o'rnatish)

GitHub Pages yoki boshqa HTTPS saytdan ochilganda ilovani telefonga o'rnatish mumkin:

- Android (Chrome): bosh sahifadagi “📲 Ilovani telefonga o'rnatish” tugmasi yoki brauzer menyusidagi o'rnatish bandi
- iPhone (Safari): Ulashish → “Bosh ekranga”

O'rnatilgandan keyin ilova o'z oynasida ochiladi va internetsiz ham ishlaydi
(service worker sahifani keshlaydi). claude.ai ichida PWA qismi o'chiq turadi.

## Fayllar

- `index.html` — butun ilova (HTML, CSS, JavaScript bitta faylda)
- `manifest.webmanifest` — ilova nomi, ranglari va ikonkalari
- `sw.js` — offline ishlash uchun service worker
- `icons/` — ilova ikonkalari
- `data/lineups.json` — lineuplar (artifaktdan eksport)
- `img/` — xarita va lineup rasmlari
