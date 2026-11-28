# 📱 جدولي الذكي — تعليمات الإعداد

## الملفات المنشأة
```
Ai Table Setup/
├── index.html          ← صفحة الدخول / إنشاء حساب
├── schedule.html       ← صفحة الجدول الأسبوعي + AI
├── css/
│   └── style.css       ← تصميم Neumorphism كامل
└── firebase-config.js  ← ملف توثيق الإعداد
```

---

## 🔥 خطوة 1: إعداد Firebase

### أ) إنشاء مشروع Firebase
1. اذهب إلى [console.firebase.google.com](https://console.firebase.google.com)
2. اضغط **Add project** → اختر اسماً → أكمل الخطوات
3. في الصفحة الرئيسية للمشروع، اضغط على **Web icon** `</>`
4. سجّل التطبيق → ستحصل على `firebaseConfig`

### ب) تفعيل Authentication
1. من القائمة الجانبية: **Build → Authentication**
2. اضغط **Get started**
3. اختر **Email/Password** وفعّله

### ج) إنشاء Firestore Database
1. من القائمة الجانبية: **Build → Firestore Database**
2. اضغط **Create database**
3. اختر **Start in test mode** (للتطوير)
4. اختر أقرب region ليك

---

## 🔑 خطوة 2: إضافة إعدادات Firebase

افتح `index.html` و `schedule.html` وفي كلٍّ منهما ابحث عن:

```js
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_AUTH_DOMAIN",
  ...
};
```

استبدل القيم بإعداداتك الحقيقية من Firebase Console.

---

## 🤖 خطوة 3: إضافة مفتاح Gemini API

1. اذهب إلى [aistudio.google.com/app/apikey](https://aistudio.google.com/app/apikey)
2. اضغط **Create API key** (مجاني)
3. في `schedule.html` ابحث عن:
   ```js
   const GEMINI_API_KEY = "YOUR_GEMINI_API_KEY";
   ```
4. استبدلها بمفتاحك الحقيقي

---

## 🚀 خطوة 4: تشغيل التطبيق

افتح `index.html` في المتصفح مباشرة، أو استخدم **Live Server** في VS Code.

---

## ✨ ميزات التطبيق

| الميزة | التفاصيل |
|---|---|
| 🎨 التصميم | Neumorphism كامل (Light + Dark mode) |
| 🤖 AI | Gemini Flash — يفهم العربية ويضيف للجدول تلقائياً |
| 🔐 الحسابات | كل واحد عنده حسابه وجدوله الخاص |
| 📅 الجدول | أسبوعي (السبت → الجمعة) |
| ✅ المهام | إضافة / حذف / إكمال / أولويات |
| 🌙 الوضع الليلي | زرار تبديل بين فاتح وداكن |
| 💾 الحفظ | تلقائي على Firebase |

---

## 💬 أمثلة على استخدام AI

> "أضف مهمة رياضة كل يوم السبت الساعة 7 صباحاً"
> 
> "عندي اجتماع يوم الاثنين الساعة 3 العصر"
> 
> "احذف مهمة الرياضة من السبت"
> 
> "ايه اللي عندي يوم الثلاثاء؟"
