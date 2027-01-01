# 📊 نتایج استخراج: (آخرین بروزرسانی: 08:49 11-10-1405)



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
| 1 | `permiiium.lavazemi2.co.uk` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=permiiium.lavazemi2.co.uk&port=2096&secret=ee1603010200010001fc030386e24c3add7777772e7961686f6f2e636f6d) |
| 2 | `62.60.184.200` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.200&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 3 | `mashtibash.vafadari.co.uk` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=mashtibash.vafadari.co.uk&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 4 | `85.133.196.130` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.130&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 5 | `87.248.144.151` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.151&port=8880&secret=dd1603010200010001fc030386e24c3add) |
| 6 | `parts.kemerovo.online` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=parts.kemerovo.online&port=443&secret=ee1111222233334444555566667777888874342e6d79726b612e6469676974616c) |
| 7 | `87.248.144.81` | `2083` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.81&port=2083&secret=79e344818749bd7ac519130220c25d09) |
| 8 | `caboched.caesarism.genomic.siphuncle.vientiane.hapka.info` | `46124` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=caboched.caesarism.genomic.siphuncle.vientiane.hapka.info&port=46124&secret=4cc9acb8dcf18a94c0723d8f9ad27389) |
| 9 | `62.60.184.137` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.137&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 10 | `paydar.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=paydar.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 11 | `62.60.184.104` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.104&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 12 | `85.133.219.112` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.112&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 13 | `server2.esantion.info` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=server2.esantion.info&port=443&secret=00000000000000000000000000000000) |
| 14 | `spring.ashwren.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=spring.ashwren.xyz&port=8443&secret=eefd7fd1e8f728bad75c6c2cbf71854a526f7a6f6e2e7275) |
| 15 | `62.60.184.191` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.191&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 16 | `62.60.184.46` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.46&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 17 | `server63.server-space52.info` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=server63.server-space52.info&port=2020&secret=00000000000000000000000000000000) |
| 18 | `62.60.223.95` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.223.95&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 19 | `server.api.mur-mur.cv` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=server.api.mur-mur.cv&port=443&secret=1603010200010001fc030386e24c3add) |
| 20 | `opalhorizon.sorrelbay.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=opalhorizon.sorrelbay.xyz&port=443&secret=ee1bcb773581c1dda3ea34dea0705ac20b6f7a6f6e2e7275) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
