# 📊 نتایج استخراج: (آخرین بروزرسانی: 03:01 08-10-1405)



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
| 1 | `tables.tamarwood.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=tables.tamarwood.com&port=8443&secret=ee28082c3f326f60a2559737e719b5afad616c646572706174682e6272656e6b746563682e636f6d) |
| 2 | `87.248.144.88` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.88&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 3 | `85.133.219.38` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.38&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 4 | `62.60.184.101` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.101&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 5 | `62.60.184.235` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.235&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 6 | `85.133.199.95` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.95&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 7 | `2gh356.ir.ir.ir.meli-n12.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=2gh356.ir.ir.ir.meli-n12.info&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 8 | `79.137.205.236` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.205.236&port=443&secret=79e344818749bd7ac519130220c25d09) |
| 9 | `ariobarzanes.ir.igakwvwa.info` | `7443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ariobarzanes.ir.igakwvwa.info&port=7443&secret=79e344818749bd7ac519130220c25d09) |
| 10 | `host.banafsh.co.uk` | `2083` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=host.banafsh.co.uk&port=2083&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 11 | `176.65.135.69` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=176.65.135.69&port=443&secret=3XnnAQIAAQAH8AMDhuJMOt0) |
| 12 | `amper.road-digger.info` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=amper.road-digger.info&port=443&secret=dd89e344818749bd7ac121330220c25d09) |
| 13 | `62.60.184.200` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.200&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 14 | `figflora.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=figflora.brenktech.com&port=8443&secret=eed5333365c13229e0cc6430700259fb16666967666c6f72612e6272656e6b746563682e636f6d) |
| 15 | `87.248.144.82` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.82&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 16 | `proxy-daemi-s1.esantion.info` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=proxy-daemi-s1.esantion.info&port=443&secret=00000000000000000000000000000000) |
| 17 | `91.98.101.142` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.98.101.142&port=8443&secret=104462821249bd7ac519130220c8dd09) |
| 18 | `reef.kelpmoor.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=reef.kelpmoor.xyz&port=8443&secret=ee98647a841202bfaad8464ac5e6e03a6862726f777365722e79616e6465782e7275) |
| 19 | `167.233.238.97` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=167.233.238.97&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 20 | `hafez.naaab.lol` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=hafez.naaab.lol&port=8443&secret=dd104462821249bd7ac519130220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
