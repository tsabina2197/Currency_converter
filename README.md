# 💱 Valyuta Konvertatori

O'zbek so'm (UZS), AQSH dollari (USD) va Rossiya rubli (RUB) o'rtasida konvertatsiya qilish uchun oddiy va chiroyli web ilovasi.

## ✨ Xususiyatlar

- **3 asosiy valyuta**: So'm (UZS), Dollar (USD), Rubl (RUB)
- **Chiroyli dizayn**: Zamonaviy gradient va glassmorphism uslubi
- **Responsive**: Mobil va desktop qurilmalarda mukammal ishlaydi
- **Oddiy foydalanish**: Minimal JavaScript, tez yuklash
- **Real vaqt kurslari**: Joriy valyuta kurslarini ko'rsatish
- **Valyuta almashtirish**: Bir tugma bosish bilan valyutalarni almashtirish

## 🎯 Demo

![Valyuta Konvertatori](https://via.placeholder.com/600x400/667eea/ffffff?text=Currency+Converter)

## 🚀 Foydalanish

1. **Summani kiriting**: "Konvertatsiya qilinadigan summa" maydoniga kerakli miqdorni yozing
2. **Valyutalarni tanlang**: Dropdown menyulardan kerakli valyutalarni tanlang
3. **Konvertatsiya tugmasini bosing**: "Konvertatsiya qilish" tugmasini bosing
4. **Natijani ko'ring**: Konvertatsiya natijasi pastda ko'rsatiladi

### Qo'shimcha funksiyalar

- **⇅ Almashtirish tugmasi**: Valyutalarni bir-biri bilan almashtirish
- **📈 Kurslar paneli**: Joriy valyuta kurslarini ko'rish

## 🛠️ Texnik ma'lumotlar

### Ishlatilgan texnologiyalar
- **HTML5** - Strukturaviy markup
- **CSS3** - Zamonaviy styling va animatsiyalar
- **Vanilla JavaScript** - Minimal funksionallik

### Valyuta kurslari
```javascript
const exchangeRates = {
    UZS: { USD: 0.000080, RUB: 0.0075 },
    USD: { UZS: 12450, RUB: 93.5 },
    RUB: { UZS: 133, USD: 0.0107 }
};
```

### CSS xususiyatlari
- **Gradient backgrounds** - Chiroyli orqa fonlar
- **Glassmorphism effect** - Shaffof karta dizayni
- **Smooth transitions** - Yumshoq animatsiyalar
- **Mobile-first design** - Responsive layout

## 📁 Fayl tuzilishi

```
currency-converter/
├── index.html          # Asosiy HTML fayli
├── README.md           # Loyiha haqida ma'lumot
└── screenshots/        # Ekran rasmlari (ixtiyoriy)
```

## 🎨 Dizayn tafsilotlari

### Rang palitesi
- **Asosiy gradient**: `#667eea` → `#764ba2`
- **Ikkinchi gradient**: `#4facfe` → `#00f2fe`
- **Orqa fon**: `#f8f9fa`
- **Matn rangi**: `#333`, `#555`

### Responsivlik
- **Desktop**: Maksimal kenglik 450px
- **Mobile**: To'liq kenglikda, vertikal layout
- **Breakpoint**: 600px

## ⚙️ O'rnatish va ishga tushirish

### 1. Loyihani yuklab olish
```bash
# Git orqali klonlash
git clone https://github.com/username/currency-converter.git

# Yoki ZIP fayl sifatida yuklab olish
```

### 2. Faylni ochish
```bash
# Loyiha papkasiga o'tish
cd currency-converter

# Brauzerda ochish
open index.html
# yoki
start index.html
# yoki oddiy brauzerdagi "File > Open" orqali
```

### 3. Web serverda ishlatish (ixtiyoriy)
```bash
# Python bilan oddiy server ishga tushirish
python -m http.server 8000

# Node.js bilan
npx serve .

# Keyin http://localhost:8000 ga o'ting
```

## 🔧 Sozlash

### Valyuta kurslarini yangilash
`exchangeRates` obyektidagi qiymatlarni o'zgartiring:

```javascript
const exchangeRates = {
    UZS: {
        USD: 0.000080,  // Yangi kurs
        RUB: 0.0075     // Yangi kurs
    },
    // ...
};
```

### Yangi valyuta qo'shish
1. HTML `select` elementlariga yangi option qo'shing
2. `exchangeRates` obyektiga yangi valyuta ma'lumotlarini qo'shing
3. Kurslar panelida yangi valyutani ko'rsating

## 📊 Browser qo'llab-quvvatlash

| Browser | Versiya | Qo'llab-quvvatlash |
|---------|---------|-------------------|
| Chrome  | 60+     | ✅ To'liq          |
| Firefox | 55+     | ✅ To'liq          |
| Safari  | 12+     | ✅ To'liq          |
| Edge    | 79+     | ✅ To'liq          |

## 🤝 Hissa qo'shish

1. Loyihani fork qiling
2. Yangi branch yarating (`git checkout -b feature/AmazingFeature`)
3. O'zgarishlaringizni commit qiling (`git commit -m 'Add some AmazingFeature'`)
4. Branch ga push qiling (`git push origin feature/AmazingFeature`)
5. Pull Request oching

## 📝 Litsenziya

Bu loyiha MIT litsenziyasi ostida tarqatiladi. Batafsil ma'lumot uchun `LICENSE` faylini ko'ring.

## 📞 Aloqa

- **Muallif**: [Sizning ismingiz]
- **Email**: your.email@example.com
- **GitHub**: [@username](https://github.com/username)
- **Telegram**: [@username](https://t.me/username)

## 🙏 Minnatdorchilik

- [Gradient Hunt](https://gradienthunt.com/) - Chiroyli gradientlar uchun
- [Google Fonts](https://fonts.google.com/) - Web shriftlari uchun
- [O'zbekiston Respublikasi Markaziy banki](https://cbu.uz) - Valyuta kurslari uchun

---

⭐ Agar loyiha yoqsa, star bosishni unutmang!