# 📊 نتایج استخراج: (آخرین بروزرسانی: 21:01 10-10-1405)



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
| 1 | `62.60.184.65` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.65&port=2053&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 2 | `62.60.184.41` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.41&port=2053&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 3 | `85.133.199.136` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.136&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 4 | `85.133.196.85` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.85&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 5 | `t02.b.qaz.it.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=t02.b.qaz.it.com&port=443&secret=eed1562f51f9294ece3bcfafde154da5fa6170692e74696d657765622e636c6f7564) |
| 6 | `213.207.241.26` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=213.207.241.26&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 7 | `5.222.51.192` | `56497` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.51.192&port=56497&secret=2db729f057f7c95491929d1a29b9134b) |
| 8 | `62.60.184.41` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.41&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 9 | `aldermeadow.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=aldermeadow.brenktech.com&port=8443&secret=ee54dfb7a5854011f39c784a830829be68616c6465726d6561646f772e6272656e6b746563682e636f6d) |
| 10 | `62.60.223.60` | `8080` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.223.60&port=8080&secret=104462821249bd7ac519130220c25d09) |
| 11 | `lemonzephyr.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=lemonzephyr.brenktech.com&port=8443&secret=eecac99ecf849825c59b9dcad58c449cd86c656d6f6e7a65706879722e6272656e6b746563682e636f6d) |
| 12 | `harvESt.quincebarn.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=harvESt.quincebarn.com&port=8443&secret=eeda473c0df5294ffaddcf4b67b44900dd72697665722e6b657374726f627974652e636f6d) |
| 13 | `85.133.200.44` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.44&port=8880&secret=dd1603010200010001fc030386e24c3add) |
| 14 | `91.234.147.13` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.234.147.13&port=2020&secret=00000000000000000000000000000000) |
| 15 | `85.133.199.192` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.192&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 16 | `orChardloAf.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=orChardloAf.com&port=8443&secret=ee3a71261203958fcead0e6914cd8792516d69737472696467652e76616c656e6361726f6173742e636f6d) |
| 17 | `orders.cedarbakes.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=orders.cedarbakes.com&port=8443&secret=ee0cadff10d214940c11d8c2047aa1ff456f616b2e74617276656e6c6f6769632e636f6d) |
| 18 | `c59.ir.meli-n13.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=c59.ir.meli-n13.info&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 19 | `185.19.40.108` | `4455` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=185.19.40.108&port=4455&secret=dd104462821249bd7ac519130220c25d09) |
| 20 | `horizon.sorrelbay.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=horizon.sorrelbay.xyz&port=443&secret=eef5ee6a178ac47a38df0cf8dbb619d5f462726f777365722e79616e6465782e7275) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
