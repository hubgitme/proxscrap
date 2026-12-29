# 📊 نتایج استخراج: (آخرین بروزرسانی: 09:23 08-10-1405)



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
| 1 | `62.60.184.99` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.99&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 2 | `5.222.254.74` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.254.74&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 3 | `apex.telehelp.top` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=apex.telehelp.top&port=443&secret=ee1a61b4dc45ac794038bb0bb26bcbd49d64726976652e676f6f676c652e636f6d) |
| 4 | `62.60.184.151` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.151&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 5 | `85.133.199.93` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.93&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 6 | `62.60.184.70` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.70&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 7 | `87.248.144.92` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.92&port=2053&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 8 | `87.248.144.40` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.40&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 9 | `62.83.102.197` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.83.102.197&port=2053&secret=8e21d855ee0468e836c9938a2b4f4db4) |
| 10 | `glademoon.kelpmoor.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=glademoon.kelpmoor.xyz&port=443&secret=eefc98fa5e7b3ea64e5a098c9563a80eed676c6164656d6f6f6e2e6b656c706d6f6f722e78797a) |
| 11 | `river.ostrelcraft.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=river.ostrelcraft.com&port=8443&secret=ee8e1c710afb4e07e6d6baed0c8c2881a172697665722e6f737472656c63726166742e636f6d) |
| 12 | `62.60.184.120` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.120&port=2053&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 13 | `server83.esantion.info` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=server83.esantion.info&port=2020&secret=00000000000000000000000000000000) |
| 14 | `62.60.184.137` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.137&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 15 | `62.60.184.90` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.90&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 16 | `145.225.89.132` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=145.225.89.132&port=443&secret=ee31ab815a5bbb0544546ea62fd367b636636c6f7564666c6172652e636f6d) |
| 17 | `62.60.184.22` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.22&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 18 | `25dh69.ir.meli-n13.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=25dh69.ir.meli-n13.info&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 19 | `67.159.52.118` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=67.159.52.118&port=443&secret=eea4fe5aa1555a2a037da9a96bb22f1e847777772e676f6f676c652e636f6d) |
| 20 | `195.10.227.48` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=195.10.227.48&port=443&secret=5ec23bf5a3e0af6002eedf02a9577237) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
