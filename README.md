# 📊 نتایج استخراج: (آخرین بروزرسانی: 09:01 02-10-1405)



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
| 1 | `maplecherry.heronglade.space` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=maplecherry.heronglade.space&port=8443&secret=ee0b9d1429d658f24858b7e21f0f7a6871706574726f766963682e7275) |
| 2 | `alderhaven.brenktech.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=alderhaven.brenktech.com&port=443&secret=ee698308788122cbabc4d9068e526f33cb616c646572686176656e2e6272656e6b746563682e636f6d) |
| 3 | `85.133.219.14` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.14&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 4 | `0b03.ir.ir.ir.meli-n12.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=0b03.ir.ir.ir.meli-n12.info&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 5 | `server83.esantion.info` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=server83.esantion.info&port=2020&secret=00000000000000000000000000000000) |
| 6 | `62.60.184.21` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.21&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 7 | `62.60.184.19` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.19&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 8 | `62.60.184.24` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.24&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 9 | `62.60.184.137` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.137&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 10 | `shared.ddproxy.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=shared.ddproxy.xyz&port=443&secret=eedddddddddddddddddddddddddddddddd6d2e6265626f6f2e7275) |
| 11 | `3fjs5.masi.ir.he6fhd.ru` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=3fjs5.masi.ir.he6fhd.ru&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 12 | `31.76.43.200` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=31.76.43.200&port=443&secret=ee91d3588c06eb5720dfec98b9b1cbef677368616e676861696175746f2e7275) |
| 13 | `91.98.110.59` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.98.110.59&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 14 | `cosmos.kelpmoor.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=cosmos.kelpmoor.xyz&port=443&secret=eef5ee6a178ac47a38df0cf8dbb619d5f4617669746f2e7275) |
| 15 | `62.60.223.30` | `8080` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.223.30&port=8080&secret=104462821249bd7ac519130220c25d09) |
| 16 | `62.60.184.27` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.27&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 17 | `85.133.219.44` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.44&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 18 | `62.60.223.65` | `8080` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.223.65&port=8080&secret=104462821249bd7ac519130220c25d09) |
| 19 | `media.rabotaet.online` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=media.rabotaet.online&port=443&secret=ee12e7e5f961f258b04af168a1cba6318a6b696d612e7261626f746165742e6f6e6c696e65) |
| 20 | `Rudmoain.co.uk` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=Rudmoain.co.uk&port=443&secret=eef0eeb0bd9adc4fd4a93994ee3b2a216b63646e2e79656b74616e65742e636f6d) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
