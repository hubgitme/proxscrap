# 📊 نتایج استخراج: (آخرین بروزرسانی: 21:08 26-09-1405)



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
| 1 | `47.82.73.42` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=47.82.73.42&port=443&secret=ee1038e00eaa4641b66428c8d5f5cedbf5617a7572652e6d6963726f736f66742e636f6d) |
| 2 | `115.masi.ir.he6fhd.ru` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=115.masi.ir.he6fhd.ru&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 3 | `2.189.84.23` | `9450` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=2.189.84.23&port=9450&secret=ddff9de92bfad6c2ac0a160666409a3095) |
| 4 | `62.60.184.137` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.137&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 5 | `oasissapphire.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=oasissapphire.brenktech.com&port=8443&secret=ee801b67c6a7ac77c031e32ba25b8381006f6173697373617070686972652e6272656e6b746563682e636f6d) |
| 6 | `web.net.rotinwest.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=web.net.rotinwest.com&port=443&secret=10400103324995b07c030386e886e7f1) |
| 7 | `91.107.140.144` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.107.140.144&port=443&secret=3XnnAQIAAQAH8AMDhuJMOt0) |
| 8 | `server2.esantion.info` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=server2.esantion.info&port=2020&secret=00000000000000000000000000000000) |
| 9 | `dewmint.sorrelbay.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=dewmint.sorrelbay.xyz&port=8443&secret=ee375ea1c51c7006b9c3276f31e9f792b2706574726f766963682e7275) |
| 10 | `speed.runserver.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=speed.runserver.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 11 | `fablegarden.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=fablegarden.valencaroast.com&port=8443&secret=ee18d6f7408c9eaba7ad56afaa88c4de0c6661626c6567617264656e2e76616c656e6361726f6173742e636f6d) |
| 12 | `85.133.219.34` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.34&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 13 | `85.133.204.13` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.204.13&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 14 | `62.60.184.230` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.230&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 15 | `brookcrystal.dornavolt.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=brookcrystal.dornavolt.com&port=8443&secret=ee3594e6131ded81a08d2db4656f79655562726f6f6b6372797374616c2e646f726e61766f6c742e636f6d) |
| 16 | `62.60.184.63` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.63&port=2053&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 17 | `edge.turboass.live` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=edge.turboass.live&port=443&secret=ee51116f4018a2b3dfc9bda286c52afe9f656467652e747572626f6173732e6c697665) |
| 18 | `olive.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=olive.brenktech.com&port=8443&secret=ee4221a81a2d7e2b542772a118adcd18e96f6c6976652e6272656e6b746563682e636f6d) |
| 19 | `87.248.144.92` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.92&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 20 | `cdn.donttouchmeon.com` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=cdn.donttouchmeon.com&port=2053&secret=ee73e27ec7015b3362e0912f9fdf25db4463646e2e646f6e74746f7563686d656f6e2e636f6d) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
