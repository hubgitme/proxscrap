# 📊 نتایج استخراج: (آخرین بروزرسانی: 21:01 09-09-1405)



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
| 1 | `teo.telehelp.top` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=teo.telehelp.top&port=443&secret=ee7ff258f2717b8d34fdccde7d252ad7e264726976652e676f6f676c652e636f6d) |
| 2 | `gardenkite.heronglade.space` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=gardenkite.heronglade.space&port=443&secret=ee4b20619b99880640b45f275c18e20555706574726f766963682e7275) |
| 3 | `mt.add.vg` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=mt.add.vg&port=443&secret=94556c07f32d7b515d1340dc9abc394c) |
| 4 | `5.222.17.103` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.17.103&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 5 | `52.220.200.88` | `9530` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=52.220.200.88&port=9530&secret=ee990dc68eee0ecb0f4771cf1425fba665617a7572652e6d6963726f736f66742e636f6d) |
| 6 | `87.248.144.70` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.70&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 7 | `731.masi.ir.he6fhd.ru` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=731.masi.ir.he6fhd.ru&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 8 | `www.www.360r.ir` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=www.www.360r.ir&port=443&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 9 | `rimira82.ashwren.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=rimira82.ashwren.xyz&port=443&secret=eed9f17e3daed2eba291d36ea30d9aded862726f777365722e79616e6465782e7275) |
| 10 | `79.137.196.223` | `11443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=11443&secret=ee8a160975fad14b21992a65e0db4b7cfa7777772e636c6f7564666c6172652e636f6d) |
| 11 | `65-109-191-243.sslip.io` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=65-109-191-243.sslip.io&port=443&secret=a67cd6add6276704167526bdea169979) |
| 12 | `sun.paperteapot.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=sun.paperteapot.com&port=443&secret=eed09fb30e9ba945e3eb272875413c8c9473756e2e7061706572746561706f742e636f6d) |
| 13 | `91.234.147.51` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.234.147.51&port=443&secret=AAAAAAAAAAAAAAAAAAAAAA==) |
| 14 | `soh5.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=soh5.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 15 | `zone88.sorrelbay.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=zone88.sorrelbay.xyz&port=8443&secret=ee0a717e9ba394eff63a9943ff11493cc2706574726f766963682e7275) |
| 16 | `proxy.foriran.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=proxy.foriran.co.uk&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 17 | `87.248.144.254` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.254&port=2053&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 18 | `87.248.144.151` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.151&port=8880&secret=3RYDAQIAAQAB_AMDhuJMOt0) |
| 19 | `82.27.116.165` | `7777` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=82.27.116.165&port=7777&secret=ee1eff1da6834c450e56b13426617f16d67777772e6d6963726f736f66742e636f6d) |
| 20 | `iprange.mipysq.ir` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=iprange.mipysq.ir&port=8443&secret=1603010200010001fc030386e24c3add) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
