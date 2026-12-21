# 📊 نتایج استخراج: (آخرین بروزرسانی: 03:02 01-10-1405)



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
| 1 | `194.77.220.206` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=194.77.220.206&port=2096&secret=dd0c54ef4e88ffba2e14c710caeddb90e6) |
| 2 | `ad1.arixo.shop` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ad1.arixo.shop&port=443&secret=eee09f46368021f91b92ad3dea14c7ac896164312e617269786f2e73686f70) |
| 3 | `145.225.77.97` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=145.225.77.97&port=443&secret=eeb1bf2e0d740859f6262c1f21b76c601c636c6f7564666c6172652e636f6d) |
| 4 | `www.afusbansdkfi.info` | `8081` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=www.afusbansdkfi.info&port=8081&secret=EERighJJvXrFGRMCIMJdCQ) |
| 5 | `2.26.76.109` | `3443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=2.26.76.109&port=3443&secret=eeca183721155e2e599158bf934192f2fd326769732e7275) |
| 6 | `45.94.31.240` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=45.94.31.240&port=443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 7 | `62.60.223.25` | `8080` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.223.25&port=8080&secret=104462821249bd7ac519130220c25d09) |
| 8 | `river.dornavolt.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=river.dornavolt.com&port=8443&secret=eef068e3028ec88e7423fef36af345dd5772697665722e646f726e61766f6c742e636f6d) |
| 9 | `91.98.103.237` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.98.103.237&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 10 | `62.60.223.30` | `8080` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.223.30&port=8080&secret=104462821249bd7ac519130220c25d09) |
| 11 | `mohsen.mci.abrdns.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=mohsen.mci.abrdns.com&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 12 | `pine.kestrobyte.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=pine.kestrobyte.com&port=8443&secret=eebb6c6e55a42c1786df22e9ed2433991970696e652e6b657374726f627974652e636f6d) |
| 13 | `62.60.184.17` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.17&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 14 | `85.133.196.11` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.11&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 15 | `amber.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=amber.brenktech.com&port=8443&secret=ee9f58ceb54a574a4997c3d06ae6ae3fa3616d6265722e6272656e6b746563682e636f6d) |
| 16 | `45.94.31.200` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=45.94.31.200&port=443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 17 | `barsik.subaru-volga.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=barsik.subaru-volga.com&port=443&secret=ee04daa35f7150d1d16c43f270c26831086a61726b6f2e6d79726b612e6469676974616c) |
| 18 | `support.infinityhalo.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=support.infinityhalo.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 19 | `209.94.61.107` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=209.94.61.107&port=443&secret=ee74f6feeccaba4ced3c2057328addd5b6636c6f7564666c6172652e636f6d) |
| 20 | `parts.kemerovo.online` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=parts.kemerovo.online&port=443&secret=ee1111222233334444555566667777888874342e6d79726b612e6469676974616c) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
