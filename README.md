# Halol-Xarsh (PWA)

Qarz va kreditlarni kuzatish uchun oflayn ishlaydigan veb-ilova (Progressive Web App).

## GitHub'ga yuklash va telefonga o'rnatiladigan qilib chiqarish

### 1-qadam — GitHub'da repository yaratish
1. github.com'ga kiring va **New repository** tugmasini bosing.
2. Nomini kiriting, masalan: `halol-xarsh`.
3. **Public** qilib qoldiring (GitHub Pages bepul uchun kerak).
4. **Create repository** ni bosing.

### 2-qadam — Fayllarni yuklash (eng oson yo'l — brauzer orqali)
1. Yangi repo sahifasida **"uploading an existing file"** havolasini bosing.
2. Ushbu papkadagi barcha fayllarni (index.html, manifest.json, sw.js, ikonkalar va h.k.) sudrab tashlang.
3. Pastda **Commit changes** ni bosing.

*(Yoki agar `git` bilan ishlasangiz — pastdagi buyruqlar orqali ham yuklashingiz mumkin.)*

```bash
git init
git add .
git commit -m "Halol-Xarsh PWA"
git branch -M main
git remote add origin https://github.com/FOYDALANUVCHI_NOMI/halol-xarsh.git
git push -u origin main
```

### 3-qadam — GitHub Pages'ni yoqish
1. Repo ichida **Settings → Pages** bo'limiga o'ting.
2. **Branch** ostida `main` ni tanlang, papka sifatida `/ (root)` ni tanlang, **Save** bosing.
3. Bir necha daqiqadan so'ng ilova quyidagi manzilda ishga tushadi:
   `https://FOYDALANUVCHI_NOMI.github.io/halol-xarsh/`

### 4-qadam — Telefonga "ilova" sifatida o'rnatish
Havola ishga tushgach:

**Android (Chrome):**
1. Havolani Chrome'da oching.
2. Yuqori o'ng burchakdagi ⋮ menyusini oching.
3. **"Bosh ekranga qo'shish"** yoki **"Ilovani o'rnatish"** ni tanlang.

**iPhone (Safari):**
1. Havolani Safari'da oching (Chrome emas, aynan Safari).
2. Pastdagi **Ulashish** (kvadrat + strelka) tugmasini bosing.
3. **"Bosh ekranga qo'shish"** ni tanlang.

Shundan so'ng ilova telefon bosh ekranida, o'ziga xos logotipi bilan, oddiy ilova kabi ochiladi (brauzer paneli ko'rinmaydi) va internetsiz ham ishlaydi.

## Logotip haqida
`icon-192.png`, `icon-512.png`, `apple-touch-icon.png`, `favicon.ico`, `favicon-16.png`, `favicon-32.png` fayllari yangi logotip bilan yangilangan.
