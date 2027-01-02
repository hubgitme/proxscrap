# 📊 نتایج استخراج: (آخرین بروزرسانی: 16:29 12-10-1405)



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
| 1 | `85.133.219.93` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.93&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 2 | `85.133.200.192` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.192&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 3 | `85.133.200.228` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.228&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 4 | `87.248.144.191` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.191&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 5 | `google.com.you-you.cv` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=google.com.you-you.cv&port=443&secret=1603010200010001fc030386e24c3add) |
| 6 | `62.60.184.190` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.190&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 7 | `www.esantion.info` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=www.esantion.info&port=2020&secret=00000000000000000000000000000000) |
| 8 | `onyx.heronglade.space` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=onyx.heronglade.space&port=8443&secret=ee4b3ecc7b48923619850027d5ea669824706574726f766963682e7275) |
| 9 | `152.44.44.133` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=152.44.44.133&port=443&secret=ee74f6feeccaba4ced3c2057328addd5b6636c6f7564666c6172652e636f6d) |
| 10 | `85.133.196.18` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.18&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 11 | `62.60.184.172` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.172&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 12 | `manager.iaubpanel.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=manager.iaubpanel.info&port=8443&secret=1603010200010001fc030386e24c3add) |
| 13 | `62.60.184.200` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.200&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 14 | `coveridge.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=coveridge.brenktech.com&port=8443&secret=ee698308788122cbabc4d9068e526f33cb636f766572696467652e6272656e6b746563682e636f6d) |
| 15 | `nakoshimon-jomong.lolauth.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=nakoshimon-jomong.lolauth.info&port=8443&secret=1603010200010001fc030386e24c3add) |
| 16 | `hel-hi.co.uk` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=hel-hi.co.uk&port=443&secret=eef0eeb0bd9adc4fd4a93994ee3b2a216b63646e2e79656b74616e65742e636f6d) |
| 17 | `62.60.184.116` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.116&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 18 | `31.15.17.200` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=31.15.17.200&port=443&secret=eeb0a5f3e383cd2ceec0f0241fa9b7b1387777772e636c6f7564666c6172652e636f6d) |
| 19 | `95.111.211.204` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=95.111.211.204&port=443&secret=ee31ab815a5bbb0544546ea62fd367b636636c6f7564666c6172652e636f6d) |
| 20 | `85.133.196.30` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.30&port=8443&secret=104462821249bd7ac519130220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
