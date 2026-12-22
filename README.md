<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# ترميز البيانات

**قاعدة64 وقاعدة32 والسداسي وPEM وDER وCBOR وMessagePack والأعداد متغيرة الطول**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

**العربية** · [English](docs/en/README.md)

</div>

<div dir="rtl">

الترميزات التي تحمل البيانات الثنائية في النصوص والملفات وبروتوكولات الشبكة. والمفككات صارمة: المدخل المخالف للصيغة يرفض بخطأ ولا يخمن.

## الميزات

- الترميزات النصية: قاعدة64 وصورتها للعناوين وقاعدة32 والسداسي
- صيغ الكائنات الثنائية: CBOR (RFC 8949) وMessagePack
- ترميزات الشهادات والمفاتيح: PEM (RFC 7468) وDER الصارم
- أعداد متغيرة الطول بلا إشارة وبإشارة وبالترميز المتعرج
- قاعدة64 والسداسي على التدفقات، ومحولات للقارئات والكاتبات القياسية

## التثبيت

باستعمال [سوباكس](https://github.com/sultan-language/supax)، من دليل المشروع:

<div dir="ltr">

```sh
supax add data_encoding
```

</div>

## الوحدات

| الوحدة | الاسم الإنجليزي | المحتوى |
|---|---|---|
| `ترميز_البيانات.قاعدة64` | `data_encoding.base64` | قاعدة64 وصورتها للعناوين |
| `ترميز_البيانات.قاعدة32` | `data_encoding.base32` | قاعدة32 |
| `ترميز_البيانات.سداسي` | `data_encoding.hex` | السداسي |
| `ترميز_البيانات.بي_إي_إم` | `data_encoding.pem` | كتل PEM |
| `ترميز_البيانات.دي_إي_آر` | `data_encoding.der` | قراءة عناصر DER وكتابتها |
| `ترميز_البيانات.سيبور` | `data_encoding.cbor` | صيغة CBOR |
| `ترميز_البيانات.ماسج_باك` | `data_encoding.msgpack` | صيغة MessagePack |
| `ترميز_البيانات.فارنت` | `data_encoding.varint` | الأعداد متغيرة الطول |
| `ترميز_البيانات.مرمزات` | `data_encoding.codecs` | الترميز والفك عبر القارئات والكاتبات |

## ملاحظات

- تقرأ CBOR وMessagePack عنصرا بعد عنصر، ولا تبنى وثيقة في الذاكرة.

## الاعتماديات

تثبت تلقائيا: [datetime](https://github.com/supax0/datetime)

## الترخيص

[MIT](LICENSE)

</div>
