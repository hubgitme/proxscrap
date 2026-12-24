# 📊 نتایج استخراج: (آخرین بروزرسانی: 03:01 04-10-1405)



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
| 1 | `62.60.184.200` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.200&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 2 | `tvoi.click` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=tvoi.click&port=443&secret=eea83df4f3734cf67efb5ede2d0810360274766f692e636c69636b) |
| 3 | `pr.sincevidaokthen.co.uk` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=pr.sincevidaokthen.co.uk&port=443&secret=ede6397df0e9f9e084513bc792cc4250) |
| 4 | `olamo.rafkado-co.cyou` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=olamo.rafkado-co.cyou&port=443&secret=3YnjRIGHSb16wSEzAiDCXQk) |
| 5 | `62.60.184.100` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.100&port=2053&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 6 | `85.133.196.85` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.85&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 7 | `speed.runserver.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=speed.runserver.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 8 | `62.60.223.65` | `8080` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.223.65&port=8080&secret=104462821249bd7ac519130220c25d09) |
| 9 | `62.60.184.167` | `2083` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.167&port=2083&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 10 | `212.108.98.119` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=212.108.98.119&port=2020&secret=00000000000000000000000000000000) |
| 11 | `50.116.37.226` | `4366` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=50.116.37.226&port=4366&secret=dd79e344818749bd7ac519130220c25d09) |
| 12 | `web.esantion.info` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=web.esantion.info&port=443&secret=00000000000000000000000000000000) |
| 13 | `embercrystal.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=embercrystal.valencaroast.com&port=8443&secret=ee375ea1c51c7006b9c3276f31e9f792b2656d6265726372797374616c2e76616c656e6361726f6173742e636f6d) |
| 14 | `harvestlunar.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=harvestlunar.valencaroast.com&port=8443&secret=ee18d6f7408c9eaba7ad56afaa88c4de0c686172766573746c756e61722e76616c656e6361726f6173742e636f6d) |
| 15 | `ridge.sorrelbay.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ridge.sorrelbay.xyz&port=443&secret=eed5807cd8ecfdb9637c270be7d14be62c706574726f766963682e7275) |
| 16 | `85.133.219.18` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.18&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 17 | `62.60.184.210` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.210&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 18 | `5.222.154.74` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.154.74&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 19 | `62.60.184.137` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.137&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 20 | `85.133.219.41` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.41&port=8443&secret=104462821249bd7ac519130220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
