# 📊 نتایج استخراج: (آخرین بروزرسانی: 21:02 01-10-1405)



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
| 1 | `polarspruce.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=polarspruce.valencaroast.com&port=8443&secret=ee930f828335e7d5b9230f423732a51482706f6c61727370727563652e76616c656e6361726f6173742e636f6d) |
| 2 | `168.119.142.36` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=168.119.142.36&port=443&secret=3XnnAQIAAQAH8AMDhuJMOt0) |
| 3 | `stonedrift.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=stonedrift.brenktech.com&port=8443&secret=eea0ab0c4fecabe69d1f332d42db7ebcdf73746f6e6564726966742e6272656e6b746563682e636f6d) |
| 4 | `85.133.196.65` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.65&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 5 | `vv44.ir.ir.ir.meli-n12.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=vv44.ir.ir.ir.meli-n12.info&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 6 | `amber.dornavolt.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=amber.dornavolt.com&port=8443&secret=ee3594e6131ded81a08d2db4656f796555616d6265722e646f726e61766f6c742e636f6d) |
| 7 | `prg.telehelp.one` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=prg.telehelp.one&port=443&secret=ee917501d5d540fbf0941b28b4582987c17072672e74656c6568656c702e6f6e65) |
| 8 | `trailquill.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=trailquill.valencaroast.com&port=8443&secret=ee930f828335e7d5b9230f423732a51482747261696c7175696c6c2e76616c656e6361726f6173742e636f6d) |
| 9 | `62.60.184.220` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.220&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 10 | `barsik.subaru-volga.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=barsik.subaru-volga.com&port=443&secret=ee04daa35f7150d1d16c43f270c26831086a61726b6f2e6d79726b612e6469676974616c) |
| 11 | `nectarember.kelpmoor.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=nectarember.kelpmoor.xyz&port=8443&secret=eeb7e968928916916a7bed06e219ce81266f7a6f6e2e7275) |
| 12 | `85.133.219.16` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.16&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 13 | `fablegarden.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=fablegarden.valencaroast.com&port=8443&secret=ee18d6f7408c9eaba7ad56afaa88c4de0c6661626c6567617264656e2e76616c656e6361726f6173742e636f6d) |
| 14 | `0974gv.ir.ir.ir.meli-n12.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=0974gv.ir.ir.ir.meli-n12.info&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 15 | `dh1.masi.ir.he6fhd.ru` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=dh1.masi.ir.he6fhd.ru&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 16 | `178.105.210.70` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=178.105.210.70&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 17 | `85.133.199.86` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.86&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 18 | `209.50.62.158` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=209.50.62.158&port=443&secret=ee3db86f433b3aeb5c115185432b0ca1db636c6f7564666c6172652e636f6d) |
| 19 | `87.248.144.141` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.141&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 20 | `birch.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=birch.valencaroast.com&port=8443&secret=eea8652a7b4f9ab0f8cc63e41736465f0f62697263682e76616c656e6361726f6173742e636f6d) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
