# 📊 نتایج استخراج: (آخرین بروزرسانی: 03:01 12-10-1405)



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
| 1 | `pastry.lanternloaf.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=pastry.lanternloaf.com&port=8443&secret=eea4aa4dfde86dffb0ebcd0e0974c6ec8c6865617468706174682e646f726e61766f6c742e636f6d) |
| 2 | `212.108.98.24` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=212.108.98.24&port=8443&secret=dd1603010200010001fc030386e24c3add) |
| 3 | `bread.orchardloaf.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=bread.orchardloaf.com&port=8443&secret=eebf35f8b8b28190cae83b250e5aa711b86d69737472696467652e76616c656e6361726f6173742e636f6d) |
| 4 | `j4y7nf.ir.meli-n13.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=j4y7nf.ir.meli-n13.info&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 5 | `85.133.196.35` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.35&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 6 | `server63.server-space52.info` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=server63.server-space52.info&port=2020&secret=00000000000000000000000000000000) |
| 7 | `87.248.144.159` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.159&port=8880&secret=dd1603010200010001fc030386e24c3add) |
| 8 | `clover.silkgalaxy.click` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=clover.silkgalaxy.click&port=443&secret=ee3c8522eb08f052da4a79f17354743409636c6f7665722e73696c6b67616c6178792e636c69636b) |
| 9 | `max.fastprx.top` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=max.fastprx.top&port=443&secret=eecfa453767a4b15622b61914eced57051706574726f766963682e7275) |
| 10 | `85.133.196.50` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.50&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 11 | `nfghfgvjo.ir.ir.ir.meli-n12.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=nfghfgvjo.ir.ir.ir.meli-n12.info&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 12 | `pineridge.paperteapot.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=pineridge.paperteapot.com&port=443&secret=eee8fbd90e305d245c751fd708c9c21c5b70696e6572696467652e7061706572746561706f742e636f6d) |
| 13 | `22o.ir.ir.ir.meli-n12.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=22o.ir.ir.ir.meli-n12.info&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 14 | `179.253.93.114` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=179.253.93.114&port=443&secret=ee4744890f29a9d82cf4673d7fed152ea06f7a6f6e2e7275) |
| 15 | `179.253.93.63` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=179.253.93.63&port=443&secret=ee0d26252934bc51c462b3ff58e0fe53ce72697665722e6f737472656c63726166742e636f6d) |
| 16 | `195.201.219.80` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=195.201.219.80&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 17 | `85.133.199.86` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.86&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 18 | `www.esantion.info` | `7078` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=www.esantion.info&port=7078&secret=00000000000000000000000000000000) |
| 19 | `hasht.ionox.co.uk` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=hasht.ionox.co.uk&port=8880&secret=79e344818749bd7ac519130220c25d09) |
| 20 | `microsoft.com.you-you.cv` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=microsoft.com.you-you.cv&port=443&secret=1603010200010001fc030386e24c3add) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
