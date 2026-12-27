# 📊 نتایج استخراج: (آخرین بروزرسانی: 16:09 06-10-1405)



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
| 1 | `65.109.184.171` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=65.109.184.171&port=443&secret=eed4a3eba2048f3cca4da991e0e4707ba3636c6f7564636f6e766572742e636f6d) |
| 2 | `194.120.230.120` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=194.120.230.120&port=443&secret=dd79e7010200010007f0030386e24c3add) |
| 3 | `62.60.184.235` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.235&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 4 | `62.60.184.195` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.195&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 5 | `62.60.184.192` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.192&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 6 | `87.248.144.142` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.142&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 7 | `79.137.196.223` | `17443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=17443&secret=ee619628651747706ea93bfbd344ba3fc17777772e636c6f7564666c6172652e636f6d) |
| 8 | `birchpath.dornavolt.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=birchpath.dornavolt.com&port=8443&secret=eea4e91b0e8b6fd4dda0196cfbd4224f7d6269726368706174682e646f726e61766f6c742e636f6d) |
| 9 | `62.60.184.13` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.13&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 10 | `85.133.219.131` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.131&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 11 | `proxy.foriran.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=proxy.foriran.co.uk&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 12 | `62.60.184.204` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.204&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 13 | `shoes.golgoli2.co.uk` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=shoes.golgoli2.co.uk&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 14 | `62.60.184.100` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.100&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 15 | `62.60.184.63` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.63&port=2053&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 16 | `62.60.184.209` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.209&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 17 | `62.60.184.226` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.226&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 18 | `62.60.184.210` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.210&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 19 | `185.19.40.56` | `4455` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=185.19.40.56&port=4455&secret=dd104462821249bd7ac519130220c25d09) |
| 20 | `lemonzephyr.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=lemonzephyr.brenktech.com&port=8443&secret=eecac99ecf849825c59b9dcad58c449cd86c656d6f6e7a65706879722e6272656e6b746563682e636f6d) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
