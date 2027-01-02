# 📊 نتایج استخراج: (آخرین بروزرسانی: 15:02 12-10-1405)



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
| 1 | `eyiran33.suser.ir` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=eyiran33.suser.ir&port=2020&secret=00000000000000000000000000000000) |
| 2 | `nocloudnew.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=nocloudnew.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 3 | `87.248.144.90` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.90&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 4 | `62.60.184.139` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.139&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 5 | `www.esantion.info` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=www.esantion.info&port=2020&secret=00000000000000000000000000000000) |
| 6 | `barsik.subaru-volga.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=barsik.subaru-volga.com&port=443&secret=ee04daa35f7150d1d16c43f270c26831086a61726b6f2e6d79726b612e6469676974616c) |
| 7 | `85.133.200.81` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.81&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 8 | `new2.lambforkebeb.co.uk` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=new2.lambforkebeb.co.uk&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 9 | `mio.mozitop.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=mio.mozitop.co.uk&port=8443&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 10 | `731.masi.ir.he6fhd.ru` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=731.masi.ir.he6fhd.ru&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 11 | `213.207.241.11` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=213.207.241.11&port=8443&secret=1603010200010001fc030386e24c3add) |
| 12 | `66.33.22.223` | `51746` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=66.33.22.223&port=51746&secret=dd100f31c5f66e6283ecec851659e7cc19) |
| 13 | `cdncoast.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=cdncoast.com&port=443&secret=eea0802366dd565a104bdfb2f9e390c2d4686f66662e7275) |
| 14 | `85.133.219.138` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.138&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 15 | `85.133.224.11` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.224.11&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 16 | `179.253.93.118` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=179.253.93.118&port=8443&secret=eee3c6c602fd02398dae83e20af80c7bc166616c636f6e2e6272656e6b746563682e636f6d) |
| 17 | `essien.iaubpanel.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=essien.iaubpanel.info&port=8443&secret=1603010200010001fc030386e24c3add) |
| 18 | `orders.cedarbakes.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=orders.cedarbakes.com&port=8443&secret=ee0cadff10d214940c11d8c2047aa1ff456f616b2e74617276656e6c6f6769632e636f6d) |
| 19 | `tamarwood.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=tamarwood.com&port=8443&secret=eecaca4ccb0d6f41c58aef1775be47badc616c646572706174682e6272656e6b746563682e636f6d) |
| 20 | `194.26.211.70` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=194.26.211.70&port=8443&secret=00000000000000000000000000000000) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
