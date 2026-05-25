# 🚀 Affiliate Marketing Telegram Bot

ایک طاقتور Telegram bot جو affiliate marketing، Gemini AI، اور تعلیمی معلومات فراہم کرتا ہے۔

## ✨ خصوصیات

### 💰 Affiliate Marketing
- **Referral Tracking**: صارفین کو ریفر کریں اور کمائیں
- **Unique Deep Links**: ہر صارف کے لیے یونیک لنک
- **Click Tracking**: تمام کلکس ریکارڈ ہوتے ہیں
- **Stats Dashboard**: اپنی کمائی اور اعدادوشمار دیکھیں
- **TEMU Affiliate**: تیمو پر شیئر کریں اور کمائیں

### 🤖 Gemini AI
- AI سے کوئی بھی سوال پوچھیں
- فوری جوابات حاصل کریں
- مختلف موضوعات پر رہنمائی

### 📚 تعلیمی معلومات
- **Board Papers**: امتحان کے سوالات
- **MCQs**: اختبارات اور سوال و جواب
- **Instructions**: تفصیلی ہدایات

### 🕌 مزید سہولیات
- اسلامی رہنمائی
- Fitness کی معلومات
- Business کے آئیڈیز
- Email سپورٹ

## 📦 Installation

### 1. Requirements انسٹال کریں
```bash
pip install -r requirements.txt
```

### 2. Environment Variables سیٹ کریں
```bash
cp .env.example .env
# .env میں اپنی معلومات ڈالیں
```

### 3. Bot چلائیں
```bash
python bot.py
```

## 🔑 Environment Variables

- `BOT_TOKEN`: اپنا Telegram Bot Token
- `GEMINI_API_KEY`: Google Gemini API Key
- `TEMU_LINK`: Affiliate link
- `AFFILIATE_ID`: Affiliate ID
- `EMAIL`: سپورٹ کے لیے ای میل

## 📊 Database

Bot SQLite استعمال کرتا ہے جو خودکار طور پر بنایا جاتا ہے:
- `users`: صارفین کی معلومات
- `referrals`: ریفرل ٹریکنگ
- `affiliate_links`: affiliate لنکس

## 🎯 استعمال

### Telegram میں
1. `/start` - شروع کریں
2. مینو سے آپشن منتخب کریں
3. Affiliate لنک شیئر کریں اور کمائیں

### Affiliate Link
ہر صارف کو ایک یونیک لنک ملتا ہے:
```
https://t.me/your_bot?start=aff_USER_ID
```

## 💡 Development

نئی خصوصیات شامل کرنے کے لیے `bot.py` میں ترمیم کریں۔

## ⚠️ Security

- کبھی اپنی API keys شیئر نہ کریں
- `.env` فائل کو `.gitignore` میں رکھیں
- ہمیشہ environment variables استعمال کریں

## 📞 Support

Email: afridikhan9932449@gmail.com

---

**بنایا گیا**: 2026
**Status**: 🟢 Active
