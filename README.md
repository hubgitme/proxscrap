# 📊 نتایج استخراج: (آخرین بروزرسانی: 21:01 26-09-1405)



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
| 1 | `85.133.219.49` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.49&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 2 | `2.189.84.23` | `9450` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=2.189.84.23&port=9450&secret=ddff9de92bfad6c2ac0a160666409a3095) |
| 3 | `5.222.25.221` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.25.221&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 4 | `meadowriver.heronglade.space` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=meadowriver.heronglade.space&port=443&secret=eea4e91b0e8b6fd4dda0196cfbd4224f7d786170692e6f7a6f6e2e7275) |
| 5 | `ivoryharbor.ashwren.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ivoryharbor.ashwren.xyz&port=443&secret=ee1b23e2b8b77686e9178974a63cef7b78706574726f766963682e7275) |
| 6 | `one.horizon555.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=one.horizon555.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 7 | `w2s1.wrentrail.cfd` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=w2s1.wrentrail.cfd&port=8443&secret=eecaf069ca63b45ad53e55bb6d55b45b56773273312e7772656e747261696c2e636664) |
| 8 | `79.137.196.223` | `5443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=5443&secret=eeee1b84950935ebf99951bc30e394445c9b7777772e636c6f7564666c6172652e636f6d) |
| 9 | `79.137.196.223` | `4443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=4443&secret=eeee4026e99e99216664b0cb156da676d7707777772e636c6f7564666c6172652e636f6d) |
| 10 | `baroonedarya.ir` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=baroonedarya.ir&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 11 | `85.133.199.130` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.130&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 12 | `85.133.204.11` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.204.11&port=8443&secret=3480844ce30411360e50000000000000) |
| 13 | `appoint.computistical.exclusive.teleseryerepaly.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=appoint.computistical.exclusive.teleseryerepaly.com&port=443&secret=ee5e64fb768efbb9810d93db43e98ebd23647a656e2e7275) |
| 14 | `azure.kelpmoor.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=azure.kelpmoor.xyz&port=443&secret=eee2c5518fbe2912afd486461741874a54617a7572652e6b656c706d6f6f722e78797a) |
| 15 | `62.60.184.100` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.100&port=2053&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 16 | `galaxy.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=galaxy.valencaroast.com&port=8443&secret=ee18d6f7408c9eaba7ad56afaa88c4de0c67616c6178792e76616c656e6361726f6173742e636f6d) |
| 17 | `oasissapphire.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=oasissapphire.brenktech.com&port=8443&secret=ee801b67c6a7ac77c031e32ba25b8381006f6173697373617070686972652e6272656e6b746563682e636f6d) |
| 18 | `91.234.147.63` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.234.147.63&port=443&secret=00000000000000000000000000000000) |
| 19 | `148.230.71.12` | `18443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=148.230.71.12&port=18443&secret=0c9459c796a3fad2b435b83bbeff7422) |
| 20 | `cherry.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=cherry.brenktech.com&port=8443&secret=eea0ab0c4fecabe69d1f332d42db7ebcdf6368657272792e6272656e6b746563682e636f6d) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
