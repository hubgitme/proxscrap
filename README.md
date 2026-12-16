# 📊 نتایج استخراج: (آخرین بروزرسانی: 22:47 25-09-1405)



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
| 1 | `sailfrost.heronglade.space` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=sailfrost.heronglade.space&port=443&secret=eedbace7941bf820ff0ea426e464021476786170692e6f7a6f6e2e7275) |
| 2 | `for.you.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=for.you.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 3 | `roseivory.ashwren.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=roseivory.ashwren.xyz&port=443&secret=ee4b23f8b79c6cf5f0edd3030c5e9acca2706574726f766963682e7275) |
| 4 | `85.133.204.9` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.204.9&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 5 | `puot.mozitop.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=puot.mozitop.co.uk&port=8443&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 6 | `194.60.228.69` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=194.60.228.69&port=8880&secret=79e344818749bd7ac519130220c25d09) |
| 7 | `145.225.88.43` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=145.225.88.43&port=443&secret=ee3b9a998f2ec77129e5e848ca059edaf8636c6f7564666c6172652e636f6d) |
| 8 | `91.107.150.42` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.107.150.42&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 9 | `azure.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=azure.valencaroast.com&port=8443&secret=ee375ea1c51c7006b9c3276f31e9f792b2617a7572652e76616c656e6361726f6173742e636f6d) |
| 10 | `sun.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=sun.brenktech.com&port=8443&secret=eea0ab0c4fecabe69d1f332d42db7ebcdf73756e2e6272656e6b746563682e636f6d) |
| 11 | `mmd.mci.abrdns.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=mmd.mci.abrdns.com&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 12 | `62.60.184.70` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.70&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 13 | `87.248.144.80` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.80&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 14 | `malopo59.ashwren.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=malopo59.ashwren.xyz&port=443&secret=ee7f5e771494e85b136c03fd8ed176b77b62726f777365722e79616e6465782e7275) |
| 15 | `87.248.144.253` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.253&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 16 | `server83.esantion.info` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=server83.esantion.info&port=2020&secret=00000000000000000000000000000000) |
| 17 | `62.60.184.14` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.14&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 18 | `79.137.196.223` | `20443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=20443&secret=ee19cebd24e6780701cc9839053c6da7677777772e636c6f7564666c6172652e636f6d) |
| 19 | `azure.kelpmoor.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=azure.kelpmoor.xyz&port=443&secret=eee2c5518fbe2912afd486461741874a54617a7572652e6b656c706d6f6f722e78797a) |
| 20 | `85.133.204.8` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.204.8&port=8443&secret=104462821249bd7ac519130220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
