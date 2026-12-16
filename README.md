# 📊 نتایج استخراج: (آخرین بروزرسانی: 11:52 25-09-1405)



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
| 1 | `matrixxx.wtf` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=matrixxx.wtf&port=443&secret=ee9250b2b65b8921d01a306376fc2dd2ca6d617472697878782e777466) |
| 2 | `85.133.196.35` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.35&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 3 | `45.94.31.240` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=45.94.31.240&port=443&secret=104462821249bd7ac519130220c25d09) |
| 4 | `bimeh.my-moon.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=bimeh.my-moon.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 5 | `1.mci.abrdns.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=1.mci.abrdns.com&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 6 | `api.esantion.info` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=api.esantion.info&port=443&secret=00000000000000000000000000000000) |
| 7 | `jackal.keremlino.lifestyle` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=jackal.keremlino.lifestyle&port=443&secret=00000000000000000000000000000000) |
| 8 | `85.133.200.50` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.50&port=8880&secret=dd1603010200010001fc030386e24c3add) |
| 9 | `85.133.200.210` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.210&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 10 | `79.137.196.223` | `19443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=19443&secret=ee34faea79631cc8b7b884a3d513857e7b7777772e636c6f7564666c6172652e636f6d) |
| 11 | `155.103.68.174` | `8444` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=155.103.68.174&port=8444&secret=eed7233ecb083a42bc47b46297664a9644646c2e676f6f676c652e636f6d) |
| 12 | `ivoryharbor.ashwren.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ivoryharbor.ashwren.xyz&port=443&secret=ee1b23e2b8b77686e9178974a63cef7b78706574726f766963682e7275) |
| 13 | `62.60.184.230` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.230&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 14 | `ai.ravan.my.uy` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ai.ravan.my.uy&port=443&secret=eea81b58c0cf3ac30846d596262f9fffdd7777772e636c6f7564666c6172652e636f6d7894cc05caeb209e977534a19746c71c) |
| 15 | `pine.velvetwindow.cc` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=pine.velvetwindow.cc&port=8443&secret=ee0877c2baccb77b19fb8dac58c285320f70696e652e76656c76657477696e646f772e6363) |
| 16 | `79.137.196.223` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=8443&secret=eeeeacd334a255675ccc880cb6b8c9caf07777772e636c6f7564666c6172652e636f6d) |
| 17 | `ultraproxy.shop` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ultraproxy.shop&port=443&secret=eeec15a78c3842e866c302c8526175a68c7975672d6c696e6b2e7275) |
| 18 | `87.248.144.157` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.157&port=8880&secret=dd1603010200010001fc030386e24c3add) |
| 19 | `cover.hono.mrdatac.ir` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=cover.hono.mrdatac.ir&port=443&secret=1690010222018701fc030386e36c4bdd) |
| 20 | `91.98.133.81` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.98.133.81&port=8443&secret=dd104462821249bd7ac519130220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
