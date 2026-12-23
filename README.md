# 📊 نتایج استخراج: (آخرین بروزرسانی: 03:01 03-10-1405)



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
| 1 | `62.60.184.204` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.204&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 2 | `78.18.40.33` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=78.18.40.33&port=443&secret=ee0c6d42c1302b71df389fac1cd73ed31962696c6c732e6b65726e656c6d616e616765722e636f6d) |
| 3 | `auroravalley.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=auroravalley.brenktech.com&port=8443&secret=ee801b67c6a7ac77c031e32ba25b8381006175726f726176616c6c65792e6272656e6b746563682e636f6d) |
| 4 | `orchid.kelpmoor.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=orchid.kelpmoor.xyz&port=8443&secret=ee1bcb773581c1dda3ea34dea0705ac20b62726f777365722e79616e6465782e7275) |
| 5 | `87.248.144.191` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.191&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 6 | `62.60.184.76` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.76&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 7 | `62.60.184.210` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.210&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 8 | `3621.mmd1.meli-n12.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=3621.mmd1.meli-n12.info&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 9 | `62.60.184.65` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.65&port=2053&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 10 | `62.60.223.55` | `8080` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.223.55&port=8080&secret=EERighJJvXrFGRMCIMJdCQ) |
| 11 | `top.fastprx.top` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=top.fastprx.top&port=443&secret=ee2eaa3efe26957df17447871a78aa19b0786170692e6f7a6f6e2e7275) |
| 12 | `river.dornavolt.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=river.dornavolt.com&port=8443&secret=eef068e3028ec88e7423fef36af345dd5772697665722e646f726e61766f6c742e636f6d) |
| 13 | `dns.speed-benz.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=dns.speed-benz.co.uk&port=8443&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 14 | `myweb.mangom-kangom.info` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=myweb.mangom-kangom.info&port=443&secret=79e344818749bd7ac519130220c25d09) |
| 15 | `anchorcoral.heronglade.space` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=anchorcoral.heronglade.space&port=8443&secret=ee251f38427f89013b28f9114a754ee704706574726f766963682e7275) |
| 16 | `point.mamadkhatar.com` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=point.mamadkhatar.com&port=2053&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 17 | `sunprism.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=sunprism.valencaroast.com&port=8443&secret=ee388a089dcaef06f7985e090437486c4f73756e707269736d2e76616c656e6361726f6173742e636f6d) |
| 18 | `puot.mozitop.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=puot.mozitop.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 19 | `87.248.144.188` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.188&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 20 | `87.248.144.142` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.142&port=8880&secret=104462821249bd7ac519130220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
