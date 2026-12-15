# 📊 نتایج استخراج: (آخرین بروزرسانی: 21:01 24-09-1405)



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
| 1 | `tide.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=tide.valencaroast.com&port=8443&secret=ee16c9da495be8fdc1a3b862cca8acd887746964652e76616c656e6361726f6173742e636f6d) |
| 2 | `freeconnect.lol` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=freeconnect.lol&port=443&secret=eeec15a78c3842e866c302c8526175a68c7975672d6c696e6b2e7275) |
| 3 | `hs7s1as.ir.meli-n13.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=hs7s1as.ir.meli-n13.info&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 4 | `exiscos.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=exiscos.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 5 | `mossvalley.sorrelbay.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=mossvalley.sorrelbay.xyz&port=443&secret=ee48612802fdd28ac10a85c49d5ad6c8ac6f7a6f6e2e7275) |
| 6 | `87.248.144.81` | `2083` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.81&port=2083&secret=79e344818749bd7ac519130220c25d09) |
| 7 | `master.master.bookmarksman.ir` | `44300` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=master.master.bookmarksman.ir&port=44300&secret=88e462779949db7ec888130660c40c77) |
| 8 | `its.fastprx.co.uk` | `2086` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=its.fastprx.co.uk&port=2086&secret=d2289d65c760a8245e24ffc2e3a3ba27) |
| 9 | `stonedrift.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=stonedrift.brenktech.com&port=8443&secret=eea0ab0c4fecabe69d1f332d42db7ebcdf73746f6e6564726966742e6272656e6b746563682e636f6d) |
| 10 | `mmd2.mci.abrdns.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=mmd2.mci.abrdns.com&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 11 | `185.126.237.124` | `4455` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=185.126.237.124&port=4455&secret=dd104462821249bd7ac519130220c25d09) |
| 12 | `soheil.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=soheil.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 13 | `roskompozor.ddns.net` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=roskompozor.ddns.net&port=443&secret=ee9dd5b81d3ebd7ad777848c64f111e148726f736b6f6d706f7a6f722e64646e732e6e6574) |
| 14 | `3etare.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=3etare.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 15 | `nyakawai.shop` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=nyakawai.shop&port=443&secret=eeec15a78c3842e866c302c8526175a68c7975672d6c696e6b2e7275) |
| 16 | `85.133.200.240` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.240&port=443&secret=dd1603010200010001fc030386e24c3add) |
| 17 | `193.23.213.241` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=193.23.213.241&port=443&secret=ee2b12b38a52dd2f28634ffe2c615f7165617669746f2e7275) |
| 18 | `ir.closcloud.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ir.closcloud.co.uk&port=8443&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 19 | `server63.esantion.info` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=server63.esantion.info&port=2020&secret=00000000000000000000000000000000) |
| 20 | `1.checker-server.ir` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=1.checker-server.ir&port=8880&secret=104462821249bd7ac519130220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
