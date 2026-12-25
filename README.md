# 📊 نتایج استخراج: (آخرین بروزرسانی: 03:01 05-10-1405)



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
| 1 | `aldermeadow.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=aldermeadow.brenktech.com&port=8443&secret=ee54dfb7a5854011f39c784a830829be68616c6465726d6561646f772e6272656e6b746563682e636f6d) |
| 2 | `ath.telehelp.one` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ath.telehelp.one&port=443&secret=ee82570efedbea9ea64cb692d5d876fae16174682e74656c6568656c702e6f6e65) |
| 3 | `62.60.223.80` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.223.80&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 4 | `www.esantion.info` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=www.esantion.info&port=2020&secret=00000000000000000000000000000000) |
| 5 | `orders.cedarbakes.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=orders.cedarbakes.com&port=8443&secret=ee043f83af69788e6f32fbfc6b678b86de6f616b2e74617276656e6c6f6769632e636f6d) |
| 6 | `25dh69.ir.meli-n13.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=25dh69.ir.meli-n13.info&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 7 | `87.248.144.82` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.82&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 8 | `195.10.227.48` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=195.10.227.48&port=443&secret=5ec23bf5a3e0af6002eedf02a9577237) |
| 9 | `valenki.kemerovo.online` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=valenki.kemerovo.online&port=443&secret=eed80703ad02e82988a4b6b4d437fe2c9c76616c656e6b692e6b656d65726f766f2e6f6e6c696e65) |
| 10 | `3etare.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=3etare.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 11 | `62.60.184.11` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.11&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 12 | `yosta.roxa.org` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=yosta.roxa.org&port=443&secret=eef8b5786911b10213c7b4038630d89d8b796f7374612e726f78612e6f7267) |
| 13 | `62.60.184.87` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.87&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 14 | `162.19.156.148` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=162.19.156.148&port=443&secret=dd1888fa54d5a5382fba0cfe80fdfbafef) |
| 15 | `62.60.184.219` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.219&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 16 | `144.31.148.11` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=144.31.148.11&port=443&secret=db047914d9f76a203ca9e2d3d78edd03) |
| 17 | `62.60.184.87` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.87&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 18 | `85.133.219.120` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.120&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 19 | `arash-kamangir.ir.igakwvwa.info` | `7443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=arash-kamangir.ir.igakwvwa.info&port=7443&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 20 | `62.60.184.232` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.232&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
