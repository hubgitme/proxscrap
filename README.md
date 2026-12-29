# 📊 نتایج استخراج: (آخرین بروزرسانی: 15:01 08-10-1405)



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
| 1 | `k7.prxtg.top` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=k7.prxtg.top&port=8443&secret=eeeda93dfc1ee9042481314271b1b3f53f6b372e70727874672e746f70) |
| 2 | `crystalsun.ashwren.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=crystalsun.ashwren.xyz&port=443&secret=eed5807cd8ecfdb9637c270be7d14be62c6f7a6f6e2e7275) |
| 3 | `45.94.31.200` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=45.94.31.200&port=443&secret=104462821249bd7ac519130220c25d09) |
| 4 | `62.60.184.145` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.145&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 5 | `62.60.184.221` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.221&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 6 | `62.60.184.157` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.157&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 7 | `support.infinityhalo.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=support.infinityhalo.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 8 | `62.60.184.60` | `2083` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.60&port=2083&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 9 | `62.60.184.107` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.107&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 10 | `apple.kelpmoor.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=apple.kelpmoor.xyz&port=443&secret=ee4de8688eb87423566f7282cf0fa9545262726f777365722e79616e6465782e7275) |
| 11 | `194.77.220.195` | `2060` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=194.77.220.195&port=2060&secret=eecd501de715ce4b91f382caa0336f339e7777772e636c6f7564666c6172652e636f6d) |
| 12 | `freeconnect.lol` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=freeconnect.lol&port=443&secret=eeec15a78c3842e866c302c8526175a68c7975672d6c696e6b2e7275) |
| 13 | `62.83.102.197` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.83.102.197&port=2053&secret=8e21d855ee0468e836c9938a2b4f4db4) |
| 14 | `62.60.184.97` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.97&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 15 | `trailbrook.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=trailbrook.valencaroast.com&port=8443&secret=ee930f828335e7d5b9230f423732a51482747261696c62726f6f6b2e76616c656e6361726f6173742e636f6d) |
| 16 | `pastry.lanternloaf.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=pastry.lanternloaf.com&port=8443&secret=ee906edd65b59fa18ee8618b51ffa7e7ae6865617468706174682e646f726e61766f6c742e636f6d) |
| 17 | `hafez.naaab.lol` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=hafez.naaab.lol&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 18 | `62.60.184.233` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.233&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 19 | `62.60.184.218` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.218&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 20 | `87.248.144.82` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.82&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
