# 📊 نتایج استخراج: (آخرین بروزرسانی: 15:01 02-10-1405)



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
| 1 | `176.117.107.219` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=176.117.107.219&port=8443&secret=dd78454993a1ea59519e4acd62f6193732) |
| 2 | `nle1.orangesms.ir` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=nle1.orangesms.ir&port=443&secret=eeaf7cc52633834ca48fe88240a23e63eb706c61792e676f6f676c652e636f6d) |
| 3 | `95.179.255.101` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=95.179.255.101&port=443&secret=ee7a6047adf345e77b0fcb75c92485211a7777772e6d6f7a696c6c612e6f7267) |
| 4 | `bb42.ir.meli-n13.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=bb42.ir.meli-n13.info&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 5 | `62.60.184.100` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.100&port=2053&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 6 | `nocloudnew.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=nocloudnew.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 7 | `91.234.147.63` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.234.147.63&port=443&secret=00000000000000000000000000000000) |
| 8 | `62.60.184.70` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.70&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 9 | `62.60.184.230` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.230&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 10 | `193.23.212.221` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=193.23.212.221&port=443&secret=eee37d2ac00492bf7c77672c84a4a00c4364756e652e6c69746536342e746f70) |
| 11 | `www.esantion.info` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=www.esantion.info&port=443&secret=00000000000000000000000000000000) |
| 12 | `trailbrook.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=trailbrook.valencaroast.com&port=8443&secret=ee930f828335e7d5b9230f423732a51482747261696c62726f6f6b2e76616c656e6361726f6173742e636f6d) |
| 13 | `floraruby.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=floraruby.valencaroast.com&port=8443&secret=eea8652a7b4f9ab0f8cc63e41736465f0f666c6f7261727562792e76616c656e6361726f6173742e636f6d) |
| 14 | `145.225.77.97` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=145.225.77.97&port=443&secret=eeb1bf2e0d740859f6262c1f21b76c601c636c6f7564666c6172652e636f6d) |
| 15 | `roto.sincevidaokthen.co.uk` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=roto.sincevidaokthen.co.uk&port=443&secret=fdd43249ee326ee78fc3d8e8fdb1f2e7) |
| 16 | `13.61.46.191` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=13.61.46.191&port=443&secret=eeba80b186aff11142163952de1e7c8f6c706574726f766963682e7275) |
| 17 | `fern.sorrelbay.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=fern.sorrelbay.xyz&port=8443&secret=ee98647a841202bfaad8464ac5e6e03a686f7a6f6e2e7275) |
| 18 | `91.107.150.42` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.107.150.42&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 19 | `amber.dornavolt.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=amber.dornavolt.com&port=8443&secret=ee4b0c7ce22fbf78a95e1beee3435aed6a616d6265722e646f726e61766f6c742e636f6d) |
| 20 | `85.133.199.130` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.130&port=8443&secret=104462821249bd7ac519130220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
