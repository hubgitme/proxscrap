# 📊 نتایج استخراج: (آخرین بروزرسانی: 18:43 15-09-1405)



این پروژه یک اسکریپت پایتون برای جمع‌آوری خودکار پروکسی‌های MTProto تلگرام از منابع متنی و کانال‌های تلگرام است. پروکسی‌ها در فایل `proxy.txt` ذخیره می‌شوند و هر 3 ساعت به‌صورت خودکار به‌روزرسانی می‌شوند.

## ✨ درباره پروژه

این اسکریپت با استفاده از `requests` برای منابع متنی و کانال‌های تلگرام، پروکسی‌های MTProto را جمع‌آوری می‌کند. پروکسی‌های تکراری حذف شده و نتایج در فایل `proxy.txt` ذخیره می‌شوند. این فرآیند به‌صورت خودکار با **GitHub Actions** هر 3 ساعت اجرا می‌شود.

## 🚀 ویژگی‌ها
- 🌐 جمع‌آوری پروکسی از منابع متنی و کانال‌های تلگرام
- 🔄 به‌روزرسانی خودکار هر 3 ساعت
- 🗑 حذف پروکسی‌های تکراری
- 🔑 بدون نیاز به API تلگرام
- 📱 مناسب برای کاربران در جستجوی پروکسی‌های فعال MTProto

## 📋 پیش‌نیازها
- 🐍 پایتون 3.11
- 📦 کتابخانه‌های مورد نیاز: `requests`, `beautifulsoup4`, `pytz`, `jdatetime`
- نصب وابستگی‌ها با: `pip install -r requirements.txt`

## 🛠 نحوه استفاده
1. فایل `proxy.txt` را از [اینجا](proxy.txt) دانلود کنید.
2. لینک‌های پروکسی (با فرمت `tg://proxy?...` یا `https://t.me/proxy?...`) را در کلاینت تلگرام وارد کنید.
3. در جدول زیر، روی لینک‌های ستون **لینک پروکسی** کلیک کنید تا به تلگرام هدایت شوید یا لینک را کپی کنید.
4. برای به‌روزرسانی دستی، به تب **Actions** در مخزن بروید و روی **Run workflow** کلیک کنید.

## 🌍 منابع پروکسی
- **منابع متنی**:
  - [MhdiTaheri/ProxyCollector](https://raw.githubusercontent.com/MhdiTaheri/ProxyCollector/main/proxy.txt)
  - [SoliSpirit/mtproto](https://raw.githubusercontent.com/SoliSpirit/mtproto/master/all_proxies.txt)
  - [itsyebekhe.github.io/MTProtoNexus/extracted_proxies.json](https://itsyebekhe.github.io/MTProtoNexus/extracted_proxies.json)
  - [darkvibez456/mtproto-proxy-auto](https://raw.githubusercontent.com/darkvibez456/mtproto-proxy-auto/refs/heads/main/proxies.txt)
- **کانال‌های تلگرام**:
  - webproxy, iporoto, HiProxy, iproxy, iRoProxy, proxyforopeta, IRN_Proxy, MProxy_ir, ProxyHagh, PyroProxy, ProxyMTProto, MTPro_XYZ, vpns, mtmvpn, asr_proxy, proxyskyy, MFDL000

## 📈 نمونه پروکسی‌ها
جدول زیر نمونه‌ای از 20 پروکسی فعال از فایل `proxy.txt` را نمایش می‌دهد. برای استفاده، روی لینک پروکسی کلیک کنید یا آن را کپی کنید:

| # | سرور (Server) | پورت (Port) | وضعیت | لینک پروکسی |
|---|---------------|-------------|-------|-------------|
| 1 | `web.esantion.info` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=web.esantion.info&port=2020&secret=00000000000000000000000000000000) |
| 2 | `50.116.37.226` | `4366` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=50.116.37.226&port=4366&secret=dd79e344818749bd7ac519130220c25d09) |
| 3 | `87.248.144.98` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.98&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 4 | `87.248.144.151` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.151&port=8880&secret=dd1603010200010001fc030386e24c3add) |
| 5 | `static.b-telega.shop` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=static.b-telega.shop&port=443&secret=eec9f4da3fdfbfccdb13cd63d487b4804273746f72652e737465616d706f77657265642e636f6d) |
| 6 | `87.248.144.212` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.212&port=8880&secret=dd79e344818749bd7ac519130220c25d09) |
| 7 | `87.248.144.222` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.222&port=8880&secret=dd1603010200010001fc030386e24c3add) |
| 8 | `85.133.219.16` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.16&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 9 | `pro.khoorshid.co.uk` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=pro.khoorshid.co.uk&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 10 | `88.99.211.15` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=88.99.211.15&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 11 | `2.31.160.51` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=2.31.160.51&port=443&secret=dddfa600d7ef245fa1b0b2629bf0a92548) |
| 12 | `puot.mozitop.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=puot.mozitop.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 13 | `87.248.149.203` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.149.203&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 14 | `cdn.turboass.live` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=cdn.turboass.live&port=443&secret=7lERb0AYorPfyb2ihsUq_p9lZGdlLnR1cmJvYXNzLmxpdmU) |
| 15 | `87.248.149.221` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.149.221&port=8880&secret=dd1603010200010001fc030386e24c3add) |
| 16 | `fandogh.co.uk` | `4455` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=fandogh.co.uk&port=4455&secret=dd104462821249bd7ac519130220c25d09) |
| 17 | `91.234.147.37` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.234.147.37&port=2020&secret=00000000000000000000000000000000) |
| 18 | `87.248.144.50` | `2083` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.50&port=2083&secret=79e344818749bd7ac519130220c25d09) |
| 19 | `85.133.200.154` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.154&port=2053&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 20 | `17fh.masi.ir.he6fhd.ru` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=17fh.masi.ir.he6fhd.ru&port=8443&secret=dd104462821249bd7ac519130220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
