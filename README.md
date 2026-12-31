# 📊 نتایج استخراج: (آخرین بروزرسانی: 17:23 10-10-1405)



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
| 1 | `85.133.219.115` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.115&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 2 | `194.60.228.96` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=194.60.228.96&port=8880&secret=79e344818749bd7ac519130220c25d09) |
| 3 | `85.133.196.185` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.185&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 4 | `lemon.heronglade.space` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=lemon.heronglade.space&port=443&secret=ee0b9d1429d658f24858b7e21f0f7a6871786170692e6f7a6f6e2e7275) |
| 5 | `tables.tamarwood.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=tables.tamarwood.com&port=8443&secret=ee0c935561cabb6ca6e9199d01ee182938616c646572706174682e6272656e6b746563682e636f6d) |
| 6 | `jams.quincebarn.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=jams.quincebarn.com&port=8443&secret=eebeffee0a0a710b522f3c2ed78712d4c372697665722e6b657374726f627974652e636f6d) |
| 7 | `heathmeadow.dornavolt.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=heathmeadow.dornavolt.com&port=8443&secret=eea4e91b0e8b6fd4dda0196cfbd4224f7d68656174686d6561646f772e646f726e61766f6c742e636f6d) |
| 8 | `731.masi.ir.he6fhd.ru` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=731.masi.ir.he6fhd.ru&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 9 | `87.248.144.80` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.80&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 10 | `harbor.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=harbor.valencaroast.com&port=8443&secret=ee28ad95997c54e65abe7daf6b0fc96988686172626f722e76616c656e6361726f6173742e636f6d) |
| 11 | `62.60.184.233` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.233&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 12 | `62.60.184.168` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.168&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 13 | `proxy.foriran.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=proxy.foriran.co.uk&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 14 | `85.133.196.80` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.80&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 15 | `crust.lanternloaf.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=crust.lanternloaf.com&port=8443&secret=ee4717fc62204565bed96635e6dedec6df6865617468706174682e646f726e61766f6c742e636f6d) |
| 16 | `ariobarzanes.ir.igakwvwa.info` | `7443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ariobarzanes.ir.igakwvwa.info&port=7443&secret=79e344818749bd7ac519130220c25d09) |
| 17 | `62.60.184.144` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.144&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 18 | `im.dumaniltd.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=im.dumaniltd.co.uk&port=8443&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 19 | `support.infinityhalo.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=support.infinityhalo.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 20 | `catpetshop2.ir` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=catpetshop2.ir&port=2053&secret=79e344818749bd7ac519130220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
