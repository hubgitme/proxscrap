# 📊 نتایج استخراج: (آخرین بروزرسانی: 15:01 30-09-1405)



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
| 1 | `91.234.147.63` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.234.147.63&port=443&secret=00000000000000000000000000000000) |
| 2 | `olivefable.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=olivefable.brenktech.com&port=8443&secret=ee9f58ceb54a574a4997c3d06ae6ae3fa36f6c6976656661626c652e6272656e6b746563682e636f6d) |
| 3 | `62.60.184.19` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.19&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 4 | `nectarember.kelpmoor.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=nectarember.kelpmoor.xyz&port=8443&secret=eeb7e968928916916a7bed06e219ce81266f7a6f6e2e7275) |
| 5 | `62.60.184.11` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.11&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 6 | `iq2.edu2iq.net` | `25565` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=iq2.edu2iq.net&port=25565&secret=a4d9c2e8b1f6037ea5c8d4b29f1e6a0c) |
| 7 | `85.133.196.45` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.45&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 8 | `62.60.184.137` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.137&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 9 | `pinepath.paperteapot.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=pinepath.paperteapot.com&port=8443&secret=ee8e1c710afb4e07e6d6baed0c8c2881a170696e65706174682e7061706572746561706f742e636f6d) |
| 10 | `87.248.149.203` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.149.203&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 11 | `193.23.212.114` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=193.23.212.114&port=443&secret=eefd7fd1e8f728bad75c6c2cbf71854a52786170692e6f7a6f6e2e7275) |
| 12 | `79.137.196.223` | `6443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=6443&secret=eeee121e233e90f2720d1154f701937cc5b67777772e636c6f7564666c6172652e636f6d) |
| 13 | `176.117.107.152` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=176.117.107.152&port=443&secret=ee9a205e18fce3b5211ff3e467fe0a53ac7777772e636c6f7564666c6172652e636f6d) |
| 14 | `mist.tarvenlogic.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=mist.tarvenlogic.com&port=8443&secret=eee3c6c602fd02398dae83e20af80c7bc16d6973742e74617276656e6c6f6769632e636f6d) |
| 15 | `rudmoain.co.uk` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=rudmoain.co.uk&port=443&secret=eef0eeb0bd9adc4fd4a93994ee3b2a216b63646e2e79656b74616e65742e636f6d) |
| 16 | `176.117.107.245` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=176.117.107.245&port=443&secret=ee288ee151179dabe4a847239c903f9e557777772e636c6f7564666c6172652e636f6d) |
| 17 | `s47n.ir.ir.ir.meli-n12.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=s47n.ir.ir.ir.meli-n12.info&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 18 | `212.108.98.125` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=212.108.98.125&port=8443&secret=dd1603010200010001fc030386e24c3add) |
| 19 | `62.60.184.17` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.17&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 20 | `finch.kelpmoor.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=finch.kelpmoor.xyz&port=8443&secret=ee30b31a38258841ebc8f64c7be4f6eb8162726f777365722e79616e6465782e7275) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
