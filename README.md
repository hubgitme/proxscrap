# 📊 نتایج استخراج: (آخرین بروزرسانی: 03:01 02-10-1405)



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
| 1 | `85.133.219.41` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.41&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 2 | `91.107.180.53` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.107.180.53&port=443&secret=3XnnAQIAAQAH8AMDhuJMOt0) |
| 3 | `65.109.106.179` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=65.109.106.179&port=443&secret=dd79e7010200010007f0030386e24c3add) |
| 4 | `85.133.219.12` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.12&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 5 | `b-telega.shop` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=b-telega.shop&port=443&secret=ee9a3f90be73d8392fd072f9860a2699de622d74656c6567612e73686f70) |
| 6 | `4vh4418.ir.meli-n13.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=4vh4418.ir.meli-n13.info&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 7 | `212.108.98.9` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=212.108.98.9&port=443&secret=dd1603010200010001fc030386e24c3add) |
| 8 | `62.60.184.21` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.21&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 9 | `79.137.196.223` | `1443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=1443&secret=eeee52288a1c9bf20ef3423488f8418c3f087777772e636c6f7564666c6172652e636f6d) |
| 10 | `8.89-bar.ir` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=8.89-bar.ir&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 11 | `oakpath.paperteapot.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=oakpath.paperteapot.com&port=8443&secret=eeeb6aa67c9a2a2c8f67b23b1aee1f2ae26f616b706174682e7061706572746561706f742e636f6d) |
| 12 | `85.133.196.60` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.60&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 13 | `79.137.196.223` | `2443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=2443&secret=eeeed28dc05b23b7ccba27a3d352abf1467c7777772e636c6f7564666c6172652e636f6d) |
| 14 | `85.133.196.45` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.45&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 15 | `195.26.26.141` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=195.26.26.141&port=8443&secret=dd83792b2c6f5c5bf45c2b96400ea85678) |
| 16 | `62.60.184.116` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.116&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 17 | `194.29.79.31` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=194.29.79.31&port=8443&secret=dd97263db18109de200103a1edac6c20a7) |
| 18 | `cover.hono.mrdatac.ir` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=cover.hono.mrdatac.ir&port=443&secret=1690010222018701fc030386e36c4bdd) |
| 19 | `87.248.149.203` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.149.203&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 20 | `185.99.135.31` | `4430` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=185.99.135.31&port=4430&secret=ee6f5287d83bff30ca701993886bb4acd67777772e636c6f7564666c6172652e636f6d) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
