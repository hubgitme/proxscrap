# 📊 نتایج استخراج: (آخرین بروزرسانی: 00:41 11-10-1405)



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
| 1 | `66.187.6.244` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=66.187.6.244&port=8443&secret=eed6d155dc3f345d60f8dfd04fd23d003b646c2e676f6f676c652e636f6d) |
| 2 | `crust.lanternloaf.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=crust.lanternloaf.com&port=8443&secret=ee4717fc62204565bed96635e6dedec6df6865617468706174682e646f726e61766f6c742e636f6d) |
| 3 | `dvsgs8o.ir.meli-n13.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=dvsgs8o.ir.meli-n13.info&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 4 | `delta.heronglade.space` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=delta.heronglade.space&port=8443&secret=ee251f38427f89013b28f9114a754ee704706574726f766963682e7275) |
| 5 | `212.108.98.7` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=212.108.98.7&port=443&secret=dd1603010200010001fc030386e24c3add) |
| 6 | `213.207.241.26` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=213.207.241.26&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 7 | `85.133.200.48` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.48&port=8880&secret=dd1603010200010001fc030386e24c3add) |
| 8 | `scofield.iaubpanel.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=scofield.iaubpanel.info&port=8443&secret=1603010200010001fc030386e24c3add) |
| 9 | `62.60.184.145` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.145&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 10 | `85.133.200.133` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.133&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 11 | `85.133.200.132` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.132&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 12 | `92.246.87.242` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=92.246.87.242&port=443&secret=dd79e7010200010007f0030386e24c3add) |
| 13 | `62.60.223.55` | `8080` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.223.55&port=8080&secret=104462821249bd7ac519130220c25d09) |
| 14 | `ariobarzanes.ir.igakwvwa.info` | `7443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ariobarzanes.ir.igakwvwa.info&port=7443&secret=79e344818749bd7ac519130220c25d09) |
| 15 | `212.108.98.10` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=212.108.98.10&port=443&secret=dd1603010200010001fc030386e24c3add) |
| 16 | `62.60.223.115` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.223.115&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 17 | `62.60.184.139` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.139&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 18 | `62.60.184.19` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.19&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 19 | `web.mtp-roto.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=web.mtp-roto.info&port=8443&secret=104462821249bd7ac519130220c8dd09) |
| 20 | `62.60.184.176` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.176&port=8880&secret=104462821249bd7ac519130220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
