# 📊 نتایج استخراج: (آخرین بروزرسانی: 01:04 28-09-1405)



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
| 1 | `185.19.40.56` | `4455` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=185.19.40.56&port=4455&secret=dd104462821249bd7ac519130220c25d09) |
| 2 | `333333333333333333333333333.com` | `47381` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=333333333333333333333333333.com&port=47381&secret=e7efc030e66ba2424ef4a5ab07f15e04) |
| 3 | `apple.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=apple.brenktech.com&port=8443&secret=ee4221a81a2d7e2b542772a118adcd18e96170706c652e6272656e6b746563682e636f6d) |
| 4 | `193.23.212.77` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=193.23.212.77&port=443&secret=dd616cf892574b078aab3f73e63b8b7df4) |
| 5 | `176.98.181.232` | `444` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=176.98.181.232&port=444&secret=bbadf65cfea24fd89cdb7a158f04be41) |
| 6 | `145.225.77.97` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=145.225.77.97&port=443&secret=eeb1bf2e0d740859f6262c1f21b76c601c636c6f7564666c6172652e636f6d) |
| 7 | `51.158.202.65` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=51.158.202.65&port=443&secret=083fe0c452e2407d835537872f097c54) |
| 8 | `79.137.196.223` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=443&secret=eeee525b778775d1c3b1e2beb8af08e2017777772e636c6f7564666c6172652e636f6d) |
| 9 | `proxy.vpncitadel.id` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=proxy.vpncitadel.id&port=443&secret=04a421876006fc121651796f14540455) |
| 10 | `maplecherry.heronglade.space` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=maplecherry.heronglade.space&port=8443&secret=ee0b9d1429d658f24858b7e21f0f7a6871706574726f766963682e7275) |
| 11 | `anchorpolar.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=anchorpolar.brenktech.com&port=8443&secret=ee4221a81a2d7e2b542772a118adcd18e9616e63686f72706f6c61722e6272656e6b746563682e636f6d) |
| 12 | `65.21.227.204` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=65.21.227.204&port=443&secret=3XnnAQIAAQAH8AMDhuJMOt0) |
| 13 | `download.antenna-mzt.live` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=download.antenna-mzt.live&port=443&secret=ee1c6761642b274970692424d6ee5dc05e646f776e6c6f61642e616e74656e6e612d6d7a742e6c697665) |
| 14 | `62.60.184.120` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.120&port=2053&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 15 | `azure.kelpmoor.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=azure.kelpmoor.xyz&port=443&secret=eee2c5518fbe2912afd486461741874a54617a7572652e6b656c706d6f6f722e78797a) |
| 16 | `habib-lisanser.browncolor.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=habib-lisanser.browncolor.info&port=8443&secret=1603010200010001fc030386e24c3add) |
| 17 | `85.133.199.193` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.193&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 18 | `85.133.200.154` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.154&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 19 | `paydar.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=paydar.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 20 | `209.50.62.158` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=209.50.62.158&port=443&secret=ee3db86f433b3aeb5c115185432b0ca1db636c6f7564666c6172652e636f6d) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
