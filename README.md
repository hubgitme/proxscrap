# 📊 نتایج استخراج: (آخرین بروزرسانی: 20:18 29-09-1405)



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
| 1 | `api.com.mur-mur.cv` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=api.com.mur-mur.cv&port=443&secret=1603010200010001fc030386e24c3add) |
| 2 | `ir.closcloud.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ir.closcloud.co.uk&port=8443&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 3 | `62.60.184.23` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.23&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 4 | `206.71.158.23` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=206.71.158.23&port=2096&secret=7e46c440b7ad67520f7ae184478e79cd) |
| 5 | `62.60.184.200` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.200&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 6 | `62.60.184.220` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.220&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 7 | `87.248.149.203` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.149.203&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 8 | `pinelake.paperteapot.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=pinelake.paperteapot.com&port=8443&secret=ee8e1c710afb4e07e6d6baed0c8c2881a170696e656c616b652e7061706572746561706f742e636f6d) |
| 9 | `62.60.184.63` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.63&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 10 | `67.159.52.118` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=67.159.52.118&port=443&secret=eea4fe5aa1555a2a037da9a96bb22f1e847777772e676f6f676c652e636f6d) |
| 11 | `yaghoub.leys.safari.ir.igakwvwa.info` | `7443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=yaghoub.leys.safari.ir.igakwvwa.info&port=7443&secret=79e344818749bd7ac519130220c25d09) |
| 12 | `iphone.sincevidaokthen.co.uk` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=iphone.sincevidaokthen.co.uk&port=443&secret=6fad7a2d1f258d09a776c9242ff16872) |
| 13 | `80.47.31.106` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=80.47.31.106&port=443&secret=ee69e899d89ec68e220ca177557322b27f63686565736563726166742e6f6e6c696e65) |
| 14 | `plum.dornavolt.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=plum.dornavolt.com&port=8443&secret=eeacef3237ee0e341cde2b41542daced31706c756d2e646f726e61766f6c742e636f6d) |
| 15 | `62.60.184.19` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.19&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 16 | `144.202.7.234` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=144.202.7.234&port=443&secret=dd34efeb2189f8403594e86d7eb740813c) |
| 17 | `89.22.238.176` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=89.22.238.176&port=443&secret=dd5b0c39b910b34d85004e39e29d7399b7) |
| 18 | `winterdawn.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=winterdawn.brenktech.com&port=8443&secret=ee6ae8adf60187af83ce29aca6176506a577696e7465726461776e2e6272656e6b746563682e636f6d) |
| 19 | `85.133.196.35` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.35&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 20 | `85.133.196.50` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.50&port=8443&secret=104462821249bd7ac519130220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
