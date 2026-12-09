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
| `images/` | Loyiha skrinshotlari (webp) va `og.png` — ulashish kartochkasi |
| `favicon.svg`, `apple-touch-icon.png` | Brauzer va telefon belgisi |
| `robots.txt`, `sitemap.xml` | Qidiruv tizimlari uchun |

Framework yo'q, build yo'q: oddiy statik HTML/CSS/JS. Lokal ko'rish uchun `index.html` ni brauzerda ochish kifoya.

## Qoidalar
- Kontent o'zgarishi faqat `data.js` da. Har bir matn `{ uz, en, ru }` ko'rinishida, uchala tilda yoziladi.
- Egasi rus tilini bilmaydi: "Tillar" faktida faqat o'zbek va ingliz. Saytning RU interfeysi tashrif buyuruvchilar uchun qoladi.
- Ro'yxat chegaralari `SITE.limits` da (certificates 4, education 3).
- **Loyiha kartochkasi ikki qatlamli**: `short` (1 jumla) doim ko'rinadi, `desc` va `highlights`
  esa "Batafsil" tugmasi ostida yopiq turadi. Yangi loyihaga albatta `short` yoziladi —
  bo'lmasa `desc` ochiq qoladi va sahifa matnga to'lib ketadi.
- Jamoa bo'lib qilingan loyihada ixtiyoriy `team: [{ name, role: {uz,en,ru}, url }]` maydoni bor;
  u kartochkada "Jamoa" qatori bo'lib chiqadi. Boshqa odamning havolasi — faqat uning ruxsati bilan.
- Yangi sertifikat/ta'lim yozuvlari ro'yxat **tepasiga** qo'shiladi.
- **Shaxsiy ma'lumot chiqarilmaydi**: JSHSHR, pasport raqami va shu kabilar saytga, kodga yoki commitga tushmaydi. Milliy sertifikatlar (BMBA) PDF'i va QR havolasi ichida JSHSHR bor — ular qo'yilmaydi, faqat natija va sertifikat raqami yoziladi.
- PurchaseManagerUZ kodi ochiq qilinmaydi (kurs ishi, 3 kishilik jamoa) — faqat tavsif va skrinshotlar.
- Footerda faqat `© yil Ism` qoladi. "Toshkentda yaratildi" kabi shior egasi xohishi bilan
  olib tashlangan — qaytarilmaydi.
- O'zgarishdan keyin telefon kengligida (375px) gorizontal scroll yo'qligini va ikkala mavzuni tekshirish.

## Holat (2026-yil 10-dekabr)
- Bo'limlar: Hero, Men haqimda, Ko'nikmalar, Loyihalar, Ta'lim, Sertifikatlar, Yutuqlar (bo'sh — yashirin), Aloqa, Fikr qoldirish.
- Loyihalar (shu tartibda): AI agent, AvtoSalon, Apartment Manager Bot, PurchaseManagerUZ, Shaxsiy sayt.
- **Apartment Manager Bot** (`D:\A.Manager_bot\apartment-manager-bot-source`) qo'shildi: Cloudflare
  Worker + D1 da ishlaydigan Telegram bot, rasmsiz kartochka. Repo private, shuning uchun `github: ""`.
  Holati `progress` — bot hali yangilanmoqda. `team` da ikki ishtirokchining LinkedIn havolasi:
  Murodulla Shonazarov va Hasan Pulatov (havola egasining roziligi bilan qo'yilgan).
- **AvtoSalon** (`D:\Avtosalon(web)`, Next.js 16 + MySQL) qo'shildi: `featured: true`, 4 ta skrinshot
  `images/avtosalon/` da. Skrinshotlar headless Chrome bilan olingan (`--window-size=1440,900`),
  Next.js dev belgisi chap pastdan o'chirilgan, 1100px enggacha kichraytirilib webp'ga o'girilgan.
  Admin panel skrinshoti yo'q — kirish uchun login/parol kerak.
- Ko'nikmalar olti guruh: tillar, AI, veb, ma'lumotlar bazalari, informatika asoslari, vositalar.
  Guruh ichidagi elementlar tarjima qilinmaydi, shuning uchun ular inglizcha/xalqaro atamalar bo'lishi kerak.
- SEO va ulashish: canonical, Open Graph va Twitter kartochkasi, JSON-LD (Person), `robots.txt`,
  `sitemap.xml`, favicon va apple-touch-icon. `og.png` 1200×630 — sayt ranglarida, headless Chrome bilan yasalgan.
- Qulaylik: Tab bosilganda chiqadigan "Asosiy qismga o'tish" havolasi, navbarda joriy bo'lim
  ostiga chiziq (IntersectionObserver), bo'limlar ekranga kirganda silliq chiqishi.
  Ikkala effekt ham faqat JS orqali qo'shiladi va `prefers-reduced-motion` ni hurmat qiladi.
- Feedback: "Yuborish" → FormSubmit orqali egasining Gmail'iga. "Telegram orqali yozish" → `t.me/murodulla_xamidullayevich?text=...`.
  Telegram bot (`SITE.feedbackApi`) egasi tomonidan bekor qilingan, bo'sh turadi.
- AI agent kartochkasi `featured: false`: `images/ai-agent/{fact,subtitles,tip}.webp` hali repoga yuklanmagan.
  Yuklangach `featured: true` qilinadi (tik/portret galereya tayyor).
- CV tugmasi "tez orada" holatida — PDF tayyor bo'lsa ulanadi.
- **Kutilayotgan ma'lumot**: "weekly routine" loyihasi — Google Sheets jadvali
  (`docs.google.com/spreadsheets/d/1GeshB9Jqjji0koyUKA3ckQ63cbpuV_n5tsASLRhqsmA`). Jadval yopiq
  (401), Claude in Chrome kengaytmasi ham ulanmagan. Egasi "Anyone with the link → Viewer" qilishi
  yoki mazmunini yozib berishi kerak.
- Keyingi g'oyalar: AvtoSalon admin panel skrinshoti (login kerak), CV PDF, AI agent rasmlari,
  yangi sertifikat va yutuqlar.

## Lokal ko'rish
`D:\Projects\.claude\launch.json` da ikki server bor: `site` (bu sayt, 5500-port,
`py -m http.server`) va `avtosalon` (3000-port). Oddiy `index.html` ni ochish ham ishlaydi,
lekin `fetch` va manzil bilan bog'liq narsalarni tekshirish uchun server afzal.

## Bog'liq loyiha
AI agent ("Xorijda o'qish" video agenti) — `D:\Projects\AI_agent`, alohida repo. Saytdagi tavsif o'sha loyihaning CLAUDE.md'iga asoslangan.
