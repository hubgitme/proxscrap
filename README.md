# 📊 نتایج استخراج: (آخرین بروزرسانی: 07:45 06-10-1405)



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
| 1 | `62.60.184.14` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.14&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 2 | `62.60.184.209` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.209&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 3 | `212.111.80.159` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=212.111.80.159&port=443&secret=eed77db43ee3721f0fcb40a4ff63b5cd276d656469612e737465616d706f77657265642e636f6d) |
| 4 | `62.60.184.191` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.191&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 5 | `willow.sorrelbay.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=willow.sorrelbay.xyz&port=443&secret=ee98647a841202bfaad8464ac5e6e03a68617669746f2e7275) |
| 6 | `34.124.136.8` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=34.124.136.8&port=443&secret=ee3678f9514c9a622c37e9bdfec9d154ba7777772e6d6963726f736f66742e636f6d) |
| 7 | `tamarwood.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=tamarwood.com&port=8443&secret=eebd3a46a0ceff4894e2a14c9b28743dbd616c646572706174682e6272656e6b746563682e636f6d) |
| 8 | `17fh.masi.ir.he6fhd.ru` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=17fh.masi.ir.he6fhd.ru&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 9 | `ath.telehelp.one` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ath.telehelp.one&port=443&secret=ee82570efedbea9ea64cb692d5d876fae16174682e74656c6568656c702e6f6e65) |
| 10 | `5.78.77.99` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.78.77.99&port=443&secret=ee00000000000000000000000000000000616e6e6173682e636f6d) |
| 11 | `harbor.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=harbor.valencaroast.com&port=8443&secret=ee28ad95997c54e65abe7daf6b0fc96988686172626f722e76616c656e6361726f6173742e636f6d) |
| 12 | `00569.ir.meli-n13.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=00569.ir.meli-n13.info&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 13 | `87.248.144.92` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.92&port=2053&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 14 | `178.105.214.75` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=178.105.214.75&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 15 | `87.248.144.154` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.154&port=8880&secret=dd79e344818749bd7ac519130220c25d09) |
| 16 | `62.60.184.207` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.207&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 17 | `87.248.144.191` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.191&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 18 | `62.60.184.116` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.116&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 19 | `172.239.145.141` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=172.239.145.141&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 20 | `62.60.184.206` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.206&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
