# 📊 نتایج استخراج: (آخرین بروزرسانی: 21:01 23-09-1405)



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
| 1 | `79.137.196.223` | `16443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=16443&secret=ee64cb94437cedd507cf9c4d83fbc229287777772e636c6f7564666c6172652e636f6d) |
| 2 | `m2.badwwiwn.win` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=m2.badwwiwn.win&port=443&secret=eed2331bea788cb6fbec8a0e0fe4b17c80706574726f766963682e7275) |
| 3 | `canyon.paperteapot.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=canyon.paperteapot.com&port=443&secret=eed09fb30e9ba945e3eb272875413c8c9463616e796f6e2e7061706572746561706f742e636f6d) |
| 4 | `85.133.200.240` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.240&port=443&secret=dd1603010200010001fc030386e24c3add) |
| 5 | `172.239.117.48` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=172.239.117.48&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 6 | `87.248.144.191` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.191&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 7 | `85.133.200.154` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.154&port=2053&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 8 | `87.248.144.219` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.219&port=8880&secret=dd1603010200010001fc030386e24c3add) |
| 9 | `bo0ji.co.uk` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=bo0ji.co.uk&port=443&secret=ddf0eeb0bd9adc4fd4a93994ee3b2a216b) |
| 10 | `113h1.ir.ir.ir.meli-n12.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=113h1.ir.ir.ir.meli-n12.info&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 11 | `mistswan.heronglade.space` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=mistswan.heronglade.space&port=443&secret=ee4b3ecc7b48923619850027d5ea669824786170692e6f7a6f6e2e7275) |
| 12 | `87.248.144.40` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.40&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 13 | `ir.mauicreativos.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ir.mauicreativos.com&port=443&secret=dd44c689c12753c82ecc1c772b80890638) |
| 14 | `62.60.184.21` | `5443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.21&port=5443&secret=104462821249bd7ac519130220c25d09) |
| 15 | `87.248.144.70` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.70&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 16 | `165.245.161.252` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=165.245.161.252&port=443&secret=ee8e2967cbb062e33bbcf5f9ff0af093bb7777772e636c6f7564666c6172652e636f6d) |
| 17 | `185.19.40.56` | `4455` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=185.19.40.56&port=4455&secret=dd104462821249bd7ac519130220c25d09) |
| 18 | `0867.ir.meli-n13.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=0867.ir.meli-n13.info&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 19 | `94.237.100.111` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=94.237.100.111&port=8443&secret=eef17a634e4363520ba722b59f43fddfcb73332e616d617a6f6e6177732e636f6d) |
| 20 | `85.133.196.11` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.11&port=8443&secret=104462821249bd7ac519130220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
