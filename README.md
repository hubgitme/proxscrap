# 📊 نتایج استخراج: (آخرین بروزرسانی: 17:09 09-10-1405)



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
| 1 | `62.60.184.159` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.159&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 2 | `j7nf.ir.meli-n13.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=j7nf.ir.meli-n13.info&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 3 | `91.99.169.183` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.99.169.183&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 4 | `212.108.98.9` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=212.108.98.9&port=443&secret=dd1603010200010001fc030386e24c3add) |
| 5 | `85.133.199.138` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.138&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 6 | `87.248.144.94` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.94&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 7 | `62.60.184.230` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.230&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 8 | `85.133.219.116` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.116&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 9 | `server63.esantion.info` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=server63.esantion.info&port=2020&secret=00000000000000000000000000000000) |
| 10 | `www.esantion.info` | `7078` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=www.esantion.info&port=7078&secret=00000000000000000000000000000000) |
| 11 | `vasle.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=vasle.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 12 | `45.94.31.240` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=45.94.31.240&port=443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 13 | `95.135.125.221` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=95.135.125.221&port=443&secret=eeb29543a0af6c4cc981d06b05608e25627777772e636c6f7564666c6172652e636f6d) |
| 14 | `delestershop16.ir` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=delestershop16.ir&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 15 | `138.199.196.8` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=138.199.196.8&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 16 | `fgkj9.ir.meli-n13.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=fgkj9.ir.meli-n13.info&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 17 | `62.60.184.157` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.157&port=2053&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 18 | `for.you.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=for.you.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 19 | `ir.closcloud.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ir.closcloud.co.uk&port=8443&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 20 | `soheil.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=soheil.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
