# 📊 نتایج استخراج: (آخرین بروزرسانی: 09:01 04-10-1405)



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
| 1 | `85.133.196.60` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.60&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 2 | `85.133.219.17` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.17&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 3 | `valenki.kemerovo.online` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=valenki.kemerovo.online&port=443&secret=eed80703ad02e82988a4b6b4d437fe2c9c76616c656e6b692e6b656d65726f766f2e6f6e6c696e65) |
| 4 | `85.133.199.194` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.194&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 5 | `62.60.184.63` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.63&port=2053&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 6 | `62.60.190.6` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.190.6&port=2020&secret=00000000000000000000000000000000) |
| 7 | `web.esantion.info` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=web.esantion.info&port=443&secret=00000000000000000000000000000000) |
| 8 | `api.esantion.info` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=api.esantion.info&port=443&secret=00000000000000000000000000000000) |
| 9 | `cdnbarrel.org` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=cdnbarrel.org&port=443&secret=ee7e417407b715ff26d9fafff34e31a33b686f66662e7275) |
| 10 | `digiai.maheno.my` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=digiai.maheno.my&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 11 | `135.181.74.183` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=135.181.74.183&port=443&secret=dd79e7010200010007f0030386e24c3add) |
| 12 | `85.133.199.192` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.192&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 13 | `support.infinityhalo.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=support.infinityhalo.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 14 | `river.ostrelcraft.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=river.ostrelcraft.com&port=443&secret=ee0d26252934bc51c462b3ff58e0fe53ce72697665722e6f737472656c63726166742e636f6d) |
| 15 | `karen.mrdatac.ir` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=karen.mrdatac.ir&port=443&secret=88e462779949db7ec888130660c40c77) |
| 16 | `hide.sincevidaokthen.co.uk` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=hide.sincevidaokthen.co.uk&port=443&secret=15b83ef5e77d275f178d060abf6abeca) |
| 17 | `auroravalley.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=auroravalley.brenktech.com&port=8443&secret=ee801b67c6a7ac77c031e32ba25b8381006175726f726176616c6c65792e6272656e6b746563682e636f6d) |
| 18 | `79.137.196.223` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=2053&secret=eeee1701dff011da0ee1313d584fc565187777772e636c6f7564666c6172652e636f6d) |
| 19 | `62.60.184.220` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.220&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 20 | `65.21.7.22` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=65.21.7.22&port=8443&secret=dd104462821249bd7ac519130220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
