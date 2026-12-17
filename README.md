# 📊 نتایج استخراج: (آخرین بروزرسانی: 05:12 26-09-1405)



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
| 1 | `orbit.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=orbit.brenktech.com&port=8443&secret=eeadd68ea1c8f82c30e2bedad311c4271c6f726269742e6272656e6b746563682e636f6d) |
| 2 | `proxtstar.live` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=proxtstar.live&port=443&secret=eeec15a78c3842e866c302c8526175a68c7975672d6c696e6b2e7275) |
| 3 | `77.42.65.72` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=77.42.65.72&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 4 | `opalautumn.ashwren.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=opalautumn.ashwren.xyz&port=8443&secret=ee35b77f4185bde986b7b7eb06888207b66f70616c617574756d6e2e6173687772656e2e78797a) |
| 5 | `master.master.bookmarksman.ir` | `44300` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=master.master.bookmarksman.ir&port=44300&secret=88e462779949db7ec888130660c40c77) |
| 6 | `ocean.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ocean.brenktech.com&port=8443&secret=eeadd68ea1c8f82c30e2bedad311c4271c6f6365616e2e6272656e6b746563682e636f6d) |
| 7 | `hapoo.nanaz.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=hapoo.nanaz.co.uk&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 8 | `62.60.190.4` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.190.4&port=2020&secret=00000000000000000000000000000000) |
| 9 | `maple.ashwren.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=maple.ashwren.xyz&port=443&secret=eefd7fd1e8f728bad75c6c2cbf71854a526f7a6f6e2e7275) |
| 10 | `azure.kelpmoor.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=azure.kelpmoor.xyz&port=443&secret=eee2c5518fbe2912afd486461741874a54617a7572652e6b656c706d6f6f722e78797a) |
| 11 | `w2a.silkgalaxy.click` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=w2a.silkgalaxy.click&port=8443&secret=ee1f27bae6233ccf450d22d8689510512d7732612e73696c6b67616c6178792e636c69636b) |
| 12 | `85.133.200.149` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.149&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 13 | `85.133.194.18` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.194.18&port=443&secret=1603010200010001fc030386e24c3add) |
| 14 | `5.222.111.207` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.111.207&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 15 | `5.222.25.221` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.25.221&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 16 | `api.esantion.info` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=api.esantion.info&port=443&secret=00000000000000000000000000000000) |
| 17 | `195.10.227.48` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=195.10.227.48&port=443&secret=5ec23bf5a3e0af6002eedf02a9577237) |
| 18 | `ivoryharbor.ashwren.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ivoryharbor.ashwren.xyz&port=443&secret=ee1b23e2b8b77686e9178974a63cef7b78706574726f766963682e7275) |
| 19 | `samecore.sincevidaokthen.co.uk` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=samecore.sincevidaokthen.co.uk&port=443&secret=ca2a359591ad2004613c455c1f4d8d90) |
| 20 | `62.60.184.100` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.100&port=2053&secret=79e344818749bd7ac519130220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
