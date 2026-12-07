# 📊 نتایج استخراج: (آخرین بروزرسانی: 01:58 17-09-1405)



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
| 1 | `87.248.144.213` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.213&port=8880&secret=3XnjRIGHSb16xRkTAiDCXQk) |
| 2 | `host.maheno.me.uk` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=host.maheno.me.uk&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 3 | `proxy.foriran.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=proxy.foriran.co.uk&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 4 | `176.117.107.179` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=176.117.107.179&port=443&secret=dd27729feca8dbcd8008c3fa4f12d92793) |
| 5 | `all-internets.ir.yplkmbcyu.info` | `88` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=all-internets.ir.yplkmbcyu.info&port=88&secret=ee0000f00f0f775555fffffff5006e2e697374617469632e666172616b61762e636f6d) |
| 6 | `87.248.144.154` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.154&port=8880&secret=3XnjRIGHSb16xRkTAiDCXQk) |
| 7 | `proxtstar.live` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=proxtstar.live&port=443&secret=eeec15a78c3842e866c302c8526175a68c7975672d6c696e6b2e7275) |
| 8 | `melli.sincevidaokthen.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=melli.sincevidaokthen.co.uk&port=8443&secret=838619267a919dacbdef5e65f34a1043) |
| 9 | `n391810.tidalcache.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=n391810.tidalcache.com&port=443&secret=ee5c89ab20266ce759f96a0745b63d7cdf656467652e746964616c63616368652e636f6d) |
| 10 | `87.248.149.212` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.149.212&port=8880&secret=3XnjRIGHSb16xRkTAiDCXQk) |
| 11 | `po.lock1.app` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=po.lock1.app&port=443&secret=ee1c770940ea7b3d67be7ecd6e24b8ca54706574726f766963682e7275) |
| 12 | `85.133.200.230` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.230&port=443&secret=dd79e344818749bd7ac519130220c25d09) |
| 13 | `5.222.17.103` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.17.103&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 14 | `87.248.149.219` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.149.219&port=8880&secret=dd1603010200010001fc030386e24c3add) |
| 15 | `www.esantion.info` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=www.esantion.info&port=443&secret=00000000000000000000000000000000) |
| 16 | `proxy.irmnets.com` | `4366` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=proxy.irmnets.com&port=4366&secret=dd79e344818749bd7ac519130220c25d09) |
| 17 | `85.133.219.24` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.24&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 18 | `87.248.144.156` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.156&port=8880&secret=3RBEYoISSb16xRkTAiDCXQk) |
| 19 | `62.238.74.139` | `22` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.238.74.139&port=22&secret=00000000000000000000000000000000) |
| 20 | `85.133.219.14` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.14&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
