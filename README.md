# 📊 نتایج استخراج: (آخرین بروزرسانی: 21:01 08-10-1405)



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
| 1 | `prismjasmine.sorrelbay.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=prismjasmine.sorrelbay.xyz&port=443&secret=ee786a515d6869b7b08befd1e6e78fe60c6f7a6f6e2e7275) |
| 2 | `178.105.221.129` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=178.105.221.129&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 3 | `web.mtp-roto.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=web.mtp-roto.info&port=8443&secret=104462821249bd7ac519130220c8dd09) |
| 4 | `62.60.184.104` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.104&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 5 | `ifb.opik.net` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ifb.opik.net&port=8443&secret=eedb3e1787785c25fb3dafd0daf9ad02196966622e6f70696b2e6e6574) |
| 6 | `p6.ir.ir.ir.meli-n12.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=p6.ir.ir.ir.meli-n12.info&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 7 | `62.60.184.108` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.108&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 8 | `62.60.184.95` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.95&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 9 | `85.133.219.143` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.143&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 10 | `62.60.184.231` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.231&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 11 | `167.233.188.82` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=167.233.188.82&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 12 | `megaconnect.click` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=megaconnect.click&port=443&secret=eeec15a78c3842e866c302c8526175a68c7975672d6c696e6b2e7275) |
| 13 | `87.248.144.81` | `2083` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.81&port=2083&secret=79e344818749bd7ac519130220c25d09) |
| 14 | `62.60.184.217` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.217&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 15 | `novii-god.subaru-volga.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=novii-god.subaru-volga.com&port=443&secret=ee111122223333848e2acc2b5f07f9e7e6626f67617479722e6b656d65726f766f2e6f6e6c696e65) |
| 16 | `62.60.223.30` | `8080` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.223.30&port=8080&secret=EERighJJvXrFGRMCIMJdCQ) |
| 17 | `85.133.224.135` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.224.135&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 18 | `oceansail.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=oceansail.valencaroast.com&port=8443&secret=ee930f828335e7d5b9230f423732a514826f6365616e7361696c2e76616c656e6361726f6173742e636f6d) |
| 19 | `87.248.144.90` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.90&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 20 | `135.181.74.183` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=135.181.74.183&port=443&secret=dd79e7010200010007f0030386e24c3add) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
