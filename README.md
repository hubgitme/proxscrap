# 📊 نتایج استخراج: (آخرین بروزرسانی: 03:01 16-09-1405)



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
| 1 | `85.133.219.14` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.14&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 2 | `5.222.51.84` | `7443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.51.84&port=7443&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 3 | `77.42.59.198` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=77.42.59.198&port=443&secret=ee1a499af9a7a18282da82e30714402e15706c61792e676f6f676c652e636f6d) |
| 4 | `lily.heronglade.space` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=lily.heronglade.space&port=443&secret=ee69ddd419c3b2269c2959013a2265f734786170692e6f7a6f6e2e7275) |
| 5 | `for.you.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=for.you.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 6 | `max.fastprx.top` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=max.fastprx.top&port=443&secret=eecfa453767a4b15622b61914eced5705164726976652e676f6f676c652e636f6d) |
| 7 | `ir-ourmainland.fourie.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ir-ourmainland.fourie.co.uk&port=8443&secret=104462821249bd7ac519130220c8dd09) |
| 8 | `85.133.200.239` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.239&port=443&secret=dd1603010200010001fc030386e24c3add) |
| 9 | `87.248.144.40` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.40&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 10 | `broxy.saatchi.space` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=broxy.saatchi.space&port=443&secret=ddf0eeb0bd9adc4fd4a93994ee3b2a216b) |
| 11 | `87.248.144.188` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.188&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 12 | `www.artzxcb1000.info` | `7443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=www.artzxcb1000.info&port=7443&secret=79e344818749bd7ac519130220c25d09) |
| 13 | `87.248.144.159` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.159&port=8880&secret=3RYDAQIAAQAB_AMDhuJMOt0) |
| 14 | `87.248.149.217` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.149.217&port=8880&secret=3RYDAQIAAQAB_AMDhuJMOt0) |
| 15 | `85.133.219.16` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.16&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 16 | `web.esantion.info` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=web.esantion.info&port=2020&secret=00000000000000000000000000000000) |
| 17 | `api.com.mur-mur.cv` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=api.com.mur-mur.cv&port=443&secret=1603010200010001fc030386e24c3add) |
| 18 | `nectar.heronglade.space` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=nectar.heronglade.space&port=8443&secret=eedbace7941bf820ff0ea426e464021476706574726f766963682e7275) |
| 19 | `87.248.144.155` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.155&port=8880&secret=dd1603010200010001fc030386e24c3add) |
| 20 | `104.167.196.249` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=104.167.196.249&port=443&secret=47f9c87396f3571bd9c77c6ae636cd9f) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
