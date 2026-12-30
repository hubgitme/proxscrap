# 📊 نتایج استخراج: (آخرین بروزرسانی: 15:01 09-10-1405)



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
| 1 | `rond-hamrahaval.ebimarh.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=rond-hamrahaval.ebimarh.info&port=8443&secret=1603010200010001fc030386e24c3add) |
| 2 | `0746.ir.ir.ir.meli-n12.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=0746.ir.ir.ir.meli-n12.info&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 3 | `sedge.paperteapot.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=sedge.paperteapot.com&port=443&secret=ee8e1c710afb4e07e6d6baed0c8c2881a1706574726f766963682e7275) |
| 4 | `www.esantion.info` | `7078` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=www.esantion.info&port=7078&secret=00000000000000000000000000000000) |
| 5 | `79.137.196.223` | `20443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=20443&secret=ee19cebd24e6780701cc9839053c6da7677777772e636c6f7564666c6172652e636f6d) |
| 6 | `lemonzephyr.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=lemonzephyr.brenktech.com&port=8443&secret=eecac99ecf849825c59b9dcad58c449cd86c656d6f6e7a65706879722e6272656e6b746563682e636f6d) |
| 7 | `boost.fastprx.top` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=boost.fastprx.top&port=443&secret=ee5099fb539ecaf232c0f374bfcefd0265626f6f73742e666173747072782e746f70) |
| 8 | `193.5.64.187` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=193.5.64.187&port=443&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 9 | `145.225.77.90` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=145.225.77.90&port=443&secret=eece6599c258292367a808bd07e165e492636c6f7564666c6172652e636f6d) |
| 10 | `85.133.194.242` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.194.242&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 11 | `95.111.214.232` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=95.111.214.232&port=443&secret=ee74f6feeccaba4ced3c2057328addd5b6636c6f7564666c6172652e636f6d) |
| 12 | `62.60.184.90` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.90&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 13 | `server2.esantion.info` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=server2.esantion.info&port=2020&secret=00000000000000000000000000000000) |
| 14 | `87.248.144.92` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.92&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 15 | `79.137.196.223` | `3443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=3443&secret=eeee33159ebd0ee0dcafef811a9bc7c2ab8d7777772e636c6f7564666c6172652e636f6d) |
| 16 | `95.156.227.199` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=95.156.227.199&port=443&secret=ddead02a7b43165bff19c4e544ec18552b) |
| 17 | `s47n.ir.ir.ir.meli-n12.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=s47n.ir.ir.ir.meli-n12.info&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 18 | `62.60.184.203` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.203&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 19 | `fox.kelpmoor.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=fox.kelpmoor.xyz&port=8443&secret=ee4de8688eb87423566f7282cf0fa954526f7a6f6e2e7275) |
| 20 | `79.137.196.223` | `11443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=11443&secret=ee8a160975fad14b21992a65e0db4b7cfa7777772e636c6f7564666c6172652e636f6d) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
