# 📊 نتایج استخراج: (آخرین بروزرسانی: 03:01 14-09-1405)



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
| 1 | `176.117.107.91` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=176.117.107.91&port=443&secret=dd27729feca8dbcd8008c3fa4f12d92793) |
| 2 | `37.27.244.185` | `7443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=37.27.244.185&port=7443&secret=79e344818749bd7ac519130220c25d09) |
| 3 | `79.137.196.223` | `21443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=21443&secret=ee70d02df07ecb5669b6eb010aba55eab07777772e636c6f7564666c6172652e636f6d) |
| 4 | `168.119.142.41` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=168.119.142.41&port=443&secret=dd79e7010200010007f0030386e24c3add) |
| 5 | `87.248.144.212` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.212&port=8880&secret=dd79e344818749bd7ac519130220c25d09) |
| 6 | `91.98.97.225` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.98.97.225&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 7 | `85.133.219.15` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.15&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 8 | `83.243.86.244` | `7443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=83.243.86.244&port=7443&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 9 | `135.181.74.183` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=135.181.74.183&port=443&secret=dd79e7010200010007f0030386e24c3add) |
| 10 | `yastatic.co.uk` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=yastatic.co.uk&port=443&secret=ee4d529b445ca1cfa716b340ef99877570727a796d68702e79617374617469632e6e6574) |
| 11 | `83.243.86.243` | `7443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=83.243.86.243&port=7443&secret=79e344818749bd7ac519130220c25d09) |
| 12 | `87.248.144.167` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.167&port=8880&secret=3RYDAQIAAQAB_AMDhuJMOt0) |
| 13 | `87.248.144.40` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.40&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 14 | `38.17.115.245` | `31337` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=38.17.115.245&port=31337&secret=5dea1289c61729a9edad8687f1901f64) |
| 15 | `87.248.144.151` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.151&port=8880&secret=3RYDAQIAAQAB_AMDhuJMOt0) |
| 16 | `95.179.255.101` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=95.179.255.101&port=443&secret=ee7a6047adf345e77b0fcb75c92485211a7777772e6d6f7a696c6c612e6f7267) |
| 17 | `5.222.28.41` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.28.41&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 18 | `5.222.1.17` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.1.17&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 19 | `https-dns.dnstls.info` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=https-dns.dnstls.info&port=443&secret=79e344818749bd7ac519130220c25d09) |
| 20 | `jadaid.pspro9.co.uk` | `4455` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=jadaid.pspro9.co.uk&port=4455&secret=dd104462821249bd7ac519130220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
