# Mening CS2 Lineuplarim

Shaxsiy CS2 granata (lineup) daftari. Telefon uchun moslangan bitta sahifali ilova.

## Imkoniyatlar

- Bosqichma-bosqich tanlov: xarita → taraf (T / CT) → sayt (A / B / Mid)
- Lineup qo'shish, tahrirlash, o'chirish: nom, granata turi (Smoke, Molotov, Flash, HE), turish joyi, nishon, otish turi, izoh, video havola
- Xaritada turish va tushish nuqtalarini qo'lda belgilash
- Xaritani kattalashtirish (zoom): +/− tugmalari, ikki barmoq, sichqoncha g'ildiragi
- Xaritani burish: tanlangan tarafning spawni pastda turadi
- O'z radar rasmini va lineup skrinshotlarini qo'yish
- Har bir sayt uchun jamoa taktikasi eslatmasi
- Offline mashq serveri buyruqlari

## Saqlash

`index.html` claude.ai artifakti sifatida ishlaganda ma'lumotlar akkaunt bulutida saqlanadi.
Boshqa joydan (masalan GitHub Pages) ochilsa, ma'lumotlar o'sha brauzerning o'zida
(localStorage va IndexedDB) saqlanadi.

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
