# 📊 نتایج استخراج: (آخرین بروزرسانی: 03:01 30-09-1405)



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
| 1 | `www.zone51.website` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=www.zone51.website&port=443&secret=ee3c3e7fd2980e2b3c5d8ffaf8bf4caffa7777772e7a6f6e6535312e77656273697465) |
| 2 | `143.14.59.235` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=143.14.59.235&port=2096&secret=dde3e2ce1c0508cae7fc998a018a2723bb) |
| 3 | `62.60.184.63` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.63&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 4 | `server63.esantion.info` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=server63.esantion.info&port=2020&secret=00000000000000000000000000000000) |
| 5 | `river.ostrelcraft.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=river.ostrelcraft.com&port=8443&secret=ee8e1c710afb4e07e6d6baed0c8c2881a172697665722e6f737472656c63726166742e636f6d) |
| 6 | `1.1.1.1.forwarding-co.site` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=1.1.1.1.forwarding-co.site&port=443&secret=00000000000000000000000000000000) |
| 7 | `62.60.223.40` | `8080` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.223.40&port=8080&secret=EERighJJvXrFGRMCIMJdCQ) |
| 8 | `ir-www.webmastering.info` | `5500` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ir-www.webmastering.info&port=5500&secret=88e462779949db7ec888130660c40c77) |
| 9 | `tide.sorrelbay.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=tide.sorrelbay.xyz&port=8443&secret=ee9c38052c4750fa1cf98a9391caf3eb24786170692e6f7a6f6e2e7275) |
| 10 | `jy7nf.ir.meli-n13.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=jy7nf.ir.meli-n13.info&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 11 | `j4y7nf.ir.meli-n13.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=j4y7nf.ir.meli-n13.info&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 12 | `185.19.40.108` | `4455` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=185.19.40.108&port=4455&secret=dd104462821249bd7ac519130220c25d09) |
| 13 | `matrixxx.wtf` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=matrixxx.wtf&port=443&secret=ee9250b2b65b8921d01a306376fc2dd2ca6d617472697878782e777466) |
| 14 | `support.infinityhalo.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=support.infinityhalo.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 15 | `proxy.vpncitadel.id` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=proxy.vpncitadel.id&port=443&secret=04a421876006fc121651796f14540455) |
| 16 | `server2.esantion.info` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=server2.esantion.info&port=443&secret=00000000000000000000000000000000) |
| 17 | `85.133.219.14` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.14&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 18 | `top.fastprx.top` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=top.fastprx.top&port=443&secret=ee2eaa3efe26957df17447871a78aa19b0786170692e6f7a6f6e2e7275) |
| 19 | `85.133.219.40` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.40&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 20 | `62.60.184.230` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.230&port=2096&secret=79e344818749bd7ac519130220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
