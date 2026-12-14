# 📊 نتایج استخراج: (آخرین بروزرسانی: 03:01 24-09-1405)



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
| 1 | `85.133.219.34` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.34&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 2 | `176.117.107.50` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=176.117.107.50&port=443&secret=dd27729feca8dbcd8008c3fa4f12d92793) |
| 3 | `85.133.196.10` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.10&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 4 | `canyon.paperteapot.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=canyon.paperteapot.com&port=443&secret=eed09fb30e9ba945e3eb272875413c8c9463616e796f6e2e7061706572746561706f742e636f6d) |
| 5 | `91.107.240.173` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.107.240.173&port=443&secret=f4413c17777a0b2654e88f47268d9370) |
| 6 | `62.60.184.100` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.100&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 7 | `support.infinityhalo.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=support.infinityhalo.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 8 | `62.60.184.25` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.25&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 9 | `91.107.140.144` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.107.140.144&port=443&secret=dd79e7010200010007f0030386e24c3add) |
| 10 | `barsik.subaru-volga.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=barsik.subaru-volga.com&port=443&secret=ee04daa35f7150d1d16c43f270c26831086a61726b6f2e6d79726b612e6469676974616c) |
| 11 | `89.34.219.173` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=89.34.219.173&port=8443&secret=95289ad6fde8e311b3b3e2747d083a9f) |
| 12 | `85.133.219.21` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.21&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 13 | `85.133.196.40` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.40&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 14 | `proxy.foriran.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=proxy.foriran.co.uk&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 15 | `85.133.200.232` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.232&port=443&secret=dd79e344818749bd7ac519130220c25d09) |
| 16 | `195.18.10.204` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=195.18.10.204&port=443&secret=eecBAgABAAfwAwOG4kw63QAAAARueWVrdGFuZXQuY29tZmFyYWthdi5jb212YW4ubmFqdmEuY29t) |
| 17 | `us-ohio-aws.matialz.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=us-ohio-aws.matialz.xyz&port=443&secret=eeb6f54361d01784907499436b4061df1c7777772e676f6f676c652e636f6d) |
| 18 | `coco.mrdatac.ir` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=coco.mrdatac.ir&port=443&secret=00000000000000000000000000000000) |
| 19 | `146.103.43.30` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=146.103.43.30&port=8443&secret=ee3bacb290147085c626fe034e1efcd49d7777772e676f6f676c652e636f6d) |
| 20 | `solarprism.heronglade.space` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=solarprism.heronglade.space&port=443&secret=eeb682303bbbaf9f694c76300ce2b0f0b9786170692e6f7a6f6e2e7275) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
