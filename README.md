# 📊 نتایج استخراج: (آخرین بروزرسانی: 09:01 12-10-1405)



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
| 1 | `85.133.200.133` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.133&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 2 | `hey.foltmeingop.co.uk` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=hey.foltmeingop.co.uk&port=8880&secret=79e344818749bd7ac519130220c25d09) |
| 3 | `85.133.219.38` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.38&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 4 | `91.234.147.7.aprawood.ir` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.234.147.7.aprawood.ir&port=2020&secret=00000000000000000000000000000000) |
| 5 | `harry-butter.my-miner.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=harry-butter.my-miner.info&port=8443&secret=104462821249bd7ac519130220c8dd09) |
| 6 | `pack.talebi.co.uk` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=pack.talebi.co.uk&port=443&secret=ee1603010200010001fc030386e24c3add626973636f7474692e79656b74616e65742e636f6d) |
| 7 | `boro.poolaki.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=boro.poolaki.co.uk&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 8 | `85.133.200.200` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.200&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 9 | `179.253.93.108` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=179.253.93.108&port=8443&secret=ee93d50b8b7f420a87bb45e12efef4413174676368392e6a6c706f6b63752d3665332d636d632e696e6b) |
| 10 | `85.133.199.200` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.200&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 11 | `85.133.200.70` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.70&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 12 | `85.133.200.218` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.218&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 13 | `otp.telehelp.one` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=otp.telehelp.one&port=443&secret=ee48f7567458cf3a72f872535c1a1cf88b6f74702e74656c6568656c702e6f6e65) |
| 14 | `1.1.1.1.forwarding-co.site` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=1.1.1.1.forwarding-co.site&port=443&secret=00000000000000000000000000000000) |
| 15 | `studio.harborkiln.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=studio.harborkiln.com&port=8443&secret=eee8ef05f93ea342c9373a9c51aa77d29862617972696467652e76616c656e6361726f6173742e636f6d) |
| 16 | `85.133.196.45` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.45&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 17 | `62.60.184.156` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.156&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 18 | `85.133.219.135` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.135&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 19 | `85.133.200.205` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.205&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 20 | `85.133.219.129` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.129&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
