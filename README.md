# 📊 نتایج استخراج: (آخرین بروزرسانی: 13:16 17-09-1405)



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
| 1 | `85.133.200.155` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.155&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 2 | `dev.vetka.rest` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=dev.vetka.rest&port=443&secret=eecdd6a7c79fc13f435c20a0874f0658da6465762e7665746b612e72657374) |
| 3 | `91.107.170.11` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.107.170.11&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 4 | `212.108.98.204` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=212.108.98.204&port=443&secret=1603010200010001fc030386e24c3add) |
| 5 | `87.248.149.48` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.149.48&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 6 | `tnnls.k.vu` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=tnnls.k.vu&port=443&secret=eefcbdb7ddc543db19046e07a2861cf5ee746e6e6c732e6b2e7675) |
| 7 | `srv-pyibmm.nova-seacology-2.shop` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=srv-pyibmm.nova-seacology-2.shop&port=443&secret=ee1fe78b9f487641571195c4af28b40351646c2e676f6f676c652e636f6d) |
| 8 | `85.133.200.149` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.149&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 9 | `srv-kmgybb.sixlimp.shop` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=srv-kmgybb.sixlimp.shop&port=443&secret=ee75c62721fd8bb33bcf33f6e43d165c50646c2e676f6f676c652e636f6d) |
| 10 | `85.133.196.35` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.35&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 11 | `all-internets.ir.yplkmbcyu.info` | `88` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=all-internets.ir.yplkmbcyu.info&port=88&secret=ee0000f00f0f775555fffffff5006e2e697374617469632e666172616b61762e636f6d) |
| 12 | `212.108.98.201` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=212.108.98.201&port=443&secret=1603010200010001fc030386e24c3add) |
| 13 | `66.63.162.192` | `9443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=66.63.162.192&port=9443&secret=eeaf476670f9161514e051899e390297aa7777772e636c6f7564666c6172652e636f6d) |
| 14 | `87.248.144.214` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.214&port=8880&secret=3XnjRIGHSb16xRkTAiDCXQk) |
| 15 | `139.162.185.240` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=139.162.185.240&port=443&secret=ee0c19d0d9e710accc359cdc2b1b3939ef3133392d3136322d3138352d3234302e6261636b6e616d652e696f) |
| 16 | `50.116.37.226` | `4366` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=50.116.37.226&port=4366&secret=dd79e344818749bd7ac519130220c25d09) |
| 17 | `server83.esantion.info` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=server83.esantion.info&port=2020&secret=00000000000000000000000000000000) |
| 18 | `87.248.149.214` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.149.214&port=8880&secret=dd79e344818749bd7ac519130220c25d09) |
| 19 | `5.222.38.9` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.38.9&port=8443&secret=1603010200010001fc030386e24c3add) |
| 20 | `puot.mozitop.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=puot.mozitop.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
