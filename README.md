# 📊 نتایج استخراج: (آخرین بروزرسانی: 04:33 04-10-1405)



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
| 1 | `nigan.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=nigan.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 2 | `62.60.184.70` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.70&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 3 | `5.222.144.127` | `56487` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.144.127&port=56487&secret=2db729f057f7c95491929d1a29b9134b) |
| 4 | `behtarin.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=behtarin.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 5 | `silnet.varfootball.co.uk` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=silnet.varfootball.co.uk&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 6 | `85.133.219.37` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.37&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 7 | `85.133.219.38` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.38&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 8 | `194.60.228.94` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=194.60.228.94&port=8880&secret=79e344818749bd7ac519130220c25d09) |
| 9 | `proxy.foriran.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=proxy.foriran.co.uk&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 10 | `62.60.184.167` | `2083` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.167&port=2083&secret=79e344818749bd7ac519130220c25d09) |
| 11 | `62.60.184.27` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.27&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 12 | `62.60.184.210` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.210&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 13 | `178.105.210.70` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=178.105.210.70&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 14 | `85.133.199.95` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.95&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 15 | `62.60.184.230` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.230&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 16 | `web.esantion.info` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=web.esantion.info&port=443&secret=00000000000000000000000000000000) |
| 17 | `62.60.223.65` | `8080` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.223.65&port=8080&secret=104462821249bd7ac519130220c25d09) |
| 18 | `62.60.184.116` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.116&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 19 | `65.109.147.39` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=65.109.147.39&port=443&secret=3XnnAQIAAQAH8AMDhuJMOt0) |
| 20 | `1.petros-m.ir` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=1.petros-m.ir&port=8443&secret=104462821249bd7ac519130220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
