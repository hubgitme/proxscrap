# 📊 نتایج استخراج: (آخرین بروزرسانی: 03:01 17-09-1405)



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
| 1 | `212.108.98.203` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=212.108.98.203&port=443&secret=1603010200010001fc030386e24c3add) |
| 2 | `5.222.77.55` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.77.55&port=8443&secret=1603010200010001fc030386e24c3add) |
| 3 | `85.133.200.238` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.238&port=443&secret=dd104462821249bd7ac519130220c25d09) |
| 4 | `plus.telehelp.top` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=plus.telehelp.top&port=443&secret=ee8ab0b621e12d316cde00c994b7802b05706c75732e74656c6568656c702e746f70) |
| 5 | `premium.speed-benz.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=premium.speed-benz.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 6 | `87.248.144.214` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.214&port=8880&secret=3XnjRIGHSb16xRkTAiDCXQk) |
| 7 | `support.infinityhalo.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=support.infinityhalo.co.uk&port=8443&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 8 | `matrixxx.vip` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=matrixxx.vip&port=443&secret=eed0c83b444210a4302be4b1fe17714d4e6d617472697878782e766970) |
| 9 | `speed.runserver.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=speed.runserver.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 10 | `46.224.111.156` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=46.224.111.156&port=443&secret=dd3c139860107863810be84d0aa4e08f69) |
| 11 | `85.133.196.18` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.18&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 12 | `87.248.144.191` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.191&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 13 | `mahiyedarya.ir` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=mahiyedarya.ir&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 14 | `web.esantion.info` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=web.esantion.info&port=443&secret=00000000000000000000000000000000) |
| 15 | `roto.sincevidaokthen.co.uk` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=roto.sincevidaokthen.co.uk&port=443&secret=fdd43249ee326ee78fc3d8e8fdb1f2e7) |
| 16 | `185.84.159.64` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=185.84.159.64&port=443&secret=eeabb6f5983be9a75bf20027a8b61e3c76706c61792e676f6f676c652e636f6d) |
| 17 | `85.133.199.22` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.22&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 18 | `85.133.200.249` | `1234` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.249&port=1234&secret=ee1603010200010001fc030386e24c3add63646e2e79656b74616e65742e636f6d) |
| 19 | `3etare.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=3etare.co.uk&port=8443&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 20 | `79.137.196.223` | `7443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=7443&secret=eeeeb30662ee79541fb143515ad872d2e9dd7777772e636c6f7564666c6172652e636f6d) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
