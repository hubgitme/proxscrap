# 📊 نتایج استخراج: (آخرین بروزرسانی: 15:01 10-10-1405)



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
| 1 | `studio.harborkiln.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=studio.harborkiln.com&port=8443&secret=eebf35f8b8b28190cae83b250e5aa711b862617972696467652e76616c656e6361726f6173742e636f6d) |
| 2 | `62.60.184.182` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.182&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 3 | `62.60.184.118` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.118&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 4 | `62.60.184.203` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.203&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 5 | `85.133.204.13` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.204.13&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 6 | `62.60.184.41` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.41&port=2053&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 7 | `194.120.230.26` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=194.120.230.26&port=443&secret=3XnnAQIAAQAH8AMDhuJMOt0) |
| 8 | `178.105.218.155` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=178.105.218.155&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 9 | `api.my-miner.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=api.my-miner.info&port=8443&secret=104462821249bd7ac519130220c8dd09) |
| 10 | `Bread.orchardloaf.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=Bread.orchardloaf.com&port=8443&secret=eebf35f8b8b28190cae83b250e5aa711b86d69737472696467652e76616c656e6361726f6173742e636f6d) |
| 11 | `87.248.144.81` | `2083` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.81&port=2083&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 12 | `62.60.184.181` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.181&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 13 | `j4y7nf.ir.meli-n13.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=j4y7nf.ir.meli-n13.info&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 14 | `sephervip.privatedns.org` | `6566` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=sephervip.privatedns.org&port=6566&secret=ee3257c4689fb94eeb1ebb6f0f0da15ebf7777772e6972616e6369632e7365706865727669702e636f6d) |
| 15 | `62.60.184.224` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.224&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 16 | `ir.closcloud.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ir.closcloud.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 17 | `speed-speed.co.uk` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=speed-speed.co.uk&port=443&secret=eef0eeb0bd9adc4fd4a93994ee3b2a216b63646e2e79656b74616e65742e636f6d) |
| 18 | `62.60.184.185` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.185&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 19 | `62.60.184.240` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.240&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 20 | `jackal.keremlino.lifestyle` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=jackal.keremlino.lifestyle&port=443&secret=00000000000000000000000000000000) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
