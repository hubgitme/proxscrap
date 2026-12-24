# 📊 نتایج استخراج: (آخرین بروزرسانی: 13:20 03-10-1405)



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
| 1 | `85.133.219.47` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.47&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 2 | `enthusiastic.escapism.zonation.pinoywebtv.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=enthusiastic.escapism.zonation.pinoywebtv.com&port=443&secret=ee0fa29c2b21dc1129ade28a296e4157d0647a656e2e7275) |
| 3 | `144.31.148.11` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=144.31.148.11&port=443&secret=db047914d9f76a203ca9e2d3d78edd03) |
| 4 | `87.248.144.141` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.141&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 5 | `176.65.135.69` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=176.65.135.69&port=443&secret=dd79e7010200010007f0030386e24c3add) |
| 6 | `api.com.mur-mur.cv` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=api.com.mur-mur.cv&port=443&secret=1603010200010001fc030386e24c3add) |
| 7 | `85.133.196.80` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.80&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 8 | `85.133.199.192` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.192&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 9 | `max.fastprx.top` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=max.fastprx.top&port=443&secret=eecfa453767a4b15622b61914eced57051706574726f766963682e7275) |
| 10 | `62.60.184.19` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.19&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 11 | `oasissapphire.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=oasissapphire.brenktech.com&port=8443&secret=ee801b67c6a7ac77c031e32ba25b8381006f6173697373617070686972652e6272656e6b746563682e636f6d) |
| 12 | `point.mamadkhatar.com` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=point.mamadkhatar.com&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 13 | `62.60.223.30` | `8080` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.223.30&port=8080&secret=EERighJJvXrFGRMCIMJdCQ) |
| 14 | `jy7nf.ir.meli-n13.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=jy7nf.ir.meli-n13.info&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 15 | `5.9.133.26` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.9.133.26&port=443&secret=ee0000f00f0f775555fffffff5006e2e692d2d2d2d2d2d696e2e61707063656e7465722e6d732d2d2d2d2d2d) |
| 16 | `62.60.184.203` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.203&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 17 | `www.mangom-kangom.info` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=www.mangom-kangom.info&port=443&secret=79e344818749bd7ac519130220c25d09) |
| 18 | `prater.shoeblack.sunny.teleseryepinoytv.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=prater.shoeblack.sunny.teleseryepinoytv.com&port=443&secret=eedd184c9cc739c88d2c2e9fa110ca6281647a656e2e7275) |
| 19 | `85.133.219.17` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.17&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 20 | `Rudmoain.co.uk` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=Rudmoain.co.uk&port=443&secret=eef0eeb0bd9adc4fd4a93994ee3b2a216b63646e2e79656b74616e65742e636f6d) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
