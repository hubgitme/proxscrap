# 📊 نتایج استخراج: (آخرین بروزرسانی: 04:04 07-10-1405)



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
| 1 | `79.137.196.223` | `18443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=18443&secret=eefd7ec32323aa5b4fc5cdd6b7dd28836a7777772e636c6f7564666c6172652e636f6d) |
| 2 | `j7nf.ir.meli-n13.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=j7nf.ir.meli-n13.info&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 3 | `62.60.184.137` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.137&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 4 | `62.60.184.224` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.224&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 5 | `barococo.delftware.tar.pinoyteleseryeonline.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=barococo.delftware.tar.pinoyteleseryeonline.com&port=443&secret=eedd489af81e4d341067037cecf26e83f6647a656e2e7275) |
| 6 | `62.60.184.226` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.226&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 7 | `62.60.184.209` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.209&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 8 | `85.133.219.121` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.121&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 9 | `pine.tarvenlogic.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=pine.tarvenlogic.com&port=8443&secret=eedde249c7c14c3cd7e481823a3454c0e170696e652e74617276656e6c6f6769632e636f6d) |
| 10 | `birchpath.dornavolt.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=birchpath.dornavolt.com&port=8443&secret=eea4e91b0e8b6fd4dda0196cfbd4224f7d6269726368706174682e646f726e61766f6c742e636f6d) |
| 11 | `89.34.219.173` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=89.34.219.173&port=8443&secret=95289ad6fde8e311b3b3e2747d083a9f) |
| 12 | `79.172.204.157` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.172.204.157&port=443&secret=ddf0eeb0bd9adc4fd4a93994ee3b2a216b) |
| 13 | `62.60.184.98` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.98&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 14 | `62.60.223.125` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.223.125&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 15 | `91.107.180.53` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.107.180.53&port=443&secret=dd79e7010200010007f0030386e24c3add) |
| 16 | `tide.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=tide.valencaroast.com&port=8443&secret=ee16c9da495be8fdc1a3b862cca8acd887746964652e76616c656e6361726f6173742e636f6d) |
| 17 | `5.222.253.19` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.253.19&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 18 | `85.133.219.112` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.112&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 19 | `85.133.219.113` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.113&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 20 | `62.60.184.220` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.220&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
