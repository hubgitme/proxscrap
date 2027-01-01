# 📊 نتایج استخراج: (آخرین بروزرسانی: 15:02 11-10-1405)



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
| 1 | `eyiran35.suser.ir` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=eyiran35.suser.ir&port=2020&secret=00000000000000000000000000000000) |
| 2 | `91.107.174.77` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.107.174.77&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 3 | `37.27.38.205` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=37.27.38.205&port=443&secret=ee9d659fc2ae43e0b8323c082960233d7b7777772e636c6f7564666c6172652e636f6d) |
| 4 | `195.18.10.204` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=195.18.10.204&port=443&secret=eecBAgABAAfwAwOG4kw63QAAAARueWVrdGFuZXQuY29tZmFyYWthdi5jb212YW4ubmFqdmEuY29t) |
| 5 | `62.60.184.207` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.207&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 6 | `ir-www.webmastering.info` | `5500` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ir-www.webmastering.info&port=5500&secret=88e462779949db7ec888130660c40c77) |
| 7 | `ceramICs.harborkiln.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ceramICs.harborkiln.com&port=8443&secret=ee2e204a6ae022fb3e8fffb0ac66a3081e62617972696467652e76616c656e6361726f6173742e636f6d) |
| 8 | `91.107.170.11` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.107.170.11&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 9 | `delta.heronglade.space` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=delta.heronglade.space&port=8443&secret=ee251f38427f89013b28f9114a754ee704706574726f766963682e7275) |
| 10 | `179.253.93.86` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=179.253.93.86&port=8443&secret=eeb7e968928916916a7bed06e219ce81266f7a6f6e2e7275) |
| 11 | `176.117.107.18` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=176.117.107.18&port=443&secret=eef3a73c230e832256543853a05c3af4527777772e636c6f7564666c6172452e636f6d) |
| 12 | `25dh69.ir.meli-n13.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=25dh69.ir.meli-n13.info&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 13 | `62.60.184.63` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.63&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 14 | `62.60.184.98` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.98&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 15 | `are-are-are.ir.paeez-amad.info` | `88` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=are-are-are.ir.paeez-amad.info&port=88&secret=ee0000f00f0f775555fffffff5006e2e697374617469632e666172616b61762e636f6d) |
| 16 | `85.133.199.131` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.131&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 17 | `85.133.200.192` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.192&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 18 | `cedarbakes.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=cedarbakes.com&port=8443&secret=ee0bd570cde2e809421b4d04fd7d33972d6f616b2e74617276656e6c6f6769632e636f6d) |
| 19 | `c59.ir.meli-n13.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=c59.ir.meli-n13.info&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 20 | `62.60.184.168` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.168&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
