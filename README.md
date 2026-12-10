# 📊 نتایج استخراج: (آخرین بروزرسانی: 09:01 19-09-1405)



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
| 1 | `87.248.144.218` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.218&port=8880&secret=3RYDAQIAAQAB_AMDhuJMOt0) |
| 2 | `srv-bvyoik.smbiran.shop` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=srv-bvyoik.smbiran.shop&port=443&secret=ee9d9ef18e7913503689cfddc444782ebe646c2e676f6f676c652e636f6d) |
| 3 | `5.222.51.84` | `7443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.51.84&port=7443&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 4 | `54.37.17.251` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=54.37.17.251&port=443&secret=ee11985e50ce5ca6ab48a4805eb490f1) |
| 5 | `server83.esantion.info` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=server83.esantion.info&port=2020&secret=00000000000000000000000000000000) |
| 6 | `87.248.149.216` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.149.216&port=8880&secret=dd1603010200010001fc030386e24c3add) |
| 7 | `87.248.144.253` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.253&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 8 | `tg.danvork.su` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=tg.danvork.su&port=443&secret=ee91c2a0aabb2de7154e28b743607b92b074672e64616e766f726b2e7375) |
| 9 | `turbo.telehelp.top` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=turbo.telehelp.top&port=443&secret=eec78d031111aa7b447ebde0120598a00664726976652e676f6f676c652e636f6d) |
| 10 | `85.133.200.210` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.210&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 11 | `5.222.38.9` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.38.9&port=8443&secret=1603010200010001fc030386e24c3add) |
| 12 | `87.248.144.191` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.191&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 13 | `87.248.144.152` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.152&port=8880&secret=dd1603010200010001fc030386e24c3add) |
| 14 | `ir.closcloud.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ir.closcloud.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 15 | `194-63.aghaee.54-65-43-p.ir` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=194-63.aghaee.54-65-43-p.ir&port=2020&secret=00000000000000000000000000000000) |
| 16 | `violet.kelpmoor.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=violet.kelpmoor.xyz&port=443&secret=ee7f5e771494e85b136c03fd8ed176b77b6f7a6f6e2e7275) |
| 17 | `87.248.144.215` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.215&port=8880&secret=dd1603010200010001fc030386e24c3add) |
| 18 | `1719ph1a.ir.ir.ir.meli-n12.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=1719ph1a.ir.ir.ir.meli-n12.info&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 19 | `89.108.71.59` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=89.108.71.59&port=443&secret=ee00d85706e58f9b5ead3b6c8a08d984df636c6f75642e6d61696c2e7275) |
| 20 | `j7nf.ir.meli-n13.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=j7nf.ir.meli-n13.info&port=8443&secret=104462821249bd7ac519130220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
