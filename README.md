# 📊 نتایج استخراج: (آخرین بروزرسانی: 21:01 05-10-1405)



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
| 1 | `mist.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=mist.brenktech.com&port=8443&secret=ee801b67c6a7ac77c031e32ba25b8381006d6973742e6272656e6b746563682e636f6d) |
| 2 | `79.137.196.223` | `20443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=20443&secret=ee19cebd24e6780701cc9839053c6da7677777772e636c6f7564666c6172652e636f6d) |
| 3 | `62.60.184.203` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.203&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 4 | `217.28.130.54` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=217.28.130.54&port=8443&secret=ee5d7ca45e8a114f2ab9a5322eb65027e87777772e74616f7374616e642e636f6d) |
| 5 | `62.60.184.202` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.202&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 6 | `79.137.196.223` | `19443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=19443&secret=ee34faea79631cc8b7b884a3d513857e7b7777772e636c6f7564666c6172652e636f6d) |
| 7 | `185.19.40.108` | `4455` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=185.19.40.108&port=4455&secret=dd104462821249bd7ac519130220c25d09) |
| 8 | `k7.prxtg.top` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=k7.prxtg.top&port=8443&secret=eeeda93dfc1ee9042481314271b1b3f53f6b372e70727874672e746f70) |
| 9 | `212.108.98.7` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=212.108.98.7&port=443&secret=1603010200010001fc030386e24c3add) |
| 10 | `arash-kamangir.ir.igakwvwa.info` | `7443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=arash-kamangir.ir.igakwvwa.info&port=7443&secret=79e344818749bd7ac519130220c25d09) |
| 11 | `www.mtp-roto.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=www.mtp-roto.info&port=8443&secret=104462821249bd7ac519130220c8dd09) |
| 12 | `91.238.123.187` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.238.123.187&port=443&secret=eeb29543a0af6c4cc981d06b05608e25627777772e636c6f7564666c6172652e636f6d) |
| 13 | `mist.tarvenlogic.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=mist.tarvenlogic.com&port=8443&secret=ee672d90684641cc6872c26a8df8bb861c6d6973742e74617276656e6c6f6769632e636f6d) |
| 14 | `80.47.31.57` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=80.47.31.57&port=443&secret=ee69e899d89ec68e220ca177557322b27f726564666c61672e79617a616562616c73796164656c617470726f78792e6363) |
| 15 | `ariobarzanes.ir.igakwvwa.info` | `7443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ariobarzanes.ir.igakwvwa.info&port=7443&secret=79e344818749bd7ac519130220c25d09) |
| 16 | `85.133.219.37` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.37&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 17 | `bread.orchardloaf.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=bread.orchardloaf.com&port=8443&secret=eef50bcd871b08afe3a84c40f1c66492cf6d69737472696467652e76616c656e6361726f6173742e636f6d) |
| 18 | `46.224.212.192` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=46.224.212.192&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 19 | `62.60.184.224` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.224&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 20 | `87.248.144.82` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.82&port=8880&secret=104462821249bd7ac519130220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
