# 📊 نتایج استخراج: (آخرین بروزرسانی: 00:52 06-10-1405)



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
| 1 | `mist.tarvenlogic.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=mist.tarvenlogic.com&port=443&secret=eec5bbe0ed68c9f428239fa449e6d1a8b66d6973742e74617276656e6c6f6769632e636f6d) |
| 2 | `birchpath.dornavolt.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=birchpath.dornavolt.com&port=8443&secret=eea4e91b0e8b6fd4dda0196cfbd4224f7d6269726368706174682e646f726e61766f6c742e636f6d) |
| 3 | `79.137.196.223` | `17443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=17443&secret=ee619628651747706ea93bfbd344ba3fc17777772e636c6f7564666c6172652e636f6d) |
| 4 | `37.49.227.53` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=37.49.227.53&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 5 | `62.60.184.22` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.22&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 6 | `tamarwood.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=tamarwood.com&port=8443&secret=eebd3a46a0ceff4894e2a14c9b28743dbd616c646572706174682e6272656e6b746563682e636f6d) |
| 7 | `pine.tarvenlogic.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=pine.tarvenlogic.com&port=8443&secret=eedde249c7c14c3cd7e481823a3454c0e170696e652e74617276656e6c6f6769632e636f6d) |
| 8 | `web.esantion.info` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=web.esantion.info&port=2020&secret=00000000000000000000000000000000) |
| 9 | `62.60.184.218` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.218&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 10 | `786.ir.ir.ir.meli-n12.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=786.ir.ir.ir.meli-n12.info&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 11 | `62.60.223.30` | `8080` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.223.30&port=8080&secret=104462821249bd7ac519130220c25d09) |
| 12 | `62.60.184.65` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.65&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 13 | `85.133.194.92` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.194.92&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 14 | `web.esantion.info` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=web.esantion.info&port=443&secret=00000000000000000000000000000000) |
| 15 | `79.137.196.223` | `1443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=1443&secret=eeee52288a1c9bf20ef3423488f8418c3f087777772e636c6f7564666c6172652e636f6d) |
| 16 | `13.61.46.191` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=13.61.46.191&port=443&secret=eeba80b186aff11142163952de1e7c8f6c706574726f766963682e7275) |
| 17 | `62.60.184.234` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.234&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 18 | `62.60.184.190` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.190&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 19 | `kite.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=kite.brenktech.com&port=8443&secret=ee69aa841f73ba7e3785a2a37d26b65c3a6b6974652e6272656e6b746563682e636f6d) |
| 20 | `mistpath.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=mistpath.valencaroast.com&port=8443&secret=eea8652a7b4f9ab0f8cc63e41736465f0f6d697374706174682e76616c656e6361726f6173742e636f6d) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
