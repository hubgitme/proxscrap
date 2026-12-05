# 📊 نتایج استخراج: (آخرین بروزرسانی: 18:51 14-09-1405)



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
| 1 | `shomal.bingi.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=shomal.bingi.co.uk&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 2 | `node3.serverix.cloud` | `3252` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=node3.serverix.cloud&port=3252&secret=ee511203dfda7df167a06c0b772e12018e7777772e676f6f676c652e636f6d) |
| 3 | `azadi.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=azadi.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 4 | `jhndoes.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=jhndoes.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 5 | `room.fanzon.co.uk` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=room.fanzon.co.uk&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 6 | `103.106.191.211` | `31884` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=103.106.191.211&port=31884&secret=ddf1848c5712ba670d06e99dd3fae9f11b) |
| 7 | `83.243.86.244` | `7443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=83.243.86.244&port=7443&secret=79e344818749bd7ac519130220c25d09) |
| 8 | `79.137.196.223` | `15443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=15443&secret=ee5d739d0cab70b86961816e3a9c27d4c17777772e636c6f7564666c6172652e636f6d) |
| 9 | `boro.poolaki.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=boro.poolaki.co.uk&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 10 | `91.107.155.20` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.107.155.20&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 11 | `87.248.149.222` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.149.222&port=8880&secret=3RYDAQIAAQAB_AMDhuJMOt0) |
| 12 | `85.133.219.11` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.11&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 13 | `176.65.135.69` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=176.65.135.69&port=443&secret=3XnnAQIAAQAH8AMDhuJMOt0) |
| 14 | `87.248.144.254` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.254&port=2053&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 15 | `shop.maheno.cn.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=shop.maheno.cn.com&port=443&secret=ee79e344818749bd7ac519130220c25d0973686f702e6d6168656e6f2e636e2e636f6d) |
| 16 | `167.233.159.133` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=167.233.159.133&port=8443&secret=dd79e344818749bd7ac519130220c25d09) |
| 17 | `87.248.144.156` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.156&port=8880&secret=dd104462821249bd7ac519130220c25d09) |
| 18 | `rudmoain.co.uk` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=rudmoain.co.uk&port=443&secret=eef0eeb0bd9adc4fd4a93994ee3b2a216b63646e2e79656b74616e65742e636f6d) |
| 19 | `87.248.144.98` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.98&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 20 | `2.29.200.11` | `35779` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=2.29.200.11&port=35779&secret=ee51b1e5c401d679f5dff0b3d97c5f942a7777772e636c6f7564666c6172652e636f6d) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
