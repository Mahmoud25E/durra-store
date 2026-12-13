# DURRA | درّة — متجر إكسسوارات

- `index.html` — المتجر للعملاء (منتجات من Firestore لو متاحة، وإلا الـ64 قطعة المدمجة).
- `admin.html` — داشبورد منفصلة: إضافة/تعديل/حذف منتجات بالصور، وطلبات بحالاتها.
- `firebase-config.js` — إعدادات مشروع Firebase `durra-store-84f75`.
- `firestore.rules` — قواعد الحماية (تتنشر في Firebase Console).
- `products.json` — الـ64 قطعة الأصلية، لزر الاستيراد في الداشبورد.

## خطوات التفعيل (مرة واحدة)
1. Firebase Console > Firestore Database > Create database (production mode).
2. Firestore > Rules: الصق محتوى `firestore.rules` ودوس Publish.
3. Authentication > Sign-in method: فعّل Email/Password، وبعدين Users > Add user بالإيميل `mahmoud020103@gmail.com` وباسورد من عندك.
4. GitHub repo > Settings > Pages: اختر branch `main` وفولدر `/ (root)` واحفظ.
5. افتح الداشبورد وسجل دخول، ودوس زر استيراد الـ64 قطعة مرة واحدة.
