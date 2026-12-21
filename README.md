# 📊 نتایج استخراج: (آخرین بروزرسانی: 09:01 30-09-1405)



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
| 1 | `fablegarden.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=fablegarden.valencaroast.com&port=8443&secret=ee18d6f7408c9eaba7ad56afaa88c4de0c6661626c6567617264656e2e76616c656e6361726f6173742e636f6d) |
| 2 | `142.132.160.172` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=142.132.160.172&port=8880&secret=dd104462821249bd7ac519130220c25d09) |
| 3 | `baypath.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=baypath.valencaroast.com&port=8443&secret=eec8c59c69280e0bb57e5f4e90cbf7c876626179706174682e76616c656e6361726f6173742e636f6d) |
| 4 | `violetaspen24.kozow.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=violetaspen24.kozow.com&port=8443&secret=dd10f459ef33bc435b640b639bada97438) |
| 5 | `85.133.196.50` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.50&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 6 | `85.133.219.41` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.41&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 7 | `146.103.43.30` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=146.103.43.30&port=8443&secret=ee3bacb290147085c626fe034e1efcd49d7777772e676f6f676c652e636f6d) |
| 8 | `dpi.esantion.info` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=dpi.esantion.info&port=443&secret=00000000000000000000000000000000) |
| 9 | `apple.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=apple.brenktech.com&port=8443&secret=ee4221a81a2d7e2b542772a118adcd18e96170706c652e6272656e6b746563682e636f6d) |
| 10 | `45.94.31.240` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=45.94.31.240&port=443&secret=104462821249bd7ac519130220c25d09) |
| 11 | `3.144.37.1` | `7891` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=3.144.37.1&port=7891&secret=ddf8f3b96d9f797eb13cd9896becd8d28a) |
| 12 | `85.133.196.65` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.65&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 13 | `62.60.184.14` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.14&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 14 | `amber.dornavolt.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=amber.dornavolt.com&port=8443&secret=eeacef3237ee0e341cde2b41542daced31616d6265722e646f726e61766f6c742e636f6d) |
| 15 | `winterdawn.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=winterdawn.brenktech.com&port=8443&secret=ee6ae8adf60187af83ce29aca6176506a577696e7465726461776e2e6272656e6b746563682e636f6d) |
| 16 | `topaz.kelpmoor.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=topaz.kelpmoor.xyz&port=8443&secret=eef5ee6a178ac47a38df0cf8dbb619d5f46f7a6f6e2e7275) |
| 17 | `85.133.219.40` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.40&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 18 | `85.133.219.15` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.15&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 19 | `cherrylark.heronglade.space` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=cherrylark.heronglade.space&port=443&secret=eeb682303bbbaf9f694c76300ce2b0f0b9786170692e6f7a6f6e2e7275) |
| 20 | `87.248.144.81` | `2083` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.81&port=2083&secret=79e344818749bd7ac519130220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
