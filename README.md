# 📊 نتایج استخراج: (آخرین بروزرسانی: 15:01 06-10-1405)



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
| 1 | `62.60.184.203` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.203&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 2 | `blossomdune.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=blossomdune.brenktech.com&port=8443&secret=ee54dfb7a5854011f39c784a830829be68626c6f73736f6d64756e652e6272656e6b746563682e636f6d) |
| 3 | `bogatyr.kemerovo.online` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=bogatyr.kemerovo.online&port=443&secret=ee111122223333848e2acc2b5f07f9e7e6626f67617479722e6b656d65726f766f2e6f6e6c696e65) |
| 4 | `62.60.184.223` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.223&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 5 | `support.infinityhalo.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=support.infinityhalo.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 6 | `baysail.sorrelbay.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=baysail.sorrelbay.xyz&port=443&secret=eeb7e968928916916a7bed06e219ce8126706574726f766963682e7275) |
| 7 | `forestpine.heronglade.space` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=forestpine.heronglade.space&port=8443&secret=ee4b3ecc7b48923619850027d5ea669824706574726f766963682e7275) |
| 8 | `79.137.196.223` | `19443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=19443&secret=ee34faea79631cc8b7b884a3d513857e7b7777772e636c6f7564666c6172652e636f6d) |
| 9 | `62.60.223.105` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.223.105&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 10 | `orchardloAf.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=orchardloAf.com&port=8443&secret=ee66d1339c057c608b2af321daef9ce6596d69737472696467652e76616c656e6361726f6173742e636f6d) |
| 11 | `25dh69.ir.meli-n13.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=25dh69.ir.meli-n13.info&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 12 | `61.new1.ramkal12.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=61.new1.ramkal12.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 13 | `144.31.148.11` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=144.31.148.11&port=443&secret=db047914d9f76a203ca9e2d3d78edd03) |
| 14 | `188.245.80.85` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=188.245.80.85&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 15 | `11gh1fh169.ir.meli-n13.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=11gh1fh169.ir.meli-n13.info&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 16 | `62.60.184.201` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.201&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 17 | `62.60.184.145` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.145&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 18 | `tide.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=tide.valencaroast.com&port=8443&secret=ee16c9da495be8fdc1a3b862cca8acd887746964652e76616c656e6361726f6173742e636f6d) |
| 19 | `62.60.184.231` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.231&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 20 | `62.60.184.22` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.22&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
