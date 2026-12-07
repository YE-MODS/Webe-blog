# webe-blog — منصة تفعيل قوالب بلوجر

نظام تفعيل مربوط بالمدونة نفسها: المشتري بيدخل بحساب جوجل، النظام بيقرا مدوناته من Blogger API،
بيختار مدونة واحدة، والترخيص بيتقفل على `blogId` بتاعها. أي مدونة تانية على نفس الحساب بتفضل مجانية.

## الملفات
| الملف | إيه ده |
|---|---|
| `index.html` | الموقع كله: تسجيل الدخول، اختيار المدونة، التفعيل، لوحة الأدمن، كود القالب |
| `login.html` | تحويل للصفحة الرئيسية (كانت صفحة دخول قديمة) |
| `dashboard.html` | تحويل للصفحة الرئيسية (كانت لوحة قديمة مكسورة) |
| `landing.html` | صفحة عرض وبيع القالب (هيرو، مزايا، مقارنة، سعر، أسئلة) |
| `assets/` | صور القالب الحقيقية (webp) — لازم تترفع مع الصفحة |
| `firestore.rules` | قواعد Firestore — لازم تتنشر |

## اللي لازم يتعمل مرة واحدة في Firebase / جوجل

المشروع: `web-blog-t` — وقاعدة البيانات بالاسم **`webbloog`** (مش `(default)`).

1. **Authentication ← Sign-in method**: فعّل **Google**. (وحط إيميل الدعم.)
2. **Authentication ← Settings ← Authorized domains**: ضيف `ye-mods.github.io`.
3. **Google Cloud Console** (نفس المشروع) ← **APIs & Services ← Library**: فعّل **Blogger API v3**.
4. **OAuth consent screen**: ضيف الصلاحية `https://www.googleapis.com/auth/blogger`.
   لو التطبيق على وضع Testing، ضيف إيميلك وإيميل أي حد هيجرب كـ Test user.
5. **Firestore Database ← Rules**: اختار قاعدة **webbloog** من قايمة القواعد (مش (default))، الصق محتوى `firestore.rules` واضغط **Publish**. القواعد بتتنشر لكل قاعدة لوحدها.
6. ارفع `index.html` و`login.html` و`dashboard.html` و`landing.html` في روت الريبو، وفولدر `assets` زي ما هو (فيه صور القالب).

بعد كده: افتح الموقع، سجّل دخول بجوجل، اختار المدونة، اضغط «فعّل المدونة المختارة».

## الأدمن
بريد الأدمن مكتوب في مكانين (لازم يتطابقوا):
- `index.html` ← `CFG.adminEmail`
- `firestore.rules` ← دالة `isAdmin()`

الأدمن بس اللي بيشوف قايمة كل التراخيص، ويقدر يمدد، يرقّي لمدفوعة، ويوقف.

## صفحة البيع
`landing.html` صفحة عرض وبيع: هيرو، مزايا، معاينة، مقارنة مجاني/مدفوع، سعر، أسئلة شائعة.
النصوص والأرقام فيها **مسودة** — عدّلها على اللي يخصك (السعر، المزايا، الشعار).
الصور اللي فيها هي سكرين شوتس حقيقية للقالب (assets/home-mobile.webp وpost-mobile.webp وhome-desktop.webp).
لو غيّرت القالب، بدّل الصور بنفس الأسماء وهتتحدث لوحدها. الصور webp عشان تبقى خفيفة (المجموع ~١٧٠ كيلو).

## ربط القالب بالترخيص
الكود اللي في تبويب «كود التفعيل في القالب» بيتحط قبل `</body>`، ومعاه في الهيد:

```xml
<meta name="blogger-blog-id" content="<data:blog.blogId/>"/>
```

بعدها القالب بيقرا:

```js
window.BloggerLicense.ready.then(function (info) {
  // info = { active: true|false, plan: 'pro'|'free', blogId, checked }
  if (!info.active) { /* شغّل نسخة المجاني */ }
});
```

- في طلب واحد بس (قراءة مستند واحد)، ومفيش أي مكتبة خارجية.
- لو مفيش رد في **١.٨ ثانية**، أو النت وقع، أو الترخيص مش موجود → `active: false` ونسخة المجاني. الصفحة مش بتتعلق.
- كمان: `<html data-license-plan="pro|free">` وحدث `blogger-license` على `window`.

## شكل مستند الترخيص
`licenses/{blogId}`

```json
{
  "blogId": "7065175033273792935",
  "blogName": "اسم المدونة",
  "blogUrl": "https://example.blogspot.com/",
  "owner": "uid بتاع حساب جوجل",
  "plan": "trial | pro",
  "status": "active | revoked",
  "activatedAt": "<timestamp>",
  "expiresAt": "<timestamp>"
}
```

الإيميل مش مخزّن هنا (المستند مقروء لأي حد عشان القالب يشوفه). الإيميل في `licenseContacts/{blogId}` وقراءته للأدمن بس.
