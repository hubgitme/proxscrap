# 📊 نتایج استخراج: (آخرین بروزرسانی: 04:40 11-09-1405)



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
| 1 | `hope.fastprx.co.uk` | `2082` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=hope.fastprx.co.uk&port=2082&secret=76a2652b198f51c549fc328176180bb6) |
| 2 | `ir.hamoras.hamoras.co.uk` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ir.hamoras.hamoras.co.uk&port=443&secret=88e462779949db7ec888130660c40c77) |
| 3 | `85.133.194.5` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.194.5&port=2020&secret=00000000000000000000000000000000) |
| 4 | `batlle.mipysq.ir` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=batlle.mipysq.ir&port=8443&secret=1603010200010001fc030386e24c3add) |
| 5 | `65.109.208.250` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=65.109.208.250&port=443&secret=ddf0eeb0bd9adc4fd4a93994ee3b2a216b) |
| 6 | `shahi.shambelile.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=shahi.shambelile.co.uk&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 7 | `craft.malavanann.co.uk` | `2083` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=craft.malavanann.co.uk&port=2083&secret=79e344818749bd7ac519130220c25d09) |
| 8 | `87.248.144.167` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.167&port=8880&secret=3RYDAQIAAQAB_AMDhuJMOt0) |
| 9 | `freeconnect.lol` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=freeconnect.lol&port=443&secret=eeec15a78c3842e866c302c8526175a68c7975672d6c696e6b2e7275) |
| 10 | `209.248.31.137` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=209.248.31.137&port=443&secret=ee5ac097f77370a95bd035130f2c7d6ac07777772e6d6963726f736f66742e636f6d) |
| 11 | `209.248.31.18` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=209.248.31.18&port=443&secret=ee1744201f12b3398698ac6345e065d21f7777772e6d6963726f736f66742e636f6d) |
| 12 | `87.248.144.252` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.252&port=2053&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 13 | `5.222.9.46` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.9.46&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 14 | `5.222.20.225` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.20.225&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 15 | `paydar.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=paydar.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 16 | `as.mkim.click` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=as.mkim.click&port=443&secret=ee2dfa3526fc70b7abd7a09eade6ccea1f61732e6d6b696d2e636c69636b) |
| 17 | `sontri.bid` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=sontri.bid&port=8443&secret=104462821249bd7ac519130220c8dd09) |
| 18 | `connect.lero.one` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=connect.lero.one&port=443&secret=ee2f25099ee2913cd5796afa4482c0bca46d2e6265626f6f2e7275) |
| 19 | `azadi.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=azadi.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 20 | `209.250.237.30` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=209.250.237.30&port=443&secret=dd758313e8b619f97d518657d4792130b1) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
