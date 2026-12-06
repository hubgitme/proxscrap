# 📊 نتایج استخراج: (آخرین بروزرسانی: 09:01 15-09-1405)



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
| 1 | `manginess.northwestern.pimple.teleseryestv.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=manginess.northwestern.pimple.teleseryestv.com&port=443&secret=eec6d0feff492259e8e6b8e2bd223b63b0647a656e2e7275) |
| 2 | `209.94.60.170` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=209.94.60.170&port=443&secret=ee3db86f433b3aeb5c115185432b0ca1db636c6f7564666c6172652e636f6d) |
| 3 | `87.248.144.151` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.151&port=8880&secret=3RYDAQIAAQAB_AMDhuJMOt0) |
| 4 | `87.248.144.222` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.222&port=8880&secret=dd1603010200010001fc030386e24c3add) |
| 5 | `87.248.144.167` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.167&port=8880&secret=3RYDAQIAAQAB_AMDhuJMOt0) |
| 6 | `167.233.158.211` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=167.233.158.211&port=443&secret=ee75697eb1d5af1c6eeef31a41ccf7d77369722e70726f61736973742e636c) |
| 7 | `jhndoes.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=jhndoes.co.uk&port=8443&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 8 | `5.75.221.100` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.75.221.100&port=443&secret=dd6c7ac46da1c722611dbbe0601a3ef6a4) |
| 9 | `65.109.98.213` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=65.109.98.213&port=443&secret=dd79e7010200010007f0030386e24c3add) |
| 10 | `for-iran.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=for-iran.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 11 | `88.99.211.15` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=88.99.211.15&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 12 | `lok1atomi.pr.deampro.pw` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=lok1atomi.pr.deampro.pw&port=443&secret=ee85e36b1fea9add1b2b9de8996259df0f662d70312d733031352d3934356139666164653832312d3162623736356263333438612e6c6f6b3161746f6d692e70722e6465616d70726f2e7077) |
| 13 | `85.133.219.13` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.13&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 14 | `87.248.149.203` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.149.203&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 15 | `5.222.17.103` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.17.103&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 16 | `5.222.20.186` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.20.186&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 17 | `jadid.zhigool.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=jadid.zhigool.co.uk&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 18 | `avataro.8keymond.site` | `9988` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=avataro.8keymond.site&port=9988&secret=10400103324995b07c030386e886e7f1) |
| 19 | `baran.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=baran.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 20 | `87.248.144.159` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.159&port=8880&secret=3RYDAQIAAQAB_AMDhuJMOt0) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
