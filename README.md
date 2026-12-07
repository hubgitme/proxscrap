# 📊 نتایج استخراج: (آخرین بروزرسانی: 09:38 16-09-1405)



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
| 1 | `5.75.221.100` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.75.221.100&port=443&secret=dd6c7ac46da1c722611dbbe0601a3ef6a4) |
| 2 | `79.137.196.223` | `15443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=15443&secret=ee5d739d0cab70b86961816e3a9c27d4c17777772e636c6f7564666c6172652e636f6d) |
| 3 | `google.com.you-you.cv` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=google.com.you-you.cv&port=443&secret=FgMBAgABAAH8AwOG4kw63Q==) |
| 4 | `ir.closcloud.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ir.closcloud.co.uk&port=8443&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 5 | `82.27.116.163` | `7777` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=82.27.116.163&port=7777&secret=ee1eff1da6834c450e56b13426617f16d67777772e6d6963726f736f66742e636f6d) |
| 6 | `91.107.150.42` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.107.150.42&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 7 | `79.137.196.223` | `16443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=16443&secret=ee64cb94437cedd507cf9c4d83fbc229287777772e636c6f7564666c6172652e636f6d) |
| 8 | `109.70.74.231` | `2525` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=109.70.74.231&port=2525&secret=ee0191a47b0c528db21b0b2010c0447f877777772e636c6f7564666c6172652e636f6d) |
| 9 | `ir.closcloud.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ir.closcloud.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 10 | `matrixxx.vip` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=matrixxx.vip&port=443&secret=eed0c83b444210a4302be4b1fe17714d4e6d617472697878782e766970) |
| 11 | `172.104.203.20` | `4366` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=172.104.203.20&port=4366&secret=79e344818749bd7ac519130220c25d09) |
| 12 | `srv-pyibmm.nova-seacology-2.shop` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=srv-pyibmm.nova-seacology-2.shop&port=443&secret=ee1fe78b9f487641571195c4af28b40351646c2e676f6f676c652e636f6d) |
| 13 | `85.133.196.25` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.25&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 14 | `checker-mizban.dablecheckz.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=checker-mizban.dablecheckz.info&port=8443&secret=1603010200010001fc030386e24c3add) |
| 15 | `87.248.149.203` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.149.203&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 16 | `159.195.209.67` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=159.195.209.67&port=443&secret=ee4fb200efee69e1483217f47443884045706574726f766963682e7275) |
| 17 | `87.248.149.213` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.149.213&port=8880&secret=3XnjRIGHSb16xRkTAiDCXQk) |
| 18 | `82.27.116.170` | `7777` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=82.27.116.170&port=7777&secret=ee1eff1da6834c450e56b13426617f16d67777772e6d6963726f736f66742e636f6d) |
| 19 | `naznazi.co.uk` | `4455` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=naznazi.co.uk&port=4455&secret=dd104462821249bd7ac519130220c25d09) |
| 20 | `13.140.208.52` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=13.140.208.52&port=8443&secret=eef84c24eeb7071949f2322e46382f702c636c6f7564666c6172652e636f6d) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
