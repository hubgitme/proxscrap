# 📊 نتایج استخراج: (آخرین بروزرسانی: 21:01 11-10-1405)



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
| 1 | `85.133.200.48` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.48&port=8880&secret=dd1603010200010001fc030386e24c3add) |
| 2 | `62.60.184.70` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.70&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 3 | `web.mangoseason7.co.uk` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=web.mangoseason7.co.uk&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 4 | `62.60.184.240` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.240&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 5 | `puot.mozitop.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=puot.mozitop.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 6 | `85.133.200.166` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.166&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 7 | `khaje-hafez-shirazi.logmanfi.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=khaje-hafez-shirazi.logmanfi.info&port=8443&secret=1603010200010001fc030386e24c3add) |
| 8 | `79.137.196.223` | `7443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=7443&secret=eeeeb30662ee79541fb143515ad872d2e9dd7777772e636c6f7564666c6172652e636f6d) |
| 9 | `are-are-are.ir.paeez-amad.info` | `88` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=are-are-are.ir.paeez-amad.info&port=88&secret=ee0000f00f0f775555fffffff5006e2e697374617469632e666172616b61762e636f6d) |
| 10 | `62.60.184.137` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.137&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 11 | `5.222.165.27` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.165.27&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 12 | `85.133.219.125` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.125&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 13 | `round.fekr.co.uk` | `2083` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=round.fekr.co.uk&port=2083&secret=79e344818749bd7ac519130220c25d09) |
| 14 | `62.60.184.220` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.220&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 15 | `85.133.199.14` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.14&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 16 | `4x4.subaru-volga.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=4x4.subaru-volga.com&port=443&secret=ee54701e1686de96a44721501a7bee9e4c6c796e657474652e6d79726b612e6469676974616c) |
| 17 | `server63.server-space52.info` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=server63.server-space52.info&port=2020&secret=00000000000000000000000000000000) |
| 18 | `mghfgho.masi.ir.he6fhd.ru` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=mghfgho.masi.ir.he6fhd.ru&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 19 | `bread.orchardloaf.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=bread.orchardloaf.com&port=8443&secret=eebf35f8b8b28190cae83b250e5aa711b86d69737472696467652e76616c656e6361726f6173742e636f6d) |
| 20 | `xxxxxxxxxxxxxx.top` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=xxxxxxxxxxxxxx.top&port=443&secret=ee7878787878787878b66e57cc03438ef678787878787878787878787878782e746f70) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
