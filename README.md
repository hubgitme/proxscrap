# 📊 نتایج استخراج: (آخرین بروزرسانی: 08:19 12-10-1405)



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
| 1 | `85.133.200.73` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.73&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 2 | `62.60.184.100` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.100&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 3 | `87.248.144.91` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.91&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 4 | `67.159.52.118` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=67.159.52.118&port=443&secret=eea4fe5aa1555a2a037da9a96bb22f1e847777772e676f6f676c652e636f6d) |
| 5 | `85.133.200.170` | `2083` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.170&port=2083&secret=79e344818749bd7ac519130220c25d09) |
| 6 | `85.133.219.139` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.139&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 7 | `range-sal.browncolor.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=range-sal.browncolor.info&port=8443&secret=1603010200010001fc030386e24c3add) |
| 8 | `new2.lambforkebeb.co.uk` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=new2.lambforkebeb.co.uk&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 9 | `152.44.44.133` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=152.44.44.133&port=443&secret=ee74f6feeccaba4ced3c2057328addd5b6636c6f7564666c6172652e636f6d) |
| 10 | `tamarwood.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=tamarwood.com&port=8443&secret=eecaca4ccb0d6f41c58aef1775be47badc616c646572706174682e6272656e6b746563682e636f6d) |
| 11 | `62.60.184.143` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.143&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 12 | `www.hamrahe-man.ir-gq.sts.com.azeqagk-mjfaa.info` | `88` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=www.hamrahe-man.ir-gq.sts.com.azeqagk-mjfaa.info&port=88&secret=ee0000f00f0f775555fffffff5006e2e69626973636f7474692e79656b74616e65742e636f6d) |
| 13 | `33o.ir.meli-n13.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=33o.ir.meli-n13.info&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 14 | `62.60.184.116` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.116&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 15 | `catalog.tamarwood.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=catalog.tamarwood.com&port=8443&secret=ee57a44892b9e8b3f0b1d9b39fadc78ea9616c646572706174682e6272656e6b746563682e636f6d) |
| 16 | `194.26.211.70` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=194.26.211.70&port=8443&secret=00000000000000000000000000000000) |
| 17 | `pinemeadow.paperteapot.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=pinemeadow.paperteapot.com&port=443&secret=ee8e1c710afb4e07e6d6baed0c8c2881a170696e656d6561646f772e7061706572746561706f742e636f6d) |
| 18 | `beacon.heronglade.space` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=beacon.heronglade.space&port=443&secret=eeb682303bbbaf9f694c76300ce2b0f0b9786170692e6f7a6f6e2e7275) |
| 19 | `birchbrook.dornavolt.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=birchbrook.dornavolt.com&port=443&secret=eea4e91b0e8b6fd4dda0196cfbd4224f7d626972636862726f6f6b2e646f726e61766f6c742e636f6d) |
| 20 | `85.133.200.194` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.194&port=8880&secret=104462821249bd7ac519130220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
