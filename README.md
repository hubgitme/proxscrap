# 📊 نتایج استخراج: (آخرین بروزرسانی: 09:01 09-10-1405)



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
| 1 | `87.248.144.191` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.191&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 2 | `0dh0dhjh8.masi.ir.he6fhd.ru` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=0dh0dhjh8.masi.ir.he6fhd.ru&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 3 | `85.133.199.93` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.93&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 4 | `87.248.144.81` | `2083` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.81&port=2083&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 5 | `jackal.keremlino.lifestyle` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=jackal.keremlino.lifestyle&port=443&secret=00000000000000000000000000000000) |
| 6 | `194.110.210.199` | `8080` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=194.110.210.199&port=8080&secret=eeeed33a330f3d6a581c33d41186dfc8667777772e676f6f676c652e636f6d) |
| 7 | `79.137.196.223` | `2443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=2443&secret=eeeed28dc05b23b7ccba27a3d352abf1467c7777772e636c6f7564666c6172652e636f6d) |
| 8 | `studio.harborkiln.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=studio.harborkiln.com&port=8443&secret=ee704fac4efe26f7011c97bcd5bd80a92462617972696467652e76616c656e6361726f6173742e636f6d) |
| 9 | `138.199.197.42` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=138.199.197.42&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 10 | `s7n.ir.ir.ir.meli-n12.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=s7n.ir.ir.ir.meli-n12.info&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 11 | `87.248.144.89` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.89&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 12 | `web.mtp-roto.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=web.mtp-roto.info&port=8443&secret=104462821249bd7ac519130220c8dd09) |
| 13 | `h03.ir.ir.ir.meli-n12.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=h03.ir.ir.ir.meli-n12.info&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 14 | `boxwood.calash.saveloy.wowteleserye.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=boxwood.calash.saveloy.wowteleserye.com&port=443&secret=ee60e9f1a0f3ead71d8a1acf875e9c32a3647a656e2e7275) |
| 15 | `hafez.naaab.lol` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=hafez.naaab.lol&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 16 | `79.137.196.223` | `8843` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=8843&secret=eeeecd971a62719a1ccaee3177da037511167777772e636c6f7564666c6172652e636f6d) |
| 17 | `azadi.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=azadi.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 18 | `faq.slamawna.info` | `444` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=faq.slamawna.info&port=444&secret=dd41b712fe12019c64e281bcb6aeccded7) |
| 19 | `birchbrook.dornavolt.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=birchbrook.dornavolt.com&port=443&secret=eea4e91b0e8b6fd4dda0196cfbd4224f7d626972636862726f6f6b2e646f726e61766f6c742e636f6d) |
| 20 | `62.60.184.63` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.63&port=2053&secret=79e344818749bd7ac519130220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
