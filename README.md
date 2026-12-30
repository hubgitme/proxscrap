# 📊 نتایج استخراج: (آخرین بروزرسانی: 21:01 09-10-1405)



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
| 1 | `behtarin.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=behtarin.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 2 | `79.137.196.223` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=443&secret=eeee525b778775d1c3b1e2beb8af08e2017777772e636c6f7564666c6172652e636f6d) |
| 3 | `cafe.orchardloaf.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=cafe.orchardloaf.com&port=8443&secret=eec2dfc4ef6b76197ee6b0cbe801a024f16d69737472696467652e76616c656e6361726f6173742e636f6d) |
| 4 | `167.233.188.82` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=167.233.188.82&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 5 | `201.8.71.221` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=201.8.71.221&port=443&secret=dd045adfaa278192dc39f8782b9fa17dd5) |
| 6 | `5.222.31.147` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.31.147&port=8443&secret=1603010200010001fc030386e24c3add) |
| 7 | `vseti.lol` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=vseti.lol&port=443&secret=ee2a2fde6145109dee685fb20442f2012376736574692e6c6f6c) |
| 8 | `00569.ir.meli-n13.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=00569.ir.meli-n13.info&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 9 | `62.60.184.60` | `2083` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.60&port=2083&secret=79e344818749bd7ac519130220c25d09) |
| 10 | `62.60.184.221` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.221&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 11 | `lemon.heronglade.space` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=lemon.heronglade.space&port=443&secret=ee0b9d1429d658f24858b7e21f0f7a6871786170692e6f7a6f6e2e7275) |
| 12 | `web.my-miner.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=web.my-miner.info&port=8443&secret=104462821249bd7ac519130220c8dd09) |
| 13 | `62.60.184.63` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.63&port=2053&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 14 | `79.137.196.223` | `16443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=16443&secret=ee64cb94437cedd507cf9c4d83fbc229287777772e636c6f7564666c6172652e636f6d) |
| 15 | `45.94.31.240` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=45.94.31.240&port=443&secret=104462821249bd7ac519130220c25d09) |
| 16 | `delivery.tamarwood.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=delivery.tamarwood.com&port=8443&secret=ee9077f66b2c6a06fa59d8da417576a56d616c646572706174682e6272656e6b746563682e636f6d) |
| 17 | `62.60.184.121` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.121&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 18 | `harry-butter.my-miner.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=harry-butter.my-miner.info&port=8443&secret=104462821249bd7ac519130220c8dd09) |
| 19 | `heathmeadow.dornavolt.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=heathmeadow.dornavolt.com&port=8443&secret=eea4e91b0e8b6fd4dda0196cfbd4224f7d68656174686d6561646f772e646f726e61766f6c742e636f6d) |
| 20 | `85.133.196.180` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.180&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
