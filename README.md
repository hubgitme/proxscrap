# 📊 نتایج استخراج: (آخرین بروزرسانی: 21:02 29-09-1405)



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
| 1 | `209.50.62.158` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=209.50.62.158&port=443&secret=ee3db86f433b3aeb5c115185432b0ca1db636c6f7564666c6172652e636f6d) |
| 2 | `31.76.240.2` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=31.76.240.2&port=8443&secret=ee322f4b1aa92ede1744c465edaf0f47e36d61782e6d616b736d716b732e6f6e6c696e65) |
| 3 | `freeconnect.lol` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=freeconnect.lol&port=443&secret=eeec15a78c3842e866c302c8526175a68c7975672d6c696e6b2e7275) |
| 4 | `2.26.87.240` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=2.26.87.240&port=443&secret=eea04d93701c5912f1e58cf67161dd45f6706c617932676f2e636c6f7564) |
| 5 | `nab.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=nab.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 6 | `85.133.219.21` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.21&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 7 | `dpi.esantion.info` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=dpi.esantion.info&port=443&secret=00000000000000000000000000000000) |
| 8 | `193.23.212.77` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=193.23.212.77&port=443&secret=dd616cf892574b078aab3f73e63b8b7df4) |
| 9 | `85.133.196.45` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.45&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 10 | `85.133.199.193` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.193&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 11 | `iphone.sincevidaokthen.co.uk` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=iphone.sincevidaokthen.co.uk&port=443&secret=6fad7a2d1f258d09a776c9242ff16872) |
| 12 | `vasle.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=vasle.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 13 | `onYx.paperteapot.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=onYx.paperteapot.com&port=443&secret=ee5f530c249f9033b788dfb76b2cdb19f66f6e79782e7061706572746561706f742e636f6d) |
| 14 | `melli.sincevidaokthen.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=melli.sincevidaokthen.co.uk&port=8443&secret=838619267a919dacbdef5e65f34a1043) |
| 15 | `amber.dornavolt.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=amber.dornavolt.com&port=8443&secret=ee3594e6131ded81a08d2db4656f796555616d6265722e646f726e61766f6c742e636f6d) |
| 16 | `85.133.196.50` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.50&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 17 | `pineridge.paperteapot.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=pineridge.paperteapot.com&port=443&secret=eee8fbd90e305d245c751fd708c9c21c5b70696e6572696467652e7061706572746561706f742e636f6d) |
| 18 | `91.107.160.196` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.107.160.196&port=443&secret=3XnnAQIAAQAH8AMDhuJMOt0) |
| 19 | `212.108.98.24` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=212.108.98.24&port=8443&secret=dd1603010200010001fc030386e24c3add) |
| 20 | `pr.sincevidaokthen.co.uk` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=pr.sincevidaokthen.co.uk&port=443&secret=ede6397df0e9f9e084513bc792cc4250) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
