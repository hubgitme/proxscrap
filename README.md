# 📊 نتایج استخراج: (آخرین بروزرسانی: 09:01 21-09-1405)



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
| 1 | `premium.speed-benz.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=premium.speed-benz.co.uk&port=8443&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 2 | `pearl.sorrelbay.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=pearl.sorrelbay.xyz&port=8443&secret=ee2b12b38a52dd2f28634ffe2c615f7165617669746f2e7275) |
| 3 | `87.248.144.40` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.40&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 4 | `dh1.masi.ir.he6fhd.ru` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=dh1.masi.ir.he6fhd.ru&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 5 | `85.133.200.234` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.234&port=443&secret=dd79e344818749bd7ac519130220c25d09) |
| 6 | `server3.esantion.info` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=server3.esantion.info&port=2020&secret=00000000000000000000000000000000) |
| 7 | `petal.heronglade.space` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=petal.heronglade.space&port=8443&secret=ee251f38427f89013b28f9114a754ee704786170692e6f7a6f6e2e7275) |
| 8 | `185.19.40.56` | `4455` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=185.19.40.56&port=4455&secret=dd104462821249bd7ac519130220c25d09) |
| 9 | `85.133.200.211` | `9443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.211&port=9443&secret=104462821249bd7ac519130220c25d09) |
| 10 | `168.119.142.41` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=168.119.142.41&port=443&secret=3XnnAQIAAQAH8AMDhuJMOt0) |
| 11 | `ratatata.matatata.ir` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ratatata.matatata.ir&port=8443&secret=1603010200010001fc030386e24c3add) |
| 12 | `192.109.10.208` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=192.109.10.208&port=443&secret=eecf23d1fcf928bfbfcd72dfcf8c770cc17570646174652e6d6963726f736f66742e636f6d) |
| 13 | `194.120.230.120` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=194.120.230.120&port=443&secret=dd79e7010200010007f0030386e24c3add) |
| 14 | `85.133.199.16` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.16&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 15 | `slatehazel.heronglade.space` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=slatehazel.heronglade.space&port=8443&secret=eeea1640a7b0b4eadad9281c30f4b42ca8786170692e6f7a6f6e2e7275) |
| 16 | `max.kimt.click` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=max.kimt.click&port=443&secret=ee1b153cf06dbd43c6085c359a6702eb936d61782e6b696d742e636c69636b) |
| 17 | `brook.heronglade.space` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=brook.heronglade.space&port=8443&secret=eeea1640a7b0b4eadad9281c30f4b42ca8706574726f766963682e7275) |
| 18 | `62.60.184.60` | `2083` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.60&port=2083&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 19 | `samecore.sincevidaokthen.co.uk` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=samecore.sincevidaokthen.co.uk&port=443&secret=ca2a359591ad2004613c455c1f4d8d90) |
| 20 | `ssd.medisyctl.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ssd.medisyctl.info&port=8443&secret=1603010200010001fc030386e24c3add) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
