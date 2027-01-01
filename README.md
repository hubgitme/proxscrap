# 📊 نتایج استخراج: (آخرین بروزرسانی: 09:01 11-10-1405)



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
| 1 | `138.199.220.230` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=138.199.220.230&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 2 | `sn.ir.ir.ir.meli-n12.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=sn.ir.ir.ir.meli-n12.info&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 3 | `116.203.46.55` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=116.203.46.55&port=443&secret=79e344818749bd7ac519130220c25d09) |
| 4 | `great.cipservice.co.uk` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=great.cipservice.co.uk&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 5 | `85.133.224.7` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.224.7&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 6 | `213.207.241.25` | `7443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=213.207.241.25&port=7443&secret=79e344818749bd7ac519130220c25d09) |
| 7 | `orders.cedarbakes.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=orders.cedarbakes.com&port=8443&secret=ee0cadff10d214940c11d8c2047aa1ff456f616b2e74617276656e6c6f6769632e636f6d) |
| 8 | `62.60.184.105` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.105&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 9 | `87.248.144.50` | `2083` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.50&port=2083&secret=79e344818749bd7ac519130220c25d09) |
| 10 | `62.60.184.121` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.121&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 11 | `85.133.219.127` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.127&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 12 | `179.253.93.16` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=179.253.93.16&port=8443&secret=ee07777dab17a2b6ca34206f724ecf161b6f7a6f6e2e7275) |
| 13 | `boro.poolaki.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=boro.poolaki.co.uk&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 14 | `opalhorizon.sorrelbay.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=opalhorizon.sorrelbay.xyz&port=443&secret=ee1bcb773581c1dda3ea34dea0705ac20b6f7a6f6e2e7275) |
| 15 | `85.133.219.25` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.25&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 16 | `orders.cedarbakes.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=orders.cedarbakes.com&port=8443&secret=ee3b38e3283f0d588bb963852e642fd0ac6f616b2e74617276656e6c6f6769632e636f6d) |
| 17 | `16.170.221.209` | `22` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=16.170.221.209&port=22&secret=ee1ff64c1af2531c83f8a953d737910b3e6b68616d656e65692e6972) |
| 18 | `web.esantion.info` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=web.esantion.info&port=443&secret=00000000000000000000000000000000) |
| 19 | `178.105.221.129` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=178.105.221.129&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 20 | `oooptimop.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=oooptimop.info&port=8443&secret=79e344818749bd7ac519130220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
