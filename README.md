# 📊 نتایج استخراج: (آخرین بروزرسانی: 01:53 01-10-1405)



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
| 1 | `217.28.130.54` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=217.28.130.54&port=8443&secret=ee5d7ca45e8a114f2ab9a5322eb65027e87777772e74616f7374616e642e636f6d) |
| 2 | `juniper.ashwren.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=juniper.ashwren.xyz&port=8443&secret=eeadd68ea1c8f82c30e2bedad311c4271c706574726f766963682e7275) |
| 3 | `62.60.184.76` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.76&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 4 | `amber.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=amber.brenktech.com&port=8443&secret=ee9f58ceb54a574a4997c3d06ae6ae3fa3616d6265722e6272656e6b746563682e636f6d) |
| 5 | `anchorcoral.heronglade.space` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=anchorcoral.heronglade.space&port=8443&secret=ee251f38427f89013b28f9114a754ee704706574726f766963682e7275) |
| 6 | `22hjh8.masi.ir.he6fhd.ru` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=22hjh8.masi.ir.he6fhd.ru&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 7 | `62.60.184.65` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.65&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 8 | `62.60.184.25` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.25&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 9 | `www.esantion.info` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=www.esantion.info&port=443&secret=00000000000000000000000000000000) |
| 10 | `85.133.196.12` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.12&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 11 | `proxtstar.live` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=proxtstar.live&port=443&secret=eeec15a78c3842e866c302c8526175a68c7975672d6c696e6b2e7275) |
| 12 | `bo0ji.co.uk` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=bo0ji.co.uk&port=443&secret=ddf0eeb0bd9adc4fd4a93994ee3b2a216b) |
| 13 | `195.18.10.204` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=195.18.10.204&port=443&secret=eecBAgABAAfwAwOG4kw63QAAAARueWVrdGFuZXQuY29tZmFyYWthdi5jb212YW4ubmFqdmEuY29t) |
| 14 | `164.68.107.138` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=164.68.107.138&port=8443&secret=dde9ad509a2e191a42fdfbe0374593b0d8) |
| 15 | `62.60.223.60` | `8080` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.223.60&port=8080&secret=104462821249bd7ac519130220c25d09) |
| 16 | `62.60.184.90` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.90&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 17 | `178.105.221.129` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=178.105.221.129&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 18 | `85.133.219.34` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.34&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 19 | `87.248.149.203` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.149.203&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 20 | `172.239.117.48` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=172.239.117.48&port=8443&secret=dd104462821249bd7ac519130220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
