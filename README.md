# 📊 نتایج استخراج: (آخرین بروزرسانی: 21:02 30-09-1405)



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
| 1 | `31.76.241.117` | `9443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=31.76.241.117&port=9443&secret=ee2728150856860d281b3336589e9e089f7275747562652e7275) |
| 2 | `matrixxx.wtf` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=matrixxx.wtf&port=443&secret=ee9250b2b65b8921d01a306376fc2dd2ca6d617472697878782e777466) |
| 3 | `autumn.dornavolt.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=autumn.dornavolt.com&port=8443&secret=ee4b0c7ce22fbf78a95e1beee3435aed6a617574756d6e2e646f726e61766f6c742e636f6d) |
| 4 | `5.22.223.51` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.22.223.51&port=443&secret=ee4d9ab7e12eb0566ed3711363f7da88247777772e70636d61672e636f6d) |
| 5 | `62.60.184.116` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.116&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 6 | `85.133.219.45` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.45&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 7 | `pinepath.paperteapot.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=pinepath.paperteapot.com&port=8443&secret=ee8e1c710afb4e07e6d6baed0c8c2881a170696e65706174682e7061706572746561706f742e636f6d) |
| 8 | `145.225.77.90` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=145.225.77.90&port=443&secret=eece6599c258292367a808bd07e165e492636c6f7564666c6172652e636f6d) |
| 9 | `198.44.56.46` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=198.44.56.46&port=443&secret=ee623145300dc62f48ed2f253070371de07777772e636c6f7564666c6172652e636f6d) |
| 10 | `62.60.184.24` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.24&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 11 | `web.mtp-roto.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=web.mtp-roto.info&port=8443&secret=EERighJJvXrFGRMCIMjdCQ) |
| 12 | `bb42.ir.meli-n13.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=bb42.ir.meli-n13.info&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 13 | `amber.dornavolt.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=amber.dornavolt.com&port=8443&secret=ee3594e6131ded81a08d2db4656f796555616d6265722e646f726e61766f6c742e636f6d) |
| 14 | `87.248.144.40` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.40&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 15 | `oak.heronglade.space` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=oak.heronglade.space&port=8443&secret=ee7b7ab3da1b1cf3dad8b26b452df3ba82786170692e6f7a6f6e2e7275) |
| 16 | `87.248.144.81` | `2083` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.81&port=2083&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 17 | `baroonedarya.ir` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=baroonedarya.ir&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 18 | `62.60.184.70` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.70&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 19 | `85.133.196.12` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.12&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 20 | `k7.prxtg.top` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=k7.prxtg.top&port=8443&secret=eeeda93dfc1ee9042481314271b1b3f53f6b372e70727874672e746f70) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
