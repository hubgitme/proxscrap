# 📊 نتایج استخراج: (آخرین بروزرسانی: 03:01 07-10-1405)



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
| 1 | `tables.tamarwood.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=tables.tamarwood.com&port=8443&secret=ee5a456b6f1e0fe215d03fe8e5309b348d616c646572706174682e6272656e6b746563682e636f6d) |
| 2 | `85.133.219.131` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.131&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 3 | `meshki.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=meshki.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 4 | `236f1.mmd1.meli-n12.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=236f1.mmd1.meli-n12.info&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 5 | `62.60.184.210` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.210&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 6 | `85.133.196.70` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.70&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 7 | `apex.telehelp.top` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=apex.telehelp.top&port=443&secret=ee1a61b4dc45ac794038bb0bb26bcbd49d64726976652e676f6f676c652e636f6d) |
| 8 | `breezemeadow.kelpmoor.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=breezemeadow.kelpmoor.xyz&port=443&secret=eed5161be1ae90c584bb84ebd70115a9de786170692e6f7a6f6e2e7275) |
| 9 | `85.133.199.88` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.88&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 10 | `85.133.194.91` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.194.91&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 11 | `api.esantion.info` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=api.esantion.info&port=443&secret=00000000000000000000000000000000) |
| 12 | `hide.sincevidaokthen.co.uk` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=hide.sincevidaokthen.co.uk&port=443&secret=15b83ef5e77d275f178d060abf6abeca) |
| 13 | `209.50.60.95` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=209.50.60.95&port=443&secret=ee89b6f6c9fd067a955fd12ca4c158ec00636c6f7564666c6172652e636f6d) |
| 14 | `azadi.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=azadi.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 15 | `62.60.223.75` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.223.75&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 16 | `jams.quincebarn.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=jams.quincebarn.com&port=8443&secret=eebeffee0a0a710b522f3c2ed78712d4c372697665722e6b657374726f627974652e636f6d) |
| 17 | `62.60.184.159` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.159&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 18 | `87.248.149.81` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.149.81&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 19 | `206.71.158.23` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=206.71.158.23&port=2096&secret=7e46c440b7ad67520f7ae184478e79cd) |
| 20 | `5.222.251.16` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.251.16&port=8443&secret=dd104462821249bd7ac519130220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
