# 📊 نتایج استخراج: (آخرین بروزرسانی: 09:01 25-09-1405)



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
| 1 | `46.19.141.252` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=46.19.141.252&port=443&secret=ddee8ef83bae32c2518ee1e5168210ad9b) |
| 2 | `85.133.200.50` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.50&port=8880&secret=dd1603010200010001fc030386e24c3add) |
| 3 | `w2b.silkgalaxy.click` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=w2b.silkgalaxy.click&port=8443&secret=ee1f27bae6233ccf450d22d8689510512d7732622e73696c6b67616c6178792e636c69636b) |
| 4 | `62.60.184.21` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.21&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 5 | `oceanaurora.heronglade.space` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=oceanaurora.heronglade.space&port=443&secret=ee0877c2baccb77b19fb8dac58c285320f6f6365616e6175726f72612e6865726f6e676c6164652e7370616365) |
| 6 | `ivoryharbor.ashwren.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ivoryharbor.ashwren.xyz&port=443&secret=ee1b23e2b8b77686e9178974a63cef7b78706574726f766963682e7275) |
| 7 | `85.133.200.211` | `9443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.211&port=9443&secret=104462821249bd7ac519130220c25d09) |
| 8 | `176.117.107.50` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=176.117.107.50&port=443&secret=dd27729feca8dbcd8008c3fa4f12d92793) |
| 9 | `valenki.kemerovo.online` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=valenki.kemerovo.online&port=443&secret=eed80703ad02e82988a4b6b4d437fe2c9c76616c656e6b692e6b656d65726f766f2e6f6e6c696e65) |
| 10 | `62.60.184.200` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.200&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 11 | `web.esantion.info` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=web.esantion.info&port=2020&secret=00000000000000000000000000000000) |
| 12 | `unlimited.maxvpn.me` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=unlimited.maxvpn.me&port=443&secret=eee613e5ad5a715b314a795b63ef63c0467777772e6d6963726f736f66742e636f6d) |
| 13 | `82.148.226.155` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=82.148.226.155&port=8443&secret=eea077fa51308863cd19efeb72a9b6db0d7777772e636c6f7564666c6172652e636f6d) |
| 14 | `194.60.228.218` | `2083` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=194.60.228.218&port=2083&secret=79e344818749bd7ac519130220c25d09) |
| 15 | `62.60.184.137` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.137&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 16 | `sanjesh.ir.rotinwest.com` | `8770` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=sanjesh.ir.rotinwest.com&port=8770&secret=10400103324995b07c030386e886e7f1) |
| 17 | `85.133.196.40` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.40&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 18 | `85.133.200.149` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.149&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 19 | `petal.heronglade.space` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=petal.heronglade.space&port=8443&secret=ee251f38427f89013b28f9114a754ee704786170692e6f7a6f6e2e7275) |
| 20 | `79.137.196.223` | `15443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=15443&secret=ee5d739d0cab70b86961816e3a9c27d4c17777772e636c6f7564666c6172652e636f6d) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
