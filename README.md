# 📊 نتایج استخراج: (آخرین بروزرسانی: 03:01 10-10-1405)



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
| 1 | `87.248.144.81` | `2083` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.81&port=2083&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 2 | `2dy569.ir.meli-n13.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=2dy569.ir.meli-n13.info&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 3 | `16.170.221.209` | `22` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=16.170.221.209&port=22&secret=ee1ff64c1af2531c83f8a953d737910b3e6b68616d656e65692e6972) |
| 4 | `116.203.46.55` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=116.203.46.55&port=443&secret=79e344818749bd7ac519130220c25d09) |
| 5 | `rrfhoo88001m1.ir.ir.ir.meli-n12.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=rrfhoo88001m1.ir.ir.ir.meli-n12.info&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 6 | `lemonzephyr.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=lemonzephyr.brenktech.com&port=8443&secret=eecac99ecf849825c59b9dcad58c449cd86c656d6f6e7a65706879722e6272656e6b746563682e636f6d) |
| 7 | `dune.ashwren.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=dune.ashwren.xyz&port=443&secret=eeb7e968928916916a7bed06e219ce8126617669746f2e7275) |
| 8 | `62.60.184.133` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.133&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 9 | `94.237.55.254` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=94.237.55.254&port=443&secret=ee46df10bc2c2857f92819ddbdbdc7fde8636c6f7564666c6172652e636f6d) |
| 10 | `host.banafsh.co.uk` | `2083` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=host.banafsh.co.uk&port=2083&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 11 | `212.118.53.195` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=212.118.53.195&port=443&secret=dd4482437e89f9af8929514eee7faaf61f) |
| 12 | `noon.begir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=noon.begir.co.uk&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 13 | `213.207.241.25` | `7443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=213.207.241.25&port=7443&secret=79e344818749bd7ac519130220c25d09) |
| 14 | `ginger.heronglade.space` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ginger.heronglade.space&port=443&secret=ee0b9d1429d658f24858b7e21f0f7a6871786170692e6f7a6f6e2e7275) |
| 15 | `0746.ir.ir.ir.meli-n12.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=0746.ir.ir.ir.meli-n12.info&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 16 | `vasle.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=vasle.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 17 | `nostalgi.khodkarbic.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=nostalgi.khodkarbic.info&port=8443&secret=1603010200010001fc030386e24c3add) |
| 18 | `62.60.184.11` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.11&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 19 | `85.133.196.85` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.85&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 20 | `87.248.144.81` | `2083` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.81&port=2083&secret=79e344818749bd7ac519130220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
