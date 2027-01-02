# 📊 نتایج استخراج: (آخرین بروزرسانی: 21:01 12-10-1405)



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
| 1 | `top.fastprx.top` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=top.fastprx.top&port=443&secret=ee2eaa3efe26957df17447871a78aa19b0786170692e6f7a6f6e2e7275) |
| 2 | `5.75.200.199` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.75.200.199&port=8443&secret=eea2c8021b23509aa5acc0c4c0a836d6be646c2e676f6f676c652e636f6d) |
| 3 | `62.60.190.252` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.190.252&port=2020&secret=00000000000000000000000000000000) |
| 4 | `tamarwood.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=tamarwood.com&port=8443&secret=ee25aabe950af98f1866d1c89d6912cecb616c646572706174682e6272656e6b746563682e636f6d) |
| 5 | `179.253.93.100` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=179.253.93.100&port=8443&secret=ee161a50ae8c2609a3df6daa30ca2dfb9f7269612e7275) |
| 6 | `87.248.144.94` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.94&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 7 | `62.60.184.129` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.129&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 8 | `141.11.175.24` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=141.11.175.24&port=443&secret=645b0e00c13c9800271207485914e42b) |
| 9 | `62.60.223.155` | `8080` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.223.155&port=8080&secret=EERighJJvXrFGRMCIMJdCQ) |
| 10 | `85.133.200.218` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.218&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 11 | `creation.dont.elate.gob.llano.lamidix.com` | `4028` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=creation.dont.elate.gob.llano.lamidix.com&port=4028&secret=eef382ca6f830b9ab3838914fa6b0f1f31647a656e2e7275) |
| 12 | `91.234.147.19` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.234.147.19&port=443&secret=00000000000000000000000000000000) |
| 13 | `orders.cedarbakes.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=orders.cedarbakes.com&port=8443&secret=ee434e6da30e1ad637836222a73ceddeb66f616b2e74617276656e6c6f6769632e636f6d) |
| 14 | `179.253.93.49` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=179.253.93.49&port=8443&secret=eeb8bc37ab31200fc39ffcbd38e9b4a7f9706574726f766963682e7275) |
| 15 | `120.181.254.116` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=120.181.254.116&port=8443&secret=eed8e23b55798e53b64877d42e6ef94a3f706574726f766963682e7275) |
| 16 | `62.60.184.200` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.200&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 17 | `cedarbakes.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=cedarbakes.com&port=8443&secret=ee0bd570cde2e809421b4d04fd7d33972d6f616b2e74617276656e6c6f6769632e636f6d) |
| 18 | `j7nf.ir.meli-n13.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=j7nf.ir.meli-n13.info&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 19 | `0746.ir.ir.ir.meli-n12.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=0746.ir.ir.ir.meli-n12.info&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 20 | `62.60.184.124` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.124&port=2096&secret=79e344818749bd7ac519130220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
