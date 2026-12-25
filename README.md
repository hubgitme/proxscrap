# 📊 نتایج استخراج: (آخرین بروزرسانی: 21:01 04-10-1405)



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
| 1 | `62.60.184.203` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.203&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 2 | `21.mmd1.meli-n12.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=21.mmd1.meli-n12.info&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 3 | `edgespindle.org` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=edgespindle.org&port=443&secret=eebec6acb2a5464709485d7cbeedd8612b686f66662e7275) |
| 4 | `ultraproxy.shop` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ultraproxy.shop&port=443&secret=eeec15a78c3842e866c302c8526175a68c7975672d6c696e6b2e7275) |
| 5 | `79.137.196.223` | `20443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=20443&secret=ee19cebd24e6780701cc9839053c6da7677777772e636c6f7564666c6172652e636f6d) |
| 6 | `plus.maheno.my` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=plus.maheno.my&port=2053&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 7 | `finch.kelpmoor.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=finch.kelpmoor.xyz&port=8443&secret=ee30b31a38258841ebc8f64c7be4f6eb8162726f777365722e79616e6465782e7275) |
| 8 | `host.mamadkhatar.com` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=host.mamadkhatar.com&port=2053&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 9 | `176.117.107.152` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=176.117.107.152&port=443&secret=ee9a205e18fce3b5211ff3e467fe0a53ac7777772e636c6f7564666c6172652e636f6d) |
| 10 | `2dy569.ir.meli-n13.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=2dy569.ir.meli-n13.info&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 11 | `web.my-miner.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=web.my-miner.info&port=8443&secret=EERighJJvXrFGRMCIMjdCQ) |
| 12 | `api.my-miner.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=api.my-miner.info&port=8443&secret=104462821249bd7ac519130220c8dd09) |
| 13 | `awd.subaru-volga.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=awd.subaru-volga.com&port=443&secret=ee54701e1686de96a44721501a7bee9e4c6c796e657474652e6d79726b612e6469676974616c) |
| 14 | `85.133.219.44` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.44&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 15 | `217.144.187.230` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=217.144.187.230&port=443&secret=ee68ae8284982465dfcb198342d01cdedb6f7a6f6e2e7275) |
| 16 | `85.133.219.38` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.38&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 17 | `62.60.184.17` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.17&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 18 | `62.60.184.86` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.86&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 19 | `3etare.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=3etare.co.uk&port=8443&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 20 | `82.39.154.188` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=82.39.154.188&port=8880&secret=eef706629a776e7fda0a10e5cceaecb5007777772e676f6f676c652e636f6d) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
