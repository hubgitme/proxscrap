# 📊 نتایج استخراج: (آخرین بروزرسانی: 00:32 10-10-1405)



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
| 1 | `62.60.184.203` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.203&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 2 | `85.133.196.145` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.145&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 3 | `62.60.184.41` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.41&port=2053&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 4 | `for.you.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=for.you.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 5 | `85.133.194.244` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.194.244&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 6 | `194.60.228.96` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=194.60.228.96&port=8880&secret=79e344818749bd7ac519130220c25d09) |
| 7 | `85.133.200.41` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.41&port=8880&secret=dd79e344818749bd7ac519130220c25d09) |
| 8 | `62.60.184.197` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.197&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 9 | `jade.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=jade.valencaroast.com&port=8443&secret=eeb5bd36cb7abe6524248679a648c2fdbc6a6164652e76616c656e6361726f6173742e636f6d) |
| 10 | `62.83.102.197` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.83.102.197&port=2053&secret=8e21d855ee0468e836c9938a2b4f4db4) |
| 11 | `2dy569.ir.meli-n13.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=2dy569.ir.meli-n13.info&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 12 | `85.133.199.132` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.132&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 13 | `62.60.184.226` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.226&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 14 | `109.107.166.49` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=109.107.166.49&port=443&secret=a4bc6821c58eee9b48038b104950504a) |
| 15 | `cotton.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=cotton.brenktech.com&port=8443&secret=ee5f9acd8b0cc448c42829dff982efd49c636f74746f6e2e6272656e6b746563682e636f6d) |
| 16 | `web.my-miner.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=web.my-miner.info&port=8443&secret=104462821249bd7ac519130220c8dd09) |
| 17 | `host.banafsh.co.uk` | `2083` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=host.banafsh.co.uk&port=2083&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 18 | `87.248.144.89` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.89&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 19 | `185.206.171.58` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=185.206.171.58&port=8443&secret=2adab36179e7a39026adf74034615248) |
| 20 | `116.203.34.169` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=116.203.34.169&port=443&secret=79e344818749bd7ac519130220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
