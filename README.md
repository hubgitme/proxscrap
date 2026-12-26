# 📊 نتایج استخراج: (آخرین بروزرسانی: 03:01 06-10-1405)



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
| 1 | `62.60.184.97` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.97&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 2 | `speed.runserver.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=speed.runserver.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 3 | `13.61.46.191` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=13.61.46.191&port=443&secret=eeba80b186aff11142163952de1e7c8f6c706574726f766963682e7275) |
| 4 | `62.60.184.21` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.21&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 5 | `62.60.184.99` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.99&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 6 | `62.60.184.145` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.145&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 7 | `62.60.184.210` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.210&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 8 | `46.224.212.192` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=46.224.212.192&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 9 | `62.60.184.14` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.14&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 10 | `85.133.199.12` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.12&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 11 | `harbor.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=harbor.valencaroast.com&port=8443&secret=ee28ad95997c54e65abe7daf6b0fc96988686172626f722e76616c656e6361726f6173742e636f6d) |
| 12 | `nab.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=nab.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 13 | `nyakawai.shop` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=nyakawai.shop&port=443&secret=eeec15a78c3842e866c302c8526175a68c7975672d6c696e6b2e7275) |
| 14 | `85.133.199.88` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.88&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 15 | `95.179.145.62` | `8080` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=95.179.145.62&port=8080&secret=ee32a7cc0735553f673589a6ea99cbb7a17777772e6170617261742e636f6d) |
| 16 | `62.60.184.234` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.234&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 17 | `2dy569.ir.meli-n13.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=2dy569.ir.meli-n13.info&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 18 | `tide.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=tide.valencaroast.com&port=8443&secret=ee16c9da495be8fdc1a3b862cca8acd887746964652e76616c656e6361726f6173742e636f6d) |
| 19 | `13.185.248.229` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=13.185.248.229&port=443&secret=ee9bf4fe22936db893f6a13b4fbc827d4a73746f726167652e676f6f676c65617069732e636f6d) |
| 20 | `79.137.196.223` | `19443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=19443&secret=ee34faea79631cc8b7b884a3d513857e7b7777772e636c6f7564666c6172652e636f6d) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
