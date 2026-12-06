# 📊 نتایج استخراج: (آخرین بروزرسانی: 03:24 16-09-1405)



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
| 1 | `net88.telehelp.top` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=net88.telehelp.top&port=443&secret=ee64d82259209aa26cf44e9883ccbc15d964726976652e676f6f676c652e636f6d) |
| 2 | `87.248.144.18` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.18&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 3 | `85.133.196.11` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.11&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 4 | `www.afusbansdkfi.info` | `7443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=www.afusbansdkfi.info&port=7443&secret=79e344818749bd7ac519130220c25d09) |
| 5 | `87.248.144.214` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.214&port=8880&secret=dd79e344818749bd7ac519130220c25d09) |
| 6 | `5.222.28.84` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.28.84&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 7 | `logapo72.kelpmoor.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=logapo72.kelpmoor.xyz&port=443&secret=ee2ad112aa3c927eb2ebec44fd1733cc496f7a6f6e2e7275) |
| 8 | `87.248.144.154` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.154&port=8880&secret=dd79e344818749bd7ac519130220c25d09) |
| 9 | `177.85.63.251` | `19180` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=177.85.63.251&port=19180&secret=eee1b9fba9e79d51a6595612f27707bec5676f6f676c652e636f6d) |
| 10 | `5.222.63.181` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.63.181&port=8443&secret=1603010200010001fc030386e24c3add) |
| 11 | `167.233.159.133` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=167.233.159.133&port=8443&secret=dd79e344818749bd7ac519130220c25d09) |
| 12 | `hey.softplodabc.co.uk` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=hey.softplodabc.co.uk&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 13 | `62.238.63.128` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.238.63.128&port=2053&secret=eee321fe5a93ea7ebe35e4aef538b65a83736c6173686e6572642e636f6d) |
| 14 | `dc.ionox.co.uk` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=dc.ionox.co.uk&port=8880&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 15 | `gany40.ashwren.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=gany40.ashwren.xyz&port=8443&secret=ee302cabde68f0b8c57ca48b73072cd27662726f777365722e79616e6465782e7275) |
| 16 | `176.117.107.84` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=176.117.107.84&port=443&secret=aa62c2dfb8d8bb13a0935f31a2255914) |
| 17 | `87.248.149.216` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.149.216&port=8880&secret=dd1603010200010001fc030386e24c3add) |
| 18 | `103.190.233.20` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=103.190.233.20&port=443&secret=ee00000000000000000000000000000000636c6f7564666c6172652e636f6d) |
| 19 | `85.133.196.30` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.30&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 20 | `join-to-maxvpn.maxvpn.me` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=join-to-maxvpn.maxvpn.me&port=443&secret=dda6f7b4e1a9d2bbd17d76fe91a0aa47a2) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
