# 📊 نتایج استخراج: (آخرین بروزرسانی: 09:15 15-09-1405)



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
| 1 | `87.248.144.249` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.249&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 2 | `ultraproxy.shop` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ultraproxy.shop&port=443&secret=eeec15a78c3842e866c302c8526175a68c7975672d6c696e6b2e7275) |
| 3 | `87.248.144.253` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.253&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 4 | `proxy.foriran.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=proxy.foriran.co.uk&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 5 | `87.248.149.214` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.149.214&port=8880&secret=3XnjRIGHSb16xRkTAiDCXQk) |
| 6 | `87.248.129.118` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.129.118&port=8880&secret=dd79e344818749bd7ac519130220c25d09) |
| 7 | `87.248.144.215` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.215&port=8880&secret=dd1603010200010001fc030386e24c3add) |
| 8 | `suodbo.co.uk` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=suodbo.co.uk&port=443&secret=eef0eeb0bd9adc4fd4a93994ee3b2a216b63646e2e79656b74616e65742e636f6d) |
| 9 | `proxy.irmnets.com` | `4366` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=proxy.irmnets.com&port=4366&secret=dd79e344818749bd7ac519130220c25d09) |
| 10 | `91.234.147.37` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.234.147.37&port=2020&secret=00000000000000000000000000000000) |
| 11 | `srv-kmgybb.sixlimp.shop` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=srv-kmgybb.sixlimp.shop&port=443&secret=ee75c62721fd8bb33bcf33f6e43d165c50646c2e676f6f676c652e636f6d) |
| 12 | `85.133.200.239` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.239&port=443&secret=dd1603010200010001fc030386e24c3add) |
| 13 | `177.85.63.251` | `19180` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=177.85.63.251&port=19180&secret=eee1b9fba9e79d51a6595612f27707bec5676f6f676c652e636f6d) |
| 14 | `87.248.149.217` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.149.217&port=8880&secret=dd1603010200010001fc030386e24c3add) |
| 15 | `rd.ionox.co.uk` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=rd.ionox.co.uk&port=8880&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 16 | `87.248.149.216` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.149.216&port=8880&secret=3RYDAQIAAQAB_AMDhuJMOt0) |
| 17 | `book.maheno.org.uk` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=book.maheno.org.uk&port=2053&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 18 | `87.248.144.156` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.156&port=8880&secret=dd104462821249bd7ac519130220c25d09) |
| 19 | `65.21.227.250` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=65.21.227.250&port=443&secret=3XnnAQIAAQAH8AMDhuJMOt0) |
| 20 | `moon.meyntbal.my` | `2243` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=moon.meyntbal.my&port=2243&secret=dd89e344818749bd7ac121330220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
