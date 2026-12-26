# 📊 نتایج استخراج: (آخرین بروزرسانی: 09:01 05-10-1405)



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
| 1 | `0b03.ir.ir.ir.meli-n12.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=0b03.ir.ir.ir.meli-n12.info&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 2 | `37.202.226.179` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=37.202.226.179&port=2053&secret=eee047aca8ee01f8dfea1af6c567795b3f7777772e6265796f6e64746865626f72646572732e6972) |
| 3 | `host.mamadkhatar.com` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=host.mamadkhatar.com&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 4 | `62.60.184.231` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.231&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 5 | `feed.telehelp.one` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=feed.telehelp.one&port=443&secret=eef22675c689a74cb5ae135bd0732ee614666565642e74656c6568656c702e6f6e65) |
| 6 | `62.60.184.223` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.223&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 7 | `62.83.173.241` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.83.173.241&port=443&secret=3f724d6d3981441a1cf77e8ae47c7f41) |
| 8 | `awd.subaru-volga.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=awd.subaru-volga.com&port=443&secret=ee54701e1686de96a44721501a7bee9e4c6c796e657474652e6d79726b612e6469676974616c) |
| 9 | `bo0ji.co.uk` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=bo0ji.co.uk&port=443&secret=ddf0eeb0bd9adc4fd4a93994ee3b2a216b) |
| 10 | `145.225.90.169` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=145.225.90.169&port=443&secret=ee3b9a998f2ec77129e5e848ca059edaf8636c6f7564666c6172652e636f6d) |
| 11 | `0974gv.ir.ir.ir.meli-n12.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=0974gv.ir.ir.ir.meli-n12.info&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 12 | `62.60.184.116` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.116&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 13 | `amber.dornavolt.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=amber.dornavolt.com&port=8443&secret=ee4b0c7ce22fbf78a95e1beee3435aed6a616d6265722e646f726e61766f6c742e636f6d) |
| 14 | `145.225.88.18` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=145.225.88.18&port=443&secret=ee84b31a54b405e218167d638798eb2706636c6f7564666c6172652e636f6d) |
| 15 | `62.60.184.116` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.116&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 16 | `vseti.cfd` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=vseti.cfd&port=443&secret=ee477ff2073ee3ff9f8e40b7719a21dfb076736574692e636664) |
| 17 | `62.60.184.148` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.148&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 18 | `2.28.74.20` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=2.28.74.20&port=443&secret=79e344818749bd7ac519130220c25d09) |
| 19 | `185.19.40.24` | `4455` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=185.19.40.24&port=4455&secret=dd104462821249bd7ac519130220c25d09) |
| 20 | `65.21.7.22` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=65.21.7.22&port=8443&secret=dd104462821249bd7ac519130220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
