# 📊 نتایج استخراج: (آخرین بروزرسانی: 21:01 18-09-1405)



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
| 1 | `85.133.200.245` | `1234` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.245&port=1234&secret=ee1603010200010001fc030386e24c3add63646e2e79656b74616e65742e636f6d) |
| 2 | `puot.mozitop.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=puot.mozitop.co.uk&port=8443&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 3 | `85.133.219.22` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.22&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 4 | `209.94.63.63` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=209.94.63.63&port=443&secret=ee89b6f6c9fd067a955fd12ca4c158ec00636c6f7564666c6172652e636f6d) |
| 5 | `net88.telehelp.top` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=net88.telehelp.top&port=443&secret=ee64d82259209aa26cf44e9883ccbc15d964726976652e676f6f676c652e636f6d) |
| 6 | `kima.rabotaet.online` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=kima.rabotaet.online&port=443&secret=ee12e7e5f961f258b04af168a1cba6318a6b696d612e7261626f746165742e6f6e6c696e65) |
| 7 | `79.137.196.223` | `2443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=2443&secret=eeeed28dc05b23b7ccba27a3d352abf1467c7777772e636c6f7564666c6172652e636f6d) |
| 8 | `145.225.91.60` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=145.225.91.60&port=443&secret=ee3b9a998f2ec77129e5e848ca059edaf8636c6f7564666c6172652e636f6d) |
| 9 | `87.248.129.9` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.129.9&port=8880&secret=dd1603010200010001fc030386e24c3add) |
| 10 | `103.190.233.20` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=103.190.233.20&port=443&secret=ee00000000000000000000000000000000636c6f7564666c6172652e636f6d) |
| 11 | `91.98.97.225` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.98.97.225&port=8443&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 12 | `de2.h1cloud.biz` | `26100` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=de2.h1cloud.biz&port=26100&secret=eef4a638641ac5dcc86a4dc0544c4942103135353738636d2e6465322e686f706e6f64652e696375) |
| 13 | `85.133.200.251` | `1234` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.251&port=1234&secret=ee1603010200010001fc030386e24c3add63646e2e79656b74616e65742e636f6d) |
| 14 | `srv-bvyoik.smbiran.shop` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=srv-bvyoik.smbiran.shop&port=443&secret=ee9d9ef18e7913503689cfddc444782ebe646c2e676f6f676c652e636f6d) |
| 15 | `baran.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=baran.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 16 | `87.248.144.216` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.216&port=8880&secret=dd1603010200010001fc030386e24c3add) |
| 17 | `87.248.144.218` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.218&port=8880&secret=dd1603010200010001fc030386e24c3add) |
| 18 | `web.eldoradou.living` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=web.eldoradou.living&port=443&secret=10400103324995b07c030386e886e7f1) |
| 19 | `quartz-6p8v-ridge-53.matialz.ir` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=quartz-6p8v-ridge-53.matialz.ir&port=8880&secret=ee1a0aa749f0f5e8b09db4a4bec06371b3686172626f722d3978346b2d736c6174652d36382e6d617469616c7a2e6972) |
| 20 | `87.248.144.191` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.191&port=2096&secret=79e344818749bd7ac519130220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
