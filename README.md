# 📊 نتایج استخراج: (آخرین بروزرسانی: 09:27 14-09-1405)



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
| 1 | `194.120.230.106` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=194.120.230.106&port=443&secret=dd79e7010200010007f0030386e24c3add) |
| 2 | `poo.fanzon.co.uk` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=poo.fanzon.co.uk&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 3 | `5.222.28.90` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.28.90&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 4 | `hey.softplodabc.co.uk` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=hey.softplodabc.co.uk&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 5 | `google.com.you-you.cv` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=google.com.you-you.cv&port=443&secret=FgMBAgABAAH8AwOG4kw63Q==) |
| 6 | `roto.sincevidaokthen.co.uk` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=roto.sincevidaokthen.co.uk&port=443&secret=fdd43249ee326ee78fc3d8e8fdb1f2e7) |
| 7 | `85.133.199.19` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.19&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 8 | `87.248.144.253` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.253&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 9 | `87.248.144.151` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.151&port=8880&secret=dd1603010200010001fc030386e24c3add) |
| 10 | `5.222.20.81` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.20.81&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 11 | `srv-bvyoik.smbiran.shop` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=srv-bvyoik.smbiran.shop&port=443&secret=ee9d9ef18e7913503689cfddc444782ebe646c2e676f6f676c652e636f6d) |
| 12 | `static.b-telega.shop` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=static.b-telega.shop&port=443&secret=eec9f4da3fdfbfccdb13cd63d487b4804273746f72652e737465616d706f77657265642e636f6d) |
| 13 | `matrixxx.wtf` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=matrixxx.wtf&port=443&secret=ee9250b2b65b8921d01a306376fc2dd2ca6d617472697878782e777466) |
| 14 | `tehran.bingi.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=tehran.bingi.co.uk&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 15 | `all.foriran.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=all.foriran.co.uk&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 16 | `poo.fanzon.co.uk` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=poo.fanzon.co.uk&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 17 | `5.222.9.46` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.9.46&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 18 | `yahoo.com.you-you.cv` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=yahoo.com.you-you.cv&port=443&secret=1603010200010001fc030386e24c3add) |
| 19 | `s7n.ir.ir.ir.meli-n12.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=s7n.ir.ir.ir.meli-n12.info&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 20 | `5.222.35.105` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.35.105&port=8880&secret=e7efc030e66ba2424ef4a5ab07f15e04) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
