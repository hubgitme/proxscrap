# 📊 نتایج استخراج: (آخرین بروزرسانی: 09:01 03-10-1405)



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
| 1 | `62.60.184.233` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.233&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 2 | `62.60.184.220` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.220&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 3 | `31.56.178.17` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=31.56.178.17&port=8880&secret=eee9b41d72a6c8305f2d97b14e8a63c0527777772e636c6f7564666c6172652e636f6d) |
| 4 | `62.60.184.21` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.21&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 5 | `79.137.196.223` | `4443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=4443&secret=eeee4026e99e99216664b0cb156da676d7707777772e636c6f7564666c6172652e636f6d) |
| 6 | `79.137.196.223` | `7443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=7443&secret=eeeeb30662ee79541fb143515ad872d2e9dd7777772e636c6f7564666c6172652e636f6d) |
| 7 | `85.133.199.131` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.131&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 8 | `5.222.75.160` | `57497` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.75.160&port=57497&secret=2db729f057f7c95491929d1a29b9134b) |
| 9 | `4475.masi.ir.he6fhd.ru` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=4475.masi.ir.he6fhd.ru&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 10 | `dpi.esantion.info` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=dpi.esantion.info&port=443&secret=00000000000000000000000000000000) |
| 11 | `62.60.184.200` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.200&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 12 | `4x4.subaru-volga.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=4x4.subaru-volga.com&port=443&secret=ee54701e1686de96a44721501a7bee9e4c6c796e657474652e6d79726b612e6469676974616c) |
| 13 | `85.133.199.19` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.19&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 14 | `85.133.199.194` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.194&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 15 | `91.98.106.115` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.98.106.115&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 16 | `85.133.219.21` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.21&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 17 | `62.60.184.212` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.212&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 18 | `62.60.184.17` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.17&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 19 | `anchorcoral.heronglade.space` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=anchorcoral.heronglade.space&port=8443&secret=ee251f38427f89013b28f9114a754ee704706574726f766963682e7275) |
| 20 | `alderridge.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=alderridge.brenktech.com&port=8443&secret=eee3c6c602fd02398dae83e20af80c7bc1616c64657272696467652e6272656e6b746563682e636f6d) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
