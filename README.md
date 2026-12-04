# 📊 نتایج استخراج: (آخرین بروزرسانی: 01:49 14-09-1405)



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
| 1 | `m3.badwwiwn.win` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=m3.badwwiwn.win&port=443&secret=eeaa3dafa086fdedb3ba008f1d59a24f7a6d61782e7275) |
| 2 | `static.b-telega.shop` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=static.b-telega.shop&port=443&secret=eec9f4da3fdfbfccdb13cd63d487b4804273746f72652e737465616d706f77657265642e636f6d) |
| 3 | `212.147.224.48` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=212.147.224.48&port=443&secret=ee3b9a998f2ec77129e5e848ca059edaf8636c6f7564666c6172652e636f6d) |
| 4 | `https-dns.dnstls.info` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=https-dns.dnstls.info&port=443&secret=79e344818749bd7ac519130220c25d09) |
| 5 | `5.222.28.84` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.28.84&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 6 | `37.27.244.185` | `7443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=37.27.244.185&port=7443&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 7 | `mt.add.vg` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=mt.add.vg&port=443&secret=94556c07f32d7b515d1340dc9abc394c) |
| 8 | `167.235.128.85` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=167.235.128.85&port=443&secret=dddccf216b15975abd2ef0243d1f3723c0) |
| 9 | `webo-cloud.reglator-co.space` | `1919` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=webo-cloud.reglator-co.space&port=1919&secret=ec742282124f04d318551341ead76457) |
| 10 | `194.120.230.120` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=194.120.230.120&port=443&secret=dd79e7010200010007f0030386e24c3add) |
| 11 | `89.251.9.189` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=89.251.9.189&port=443&secret=ee1a8d4c7b70e219e1dc5262c905dca665707833352e7361666573656c6c65722e6972) |
| 12 | `jadaid.pspro9.co.uk` | `4455` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=jadaid.pspro9.co.uk&port=4455&secret=dd104462821249bd7ac519130220c25d09) |
| 13 | `172.65.102.86` | `25565` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=172.65.102.86&port=25565&secret=79e344818749bd7ac519130220c25d09) |
| 14 | `91.107.182.41` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.107.182.41&port=8443&secret=dd79e344818749bd7ac519130220c25d09) |
| 15 | `team-daemi.barekatbashe.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=team-daemi.barekatbashe.info&port=8443&secret=1603010200010001fc030386e24c3add) |
| 16 | `kvas.kemerovo.online` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=kvas.kemerovo.online&port=8443&secret=ee888877776666555544443333222211117474322e6d79726b612e6469676974616c) |
| 17 | `87.248.144.155` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.155&port=8880&secret=3RYDAQIAAQAB_AMDhuJMOt0) |
| 18 | `shahi.shambelile.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=shahi.shambelile.co.uk&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 19 | `91.107.172.243` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.107.172.243&port=8443&secret=dd79e344818749bd7ac519130220c25d09) |
| 20 | `88.99.211.15` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=88.99.211.15&port=8443&secret=104462821249bd7ac519130220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
