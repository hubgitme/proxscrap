# 📊 نتایج استخراج: (آخرین بروزرسانی: 03:01 09-10-1405)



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
| 1 | `tassian.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=tassian.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 2 | `62.60.184.95` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.95&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 3 | `87.248.144.81` | `2083` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.81&port=2083&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 4 | `85.133.219.145` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.145&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 5 | `server2.esantion.info` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=server2.esantion.info&port=2020&secret=AAAAAAAAAAAAAAAAAAAAAA==) |
| 6 | `87.248.144.88` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.88&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 7 | `opalhorizon.sorrelbay.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=opalhorizon.sorrelbay.xyz&port=443&secret=ee1bcb773581c1dda3ea34dea0705ac20b6f7a6f6e2e7275) |
| 8 | `lite.telehelp.top` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=lite.telehelp.top&port=443&secret=ee833cf117afc64c6a6dde267a1d1f35346c6974652e74656c6568656c702e746f70) |
| 9 | `k7.prxtg.top` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=k7.prxtg.top&port=8443&secret=eeeda93dfc1ee9042481314271b1b3f53f6b372e70727874672e746f70) |
| 10 | `62.60.184.195` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.195&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 11 | `web.my-miner.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=web.my-miner.info&port=8443&secret=EERighJJvXrFGRMCIMjdCQ) |
| 12 | `catalog.tamarwood.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=catalog.tamarwood.com&port=8443&secret=ee57a44892b9e8b3f0b1d9b39fadc78ea9616c646572706174682e6272656e6b746563682e636f6d) |
| 13 | `www.esantion.info` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=www.esantion.info&port=2020&secret=00000000000000000000000000000000) |
| 14 | `harvest.quincebarn.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=harvest.quincebarn.com&port=8443&secret=ee17749404d562f64136ba25c6f4163d7972697665722e6b657374726f627974652e636f6d) |
| 15 | `85.133.196.85` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.85&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 16 | `786.ir.ir.ir.meli-n12.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=786.ir.ir.ir.meli-n12.info&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 17 | `185.179.153.233` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=185.179.153.233&port=443&secret=dd03ea6d8c279e81b5a1bcb44efb46332b) |
| 18 | `spring.ashwren.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=spring.ashwren.xyz&port=8443&secret=eefd7fd1e8f728bad75c6c2cbf71854a526f7a6f6e2e7275) |
| 19 | `79.137.196.223` | `10443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=10443&secret=ee63fccdeb9951e5f99d66d274148278b97777772e636c6f7564666c6172652e636f6d) |
| 20 | `cafe.orchardloaf.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=cafe.orchardloaf.com&port=8443&secret=eec2dfc4ef6b76197ee6b0cbe801a024f16d69737472696467652e76616c656e6361726f6173742e636f6d) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
