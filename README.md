# 📊 نتایج استخراج: (آخرین بروزرسانی: 20:48 05-10-1405)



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
| 1 | `dl.aapks.app` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=dl.aapks.app&port=443&secret=eeb9368cadbd8a756073e33cd2598dbef2646c2e6161706b732e617070) |
| 2 | `62.60.184.11` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.11&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 3 | `85.133.219.120` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.120&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 4 | `62.60.184.145` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.145&port=2053&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 5 | `62.60.184.98` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.98&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 6 | `proxy.foriran.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=proxy.foriran.co.uk&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 7 | `aurora.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=aurora.brenktech.com&port=8443&secret=eeef8977bfcab84465b324fadc0fd99bd86175726f72612e6272656e6b746563682e636f6d) |
| 8 | `vseti.lol` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=vseti.lol&port=443&secret=ee2a2fde6145109dee685fb20442f2012376736574692e6c6f6c) |
| 9 | `xxxxxxxxxxxxxx.top` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=xxxxxxxxxxxxxx.top&port=443&secret=ee7878787878787878b66e57cc03438ef678787878787878787878787878782e746f70) |
| 10 | `polarspruce.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=polarspruce.valencaroast.com&port=8443&secret=ee930f828335e7d5b9230f423732a51482706f6c61727370727563652e76616c656e6361726f6173742e636f6d) |
| 11 | `62.60.223.105` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.223.105&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 12 | `zzzzzzzzzzzzzzzz.top` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=zzzzzzzzzzzzzzzz.top&port=443&secret=ee7a7a7a7a7a7a7a7a32dee75c442b80cb7a7a7a7a7a7a7a7a7a7a7a7a7a7a7a7a2e746f70) |
| 13 | `62.60.184.235` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.235&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 14 | `178.105.221.129` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=178.105.221.129&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 15 | `85.133.224.136` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.224.136&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 16 | `62.60.184.201` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.201&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 17 | `web.my-miner.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=web.my-miner.info&port=8443&secret=104462821249bd7ac519130220c8dd09) |
| 18 | `tg2.x6.homes` | `7443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=tg2.x6.homes&port=7443&secret=876b09f14db7c91c7db1989c38661f49) |
| 19 | `62.60.184.204` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.204&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 20 | `62.60.184.70` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.70&port=2096&secret=79e344818749bd7ac519130220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
