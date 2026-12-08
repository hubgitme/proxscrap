# 📊 نتایج استخراج: (آخرین بروزرسانی: 15:01 17-09-1405)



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
| 1 | `87.248.144.191` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.191&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 2 | `87.248.144.151` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.151&port=8880&secret=dd1603010200010001fc030386e24c3add) |
| 3 | `objectpeak.org` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=objectpeak.org&port=443&secret=ee15d9244d7aa802e81b1736133fe059c5686f66662e7275) |
| 4 | `5.253.233.162` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.253.233.162&port=8443&secret=81e8db153330e0f95efa3a015d597f34) |
| 5 | `87.248.149.215` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.149.215&port=8880&secret=3RYDAQIAAQAB_AMDhuJMOt0) |
| 6 | `85.133.200.154` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.154&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 7 | `dpi.esantion.info` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=dpi.esantion.info&port=443&secret=00000000000000000000000000000000) |
| 8 | `79.137.196.223` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=2053&secret=eeee1701dff011da0ee1313d584fc565187777772e636c6f7564666c6172652e636f6d) |
| 9 | `152.237.230.90` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=152.237.230.90&port=443&secret=eec116caf7129f45c7f7785f9c610542c97570646174652e6d6963726f736f66742e636f6d) |
| 10 | `87.248.144.220` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.220&port=8880&secret=dd104462821249bd7ac519130220c25d09) |
| 11 | `209.94.60.170` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=209.94.60.170&port=443&secret=ee3db86f433b3aeb5c115185432b0ca1db636c6f7564666c6172652e636f6d) |
| 12 | `api.com.mur-mur.cv` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=api.com.mur-mur.cv&port=443&secret=1603010200010001fc030386e24c3add) |
| 13 | `138.201.223.110` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=138.201.223.110&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 14 | `87.248.144.221` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.221&port=8880&secret=3RYDAQIAAQAB_AMDhuJMOt0) |
| 15 | `85.133.200.237` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.237&port=443&secret=dd1603010200010001fc030386e24c3add) |
| 16 | `ext.telehelp.top` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ext.telehelp.top&port=443&secret=eeee6346afab025548078bd2a057243f0f64726976652e676f6f676c652e636f6d) |
| 17 | `62.238.63.128` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.238.63.128&port=2053&secret=eee321fe5a93ea7ebe35e4aef538b65a83736c6173686e6572642e636f6d) |
| 18 | `85.133.200.249` | `1234` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.249&port=1234&secret=ee1603010200010001fc030386e24c3add63646e2e79656b74616e65742e636f6d) |
| 19 | `77.42.59.198` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=77.42.59.198&port=443&secret=ee1a499af9a7a18282da82e30714402e15706c61792e676f6f676c652e636f6d) |
| 20 | `nocloudnew.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=nocloudnew.co.uk&port=8443&secret=eeNEgYdJvXrFGRMCIMJdCQ) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
