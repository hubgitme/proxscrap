# 📊 نتایج استخراج: (آخرین بروزرسانی: 01:04 12-10-1405)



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
| 1 | `gallery.harborkiln.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=gallery.harborkiln.com&port=8443&secret=eee50265db49f1e9cb5705fd2a81fc0af162617972696467652e76616c656e6361726f6173742e636f6d) |
| 2 | `www.esantion.info` | `7078` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=www.esantion.info&port=7078&secret=00000000000000000000000000000000) |
| 3 | `62.60.184.220` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.220&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 4 | `web.cocorichmond.site` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=web.cocorichmond.site&port=8880&secret=e8742282124f08d358551341ead76402) |
| 5 | `menu.cedarbakes.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=menu.cedarbakes.com&port=8443&secret=ee5a456b6f1e0fe215d03fe8e5309b348d6f616b2e74617276656e6c6f6769632e636f6d) |
| 6 | `85.133.200.130` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.130&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 7 | `85.133.200.197` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.197&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 8 | `62.60.184.90` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.90&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 9 | `birchbrook.dornavolt.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=birchbrook.dornavolt.com&port=443&secret=eea4e91b0e8b6fd4dda0196cfbd4224f7d626972636862726f6f6b2e646f726e61766f6c742e636f6d) |
| 10 | `beacon.heronglade.space` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=beacon.heronglade.space&port=443&secret=eeb682303bbbaf9f694c76300ce2b0f0b9786170692e6f7a6f6e2e7275) |
| 11 | `cafe.orchardloaf.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=cafe.orchardloaf.com&port=8443&secret=ee2e204a6ae022fb3e8fffb0ac66a3081e6d69737472696467652e76616c656e6361726f6173742e636f6d) |
| 12 | `62.60.223.65` | `8080` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.223.65&port=8080&secret=104462821249bd7ac519130220c25d09) |
| 13 | `62.60.223.175` | `8080` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.223.175&port=8080&secret=104462821249bd7ac519130220c25d09) |
| 14 | `reef.kelpmoor.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=reef.kelpmoor.xyz&port=8443&secret=ee98647a841202bfaad8464ac5e6e03a6862726f777365722e79616e6465782e7275) |
| 15 | `noon.begir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=noon.begir.co.uk&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 16 | `194.60.228.91` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=194.60.228.91&port=8880&secret=79e344818749bd7ac519130220c25d09) |
| 17 | `85.133.200.199` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.199&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 18 | `87.248.144.188` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.188&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 19 | `orders.cedarbakes.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=orders.cedarbakes.com&port=8443&secret=ee434e6da30e1ad637836222a73ceddeb66f616b2e74617276656e6c6f6769632e636f6d) |
| 20 | `c59.ir.meli-n13.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=c59.ir.meli-n13.info&port=8443&secret=104462821249bd7ac519130220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
