# 📊 نتایج استخراج: (آخرین بروزرسانی: 15:01 01-10-1405)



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
| 1 | `birch.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=birch.valencaroast.com&port=8443&secret=eea8652a7b4f9ab0f8cc63e41736465f0f62697263682e76616c656e6361726f6173742e636f6d) |
| 2 | `212.108.98.126` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=212.108.98.126&port=8443&secret=dd1603010200010001fc030386e24c3add) |
| 3 | `tide.sorrelbay.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=tide.sorrelbay.xyz&port=8443&secret=ee9c38052c4750fa1cf98a9391caf3eb24786170692e6f7a6f6e2e7275) |
| 4 | `reed.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=reed.valencaroast.com&port=8443&secret=ee16c9da495be8fdc1a3b862cca8acd887726565642e76616c656e6361726f6173742e636f6d) |
| 5 | `matrixxx.vip` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=matrixxx.vip&port=443&secret=eed0c83b444210a4302be4b1fe17714d4e6d617472697878782e766970) |
| 6 | `236f1.mmd1.meli-n12.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=236f1.mmd1.meli-n12.info&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 7 | `62.60.184.24` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.24&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 8 | `62.60.184.90` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.90&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 9 | `upd.road-digger.info` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=upd.road-digger.info&port=443&secret=3YnjRIGHSb16wSEzAiDCXQk) |
| 10 | `91.107.130.215` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.107.130.215&port=443&secret=eee3392db8a0fd2fe0b5ffac1bcfc15ca06662692d70616e656c2e636c6f636c6f75642e6376) |
| 11 | `4475.masi.ir.he6fhd.ru` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=4475.masi.ir.he6fhd.ru&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 12 | `212.108.98.200` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=212.108.98.200&port=2020&secret=1603010200010001fc030386e24c3add) |
| 13 | `im.dumaniltd.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=im.dumaniltd.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 14 | `baran.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=baran.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 15 | `floraruby.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=floraruby.valencaroast.com&port=8443&secret=eea8652a7b4f9ab0f8cc63e41736465f0f666c6f7261727562792e76616c656e6361726f6173742e636f6d) |
| 16 | `62.60.184.22` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.22&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 17 | `gishniz.shambelile.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=gishniz.shambelile.co.uk&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 18 | `85.133.199.132` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.132&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 19 | `narooo.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=narooo.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 20 | `85.133.196.45` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.45&port=8443&secret=104462821249bd7ac519130220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
