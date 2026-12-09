# Personal_Website — loyiha eslatmalari

Murodulla Shonazarovning shaxsiy portfolio sayti. Egasi bilan **o'zbek tilida** gaplashiladi.
U web dasturlashda boshlang'ich darajada: kodni Claude yozadi, egasi dizayn va funksiyalarni muhokama qiladi.

## Manzillar
- Asosiy: https://murodulla.vercel.app (Vercel, Hobby, team "murodulla", loyiha nomi `murodulla`)
- Zaxira: https://murodullaxamidullayevich-cyber.github.io/personal_website (GitHub Pages)
- `main` branch'ga push qilinsa, ikkalasi ham 1–2 daqiqada avtomatik yangilanadi.

## Tuzilishi
| Fayl | Vazifasi |
|---|---|
| `index.html` | Bo'limlar karkasi. Matnlar `data-i18n` kalitlari orqali to'ldiriladi |
| `style.css` | Dizayn tokenlari (`:root` — tungi, `[data-theme="light"]` — kunduzgi) |
| `script.js` | Render, til (UZ/EN/RU), mavzu, "Ko'proq/Kamroq", feedback |
| `data.js` | **Barcha kontent**: loyihalar, ta'lim, sertifikatlar, aloqa, interfeys matnlari |
| `images/` | Skrinshotlar (webp) |

Framework yo'q, build yo'q: oddiy statik HTML/CSS/JS. Lokal ko'rish uchun `index.html` ni brauzerda ochish kifoya.

## Qoidalar
- Kontent o'zgarishi faqat `data.js` da. Har bir matn `{ uz, en, ru }` ko'rinishida, uchala tilda yoziladi.
- Egasi rus tilini bilmaydi: "Tillar" faktida faqat o'zbek va ingliz. Saytning RU interfeysi tashrif buyuruvchilar uchun qoladi.
- Ro'yxat chegaralari `SITE.limits` da (highlights 3, certificates 4, education 3).
- Yangi sertifikat/ta'lim yozuvlari ro'yxat **tepasiga** qo'shiladi.
- **Shaxsiy ma'lumot chiqarilmaydi**: JSHSHR, pasport raqami va shu kabilar saytga, kodga yoki commitga tushmaydi. Milliy sertifikatlar (BMBA) PDF'i va QR havolasi ichida JSHSHR bor — ular qo'yilmaydi, faqat natija va sertifikat raqami yoziladi.
- PurchaseManagerUZ kodi ochiq qilinmaydi (kurs ishi, 3 kishilik jamoa) — faqat tavsif va skrinshotlar.
- O'zgarishdan keyin telefon kengligida (375px) gorizontal scroll yo'qligini va ikkala mavzuni tekshirish.

## Holat (2026-yil dekabr)
- Bo'limlar: Hero, Men haqimda, Ko'nikmalar, Loyihalar, Ta'lim, Sertifikatlar, Yutuqlar (bo'sh — yashirin), Aloqa, Fikr qoldirish.
- Feedback: "Yuborish" → FormSubmit orqali egasining Gmail'iga. "Telegram orqali yozish" → `t.me/murodulla_xamidullayevich?text=...`.
  Telegram bot (`SITE.feedbackApi`) egasi tomonidan bekor qilingan, bo'sh turadi.
- AI agent kartochkasi `featured: false`: `images/ai-agent/{fact,subtitles,tip}.webp` hali repoga yuklanmagan.
  Yuklangach `featured: true` qilinadi (tik/portret galereya tayyor).
- CV tugmasi "tez orada" holatida — PDF tayyor bo'lsa ulanadi.
- Keyingi g'oyalar: CV PDF, yangi sertifikatlar va yutuqlar, AI agent rasmlari.

## Bog'liq loyiha
AI agent ("Xorijda o'qish" video agenti) — `D:\Projects\AI_agent`, alohida repo. Saytdagi tavsif o'sha loyihaning CLAUDE.md'iga asoslangan.
