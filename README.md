# 📊 نتایج استخراج: (آخرین بروزرسانی: 01:28 08-10-1405)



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
| 1 | `62.60.184.231` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.231&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 2 | `62.60.223.125` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.223.125&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 3 | `62.60.184.98` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.98&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 4 | `185.19.40.130` | `4455` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=185.19.40.130&port=4455&secret=dd104462821249bd7ac519130220c25d09) |
| 5 | `62.60.184.148` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.148&port=2053&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 6 | `trailbrook.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=trailbrook.valencaroast.com&port=8443&secret=ee930f828335e7d5b9230f423732a51482747261696c62726f6f6b2e76616c656e6361726f6173742e636f6d) |
| 7 | `62.60.184.22` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.22&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 8 | `62.60.184.145` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.145&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 9 | `backcloth.hyperactivity.tighten.teleseryeepisodes.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=backcloth.hyperactivity.tighten.teleseryeepisodes.com&port=443&secret=ee449d5d9546c8dd0b8b67a880ac0a1974647a656e2e7275) |
| 10 | `87.248.144.92` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.92&port=2053&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 11 | `faq.slamawna.info` | `444` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=faq.slamawna.info&port=444&secret=dd41b712fe12019c64e281bcb6aeccded7) |
| 12 | `web.mtp-roto.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=web.mtp-roto.info&port=8443&secret=104462821249bd7ac519130220c8dd09) |
| 13 | `62.60.184.232` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.232&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 14 | `62.60.184.194` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.194&port=2053&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 15 | `91.107.151.209` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.107.151.209&port=443&secret=eedfe457cc357ec568fa0ef1721c06d1947777772e636c6f7564666c6172652e636f6d) |
| 16 | `server2.esantion.info` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=server2.esantion.info&port=2020&secret=00000000000000000000000000000000) |
| 17 | `62.60.184.221` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.221&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 18 | `62.60.184.109` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.109&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 19 | `62.60.184.108` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.108&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 20 | `45.43.92.149` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=45.43.92.149&port=443&secret=dd91e22862830fa52c8ccba7309574af6b) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
