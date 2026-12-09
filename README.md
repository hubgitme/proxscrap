# 📊 نتایج استخراج: (آخرین بروزرسانی: 09:01 18-09-1405)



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
| 1 | `lemonsolar.ashwren.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=lemonsolar.ashwren.xyz&port=8443&secret=ee07777dab17a2b6ca34206f724ecf161b617669746f2e7275) |
| 2 | `turbo.telehelp.top` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=turbo.telehelp.top&port=443&secret=eec78d031111aa7b447ebde0120598a00664726976652e676f6f676c652e636f6d) |
| 3 | `87.248.149.212` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.149.212&port=8880&secret=3XnjRIGHSb16xRkTAiDCXQk) |
| 4 | `5.222.50.110` | `5777` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.50.110&port=5777&secret=10400103324995b07c030386e886e7f1) |
| 5 | `premium.speed-benz.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=premium.speed-benz.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 6 | `178.105.249.190` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=178.105.249.190&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 7 | `linenharbor.heronglade.space` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=linenharbor.heronglade.space&port=8443&secret=ee251f38427f89013b28f9114a754ee704786170692e6f7a6f6e2e7275) |
| 8 | `151.248.116.149` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=151.248.116.149&port=443&secret=ee00d85706e58f9b5ead3b6c8a08d984df636c6f75642e6d61696c2e7275) |
| 9 | `fandogh.co.uk` | `4455` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=fandogh.co.uk&port=4455&secret=dd104462821249bd7ac519130220c25d09) |
| 10 | `87.248.144.213` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.213&port=8880&secret=dd79e344818749bd7ac519130220c25d09) |
| 11 | `212.108.98.206` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=212.108.98.206&port=443&secret=1603010200010001fc030386e24c3add) |
| 12 | `87.248.149.215` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.149.215&port=8880&secret=dd1603010200010001fc030386e24c3add) |
| 13 | `95.217.193.214` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=95.217.193.214&port=443&secret=dd79e7010200010007f0030386e24c3add) |
| 14 | `87.248.149.216` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.149.216&port=8880&secret=dd1603010200010001fc030386e24c3add) |
| 15 | `m3.badwwiwn.win` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=m3.badwwiwn.win&port=443&secret=eeaa3dafa086fdedb3ba008f1d59a24f7a6d61782e7275) |
| 16 | `ving.mozitop.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ving.mozitop.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 17 | `198.244.151.197` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=198.244.151.197&port=443&secret=ee156ecd530cf10c313b52ec63d09f4d) |
| 18 | `cr777.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=cr777.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 19 | `all-internets.ir.yplkmbcyu.info` | `88` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=all-internets.ir.yplkmbcyu.info&port=88&secret=ee0000f00f0f775555fffffff5006e2e697374617469632e666172616b61762e636f6d) |
| 20 | `gany40.ashwren.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=gany40.ashwren.xyz&port=8443&secret=ee302cabde68f0b8c57ca48b73072cd27662726f777365722e79616e6465782e7275) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
