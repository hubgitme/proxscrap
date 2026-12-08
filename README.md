# 📊 نتایج استخراج: (آخرین بروزرسانی: 02:35 18-09-1405)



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
| 1 | `85.133.194.17` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.194.17&port=443&secret=1603010200010001fc030386e24c3add) |
| 2 | `37.114.37.93` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=37.114.37.93&port=443&secret=ee100bf723c989ac93cf96a44e108fe87e6769746875622e636f6d) |
| 3 | `io.telehelp.top` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=io.telehelp.top&port=443&secret=eef5e221dd3cab5ffe7c01ddd527032cbc64726976652e676f6f676c652e636f6d) |
| 4 | `petalcinder.heronglade.space` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=petalcinder.heronglade.space&port=443&secret=ee104dfe5da09d676c233f72e6d8daaef4706574726f766963682e7275) |
| 5 | `85.133.219.20` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.20&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 6 | `87.248.144.219` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.219&port=8880&secret=3RYDAQIAAQAB_AMDhuJMOt0) |
| 7 | `87.248.144.220` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.220&port=8880&secret=dd104462821249bd7ac519130220c25d09) |
| 8 | `otter.ashwren.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=otter.ashwren.xyz&port=443&secret=eea82a786ec952abcb4fe6929c6263cce36f7a6f6e2e7275) |
| 9 | `nigan.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=nigan.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 10 | `5.222.76.65` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.76.65&port=8443&secret=1603010200010001fc030386e24c3add) |
| 11 | `212.108.98.206` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=212.108.98.206&port=443&secret=FgMBAgABAAH8AwOG4kw63Q) |
| 12 | `hide.novcae.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=hide.novcae.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 13 | `176.117.107.91` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=176.117.107.91&port=443&secret=dd27729feca8dbcd8008c3fa4f12d92793) |
| 14 | `ir.closcloud.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ir.closcloud.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 15 | `85.133.200.213` | `115` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.213&port=115&secret=7hYDAQIAAQAB_AMDhuJMOt1kb3dubG9hZC5pcg) |
| 16 | `ethnicity.garbageology.unalienable.teleseryerepaly.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ethnicity.garbageology.unalienable.teleseryerepaly.com&port=443&secret=eedd3eb34cad64c5cf10dc277942e08750647a656e2e7275) |
| 17 | `87.248.149.219` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.149.219&port=8880&secret=3RYDAQIAAQAB_AMDhuJMOt0) |
| 18 | `198.244.151.197` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=198.244.151.197&port=443&secret=ee156ecd530cf10c313b52ec63d09f4d) |
| 19 | `jadid.zhigool.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=jadid.zhigool.co.uk&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 20 | `87.248.144.188` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.188&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
