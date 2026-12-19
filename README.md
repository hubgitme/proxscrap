# 📊 نتایج استخراج: (آخرین بروزرسانی: 09:01 28-09-1405)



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
| 1 | `mt13.telehelp.one` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=mt13.telehelp.one&port=443&secret=ee9799beab7d91add246dcaeb27dd698f26d7431332e74656c6568656c702e6f6e65) |
| 2 | `209.94.62.224` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=209.94.62.224&port=443&secret=ee37d89185cc2c0d277a5506e5f18325b1636c6f7564666c6172652e636f6d) |
| 3 | `support.infinityhalo.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=support.infinityhalo.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 4 | `87.248.144.188` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.188&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 5 | `5.222.84.142` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.84.142&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 6 | `51.158.213.119` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=51.158.213.119&port=443&secret=ee2a4905e52c0b5fa1b009ec835de0e9b6616d73322e746c67666173742e636f6d) |
| 7 | `45.12.239.124` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=45.12.239.124&port=443&secret=eedddddddddddddddddddddddddddddddd6d2e6265626f6f2e7275) |
| 8 | `mohsen.mci.abrdns.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=mohsen.mci.abrdns.com&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 9 | `85.133.219.11` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.11&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 10 | `pro.trapxan.ir` | `8080` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=pro.trapxan.ir&port=8080&secret=eeae7069c07d0d41772d1c598c955b83d17777772e7370656564746573742e6e6574) |
| 11 | `mt15.telehelp.one` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=mt15.telehelp.one&port=443&secret=ee4f83bc0350eb3a47a78878a1eaa18eab6d7431352e74656c6568656c702e6f6e65) |
| 12 | `cherrylark.heronglade.space` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=cherrylark.heronglade.space&port=443&secret=eeb682303bbbaf9f694c76300ce2b0f0b9786170692e6f7a6f6e2e7275) |
| 13 | `145.225.77.97` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=145.225.77.97&port=443&secret=eeb1bf2e0d740859f6262c1f21b76c601c636c6f7564666c6172652e636f6d) |
| 14 | `mt5.telehelp.one` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=mt5.telehelp.one&port=443&secret=eecdd44ace463aa631c24cfdd953e7c5c36d74352e74656c6568656c702e6f6e65) |
| 15 | `mt11.telehelp.one` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=mt11.telehelp.one&port=443&secret=ee56942a3c0d461a249cb84099d3d73c716d7431312e74656c6568656c702e6f6e65) |
| 16 | `145.225.88.18` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=145.225.88.18&port=443&secret=ee84b31a54b405e218167d638798eb2706636c6f7564666c6172652e636f6d) |
| 17 | `www.gaallery.garden` | `44300` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=www.gaallery.garden&port=44300&secret=88e462779949db7ec888130660c40c77) |
| 18 | `sparkwillow.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=sparkwillow.valencaroast.com&port=8443&secret=eea7ec724379e500245d253e3dd4ad59b7737061726b77696c6c6f772e76616c656e6361726f6173742e636f6d) |
| 19 | `91.107.170.11` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.107.170.11&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 20 | `api.com.mur-mur.cv` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=api.com.mur-mur.cv&port=443&secret=1603010200010001fc030386e24c3add) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
