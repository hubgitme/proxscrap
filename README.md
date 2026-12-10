# 📊 نتایج استخراج: (آخرین بروزرسانی: 21:12 19-09-1405)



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
| 1 | `87.248.144.215` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.215&port=8880&secret=3RYDAQIAAQAB_AMDhuJMOt0) |
| 2 | `87.248.144.92` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.92&port=2053&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 3 | `palm.ashwren.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=palm.ashwren.xyz&port=443&secret=ee48612802fdd28ac10a85c49d5ad6c8ac617669746f2e7275) |
| 4 | `87.248.149.45` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.149.45&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 5 | `85.133.199.21` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.21&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 6 | `85.133.219.23` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.23&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 7 | `5.252.118.6` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.252.118.6&port=443&secret=dd794794f1fbbeb7e3cbb6d6c309b799a4) |
| 8 | `193.23.212.16` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=193.23.212.16&port=8443&secret=eef32039221f9a0a89f18c7388f97f8a39706574726f766963682e7275) |
| 9 | `its.fastprx.co.uk` | `2086` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=its.fastprx.co.uk&port=2086&secret=d2289d65c760a8245e24ffc2e3a3ba27) |
| 10 | `paydar.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=paydar.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 11 | `17fh.masi.ir.he6fhd.ru` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=17fh.masi.ir.he6fhd.ru&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 12 | `87.248.129.9` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.129.9&port=8880&secret=dd1603010200010001fc030386e24c3add) |
| 13 | `violet.kelpmoor.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=violet.kelpmoor.xyz&port=443&secret=ee7f5e771494e85b136c03fd8ed176b77b6f7a6f6e2e7275) |
| 14 | `85.133.200.149` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.149&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 15 | `quartzviolet.sorrelbay.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=quartzviolet.sorrelbay.xyz&port=8443&secret=eef5ee6a178ac47a38df0cf8dbb619d5f46f7a6f6e2e7275) |
| 16 | `87.248.144.110` | `7443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.110&port=7443&secret=104462821249bd7ac519130220c25d09) |
| 17 | `54.180.157.155` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=54.180.157.155&port=443&secret=ee8683c68fe41d1a7d5fa6a146f6ada687617a7572652e6d6963726f736f66742e636f6d) |
| 18 | `support.infinityhalo.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=support.infinityhalo.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 19 | `proxtstar.live` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=proxtstar.live&port=443&secret=eeec15a78c3842e866c302c8526175a68c7975672d6c696e6b2e7275) |
| 20 | `www.esantion.info` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=www.esantion.info&port=443&secret=00000000000000000000000000000000) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
