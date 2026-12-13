# 📊 نتایج استخراج: (آخرین بروزرسانی: 10:49 22-09-1405)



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
| 1 | `palm.kelpmoor.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=palm.kelpmoor.xyz&port=8443&secret=eeabbf933a938f8daa01aa18c13178fef970616c6d2e6b656c706d6f6f722e78797a) |
| 2 | `62.60.184.13` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.13&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 3 | `hope.fastprx.co.uk` | `2082` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=hope.fastprx.co.uk&port=2082&secret=76a2652b198f51c549fc328176180bb6) |
| 4 | `nova.sorrelbay.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=nova.sorrelbay.xyz&port=8443&secret=eee2c5518fbe2912afd486461741874a54617669746f2e7275) |
| 5 | `proxtstar.live` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=proxtstar.live&port=443&secret=eeec15a78c3842e866c302c8526175a68c7975672d6c696e6b2e7275) |
| 6 | `176.117.107.50` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=176.117.107.50&port=443&secret=dd27729feca8dbcd8008c3fa4f12d92793) |
| 7 | `185.126.237.143` | `4455` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=185.126.237.143&port=4455&secret=dd104462821249bd7ac519130220c25d09) |
| 8 | `79.137.196.223` | `13443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=13443&secret=eee06596f5753c0dc9b56fe4864a4665e57777772e636c6f7564666c6172652e636f6d) |
| 9 | `quartz-6p8v-ridge-53.matialz.ir` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=quartz-6p8v-ridge-53.matialz.ir&port=8880&secret=ee1a0aa749f0f5e8b09db4a4bec06371b3686172626f722d3978346b2d736c6174652d36382e6d617469616c7a2e6972) |
| 10 | `nakoshimon-jomong.lolauth.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=nakoshimon-jomong.lolauth.info&port=8443&secret=1603010200010001fc030386e24c3add) |
| 11 | `79.137.196.223` | `7443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=7443&secret=eeeeb30662ee79541fb143515ad872d2e9dd7777772e636c6f7564666c6172652e636f6d) |
| 12 | `nyakawai.shop` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=nyakawai.shop&port=443&secret=eeec15a78c3842e866c302c8526175a68c7975672d6c696e6b2e7275) |
| 13 | `fofo.rafkado-co.cyou` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=fofo.rafkado-co.cyou&port=443&secret=00000000000000000000000000000000) |
| 14 | `quilllunar.paperteapot.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=quilllunar.paperteapot.com&port=443&secret=eec1ab0b1065a44903830154f02147de257175696c6c6c756e61722e7061706572746561706f742e636f6d) |
| 15 | `speed.runserver.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=speed.runserver.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 16 | `reedviolet.heronglade.space` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=reedviolet.heronglade.space&port=443&secret=ee5f530c249f9033b788dfb76b2cdb19f67265656476696f6c65742e6865726f6e676c6164652e7370616365) |
| 17 | `proxy.meyntbal.my` | `5888` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=proxy.meyntbal.my&port=5888&secret=10400103324995b07c030386e886e7f1) |
| 18 | `87.248.149.45` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.149.45&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 19 | `87.248.149.218` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.149.218&port=8880&secret=dd1603010200010001fc030386e24c3add) |
| 20 | `dns.speed-benz.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=dns.speed-benz.co.uk&port=8443&secret=eeNEgYdJvXrFGRMCIMJdCQ) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
