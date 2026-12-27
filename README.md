# 📊 نتایج استخراج: (آخرین بروزرسانی: 21:01 06-10-1405)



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
| 1 | `34.124.136.8` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=34.124.136.8&port=443&secret=ee3678f9514c9a622c37e9bdfec9d154ba7777772e6d6963726f736f66742e636f6d) |
| 2 | `62.60.184.204` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.204&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 3 | `brambleoven.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=brambleoven.com&port=8443&secret=ee3969bdb5490142fe6d6e510a530e73b070696e6572696467652e7061706572746561706f742e636f6d) |
| 4 | `tablEs.tamarwood.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=tablEs.tamarwood.com&port=8443&secret=ee28082c3f326f60a2559737e719b5afad616c646572706174682e6272656e6b746563682e636f6d) |
| 5 | `62.60.184.234` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.234&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 6 | `172.239.145.243` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=172.239.145.243&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 7 | `65.21.227.204` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=65.21.227.204&port=443&secret=dd79e7010200010007f0030386e24c3add) |
| 8 | `mist.tarvenlogic.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=mist.tarvenlogic.com&port=443&secret=eec5bbe0ed68c9f428239fa449e6d1a8b66d6973742e74617276656e6c6f6769632e636f6d) |
| 9 | `62.60.184.153` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.153&port=2053&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 10 | `62.60.184.204` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.204&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 11 | `85.133.199.192` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.192&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 12 | `apple.kelpmoor.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=apple.kelpmoor.xyz&port=443&secret=ee4de8688eb87423566f7282cf0fa9545262726f777365722e79616e6465782e7275) |
| 13 | `auroravalley.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=auroravalley.brenktech.com&port=8443&secret=ee801b67c6a7ac77c031e32ba25b8381006175726f726176616c6c65792e6272656e6b746563682e636f6d) |
| 14 | `79.137.196.223` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=443&secret=eeee525b778775d1c3b1e2beb8af08e2017777772e636c6f7564666c6172652e636f6d) |
| 15 | `145.225.89.132` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=145.225.89.132&port=443&secret=ee31ab815a5bbb0544546ea62fd367b636636c6f7564666c6172652e636f6d) |
| 16 | `reef.sorrelbay.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=reef.sorrelbay.xyz&port=8443&secret=ee98647a841202bfaad8464ac5e6e03a68786170692e6f7a6f6e2e7275) |
| 17 | `195.10.227.48` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=195.10.227.48&port=443&secret=5ec23bf5a3e0af6002eedf02a9577237) |
| 18 | `85.133.196.70` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.70&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 19 | `plus.maheno.my` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=plus.maheno.my&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 20 | `005.masi.ir.he6fhd.ru` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=005.masi.ir.he6fhd.ru&port=8443&secret=dd104462821249bd7ac519130220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
