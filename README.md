# 📊 نتایج استخراج: (آخرین بروزرسانی: 16:58 01-10-1405)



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
| 1 | `85.133.199.132` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.132&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 2 | `kvas.kemerovo.online` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=kvas.kemerovo.online&port=8443&secret=ee888877776666555544443333222211117474322e6d79726b612e6469676974616c) |
| 3 | `heathbrook.dornavolt.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=heathbrook.dornavolt.com&port=443&secret=eea4e91b0e8b6fd4dda0196cfbd4224f7d686561746862726f6f6b2e646f726e61766f6c742e636f6d) |
| 4 | `trailquill.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=trailquill.valencaroast.com&port=8443&secret=ee930f828335e7d5b9230f423732a51482747261696c7175696c6c2e76616c656e6361726f6173742e636f6d) |
| 5 | `4475.masi.ir.he6fhd.ru` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=4475.masi.ir.he6fhd.ru&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 6 | `plum.dornavolt.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=plum.dornavolt.com&port=8443&secret=eeacef3237ee0e341cde2b41542daced31706c756d2e646f726e61766f6c742e636f6d) |
| 7 | `hey.mamadkhatar.com` | `2058` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=hey.mamadkhatar.com&port=2058&secret=eefc799aa05d09d0fc7162bf0ddd880d5c6865792e6d616d61646b68617461722e636f6d) |
| 8 | `62.60.223.60` | `8080` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.223.60&port=8080&secret=104462821249bd7ac519130220c25d09) |
| 9 | `79.137.196.223` | `16443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=16443&secret=ee64cb94437cedd507cf9c4d83fbc229287777772e636c6f7564666c6172652e636f6d) |
| 10 | `mobile.prxtg.top` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=mobile.prxtg.top&port=443&secret=ee8ae40a2aa7554a058f3340b6449e4e666d6f62696c652e70727874672e746f70) |
| 11 | `oak.tarvenlogic.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=oak.tarvenlogic.com&port=8443&secret=eeef8977bfcab84465b324fadc0fd99bd86f616b2e74617276656e6c6f6769632e636f6d) |
| 12 | `65.109.98.231` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=65.109.98.231&port=443&secret=dd79e7010200010007f0030386e24c3add) |
| 13 | `aldermeadow.brenktech.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=aldermeadow.brenktech.com&port=443&secret=ee3d8ba8401e491a8776436118cc34bee8616c6465726d6561646f772e6272656e6b746563682e636f6d) |
| 14 | `85.133.219.41` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.41&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 15 | `alderridge.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=alderridge.brenktech.com&port=8443&secret=eeef8977bfcab84465b324fadc0fd99bd8616c64657272696467652e6272656e6b746563682e636f6d) |
| 16 | `62.60.184.60` | `2083` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.60&port=2083&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 17 | `91.98.110.59` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.98.110.59&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 18 | `62.60.184.116` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.116&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 19 | `62.60.223.40` | `8080` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.223.40&port=8080&secret=104462821249bd7ac519130220c25d09) |
| 20 | `85.133.196.10` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.10&port=8443&secret=104462821249bd7ac519130220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
