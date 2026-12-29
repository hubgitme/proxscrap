# 📊 نتایج استخراج: (آخرین بروزرسانی: 09:01 08-10-1405)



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
| 1 | `online.prxtg.top` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=online.prxtg.top&port=443&secret=eeb0e34b2c1bef72ac06b44351571b978e6f6e6c696e652e70727874672e746f70) |
| 2 | `62.60.223.30` | `8080` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.223.30&port=8080&secret=104462821249bd7ac519130220c25d09) |
| 3 | `aurora.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=aurora.brenktech.com&port=8443&secret=eeef8977bfcab84465b324fadc0fd99bd86175726f72612e6272656e6b746563682e636f6d) |
| 4 | `quincebarn.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=quincebarn.com&port=8443&secret=ee2f3bfee1270930aaed547a3c863db2d572697665722e6b657374726f627974652e636f6d) |
| 5 | `kakobrand.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=kakobrand.co.uk&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 6 | `62.60.184.195` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.195&port=2053&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 7 | `sefid.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=sefid.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 8 | `clover.silkgalaxy.click` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=clover.silkgalaxy.click&port=443&secret=ee3c8522eb08f052da4a79f17354743409636c6f7665722e73696c6b67616c6178792e636c69636b) |
| 9 | `62.60.223.80` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.223.80&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 10 | `for-iran.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=for-iran.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 11 | `62.60.184.221` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.221&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 12 | `79.137.196.223` | `5443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=5443&secret=eeee1b84950935ebf99951bc30e394445c9b7777772e636c6f7564666c6172652e636f6d) |
| 13 | `recipes.orchardloaf.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=recipes.orchardloaf.com&port=8443&secret=ee704fac4efe26f7011c97bcd5bd80a9246d69737472696467652e76616c656e6361726f6173742e636f6d) |
| 14 | `62.60.184.203` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.203&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 15 | `tvoi.click` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=tvoi.click&port=443&secret=eea83df4f3734cf67efb5ede2d0810360274766f692e636c69636b) |
| 16 | `62.60.184.152` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.152&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 17 | `79.137.196.223` | `17443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=17443&secret=ee619628651747706ea93bfbd344ba3fc17777772e636c6f7564666c6172652e636f6d) |
| 18 | `pine.tarvenlogic.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=pine.tarvenlogic.com&port=8443&secret=eedde249c7c14c3cd7e481823a3454c0e170696e652e74617276656e6c6f6769632e636f6d) |
| 19 | `194.29.79.117` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=194.29.79.117&port=8443&secret=0d475bae8c2c11becf3ef4f0ed5b2c9b) |
| 20 | `62.60.184.13` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.13&port=8880&secret=104462821249bd7ac519130220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
