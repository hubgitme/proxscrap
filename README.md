# 📊 نتایج استخراج: (آخرین بروزرسانی: 09:01 06-10-1405)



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
| 1 | `62.60.184.13` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.13&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 2 | `pastry.lanternloaf.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=pastry.lanternloaf.com&port=8443&secret=eebeffee0a0a710b522f3c2ed78712d4c36865617468706174682e646f726e61766f6c742e636f6d) |
| 3 | `62.60.184.101` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.101&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 4 | `jadid.zhigool.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=jadid.zhigool.co.uk&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 5 | `167.233.177.219` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=167.233.177.219&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 6 | `167.233.178.63` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=167.233.178.63&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 7 | `Ariobarzanes.ir.igakwvwa.info` | `7443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=Ariobarzanes.ir.igakwvwa.info&port=7443&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 8 | `145.225.77.90` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=145.225.77.90&port=443&secret=eece6599c258292367a808bd07e165e492636c6f7564666c6172652e636f6d) |
| 9 | `85.133.219.10` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.10&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 10 | `willow.sorrelbay.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=willow.sorrelbay.xyz&port=443&secret=ee98647a841202bfaad8464ac5e6e03a68617669746f2e7275) |
| 11 | `62.60.184.23` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.23&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 12 | `46.224.184.128` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=46.224.184.128&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 13 | `62.60.184.200` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.200&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 14 | `62.60.184.23` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.23&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 15 | `194.120.230.120` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=194.120.230.120&port=443&secret=dd79e7010200010007f0030386e24c3add) |
| 16 | `206.71.158.23` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=206.71.158.23&port=2096&secret=7e46c440b7ad67520f7ae184478e79cd) |
| 17 | `62.60.184.11` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.11&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 18 | `web.esantion.info` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=web.esantion.info&port=2020&secret=00000000000000000000000000000000) |
| 19 | `85.133.219.10` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.10&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 20 | `62.60.190.17` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.190.17&port=8880&secret=104462821249bd7ac519130220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
