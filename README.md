# 📊 نتایج استخراج: (آخرین بروزرسانی: 09:01 26-09-1405)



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
| 1 | `web.eldoradou.living` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=web.eldoradou.living&port=443&secret=10400103324995b07c030386e886e7f1) |
| 2 | `cdn.donttouchmeon.com` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=cdn.donttouchmeon.com&port=2053&secret=ee73e27ec7015b3362e0912f9fdf25db4463646e2e646f6e74746f7563686d656f6e2e636f6d) |
| 3 | `ocean.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ocean.brenktech.com&port=8443&secret=eeadd68ea1c8f82c30e2bedad311c4271c6f6365616e2e6272656e6b746563682e636f6d) |
| 4 | `gishniz.shambelile.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=gishniz.shambelile.co.uk&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 5 | `5.222.47.163` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.47.163&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 6 | `kako3yd.cactostel.site` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=kako3yd.cactostel.site&port=443&secret=dd499ad120c0ea710d3792dbcde033fc61) |
| 7 | `91.99.200.199` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.99.200.199&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 8 | `85.133.196.40` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.40&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 9 | `reedviolet.heronglade.space` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=reedviolet.heronglade.space&port=443&secret=ee5f530c249f9033b788dfb76b2cdb19f67265656476696f6c65742e6865726f6e676c6164652e7370616365) |
| 10 | `karen.mrdatac.ir` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=karen.mrdatac.ir&port=443&secret=88e462779949db7ec888130660c40c77) |
| 11 | `pub.ultra-fast.cc` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=pub.ultra-fast.cc&port=443&secret=ee13f5cbda956d421b374d5d7bfa264f617075622e756c7472612d666173742e6363) |
| 12 | `amber.dornavolt.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=amber.dornavolt.com&port=8443&secret=ee4b0c7ce22fbf78a95e1beee3435aed6a616d6265722e646f726e61766f6c742e636f6d) |
| 13 | `orchidpixel.paperteapot.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=orchidpixel.paperteapot.com&port=8443&secret=eed22d2bd417f77da839bd92a4a00f0cab6f7263686964706978656c2e7061706572746561706f742e636f6d) |
| 14 | `333333333333333333333333333.com` | `47381` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=333333333333333333333333333.com&port=47381&secret=e7efc030e66ba2424ef4a5ab07f15e04) |
| 15 | `autumn.dornavolt.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=autumn.dornavolt.com&port=8443&secret=ee4b0c7ce22fbf78a95e1beee3435aed6a617574756d6e2e646f726e61766f6c742e636f6d) |
| 16 | `155.103.68.117` | `2086` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=155.103.68.117&port=2086&secret=eeb2fda2568ea0d8bc809d33752171c97c646c2e676f6f676c652e636f6d) |
| 17 | `85.133.196.55` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.55&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 18 | `87.248.144.220` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.220&port=8880&secret=dd104462821249bd7ac519130220c25d09) |
| 19 | `85.133.196.10` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.10&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 20 | `www.bookmarksman.ir` | `44300` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=www.bookmarksman.ir&port=44300&secret=88e462779949db7ec888130660c40c77) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
