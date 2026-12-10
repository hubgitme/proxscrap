# 📊 نتایج استخراج: (آخرین بروزرسانی: 05:53 19-09-1405)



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
| 1 | `192.109.10.191` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=192.109.10.191&port=443&secret=ee780f64f9379ead58685811daba6cda2d7570646174652e6d6963726f736f66742e636f6d) |
| 2 | `samecore.sincevidaokthen.co.uk` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=samecore.sincevidaokthen.co.uk&port=443&secret=ca2a359591ad2004613c455c1f4d8d90) |
| 3 | `mci.ertasf.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=mci.ertasf.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 4 | `core.proxynet.one` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=core.proxynet.one&port=443&secret=ee4979a9ce2ee71a636dcf3b305825745a636f72652e70726f78796e65742e6f6e65) |
| 5 | `65.21.227.250` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=65.21.227.250&port=443&secret=3XnnAQIAAQAH8AMDhuJMOt0) |
| 6 | `nab.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=nab.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 7 | `87.248.144.253` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.253&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 8 | `proxy-daemi-s1.esantion.info` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=proxy-daemi-s1.esantion.info&port=443&secret=00000000000000000000000000000000) |
| 9 | `79.137.196.223` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=8443&secret=eeeeacd334a255675ccc880cb6b8c9caf07777772e636c6f7564666c6172652e636f6d) |
| 10 | `ir.closcloud.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ir.closcloud.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 11 | `web.eldoradou.living` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=web.eldoradou.living&port=443&secret=10400103324995b07c030386e886e7f1) |
| 12 | `87.248.144.213` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.213&port=8880&secret=3XnjRIGHSb16xRkTAiDCXQk) |
| 13 | `172.245.219.148` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=172.245.219.148&port=443&secret=ee00000000000000000000000000000000636c6f7564666c6172652e636f6d) |
| 14 | `22s.ir.meli-n13.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=22s.ir.meli-n13.info&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 15 | `proxy.irmnets.com` | `4366` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=proxy.irmnets.com&port=4366&secret=dd79e344818749bd7ac519130220c25d09) |
| 16 | `87.248.144.218` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.218&port=8880&secret=dd1603010200010001fc030386e24c3add) |
| 17 | `87.248.144.157` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.157&port=8880&secret=dd1603010200010001fc030386e24c3add) |
| 18 | `46.38.233.231` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=46.38.233.231&port=443&secret=ee60255f3756112c304340ab9d7573a8) |
| 19 | `185.126.237.124` | `4455` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=185.126.237.124&port=4455&secret=dd104462821249bd7ac519130220c25d09) |
| 20 | `85.133.196.11` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.11&port=8443&secret=104462821249bd7ac519130220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
