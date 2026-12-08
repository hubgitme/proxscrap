# 📊 نتایج استخراج: (آخرین بروزرسانی: 03:01 18-09-1405)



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
| 1 | `111.235.151.82` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=111.235.151.82&port=8880&secret=4b0f74a8f3906eb06221025b8885b569) |
| 2 | `3etare.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=3etare.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 3 | `for.iranian.ir.zigoraaat.info` | `7443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=for.iranian.ir.zigoraaat.info&port=7443&secret=79e344818749bd7ac519130220c25d09) |
| 4 | `85.133.199.22` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.22&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 5 | `82.27.116.170` | `7777` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=82.27.116.170&port=7777&secret=ee1eff1da6834c450e56b13426617f16d67777772e6d6963726f736f66742e636f6d) |
| 6 | `209.50.61.94` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=209.50.61.94&port=443&secret=ee37d89185cc2c0d277a5506e5f18325b1636c6f7564666c6172652e636f6d) |
| 7 | `tech.gooodrat.co.uk` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=tech.gooodrat.co.uk&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 8 | `malopo59.ashwren.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=malopo59.ashwren.xyz&port=443&secret=ee7f5e771494e85b136c03fd8ed176b77b62726f777365722e79616e6465782e7275) |
| 9 | `89.19.217.206` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=89.19.217.206&port=443&secret=44f63df50ec68c8fa7d7ea1347ef6ea4) |
| 10 | `api.com.mur-mur.cv` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=api.com.mur-mur.cv&port=443&secret=1603010200010001fc030386e24c3add) |
| 11 | `ethnicity.garbageology.unalienable.teleseryerepaly.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ethnicity.garbageology.unalienable.teleseryerepaly.com&port=443&secret=eedd3eb34cad64c5cf10dc277942e08750647a656e2e7275) |
| 12 | `proxy.meyntbal.my` | `5888` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=proxy.meyntbal.my&port=5888&secret=10400103324995b07c030386e886e7f1) |
| 13 | `mmdf.novcae.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=mmdf.novcae.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 14 | `support.infinityhalo.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=support.infinityhalo.co.uk&port=8443&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 15 | `5.222.51.84` | `7443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.51.84&port=7443&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 16 | `srv-anviee.iriririririririr.shop` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=srv-anviee.iriririririririr.shop&port=443&secret=ee4983ba462c49fe3e6d4a9c1b17f7b2e9646c2e676f6f676c652e636f6d) |
| 17 | `speed-speed.co.uk` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=speed-speed.co.uk&port=443&secret=eef0eeb0bd9adc4fd4a93994ee3b2a216b63646e2e79656b74616e65742e636f6d) |
| 18 | `85.133.200.238` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.238&port=443&secret=dd104462821249bd7ac519130220c25d09) |
| 19 | `87.248.149.216` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.149.216&port=8880&secret=dd1603010200010001fc030386e24c3add) |
| 20 | `79.137.196.223` | `5443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=5443&secret=eeee1b84950935ebf99951bc30e394445c9b7777772e636c6f7564666c6172652e636f6d) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
