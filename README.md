# 📊 نتایج استخراج: (آخرین بروزرسانی: 21:02 25-09-1405)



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
| 1 | `79.137.196.223` | `19443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=19443&secret=ee34faea79631cc8b7b884a3d513857e7b7777772e636c6f7564666c6172652e636f6d) |
| 2 | `google.com.net.rotinwest.com` | `44300` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=google.com.net.rotinwest.com&port=44300&secret=10400103324995b07c030386e886e7f1) |
| 3 | `rako.master.bookmarksman.ir` | `44300` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=rako.master.bookmarksman.ir&port=44300&secret=88e462779949db7ec888130660c40c77) |
| 4 | `193.23.213.241` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=193.23.213.241&port=443&secret=ee2b12b38a52dd2f28634ffe2c615f7165617669746f2e7275) |
| 5 | `62.60.184.220` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.220&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 6 | `155.103.68.117` | `2086` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=155.103.68.117&port=2086&secret=eeb2fda2568ea0d8bc809d33752171c97c646c2e676f6f676c652e636f6d) |
| 7 | `85.133.200.231` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.231&port=443&secret=dd79e344818749bd7ac519130220c25d09) |
| 8 | `blackmail.phonetic.straight-off.teleseryeme.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=blackmail.phonetic.straight-off.teleseryeme.com&port=443&secret=ee25d6983997d17414270bfe7e7714f4f8647a656e2e7275) |
| 9 | `194.120.230.37` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=194.120.230.37&port=443&secret=3XnnAQIAAQAH8AMDhuJMOt0) |
| 10 | `tehran.bingi.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=tehran.bingi.co.uk&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 11 | `freeconnect.lol` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=freeconnect.lol&port=443&secret=eeec15a78c3842e866c302c8526175a68c7975672d6c696e6b2e7275) |
| 12 | `stellaris.parsiengineer.ir` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=stellaris.parsiengineer.ir&port=443&secret=eea4798813a6733137182a93894fe8a1e87777772e636c6f7564666c6172652e636f6d) |
| 13 | `isp.mrdatac.ir` | `6600` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=isp.mrdatac.ir&port=6600&secret=d77db43ee3721f0fcb40a4ff63b5cd27) |
| 14 | `107.161.86.86` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=107.161.86.86&port=443&secret=ee00000000000000000000000000000000636c6f7564666c6172652e636f6d) |
| 15 | `server2.esantion.info` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=server2.esantion.info&port=2020&secret=00000000000000000000000000000000) |
| 16 | `87.248.149.48` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.149.48&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 17 | `reedviolet.heronglade.space` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=reedviolet.heronglade.space&port=443&secret=ee5f530c249f9033b788dfb76b2cdb19f67265656476696f6c65742e6865726f6e676c6164652e7370616365) |
| 18 | `roskompozor.ddns.net` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=roskompozor.ddns.net&port=443&secret=ee9dd5b81d3ebd7ad777848c64f111e148726f736b6f6d706f7a6f722e64646e732e6e6574) |
| 19 | `47.243.120.125` | `50444` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=47.243.120.125&port=50444&secret=ee6d2532f6c15b18bc2c25216c4fde04a3617a7572652e6d6963726f736f66742e636f6d) |
| 20 | `unlimited.maxvpn.me` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=unlimited.maxvpn.me&port=443&secret=eee613e5ad5a715b314a795b63ef63c0467777772e6d6963726f736f66742e636f6d) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
