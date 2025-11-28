# 🚀 خطوات النشر على GitHub Pages

لقد قمت بتجهيز المشروع بالكامل للنشر. الآن نحتاج فقط لربطه بـ GitHub.

## 1️⃣ إنشاء مستودع (Repository) جديد
1. اذهب إلى [GitHub.com](https://github.com/new).
2. أنشئ مستودعاً جديداً (New Repository).
3. سمّه مثلاً: `horus-kemet-ai`.
4. **لا** تقم بإضافة README أو .gitignore أو License (لأننا أضفناهم بالفعل).
5. اضغط **Create repository**.

## 2️⃣ إعداد Git (إذا لم يكن معداً)
افتح التيرمينال (Terminal) في مجلد المشروع ونفذ الأوامر التالية لتعريف نفسك (استبدل البيانات ببياناتك):

```bash
git config user.email "you@example.com"
git config user.name "Your Name"
```

ثم قم بحفظ التغييرات:

```bash
git add .
git commit -m "Initial commit"
```

## 3️⃣ ربط المشروع ورفع الكود
انسخ الأوامر التالية ونفذها (استبدل `YOUR_USERNAME` باسم المستخدم الخاص بك):

```bash
# إضافة رابط المستودع
git remote add origin https://github.com/YOUR_USERNAME/horus-kemet-ai.git

# رفع الكود الأساسي
git branch -M main
git push -u origin main
```

## 4️⃣ نشر الموقع (Deploy)
بعد رفع الكود، نفذ هذا الأمر لنشر الموقع:

```bash
npm run deploy
```

✅ **مبروك!** سيظهر لك رابط الموقع (مثلاً: `https://YOUR_USERNAME.github.io/horus-kemet-ai/`) في التيرمينال بعد انتهاء النشر.
