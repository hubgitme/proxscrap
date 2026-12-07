# 📊 نتایج استخراج: (آخرین بروزرسانی: 09:01 16-09-1405)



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
| 1 | `85.133.200.213` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.213&port=8443&secret=ee104462821249bd7ac519130220c25d09626973636f7474692e79656b74616e65742e636f6d) |
| 2 | `46.224.57.44` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=46.224.57.44&port=443&secret=79e344818749bd7ac519130220c25d09) |
| 3 | `85.133.200.245` | `1234` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.245&port=1234&secret=ee1603010200010001fc030386e24c3add63646e2e79656b74616e65742e636f6d) |
| 4 | `nab.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=nab.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 5 | `www.afusbansdkfi.info` | `7443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=www.afusbansdkfi.info&port=7443&secret=79e344818749bd7ac519130220c25d09) |
| 6 | `5.222.73.79` | `7443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.73.79&port=7443&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 7 | `91.132.162.15` | `3256` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.132.162.15&port=3256&secret=1b0e31656f978c008270b53db3c92521) |
| 8 | `otter.ashwren.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=otter.ashwren.xyz&port=443&secret=eea82a786ec952abcb4fe6929c6263cce36f7a6f6e2e7275) |
| 9 | `jadid.zhigool.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=jadid.zhigool.co.uk&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 10 | `87.248.149.215` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.149.215&port=8880&secret=3RYDAQIAAQAB_AMDhuJMOt0) |
| 11 | `194.60.228.135` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=194.60.228.135&port=8880&secret=dd1603010200010001fc030386e24c3add) |
| 12 | `all-internets.ir.yplkmbcyu.info` | `88` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=all-internets.ir.yplkmbcyu.info&port=88&secret=ee0000f00f0f775555fffffff5006e2e697374617469632e666172616b61762e636f6d) |
| 13 | `87.248.149.217` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.149.217&port=8880&secret=dd1603010200010001fc030386e24c3add) |
| 14 | `87.248.144.157` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.157&port=8880&secret=dd1603010200010001fc030386e24c3add) |
| 15 | `85.133.200.149` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.149&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 16 | `proxy-daemi-s1.esantion.info` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=proxy-daemi-s1.esantion.info&port=443&secret=00000000000000000000000000000000) |
| 17 | `3etare.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=3etare.co.uk&port=8443&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 18 | `for.you.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=for.you.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 19 | `5.222.35.117` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.35.117&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 20 | `194.31.143.183` | `31337` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=194.31.143.183&port=31337&secret=5dea1289c61729a9edad8687f1901f64) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
