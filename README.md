# 📊 نتایج استخراج: (آخرین بروزرسانی: 15:01 26-09-1405)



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
| 1 | `62.60.184.25` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.25&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 2 | `62.60.184.22` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.22&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 3 | `flintcitrus.heronglade.space` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=flintcitrus.heronglade.space&port=443&secret=eea69ae64f46bab452c1cc0792c880af19706574726f766963682e7275) |
| 4 | `edge.turboass.live` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=edge.turboass.live&port=443&secret=ee51116f4018a2b3dfc9bda286c52afe9f656467652e747572626f6173732e6c697665) |
| 5 | `85.133.219.49` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.49&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 6 | `87.248.144.80` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.80&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 7 | `5.222.132.112` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.132.112&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 8 | `aaa.pikov.online` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=aaa.pikov.online&port=443&secret=eef5e5f9cdd1221f3e3664ab39ee24a8186161612e70696b6f762e6f6e6c696e65) |
| 9 | `5.222.26.27` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.26.27&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 10 | `fable.heronglade.space` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=fable.heronglade.space&port=8443&secret=eea593bfd0b0ed916bffe6755afa2f85e8786170692e6f7a6f6e2e7275) |
| 11 | `max.fastprx.top` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=max.fastprx.top&port=443&secret=eecfa453767a4b15622b61914eced57051706574726f766963682e7275) |
| 12 | `embercrystal.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=embercrystal.valencaroast.com&port=8443&secret=ee375ea1c51c7006b9c3276f31e9f792b2656d6265726372797374616c2e76616c656e6361726f6173742e636f6d) |
| 13 | `server3.esantion.info` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=server3.esantion.info&port=2020&secret=00000000000000000000000000000000) |
| 14 | `176.117.107.242` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=176.117.107.242&port=443&secret=dd1fc9786e2259e9e53dd06b4527920f83) |
| 15 | `5.178.109.194` | `30525` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.178.109.194&port=30525&secret=dd2f92dff68b1c2c6bcf50268137165166) |
| 16 | `cembalo.dorcas.hydrogen.pinoywebtv.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=cembalo.dorcas.hydrogen.pinoywebtv.com&port=443&secret=ee1181b4783faf900567e3d3d57e4c374d647a656e2e7275) |
| 17 | `ru-download.antenna-mzt.live` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ru-download.antenna-mzt.live&port=443&secret=eef97c7439529552d91724a5156037228c72752d646f776e6c6f61642e616e74656e6e612d6d7a742e6c697665) |
| 18 | `141.98.210.223` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=141.98.210.223&port=443&secret=d0f69dde9476305b00dff0428839f5b8) |
| 19 | `62.60.184.11` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.11&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 20 | `62.60.184.120` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.120&port=2053&secret=79e344818749bd7ac519130220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
