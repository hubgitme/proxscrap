# 📊 نتایج استخراج: (آخرین بروزرسانی: 09:01 07-10-1405)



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
| 1 | `85.133.219.38` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.38&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 2 | `62.60.184.152` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.152&port=2053&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 3 | `matrixxx.wtf` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=matrixxx.wtf&port=443&secret=ee9250b2b65b8921d01a306376fc2dd2ca6d617472697878782e777466) |
| 4 | `62.60.190.13` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.190.13&port=2020&secret=dd1603010200010001fc030386e24c3add) |
| 5 | `pine.tarvenlogic.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=pine.tarvenlogic.com&port=8443&secret=eedde249c7c14c3cd7e481823a3454c0e170696e652e74617276656e6c6f6769632e636f6d) |
| 6 | `62.60.184.219` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.219&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 7 | `plus.maheno.my` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=plus.maheno.my&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 8 | `62.60.184.70` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.70&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 9 | `62.60.184.23` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.23&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 10 | `62.60.184.207` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.207&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 11 | `85.133.224.10` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.224.10&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 12 | `67.159.52.118` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=67.159.52.118&port=443&secret=eea4fe5aa1555a2a037da9a96bb22f1e847777772e676f6f676c652e636f6d) |
| 13 | `5.57.37.133` | `9443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.57.37.133&port=9443&secret=dd437456702e7b3b25ca7db1f851428d81) |
| 14 | `85.133.219.112` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.112&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 15 | `vasle.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=vasle.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 16 | `62.60.184.106` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.106&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 17 | `85.133.194.31` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.194.31&port=2020&secret=dd1603010200010001fc030386e24c3add) |
| 18 | `2gh356.ir.ir.ir.meli-n12.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=2gh356.ir.ir.ir.meli-n12.info&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 19 | `nocloudnew.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=nocloudnew.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 20 | `river.ostrelcraft.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=river.ostrelcraft.com&port=8443&secret=ee8e1c710afb4e07e6d6baed0c8c2881a172697665722e6f737472656c63726166742e636f6d) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
