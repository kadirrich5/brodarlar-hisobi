# Brodarlar Hisobi

Do'stlar guruhi uchun pul yig'ish sayti: brodarlar kartaga pul o'tkazib "O'tkazdim" ni bosadi, admin tasdiqlaydi, reyting va maqsad doirasi hammaga ko'rinadi.

## Fayllar

- `index.html` — saytning o'zi.
- `firebase-config.js` — Firebase kalitlari. Bo'sh bo'lsa, sayt namuna rejimida ishlaydi.
- `firestore.rules` — ma'lumotlar bazasining xavfsizlik qoidalari.

## Firebase'ni sozlash (bir marta, ~10 daqiqa)

1. https://console.firebase.google.com ga Gmail bilan kiring, **Create a project** ni bosing (masalan `brodarlar-hisobi`). Google Analytics shart emas.
2. **Build → Authentication → Get started → Email/Password** ni yoqing (**Enable**, **Save**).
3. **Build → Firestore Database → Create database**. Joylashuvni tanlang (masalan `eur3`), **production mode** ni tanlang.
4. Firestore ichida **Rules** bo'limini oching, u yerdagi matnni o'chirib, `firestore.rules` faylidagi matnni qo'ying va **Publish** ni bosing.
5. **Project settings** (tishli g'ildirak) → **Your apps** → `</>` (Web) → nom yozib **Register app**. Chiqqan `firebaseConfig` bo'lagini `firebase-config.js` ga qo'ying.
6. Sayt GitHub Pages'da bo'lsa: **Authentication → Settings → Authorized domains → Add domain** ga `LOGIN.github.io` ni qo'shing.

## Birinchi ishga tushirish

1. Saytni oching → **Admin sifatida kirish** → **Birinchi marta o'rnatish** → admin parolini o'rnating (kamida 6 belgi). Buni sayt ochilishi bilan darhol qiling.
2. **Kiritish → Karta** da pul tushadigan kartani, **Kiritish → Maqsad** da maqsadni kiriting.
3. Sayt havolasini brodarlarga yuboring: ular **Ro'yxatdan o'tish** orqali kiradi.

## Xavfsizlik

- Brodar faqat o'z nomidan "kutilmoqda" holatidagi to'lov qo'sha oladi; tasdiqlash, o'chirish, karta va maqsadni o'zgartirish — faqat admin.
- Chek rasmlarini faqat egasi va admin ko'radi.
- Sayt hech qachon karta raqami yoki SMS kod so'ramaydi: pul brodarning o'z bank ilovasi orqali o'tkaziladi.
