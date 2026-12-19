# 📊 نتایج استخراج: (آخرین بروزرسانی: 00:22 29-09-1405)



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
| 1 | `anchorpolar.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=anchorpolar.brenktech.com&port=8443&secret=ee4221a81a2d7e2b542772a118adcd18e9616e63686f72706f6c61722e6272656e6b746563682e636f6d) |
| 2 | `5.222.83.77` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.83.77&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 3 | `62.60.184.230` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.230&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 4 | `autumn.dornavolt.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=autumn.dornavolt.com&port=8443&secret=ee3594e6131ded81a08d2db4656f796555617574756d6e2e646f726e61766f6c742e636f6d) |
| 5 | `parts.kemerovo.online` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=parts.kemerovo.online&port=443&secret=ee1111222233334444555566667777888874342e6d79726b612e6469676974616c) |
| 6 | `62.60.184.19` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.19&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 7 | `62.60.184.25` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.25&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 8 | `62.60.184.17` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.17&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 9 | `62.60.184.63` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.63&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 10 | `mt13.telehelp.one` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=mt13.telehelp.one&port=443&secret=ee9799beab7d91add246dcaeb27dd698f26d7431332e74656c6568656c702e6f6e65) |
| 11 | `proxy.vpncitadel.id` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=proxy.vpncitadel.id&port=443&secret=04a421876006fc121651796f14540455) |
| 12 | `176.98.181.232` | `444` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=176.98.181.232&port=444&secret=bbadf65cfea24fd89cdb7a158f04be41) |
| 13 | `145.225.90.169` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=145.225.90.169&port=443&secret=ee3b9a998f2ec77129e5e848ca059edaf8636c6f7564666c6172652e636f6d) |
| 14 | `85.133.219.12` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.12&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 15 | `sun.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=sun.brenktech.com&port=8443&secret=eea0ab0c4fecabe69d1f332d42db7ebcdf73756e2e6272656e6b746563682e636f6d) |
| 16 | `winterdawn.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=winterdawn.brenktech.com&port=8443&secret=ee6ae8adf60187af83ce29aca6176506a577696e7465726461776e2e6272656e6b746563682e636f6d) |
| 17 | `mist.ostrelcraft.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=mist.ostrelcraft.com&port=8443&secret=eee8fbd90e305d245c751fd708c9c21c5b6d6973742e6f737472656c63726166742e636f6d) |
| 18 | `matrixxx.wtf` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=matrixxx.wtf&port=443&secret=ee9250b2b65b8921d01a306376fc2dd2ca6d617472697878782e777466) |
| 19 | `api.com.mur-mur.cv` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=api.com.mur-mur.cv&port=443&secret=1603010200010001fc030386e24c3add) |
| 20 | `fable.heronglade.space` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=fable.heronglade.space&port=8443&secret=eea593bfd0b0ed916bffe6755afa2f85e8786170692e6f7a6f6e2e7275) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
