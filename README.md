# 📊 نتایج استخراج: (آخرین بروزرسانی: 09:01 01-10-1405)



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
| 1 | `109.70.74.120` | `8882` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=109.70.74.120&port=8882&secret=eea46ad9a195755aa9285cd421a93ccaae7777772e636c6f7564666c6172652e636f6d) |
| 2 | `www.mangom-kangom.info` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=www.mangom-kangom.info&port=443&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 3 | `79.137.196.223` | `1443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=1443&secret=eeee52288a1c9bf20ef3423488f8418c3f087777772e636c6f7564666c6172652e636f6d) |
| 4 | `amber.dornavolt.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=amber.dornavolt.com&port=8443&secret=ee4b0c7ce22fbf78a95e1beee3435aed6a616d6265722e646f726e61766f6c742e636f6d) |
| 5 | `193.23.212.114` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=193.23.212.114&port=443&secret=eefd7fd1e8f728bad75c6c2cbf71854a52786170692e6f7a6f6e2e7275) |
| 6 | `44418.ir.meli-n13.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=44418.ir.meli-n13.info&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 7 | `85.133.196.65` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.65&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 8 | `cover.hono.mrdatac.ir` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=cover.hono.mrdatac.ir&port=443&secret=1690010222018701fc030386e36c4bdd) |
| 9 | `5.222.245.229` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.245.229&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 10 | `2.26.76.109` | `3443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=2.26.76.109&port=3443&secret=eeca183721155e2e599158bf934192f2fd326769732e7275) |
| 11 | `3333.ir.ir.ir.meli-n12.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=3333.ir.ir.ir.meli-n12.info&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 12 | `anchorpolar.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=anchorpolar.brenktech.com&port=8443&secret=ee4221a81a2d7e2b542772a118adcd18e9616e63686f72706f6c61722e6272656e6b746563682e636f6d) |
| 13 | `oasissapphire.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=oasissapphire.brenktech.com&port=8443&secret=ee801b67c6a7ac77c031e32ba25b8381006f6173697373617070686972652e6272656e6b746563682e636f6d) |
| 14 | `85.133.199.131` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.131&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 15 | `embercrystal.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=embercrystal.valencaroast.com&port=8443&secret=ee375ea1c51c7006b9c3276f31e9f792b2656d6265726372797374616c2e76616c656e6361726f6173742e636f6d) |
| 16 | `85.133.196.35` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.35&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 17 | `62.60.223.25` | `8080` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.223.25&port=8080&secret=104462821249bd7ac519130220c25d09) |
| 18 | `62.60.223.15` | `8080` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.223.15&port=8080&secret=EERighJJvXrFGRMCIMJdCQ) |
| 19 | `5.222.113.249` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.113.249&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 20 | `iq2.edu2iq.net` | `25565` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=iq2.edu2iq.net&port=25565&secret=a4d9c2e8b1f6037ea5c8d4b29f1e6a0c) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
