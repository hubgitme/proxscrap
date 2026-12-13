# 📊 نتایج استخراج: (آخرین بروزرسانی: 03:01 23-09-1405)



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
| 1 | `fable.ashwren.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=fable.ashwren.xyz&port=8443&secret=ee639c86e8980a547e7797252e8649fb55786170692e6f7a6f6e2e7275) |
| 2 | `paydar.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=paydar.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 3 | `87.248.144.212` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.212&port=8880&secret=dd79e344818749bd7ac519130220c25d09) |
| 4 | `www.esantion.info` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=www.esantion.info&port=2020&secret=00000000000000000000000000000000) |
| 5 | `87.248.144.191` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.191&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 6 | `2.31.216.173` | `2525` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=2.31.216.173&port=2525&secret=ee2e93e3cff9cc36c0d735b6a42495020a7777772e636c6f7564666c6172652e636f6d) |
| 7 | `72.14.155.147` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=72.14.155.147&port=443&secret=d728c6fa0cbe346de6e350fe3979c2bd) |
| 8 | `65.21.227.250` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=65.21.227.250&port=443&secret=3XnnAQIAAQAH8AMDhuJMOt0) |
| 9 | `87.248.149.216` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.149.216&port=8880&secret=dd1603010200010001fc030386e24c3add) |
| 10 | `65.109.147.39` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=65.109.147.39&port=443&secret=dd79e7010200010007f0030386e24c3add) |
| 11 | `dpi.esantion.info` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=dpi.esantion.info&port=443&secret=00000000000000000000000000000000) |
| 12 | `spring.heronglade.space` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=spring.heronglade.space&port=443&secret=ee6fadbef58a18996e50991bf44461d55f786170692e6f7a6f6e2e7275) |
| 13 | `sanjesh.ir.rotinwest.com` | `8770` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=sanjesh.ir.rotinwest.com&port=8770&secret=10400103324995b07c030386e886e7f1) |
| 14 | `soh5.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=soh5.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 15 | `62.60.184.13` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.13&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 16 | `87.248.144.188` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.188&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 17 | `83.243.86.243` | `7443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=83.243.86.243&port=7443&secret=79e344818749bd7ac519130220c25d09) |
| 18 | `for.you.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=for.you.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 19 | `puot.mozitop.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=puot.mozitop.co.uk&port=8443&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 20 | `83.243.86.244` | `7443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=83.243.86.244&port=7443&secret=79e344818749bd7ac519130220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
