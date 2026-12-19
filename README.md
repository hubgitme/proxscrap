# 📊 نتایج استخراج: (آخرین بروزرسانی: 03:13 29-09-1405)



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
| 1 | `87.248.144.40` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.40&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 2 | `awd.subaru-volga.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=awd.subaru-volga.com&port=443&secret=ee54701e1686de96a44721501a7bee9e4c6c796e657474652e6d79726b612e6469676974616c) |
| 3 | `62.60.223.10` | `8080` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.223.10&port=8080&secret=104462821249bd7ac519130220c25d09) |
| 4 | `bo0ji.co.uk` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=bo0ji.co.uk&port=443&secret=ddf0eeb0bd9adc4fd4a93994ee3b2a216b) |
| 5 | `plum.dornavolt.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=plum.dornavolt.com&port=8443&secret=eeacef3237ee0e341cde2b41542daced31706c756d2e646f726e61766f6c742e636f6d) |
| 6 | `www.esantion.info` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=www.esantion.info&port=443&secret=00000000000000000000000000000000) |
| 7 | `91.107.150.42` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.107.150.42&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 8 | `85.133.196.60` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.60&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 9 | `tulippalm.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=tulippalm.brenktech.com&port=8443&secret=ee9f58ceb54a574a4997c3d06ae6ae3fa374756c697070616c6d2e6272656e6b746563682e636f6d) |
| 10 | `85.133.196.12` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.12&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 11 | `185.99.135.31` | `4430` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=185.99.135.31&port=4430&secret=ee6f5287d83bff30ca701993886bb4acd67777772e636c6f7564666c6172652e636f6d) |
| 12 | `85.133.196.35` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.35&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 13 | `176.117.107.219` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=176.117.107.219&port=8443&secret=NICETOMEETYOUAAAAAAAAA==) |
| 14 | `79.137.196.223` | `2443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=2443&secret=eeeed28dc05b23b7ccba27a3d352abf1467c7777772e636c6f7564666c6172652e636f6d) |
| 15 | `mobile.prxtg.top` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=mobile.prxtg.top&port=443&secret=ee8ae40a2aa7554a058f3340b6449e4e666d6f62696c652e70727874672e746f70) |
| 16 | `birch.ashwren.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=birch.ashwren.xyz&port=8443&secret=eea82a786ec952abcb4fe6929c6263cce36f7a6f6e2e7275) |
| 17 | `62.60.184.19` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.19&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 18 | `61.new1.ramkal12.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=61.new1.ramkal12.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 19 | `85.133.196.45` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.45&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 20 | `1.1.1.1.forwarding-co.site` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=1.1.1.1.forwarding-co.site&port=443&secret=00000000000000000000000000000000) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
