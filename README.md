# 📊 نتایج استخراج: (آخرین بروزرسانی: 03:01 26-09-1405)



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
| 1 | `172.65.117.217` | `25565` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=172.65.117.217&port=25565&secret=79e344818749bd7ac519130220c25d09) |
| 2 | `apple.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=apple.brenktech.com&port=8443&secret=eeadd68ea1c8f82c30e2bedad311c4271c6170706c652e6272656e6b746563682e636f6d) |
| 3 | `ivypixel.ashwren.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ivypixel.ashwren.xyz&port=443&secret=eed0450101fce8281130d2793e5efdcaeb62726f777365722e79616e6465782e7275) |
| 4 | `85.133.196.25` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.25&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 5 | `82.148.226.155` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=82.148.226.155&port=8443&secret=eea077fa51308863cd19efeb72a9b6db0d7777772e636c6f7564666c6172652e636f6d) |
| 6 | `rako.master.bookmarksman.ir` | `44300` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=rako.master.bookmarksman.ir&port=44300&secret=88e462779949db7ec888130660c40c77) |
| 7 | `5.222.47.163` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.47.163&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 8 | `87.248.144.80` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.80&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 9 | `oak.heronglade.space` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=oak.heronglade.space&port=8443&secret=ee7b7ab3da1b1cf3dad8b26b452df3ba82786170692e6f7a6f6e2e7275) |
| 10 | `hs7s1as.ir.meli-n13.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=hs7s1as.ir.meli-n13.info&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 11 | `www.mrdatac.ir` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=www.mrdatac.ir&port=443&secret=ee1603010200010001fc030386e24c3add7777772e6d7264617461632e6972) |
| 12 | `87.248.144.157` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.157&port=8880&secret=dd1603010200010001fc030386e24c3add) |
| 13 | `0867.ir.meli-n13.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=0867.ir.meli-n13.info&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 14 | `solarprism.heronglade.space` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=solarprism.heronglade.space&port=443&secret=eeb682303bbbaf9f694c76300ce2b0f0b9786170692e6f7a6f6e2e7275) |
| 15 | `87.248.144.191` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.191&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 16 | `yaghoub.leys.safari.ir.igakwvwa.info` | `7443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=yaghoub.leys.safari.ir.igakwvwa.info&port=7443&secret=79e344818749bd7ac519130220c25d09) |
| 17 | `62.60.184.220` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.220&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 18 | `87.248.144.241` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.241&port=443&secret=dd1603010200010001fc030386e24c3add) |
| 19 | `5.222.111.207` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.111.207&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 20 | `ivory.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ivory.valencaroast.com&port=8443&secret=ee388a089dcaef06f7985e090437486c4f69766f72792e76616c656e6361726f6173742e636f6d) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
