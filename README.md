# 📊 نتایج استخراج: (آخرین بروزرسانی: 09:01 12-09-1405)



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
| 1 | `87.248.144.40` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.40&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 2 | `vasle.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=vasle.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 3 | `dev.vetka.rest` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=dev.vetka.rest&port=443&secret=eecdd6a7c79fc13f435c20a0874f0658da6465762e7665746b612e72657374) |
| 4 | `termsnal.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=termsnal.co.uk&port=8443&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 5 | `87.248.144.70` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.70&port=2053&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 6 | `188.137.238.157` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=188.137.238.157&port=443&secret=ee03875d59a8811ad19f914ecb9a8919) |
| 7 | `209.94.60.170` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=209.94.60.170&port=443&secret=ee3db86f433b3aeb5c115185432b0ca1db636c6f7564666c6172652e636f6d) |
| 8 | `old.graduat.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=old.graduat.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 9 | `85.133.219.13` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.13&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 10 | `s-25207.nl10.h1clayd.click` | `25210` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=s-25207.nl10.h1clayd.click&port=25210&secret=ee5bee37f3aeeb73d5797c7a879dbcadec7777772e6e76696469612e636f6d) |
| 11 | `polyproxy.d-n-s.name` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=polyproxy.d-n-s.name&port=443&secret=eec3ba07d844ff3a384f0976dcf8ce06d0706f6c7970726f78792e642d6e2d732e6e616d65) |
| 12 | `cdnreef.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=cdnreef.com&port=443&secret=ee96241d36a66d29c9e5d94ab66867c209686f66662e7275) |
| 13 | `termsnal.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=termsnal.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 14 | `5.222.58.30` | `7443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.58.30&port=7443&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 15 | `5.222.28.90` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.28.90&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 16 | `srv-oowshw.smbiran.shop` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=srv-oowshw.smbiran.shop&port=443&secret=ee34f951f4eb7c490e26873500839bc4a1646c2e676f6f676c652e636f6d) |
| 17 | `po.lock1.app` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=po.lock1.app&port=443&secret=ee1c770940ea7b3d67be7ecd6e24b8ca54706574726f766963682e7275) |
| 18 | `135.181.74.189` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=135.181.74.189&port=443&secret=3XnnAQIAAQAH8AMDhuJMOt0) |
| 19 | `87.248.144.249` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.249&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 20 | `87.248.144.60` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.60&port=2053&secret=eeNEgYdJvXrFGRMCIMJdCQ) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
