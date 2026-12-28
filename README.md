# 📊 نتایج استخراج: (آخرین بروزرسانی: 14:21 07-10-1405)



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
| 1 | `harborkiln.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=harborkiln.com&port=8443&secret=ee66d1339c057c608b2af321daef9ce65962617972696467652e76616c656e6361726f6173742e636f6d) |
| 2 | `server3.esantion.info` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=server3.esantion.info&port=2020&secret=AAAAAAAAAAAAAAAAAAAAAA==) |
| 3 | `5.222.253.19` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.253.19&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 4 | `62.60.184.99` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.99&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 5 | `narooo.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=narooo.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 6 | `web.my-miner.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=web.my-miner.info&port=8443&secret=104462821249bd7ac519130220c8dd09) |
| 7 | `premium.speed-benz.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=premium.speed-benz.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 8 | `kakobrand.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=kakobrand.co.uk&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 9 | `62.60.184.218` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.218&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 10 | `62.60.184.223` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.223&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 11 | `62.60.184.152` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.152&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 12 | `62.60.184.203` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.203&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 13 | `87.248.149.81` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.149.81&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 14 | `37.49.227.53` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=37.49.227.53&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 15 | `62.60.184.200` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.200&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 16 | `alderlake.brenktech.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=alderlake.brenktech.com&port=443&secret=ee698308788122cbabc4d9068e526f33cb616c6465726c616b652e6272656e6b746563682e636f6d) |
| 17 | `birchpath.dornavolt.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=birchpath.dornavolt.com&port=8443&secret=eea4e91b0e8b6fd4dda0196cfbd4224f7d6269726368706174682e646f726e61766f6c742e636f6d) |
| 18 | `cakes.cedarbakes.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=cakes.cedarbakes.com&port=8443&secret=eedbd5bef60e6d051f2b71cc546fa82ed06f616b2e74617276656e6c6f6769632e636f6d) |
| 19 | `support.infinityhalo.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=support.infinityhalo.co.uk&port=8443&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 20 | `ridge.sorrelbay.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ridge.sorrelbay.xyz&port=443&secret=eed5807cd8ecfdb9637c270be7d14be62c706574726f766963682e7275) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
