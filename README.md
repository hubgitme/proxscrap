# 📊 نتایج استخراج: (آخرین بروزرسانی: 21:01 19-09-1405)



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
| 1 | `lemonmoss45.mywire.org` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=lemonmoss45.mywire.org&port=8443&secret=dd70746ef0b2d5c1b9cb71566e646280d2) |
| 2 | `159.195.209.67` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=159.195.209.67&port=443&secret=ee4fb200efee69e1483217f47443884045706574726f766963682e7275) |
| 3 | `canyon.paperteapot.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=canyon.paperteapot.com&port=443&secret=eed09fb30e9ba945e3eb272875413c8c9463616e796f6e2e7061706572746561706f742e636f6d) |
| 4 | `87.248.144.80` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.80&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 5 | `87.248.144.219` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.219&port=8880&secret=3RYDAQIAAQAB_AMDhuJMOt0) |
| 6 | `85.133.200.240` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.240&port=443&secret=dd1603010200010001fc030386e24c3add) |
| 7 | `85.133.199.21` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.21&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 8 | `85.133.200.149` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.149&port=2053&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 9 | `ir.closcloud.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ir.closcloud.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 10 | `103.190.233.20` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=103.190.233.20&port=443&secret=ee00000000000000000000000000000000636c6f7564666c6172652e636f6d) |
| 11 | `66.63.162.192` | `9443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=66.63.162.192&port=9443&secret=eeaf476670f9161514e051899e390297aa7777772e636c6f7564666c6172652e636f6d) |
| 12 | `85.133.199.22` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.22&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 13 | `85.133.200.213` | `115` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.213&port=115&secret=7hYDAQIAAQAB_AMDhuJMOt1kb3dubG9hZC5pcg) |
| 14 | `behtarin.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=behtarin.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 15 | `srv-kmgybb.sixlimp.shop` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=srv-kmgybb.sixlimp.shop&port=443&secret=ee75c62721fd8bb33bcf33f6e43d165c50646c2e676f6f676c652e636f6d) |
| 16 | `87.248.144.92` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.92&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 17 | `13.140.208.52` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=13.140.208.52&port=8443&secret=eef84c24eeb7071949f2322e46382f702c636c6f7564666c6172652e636f6d) |
| 18 | `85.133.219.33` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.33&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 19 | `65.108.209.220` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=65.108.209.220&port=443&secret=ee1a499af9a7a18282da82e30714402e157777772e6165726f666c6f742e7275) |
| 20 | `malopo59.ashwren.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=malopo59.ashwren.xyz&port=443&secret=ee7f5e771494e85b136c03fd8ed176b77b62726f777365722e79616e6465782e7275) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
