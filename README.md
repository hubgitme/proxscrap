# 📊 نتایج استخراج: (آخرین بروزرسانی: 07:07 29-09-1405)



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
| 1 | `91.107.130.215` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.107.130.215&port=443&secret=eee3392db8a0fd2fe0b5ffac1bcfc15ca06662692d70616e656c2e636c6f636c6f75642e6376) |
| 2 | `79.137.196.223` | `3443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=3443&secret=eeee33159ebd0ee0dcafef811a9bc7c2ab8d7777772e636c6f7564666c6172652e636f6d) |
| 3 | `87.248.144.81` | `2083` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.81&port=2083&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 4 | `62.60.223.10` | `8080` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.223.10&port=8080&secret=104462821249bd7ac519130220c25d09) |
| 5 | `91.234.147.101` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.234.147.101&port=443&secret=00000000000000000000000000000000) |
| 6 | `188.40.68.147` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=188.40.68.147&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 7 | `proxtstar.live` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=proxtstar.live&port=443&secret=eeec15a78c3842e866c302c8526175a68c7975672d6c696e6b2e7275) |
| 8 | `2.27.27.142` | `7443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=2.27.27.142&port=7443&secret=ee3b44975bd676eb61cf63fa6a92b81df568692e626573747375726665722e7370616365) |
| 9 | `nocloudnew.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=nocloudnew.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 10 | `65.109.147.39` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=65.109.147.39&port=443&secret=dd79e7010200010007f0030386e24c3add) |
| 11 | `85.133.219.41` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.41&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 12 | `baroonedarya.ir` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=baroonedarya.ir&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 13 | `mohsen.mci.abrdns.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=mohsen.mci.abrdns.com&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 14 | `62.60.184.137` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.137&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 15 | `164.68.107.138` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=164.68.107.138&port=8443&secret=dde9ad509a2e191a42fdfbe0374593b0d8) |
| 16 | `j7nf.ir.meli-n13.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=j7nf.ir.meli-n13.info&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 17 | `reedviolet.heronglade.space` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=reedviolet.heronglade.space&port=443&secret=ee5f530c249f9033b788dfb76b2cdb19f67265656476696f6c65742e6865726f6e676c6164652e7370616365) |
| 18 | `62.60.184.116` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.116&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 19 | `85.133.196.60` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.60&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 20 | `152.175.65.20` | `20363` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=152.175.65.20&port=20363&secret=eed6724e6c5da8dfce3e3e99d99b635866617a7572652e6d6963726f736f66742e636f6d) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
