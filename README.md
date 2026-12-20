# 📊 نتایج استخراج: (آخرین بروزرسانی: 15:01 29-09-1405)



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
| 1 | `autumn.dornavolt.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=autumn.dornavolt.com&port=8443&secret=eeacef3237ee0e341cde2b41542daced31617574756d6e2e646f726e61766f6c742e636f6d) |
| 2 | `exudative.uncurl.unprocessed.gmateleserye.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=exudative.uncurl.unprocessed.gmateleserye.com&port=443&secret=eebae98330d9c23d2684a34d3a9848ebe7647a656e2e7275) |
| 3 | `87.248.149.203` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.149.203&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 4 | `server3.esantion.info` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=server3.esantion.info&port=2020&secret=00000000000000000000000000000000) |
| 5 | `okala.mrdatac.ir` | `44300` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=okala.mrdatac.ir&port=44300&secret=88e462779949db7ec888130660c40c77) |
| 6 | `85.133.200.154` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.154&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 7 | `web.esantion.info` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=web.esantion.info&port=2020&secret=00000000000000000000000000000000) |
| 8 | `85.133.196.60` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.60&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 9 | `apple.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=apple.brenktech.com&port=8443&secret=ee801b67c6a7ac77c031e32ba25b8381006170706c652e6272656e6b746563682e636f6d) |
| 10 | `62.60.184.22` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.22&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 11 | `85.133.219.35` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.35&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 12 | `65.21.227.204` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=65.21.227.204&port=443&secret=3XnnAQIAAQAH8AMDhuJMOt0) |
| 13 | `storm.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=storm.brenktech.com&port=8443&secret=ee01cb705ac16af09f9f3589641fa0560473746f726d2e6272656e6b746563682e636f6d) |
| 14 | `jadaid.pspro9.co.uk` | `4455` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=jadaid.pspro9.co.uk&port=4455&secret=dd104462821249bd7ac519130220c25d09) |
| 15 | `193.23.212.163` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=193.23.212.163&port=443&secret=eeea71e9682cc0567c88e93adf88a2ff686772616e6974652e64726966747175696c6c2e636c69636b) |
| 16 | `mohsen.mci.abrdns.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=mohsen.mci.abrdns.com&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 17 | `212.108.98.124` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=212.108.98.124&port=2020&secret=00000000000000000000000000000000) |
| 18 | `88.198.11.59` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=88.198.11.59&port=443&secret=6df09696ed9579bc8a3bb0699d28dc06) |
| 19 | `bb42.ir.meli-n13.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=bb42.ir.meli-n13.info&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 20 | `185.99.135.31` | `4430` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=185.99.135.31&port=4430&secret=ee6f5287d83bff30ca701993886bb4acd67777772e636c6f7564666c6172652e636f6d) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
