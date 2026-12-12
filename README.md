# 📊 نتایج استخراج: (آخرین بروزرسانی: 03:01 22-09-1405)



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
| 1 | `87.248.144.222` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.222&port=8880&secret=dd1603010200010001fc030386e24c3add) |
| 2 | `87.248.144.217` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.217&port=8880&secret=dd1603010200010001fc030386e24c3add) |
| 3 | `server3.esantion.info` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=server3.esantion.info&port=2020&secret=00000000000000000000000000000000) |
| 4 | `roto.sincevidaokthen.co.uk` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=roto.sincevidaokthen.co.uk&port=443&secret=fdd43249ee326ee78fc3d8e8fdb1f2e7) |
| 5 | `172.239.237.65` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=172.239.237.65&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 6 | `172.239.117.48` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=172.239.117.48&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 7 | `83.243.86.86` | `7443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=83.243.86.86&port=7443&secret=79e344818749bd7ac519130220c25d09) |
| 8 | `65.109.98.231` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=65.109.98.231&port=443&secret=3XnnAQIAAQAH8AMDhuJMOt0) |
| 9 | `fable.ashwren.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=fable.ashwren.xyz&port=8443&secret=ee639c86e8980a547e7797252e8649fb55786170692e6f7a6f6e2e7275) |
| 10 | `roy.gamerha.co.uk` | `23` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=roy.gamerha.co.uk&port=23&secret=eed0d6e111bada5511fcce9584deadbeef61636d2e6f7267) |
| 11 | `91.107.240.173` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.107.240.173&port=443&secret=f4413c17777a0b2654e88f47268d9370) |
| 12 | `87.248.144.191` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.191&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 13 | `85.93.6.151` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.93.6.151&port=443&secret=eebaed438d54fe5055290134740fe38b467777772e6769746875622e636f6d) |
| 14 | `00c.ir.meli-n13.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=00c.ir.meli-n13.info&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 15 | `176.117.107.168` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=176.117.107.168&port=443&secret=ee231748d6b9c521384b0d8f1a143005e17777772e636c6f7564666c6172652e636f6d) |
| 16 | `62.60.184.27` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.27&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 17 | `85.133.219.25` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.25&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 18 | `62.60.184.65` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.65&port=2053&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 19 | `quartz-6p8v-ridge-53.matialz.ir` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=quartz-6p8v-ridge-53.matialz.ir&port=8880&secret=ee1a0aa749f0f5e8b09db4a4bec06371b3686172626f722d3978346b2d736c6174652d36382e6d617469616c7a2e6972) |
| 20 | `core.proxynet.one` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=core.proxynet.one&port=443&secret=ee4979a9ce2ee71a636dcf3b305825745a636f72652e70726f78796e65742e6f6e65) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
