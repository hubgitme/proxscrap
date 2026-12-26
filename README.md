# 📊 نتایج استخراج: (آخرین بروزرسانی: 12:55 05-10-1405)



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
| 1 | `web.esantion.info` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=web.esantion.info&port=2020&secret=00000000000000000000000000000000) |
| 2 | `62.60.184.219` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.219&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 3 | `62.60.223.125` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.223.125&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 4 | `amper.road-digger.info` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=amper.road-digger.info&port=443&secret=dd89e344818749bd7ac121330220c25d09) |
| 5 | `lark.sorrelbay.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=lark.sorrelbay.xyz&port=443&secret=ee98647a841202bfaad8464ac5e6e03a686f7a6f6e2e7275) |
| 6 | `87.248.144.82` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.82&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 7 | `85.133.199.19` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.19&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 8 | `pinemeadow.paperteapot.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=pinemeadow.paperteapot.com&port=8443&secret=ee8e1c710afb4e07e6d6baed0c8c2881a170696e656d6561646f772e7061706572746561706f742e636f6d) |
| 9 | `cdnmarina.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=cdnmarina.com&port=443&secret=ee1cb0e93889a416870dfa31b58f59f4bd686f66662e7275) |
| 10 | `62.60.184.22` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.22&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 11 | `45.94.31.200` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=45.94.31.200&port=443&secret=104462821249bd7ac519130220c25d09) |
| 12 | `85.133.219.48` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.48&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 13 | `62.60.184.204` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.204&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 14 | `185.201.223.12` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=185.201.223.12&port=443&secret=dd91bca4be2237eadfed758b4d75ac3343) |
| 15 | `178.105.210.70` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=178.105.210.70&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 16 | `62.60.184.209` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.209&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 17 | `point.mamadkhatar.com` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=point.mamadkhatar.com&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 18 | `209.50.62.158` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=209.50.62.158&port=443&secret=ee3db86f433b3aeb5c115185432b0ca1db636c6f7564666c6172652e636f6d) |
| 19 | `manager.iaubpanel.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=manager.iaubpanel.info&port=8443&secret=1603010200010001fc030386e24c3add) |
| 20 | `85.133.219.120` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.120&port=8443&secret=104462821249bd7ac519130220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
