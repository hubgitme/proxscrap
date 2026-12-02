# 📊 نتایج استخراج: (آخرین بروزرسانی: 21:01 11-09-1405)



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
| 1 | `jadaid.pspro9.co.uk` | `4455` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=jadaid.pspro9.co.uk&port=4455&secret=dd104462821249bd7ac519130220c25d09) |
| 2 | `support.infinityhalo.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=support.infinityhalo.co.uk&port=8443&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 3 | `87.248.144.81` | `2083` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.81&port=2083&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 4 | `mci.herze.ir.abbbbaaai.info` | `7443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=mci.herze.ir.abbbbaaai.info&port=7443&secret=79e344818749bd7ac519130220c25d09) |
| 5 | `ir.gta.cx` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ir.gta.cx&port=8443&secret=104462821249bd7ac519130220c8dd09) |
| 6 | `tech.gooodrat.co.uk` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=tech.gooodrat.co.uk&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 7 | `172.65.172.190` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=172.65.172.190&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 8 | `fi18.bot-hosting.cloud` | `25516` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=fi18.bot-hosting.cloud&port=25516&secret=55a70f331db6dddd499b8634ac4085e5) |
| 9 | `5.222.35.117` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.35.117&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 10 | `5.222.1.17` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.1.17&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 11 | `2.27.42.65` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=2.27.42.65&port=443&secret=eef71bc22c81b68c59a26beabda30e4315706c617932676f2e636c6f7564) |
| 12 | `server63.esantion.info` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=server63.esantion.info&port=2020&secret=00000000000000000000000000000000) |
| 13 | `banoo.khooorshid.co.uk` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=banoo.khooorshid.co.uk&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 14 | `bb.ew-n.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=bb.ew-n.xyz&port=8443&secret=ee5d1b98ffa9c654ee8d2c63a2bd4d9df962622e65772d6e2e78797a) |
| 15 | `a2.callofdutyc.com` | `2083` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=a2.callofdutyc.com&port=2083&secret=df9cb1eb497ea0e49d3b1af2cb774e6d) |
| 16 | `all.foriran.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=all.foriran.co.uk&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 17 | `ving.mozitop.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ving.mozitop.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 18 | `79.137.196.223` | `11443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=11443&secret=ee8a160975fad14b21992a65e0db4b7cfa7777772e636c6f7564666c6172652e636f6d) |
| 19 | `5.222.17.103` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.17.103&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 20 | `dl.linux-orgcv.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=dl.linux-orgcv.co.uk&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
