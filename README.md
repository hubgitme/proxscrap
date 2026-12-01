# 📊 نتایج استخراج: (آخرین بروزرسانی: 09:01 10-09-1405)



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
| 1 | `5.222.34.237` | `47381` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.34.237&port=47381&secret=e7efc030e66ba2424ef4a5ab07f15e04) |
| 2 | `aurora.velvetoak.work` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=aurora.velvetoak.work&port=443&secret=eee418f291b6279b0f441469b2d05e5a7e6c69746536342e73697465) |
| 3 | `soheil.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=soheil.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 4 | `rabotaetwork.lol` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=rabotaetwork.lol&port=443&secret=ee47de80df1bc0d9445e351affb498dc6a7261626f74616574776f726b2e6c6f6c) |
| 5 | `209.94.63.46` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=209.94.63.46&port=443&secret=ee37d89185cc2c0d277a5506e5f18325b1636c6f7564666c6172652e636f6d) |
| 6 | `5.222.31.55` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.31.55&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 7 | `79.137.196.223` | `8843` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=8843&secret=eeeecd971a62719a1ccaee3177da037511167777772e636c6f7564666c6172652e636f6d) |
| 8 | `zendebad.damavand.co.uk` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=zendebad.damavand.co.uk&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 9 | `web-ir.4allbest.shop` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=web-ir.4allbest.shop&port=443&secret=00000000000000000000000000000000) |
| 10 | `linen.ashwren.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=linen.ashwren.xyz&port=443&secret=ee6fcf868535df2309ee2f6ea5a6563ef96f7a6f6e2e7275) |
| 11 | `all.foriran.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=all.foriran.co.uk&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 12 | `209.94.60.170` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=209.94.60.170&port=443&secret=ee3db86f433b3aeb5c115185432b0ca1db636c6f7564666c6172652e636f6d) |
| 13 | `pebble.paperteapot.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=pebble.paperteapot.com&port=443&secret=eed09fb30e9ba945e3eb272875413c8c94706562626c652e7061706572746561706f742e636f6d) |
| 14 | `ru1.telehelp.top` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ru1.telehelp.top&port=443&secret=ee2b867f9c2ab429ed3b5abcaa1fd90f5864726976652e676f6f676c652e636f6d) |
| 15 | `79.137.196.223` | `2443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=2443&secret=eeeed28dc05b23b7ccba27a3d352abf1467c7777772e636c6f7564666c6172652e636f6d) |
| 16 | `95.156.227.199` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=95.156.227.199&port=443&secret=dd329e3a623b0e14113ec36f8ef08776f5) |
| 17 | `www.esantion.info` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=www.esantion.info&port=443&secret=00000000000000000000000000000000) |
| 18 | `shared2.ddproxy.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=shared2.ddproxy.xyz&port=443&secret=eedddddddddddddddddddddddddddddddd6d2e6265626f6f2e7275) |
| 19 | `meow.linux-orgcv.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=meow.linux-orgcv.co.uk&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 20 | `46.225.253.114` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=46.225.253.114&port=8443&secret=dd104462821249bd7ac519130220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
