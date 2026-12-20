# 📊 نتایج استخراج: (آخرین بروزرسانی: 09:01 29-09-1405)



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
| 1 | `62.60.184.22` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.22&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 2 | `cosmos.kelpmoor.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=cosmos.kelpmoor.xyz&port=443&secret=eef5ee6a178ac47a38df0cf8dbb619d5f4617669746f2e7275) |
| 3 | `212.24.100.75` | `8080` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=212.24.100.75&port=8080&secret=847e320cf906b3a05b170812d38948a1) |
| 4 | `85.133.199.194` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.194&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 5 | `62.60.184.220` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.220&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 6 | `85.133.196.70` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.70&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 7 | `matrixxx.vip` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=matrixxx.vip&port=443&secret=eed0c83b444210a4302be4b1fe17714d4e6d617472697878782e766970) |
| 8 | `borujerd-tehran-esfahan.miandoabs.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=borujerd-tehran-esfahan.miandoabs.info&port=8443&secret=1603010200010001fc030386e24c3add) |
| 9 | `river.ostrelcraft.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=river.ostrelcraft.com&port=443&secret=ee0d26252934bc51c462b3ff58e0fe53ce72697665722e6f737472656c63726166742e636f6d) |
| 10 | `plum.dornavolt.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=plum.dornavolt.com&port=8443&secret=eeacef3237ee0e341cde2b41542daced31706c756d2e646f726e61766f6c742e636f6d) |
| 11 | `5.222.111.234` | `44300` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.111.234&port=44300&secret=88e462779949db7ec888130660c40c77) |
| 12 | `87.248.144.188` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.188&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 13 | `62.60.184.22` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.22&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 14 | `87.248.144.40` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.40&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 15 | `94.237.55.254` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=94.237.55.254&port=443&secret=ee46df10bc2c2857f92819ddbdbdc7fde8636c6f7564666c6172652e636f6d) |
| 16 | `3etare.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=3etare.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 17 | `62.60.184.100` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.100&port=2053&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 18 | `85.133.219.35` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.35&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 19 | `for-iran.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=for-iran.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 20 | `soheil.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=soheil.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
