# 📊 نتایج استخراج: (آخرین بروزرسانی: 21:01 10-09-1405)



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
| 1 | `tazenafas.dingi3.co.uk` | `4455` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=tazenafas.dingi3.co.uk&port=4455&secret=dd104462821249bd7ac519130220c25d09) |
| 2 | `5.222.49.21` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.49.21&port=8443&secret=1603010200010001fc030386e24c3add) |
| 3 | `suodbo.co.uk` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=suodbo.co.uk&port=443&secret=eef0eeb0bd9adc4fd4a93994ee3b2a216b63646e2e79656b74616e65742e636f6d) |
| 4 | `185.214.101.204` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=185.214.101.204&port=8443&secret=ee4a5fca6f70a8d6f40d48660c7ab8f16c7777772e636c6f7564666c6172652e636f6d) |
| 5 | `5.222.20.144` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.20.144&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 6 | `5.222.21.217` | `6600` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.21.217&port=6600&secret=d88db99ee3721f0fcb40a4ff63b5cd28) |
| 7 | `85.133.200.13` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.13&port=8880&secret=79e344818749bd7ac519130220c25d09) |
| 8 | `perfect.lavazem3.co.uk` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=perfect.lavazem3.co.uk&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 9 | `soheil.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=soheil.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 10 | `91.108.240.224` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.108.240.224&port=443&secret=ee4e37ef322ac52cdb7653add28574367a7777772e636c6f7564666c6172652e636f6d) |
| 11 | `mci.herze.ir.abbbbaaai.info` | `7443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=mci.herze.ir.abbbbaaai.info&port=7443&secret=79e344818749bd7ac519130220c25d09) |
| 12 | `94.156.112.85` | `7777` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=94.156.112.85&port=7777&secret=18f6873694820990940da32873c239bd) |
| 13 | `138.201.223.116` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=138.201.223.116&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 14 | `162.55.45.247` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=162.55.45.247&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 15 | `5.222.0.9` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.0.9&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 16 | `tare.shambelile.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=tare.shambelile.co.uk&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 17 | `89.34.219.173` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=89.34.219.173&port=8443&secret=95289ad6fde8e311b3b3e2747d083a9f) |
| 18 | `162.19.156.148` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=162.19.156.148&port=443&secret=dd1888fa54d5a5382fba0cfe80fdfbafef) |
| 19 | `176.117.107.190` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=176.117.107.190&port=2096&secret=dd3586bc4ed735a4fdd192f325e4a40d22) |
| 20 | `api.esantion.info` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=api.esantion.info&port=443&secret=00000000000000000000000000000000) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
