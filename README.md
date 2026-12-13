# 📊 نتایج استخراج: (آخرین بروزرسانی: 21:01 22-09-1405)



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
| 1 | `88.99.211.3` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=88.99.211.3&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 2 | `slatebay.ashwren.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=slatebay.ashwren.xyz&port=443&secret=ee4744890f29a9d82cf4673d7fed152ea06f7a6f6e2e7275) |
| 3 | `87.248.149.213` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.149.213&port=8880&secret=dd79e344818749bd7ac519130220c25d09) |
| 4 | `185.126.237.143` | `4455` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=185.126.237.143&port=4455&secret=dd104462821249bd7ac519130220c25d09) |
| 5 | `85.133.219.20` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.20&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 6 | `arborlavender.heronglade.space` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=arborlavender.heronglade.space&port=443&secret=ee6fadbef58a18996e50991bf44461d55f706574726f766963682e7275) |
| 7 | `sefid.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=sefid.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 8 | `188.212.97.236` | `17161` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=188.212.97.236&port=17161&secret=ee4caeb661543207864e8205bf0aaceb3b7777772e636c6f7564666c6172652e636f6d) |
| 9 | `188.40.68.147` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=188.40.68.147&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 10 | `ccc.horizon555.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ccc.horizon555.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 11 | `finch.heronglade.space` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=finch.heronglade.space&port=8443&secret=ee7b7ab3da1b1cf3dad8b26b452df3ba82706574726f766963682e7275) |
| 12 | `77z.telehelp.top` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=77z.telehelp.top&port=443&secret=ee35888c63447fbe850611413ae180958f37377a2e74656c6568656c702e746f70) |
| 13 | `85.133.200.121` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.121&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 14 | `45.56.72.215` | `4366` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=45.56.72.215&port=4366&secret=dd344818749bd7ac519130220c25d09000) |
| 15 | `185.48.251.111` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=185.48.251.111&port=443&secret=dd3734eba41c93d0154af5016413b6a00e) |
| 16 | `87.248.144.212` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.212&port=8880&secret=dd79e344818749bd7ac519130220c25d09) |
| 17 | `iran.ir.rotinwest.com` | `8770` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=iran.ir.rotinwest.com&port=8770&secret=10400103324995b07c030386e886e7f1) |
| 18 | `62.60.184.24` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.24&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 19 | `opalautumn.ashwren.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=opalautumn.ashwren.xyz&port=8443&secret=ee35b77f4185bde986b7b7eb06888207b66f70616c617574756d6e2e6173687772656e2e78797a) |
| 20 | `85.133.200.121` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.121&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
