# 📊 نتایج استخراج: (آخرین بروزرسانی: 14:59 28-09-1405)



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
| 1 | `145.225.77.90` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=145.225.77.90&port=443&secret=eece6599c258292367a808bd07e165e492636c6f7564666c6172652e636f6d) |
| 2 | `api.esantion.info` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=api.esantion.info&port=443&secret=00000000000000000000000000000000) |
| 3 | `apple.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=apple.brenktech.com&port=8443&secret=ee4221a81a2d7e2b542772a118adcd18e96170706c652e6272656e6b746563682e636f6d) |
| 4 | `rubysage.heronglade.space` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=rubysage.heronglade.space&port=8443&secret=eeea1640a7b0b4eadad9281c30f4b42ca8786170692e6f7a6f6e2e7275) |
| 5 | `cdn.donttouchmeon.com` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=cdn.donttouchmeon.com&port=2053&secret=ee73e27ec7015b3362e0912f9fdf25db4463646e2e646f6e74746f7563686d656f6e2e636f6d) |
| 6 | `94.237.55.254` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=94.237.55.254&port=443&secret=ee46df10bc2c2857f92819ddbdbdc7fde8636c6f7564666c6172652e636f6d) |
| 7 | `im.dumaniltd.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=im.dumaniltd.co.uk&port=8443&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 8 | `5.222.105.239` | `47381` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.105.239&port=47381&secret=e7efc030e66ba2424ef4a5ab07f15e04) |
| 9 | `stone.kelpmoor.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=stone.kelpmoor.xyz&port=8443&secret=eed5161be1ae90c584bb84ebd70115a9de62726f777365722e79616e6465782e7275) |
| 10 | `62.60.184.65` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.65&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 11 | `62.60.184.230` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.230&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 12 | `31.77.138.188` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=31.77.138.188&port=443&secret=ee980ee0d4b2127251ac810ac0c99d808a72752d63646e2d63616368652e636f6d) |
| 13 | `146.103.43.30` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=146.103.43.30&port=8443&secret=ee3bacb290147085c626fe034e1efcd49d7777772e676f6f676c652e636f6d) |
| 14 | `nocloudnew.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=nocloudnew.co.uk&port=8443&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 15 | `85.133.219.11` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.11&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 16 | `www.mtp-roto.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=www.mtp-roto.info&port=8443&secret=104462821249bd7ac519130220c8dd09) |
| 17 | `baypath.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=baypath.valencaroast.com&port=8443&secret=eec8c59c69280e0bb57e5f4e90cbf7c876626179706174682e76616c656e6361726f6173742e636f6d) |
| 18 | `62.60.184.63` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.63&port=2053&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 19 | `79.137.196.223` | `4443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=4443&secret=eeee4026e99e99216664b0cb156da676d7707777772e636c6f7564666c6172652e636f6d) |
| 20 | `tulippalm.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=tulippalm.brenktech.com&port=8443&secret=ee9f58ceb54a574a4997c3d06ae6ae3fa374756c697070616c6d2e6272656e6b746563682e636f6d) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
