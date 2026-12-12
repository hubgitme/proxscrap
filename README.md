# 📊 نتایج استخراج: (آخرین بروزرسانی: 15:01 21-09-1405)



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
| 1 | `hi.asabaniat.co.uk` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=hi.asabaniat.co.uk&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 2 | `pearl.sorrelbay.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=pearl.sorrelbay.xyz&port=8443&secret=ee2b12b38a52dd2f28634ffe2c615f7165617669746f2e7275) |
| 3 | `naznazi.co.uk` | `4455` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=naznazi.co.uk&port=4455&secret=dd104462821249bd7ac519130220c25d09) |
| 4 | `malopo59.ashwren.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=malopo59.ashwren.xyz&port=443&secret=ee7f5e771494e85b136c03fd8ed176b77b62726f777365722e79616e6465782e7275) |
| 5 | `87.248.144.219` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.219&port=8880&secret=dd1603010200010001fc030386e24c3add) |
| 6 | `antenna-mzt.live` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=antenna-mzt.live&port=443&secret=eeb9164a6d41fac22b4c88cc4c47e93000616e74656e6e612d6d7a742e6c697665) |
| 7 | `168.119.142.41` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=168.119.142.41&port=443&secret=dd79e7010200010007f0030386e24c3add) |
| 8 | `85.133.196.35` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.35&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 9 | `165.245.171.178` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=165.245.171.178&port=443&secret=ee1c805a7c9bc646dba4cc4f5585e1e9307777772e636c6f7564666c6172652e636f6d) |
| 10 | `soh5.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=soh5.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 11 | `62.60.184.27` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.27&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 12 | `87.248.144.81` | `2083` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.81&port=2083&secret=79e344818749bd7ac519130220c25d09) |
| 13 | `109.206.182.45` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=109.206.182.45&port=443&secret=ee2c900b86eb17e4d96361ded4fb40bf5a73657276696365706970652e7275) |
| 14 | `172.239.233.230` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=172.239.233.230&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 15 | `support.infinityhalo.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=support.infinityhalo.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 16 | `85.133.200.238` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.238&port=443&secret=dd104462821249bd7ac519130220c25d09) |
| 17 | `62.60.184.120` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.120&port=2053&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 18 | `85.133.199.22` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.22&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 19 | `79.137.196.223` | `12443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=12443&secret=eebc63866dd7a052dbd741a691486a82127777772e636c6f7564666c6172652e636f6d) |
| 20 | `lemonsolar.ashwren.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=lemonsolar.ashwren.xyz&port=8443&secret=ee07777dab17a2b6ca34206f724ecf161b617669746f2e7275) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
