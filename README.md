# 📊 نتایج استخراج: (آخرین بروزرسانی: 03:01 19-09-1405)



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
| 1 | `petal.heronglade.space` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=petal.heronglade.space&port=8443&secret=ee251f38427f89013b28f9114a754ee704786170692e6f7a6f6e2e7275) |
| 2 | `87.248.149.215` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.149.215&port=8880&secret=dd1603010200010001fc030386e24c3add) |
| 3 | `87.248.144.191` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.191&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 4 | `85.133.199.20` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.20&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 5 | `134.209.179.191` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=134.209.179.191&port=443&secret=eed47c55c3c8a7d3e27f361602410b6a583133342d3230392d3137392d3139312e73736c69702e696f) |
| 6 | `5.222.77.55` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.77.55&port=8443&secret=1603010200010001fc030386e24c3add) |
| 7 | `87.248.149.45` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.149.45&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 8 | `193.23.212.107` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=193.23.212.107&port=443&secret=ee4de8688eb87423566f7282cf0fa95452617669746f2e7275) |
| 9 | `lily.heronglade.space` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=lily.heronglade.space&port=443&secret=ee69ddd419c3b2269c2959013a2265f734786170692e6f7a6f6e2e7275) |
| 10 | `im.dumaniltd.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=im.dumaniltd.co.uk&port=8443&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 11 | `server.api.mur-mur.cv` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=server.api.mur-mur.cv&port=443&secret=1603010200010001fc030386e24c3add) |
| 12 | `87.248.144.151` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.151&port=8880&secret=dd1603010200010001fc030386e24c3add) |
| 13 | `85.133.196.11` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.11&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 14 | `angelvpn.angelmh.cv` | `1444` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=angelvpn.angelmh.cv&port=1444&secret=cbc75c23699b158e63d865fb44ac47d8) |
| 15 | `quartzviolet.sorrelbay.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=quartzviolet.sorrelbay.xyz&port=8443&secret=eef5ee6a178ac47a38df0cf8dbb619d5f46f7a6f6e2e7275) |
| 16 | `89.108.71.59` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=89.108.71.59&port=443&secret=ee00d85706e58f9b5ead3b6c8a08d984df636c6f75642e6d61696c2e7275) |
| 17 | `premium.speed-benz.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=premium.speed-benz.co.uk&port=8443&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 18 | `samecore.sincevidaokthen.co.uk` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=samecore.sincevidaokthen.co.uk&port=443&secret=ca2a359591ad2004613c455c1f4d8d90) |
| 19 | `m3.badwwiwn.win` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=m3.badwwiwn.win&port=443&secret=eeaa3dafa086fdedb3ba008f1d59a24f7a6d61782e7275) |
| 20 | `premium.speed-benz.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=premium.speed-benz.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
