# 📊 نتایج استخراج: (آخرین بروزرسانی: 13:22 04-10-1405)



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
| 1 | `85.133.219.14` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.14&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 2 | `62.60.184.63` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.63&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 3 | `85.133.219.18` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.18&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 4 | `62.60.184.210` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.210&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 5 | `lark.sorrelbay.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=lark.sorrelbay.xyz&port=443&secret=eecaf069ca63b45ad53e55bb6d55b45b566f7a6f6e2e7275) |
| 6 | `108.130.22.147` | `23` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=108.130.22.147&port=23&secret=ddeed0e0e0de0de00e000e00e0ee0e0e02) |
| 7 | `5.222.214.97` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.214.97&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 8 | `0746.ir.ir.ir.meli-n12.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=0746.ir.ir.ir.meli-n12.info&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 9 | `barsik.subaru-volga.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=barsik.subaru-volga.com&port=443&secret=ee04daa35f7150d1d16c43f270c26831086a61726b6f2e6d79726b612e6469676974616c) |
| 10 | `85.133.224.5` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.224.5&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 11 | `85.133.224.136` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.224.136&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 12 | `194.120.230.26` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=194.120.230.26&port=443&secret=dd79e7010200010007f0030386e24c3add) |
| 13 | `4x4.subaru-volga.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=4x4.subaru-volga.com&port=443&secret=ee54701e1686de96a44721501a7bee9e4c6c796e657474652e6d79726b612e6469676974616c) |
| 14 | `prater.shoeblack.sunny.teleseryepinoytv.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=prater.shoeblack.sunny.teleseryepinoytv.com&port=443&secret=eedd184c9cc739c88d2c2e9fa110ca6281647a656e2e7275) |
| 15 | `85.133.196.65` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.65&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 16 | `5.222.221.122` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.221.122&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 17 | `91.98.110.59` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.98.110.59&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 18 | `65.109.147.39` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=65.109.147.39&port=443&secret=3XnnAQIAAQAH8AMDhuJMOt0) |
| 19 | `brookcrystal.dornavolt.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=brookcrystal.dornavolt.com&port=8443&secret=ee3594e6131ded81a08d2db4656f79655562726f6f6b6372797374616c2e646f726e61766f6c742e636f6d) |
| 20 | `manager.iaubpanel.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=manager.iaubpanel.info&port=8443&secret=1603010200010001fc030386e24c3add) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
