# 📊 نتایج استخراج: (آخرین بروزرسانی: 09:01 22-09-1405)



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
| 1 | `62.60.184.19` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.19&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 2 | `birchthistle.heronglade.space` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=birchthistle.heronglade.space&port=443&secret=eec1ab0b1065a44903830154f02147de25626972636874686973746c652e6865726f6e676c6164652e7370616365) |
| 3 | `server.api.mur-mur.cv` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=server.api.mur-mur.cv&port=443&secret=1603010200010001fc030386e24c3add) |
| 4 | `85.133.219.34` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.34&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 5 | `its.fastprx.co.uk` | `2086` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=its.fastprx.co.uk&port=2086&secret=d2289d65c760a8245e24ffc2e3a3ba27) |
| 6 | `figtulip.velvetwindow.cc` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=figtulip.velvetwindow.cc&port=8443&secret=ee5f530c249f9033b788dfb76b2cdb19f666696774756c69702e76656c76657477696e646f772e6363) |
| 7 | `88.99.211.3` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=88.99.211.3&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 8 | `87.248.144.220` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.220&port=8880&secret=dd104462821249bd7ac519130220c25d09) |
| 9 | `google.com.net.rotinwest.com` | `44300` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=google.com.net.rotinwest.com&port=44300&secret=10400103324995b07c030386e886e7f1) |
| 10 | `62.60.184.22` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.22&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 11 | `62.60.184.27` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.27&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 12 | `145.225.91.60` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=145.225.91.60&port=443&secret=ee3b9a998f2ec77129e5e848ca059edaf8636c6f7564666c6172652e636f6d) |
| 13 | `198.44.56.46` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=198.44.56.46&port=443&secret=ee623145300dc62f48ed2f253070371de07777772e636c6f7564666c6172652e636f6d) |
| 14 | `87.248.144.188` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.188&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 15 | `ir.planet35.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ir.planet35.com&port=443&secret=dd9abba50e5313be58e5e1c7a2858b0376) |
| 16 | `79.137.196.223` | `13443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=13443&secret=eee06596f5753c0dc9b56fe4864a4665e57777772e636c6f7564666c6172652e636f6d) |
| 17 | `103.161.35.56` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=103.161.35.56&port=443&secret=dd79e7010200010007f0030386e24c3add) |
| 18 | `agony.drudgery.intermarriage.teleseryestvheaven.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=agony.drudgery.intermarriage.teleseryestvheaven.com&port=443&secret=ee682a1cf1a5aac21db73a0900efc5a82f647a656e2e7275) |
| 19 | `79.137.196.223` | `20443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=20443&secret=ee19cebd24e6780701cc9839053c6da7677777772e636c6f7564666c6172652e636f6d) |
| 20 | `87.248.144.214` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.214&port=8880&secret=dd79e344818749bd7ac519130220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
