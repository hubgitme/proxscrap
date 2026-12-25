# 📊 نتایج استخراج: (آخرین بروزرسانی: 15:01 04-10-1405)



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
| 1 | `harbor.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=harbor.valencaroast.com&port=8443&secret=ee28ad95997c54e65abe7daf6b0fc96988686172626f722e76616c656e6361726f6173742e636f6d) |
| 2 | `87.248.144.82` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.82&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 3 | `176.117.107.152` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=176.117.107.152&port=443&secret=ee9a205e18fce3b5211ff3e467fe0a53ac7777772e636c6f7564666c6172652e636f6d) |
| 4 | `194.60.228.91` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=194.60.228.91&port=8880&secret=79e344818749bd7ac519130220c25d09) |
| 5 | `www.esantion.info` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=www.esantion.info&port=2020&secret=00000000000000000000000000000000) |
| 6 | `82.39.154.188` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=82.39.154.188&port=8880&secret=eef706629a776e7fda0a10e5cceaecb5007777772e676f6f676c652e636f6d) |
| 7 | `s47n.ir.ir.ir.meli-n12.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=s47n.ir.ir.ir.meli-n12.info&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 8 | `www.prxtg.top` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=www.prxtg.top&port=443&secret=ee4274afdce63c4c3a2b341bad09220a047777772e70727874672e746f70) |
| 9 | `62.60.184.206` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.206&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 10 | `silnet.varfootball.co.uk` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=silnet.varfootball.co.uk&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 11 | `bearencrypt.co` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=bearencrypt.co&port=443&secret=5e8a1c3d7f2b9a4c6d0e1f8b3a7c2d9e) |
| 12 | `79.137.205.236` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.205.236&port=443&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 13 | `Ariobarzanes.ir.igakwvwa.info` | `7443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=Ariobarzanes.ir.igakwvwa.info&port=7443&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 14 | `server2.esantion.info` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=server2.esantion.info&port=443&secret=00000000000000000000000000000000) |
| 15 | `79.137.196.223` | `8843` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=8843&secret=eeeecd971a62719a1ccaee3177da037511167777772e636c6f7564666c6172652e636f6d) |
| 16 | `server63.esantion.info` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=server63.esantion.info&port=2020&secret=00000000000000000000000000000000) |
| 17 | `162.55.191.224` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=162.55.191.224&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 18 | `85.133.224.136` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.224.136&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 19 | `87.248.144.40` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.40&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 20 | `45.94.31.200` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=45.94.31.200&port=443&secret=104462821249bd7ac519130220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
