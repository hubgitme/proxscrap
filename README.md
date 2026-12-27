# 📊 نتایج استخراج: (آخرین بروزرسانی: 22:55 06-10-1405)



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
| 1 | `3621.mmd1.meli-n12.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=3621.mmd1.meli-n12.info&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 2 | `85.133.196.105` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.105&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 3 | `62.60.184.212` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.212&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 4 | `91.132.162.15` | `3256` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.132.162.15&port=3256&secret=1b0e31656f978c008270b53db3c92521) |
| 5 | `62.60.184.23` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.23&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 6 | `62.60.184.214` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.214&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 7 | `00569.ir.meli-n13.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=00569.ir.meli-n13.info&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 8 | `top.fastprx.top` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=top.fastprx.top&port=443&secret=ee2eaa3efe26957df17447871a78aa19b0786170692e6f7a6f6e2e7275) |
| 9 | `87.248.144.141` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.141&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 10 | `dl.aapks.app` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=dl.aapks.app&port=443&secret=eeb9368cadbd8a756073e33cd2598dbef2646c2e6161706b732e617070) |
| 11 | `mistpath.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=mistpath.valencaroast.com&port=8443&secret=eea8652a7b4f9ab0f8cc63e41736465f0f6d697374706174682e76616c656e6361726f6173742e636f6d) |
| 12 | `trailbrook.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=trailbrook.valencaroast.com&port=8443&secret=ee930f828335e7d5b9230f423732a51482747261696c62726f6f6b2e76616c656e6361726f6173742e636f6d) |
| 13 | `62.60.184.219` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.219&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 14 | `bo0ji.co.uk` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=bo0ji.co.uk&port=443&secret=ddf0eeb0bd9adc4fd4a93994ee3b2a216b) |
| 15 | `forestpine.heronglade.space` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=forestpine.heronglade.space&port=8443&secret=ee4b3ecc7b48923619850027d5ea669824706574726f766963682e7275) |
| 16 | `85.133.199.88` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.88&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 17 | `62.60.184.13` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.13&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 18 | `azadi.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=azadi.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 19 | `62.60.184.95` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.95&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 20 | `dewmint.sorrelbay.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=dewmint.sorrelbay.xyz&port=8443&secret=ee375ea1c51c7006b9c3276f31e9f792b2706574726f766963682e7275) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
