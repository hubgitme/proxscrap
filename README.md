# 📊 نتایج استخراج: (آخرین بروزرسانی: 15:01 20-09-1405)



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
| 1 | `3etare.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=3etare.co.uk&port=8443&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 2 | `85.133.200.250` | `1234` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.250&port=1234&secret=ee1603010200010001fc030386e24c3add63646e2e79656b74616e65742e636f6d) |
| 3 | `palm.kelpmoor.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=palm.kelpmoor.xyz&port=8443&secret=eeabbf933a938f8daa01aa18c13178fef970616c6d2e6b656c706d6f6f722e78797a) |
| 4 | `connect.streambaza.store` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=connect.streambaza.store&port=443&secret=ee09c69df396918fa5aab07ca9022f21966d2e6265626f6f2e7275) |
| 5 | `ravan-sayeh.ravangroup.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ravan-sayeh.ravangroup.xyz&port=443&secret=ee92fd0c5958376269ef294bd3bffa8e5e7777772e636c6f7564666c6172652e636f6d) |
| 6 | `87.248.144.40` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.40&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 7 | `85.133.219.33` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.33&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 8 | `172.65.117.217` | `25565` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=172.65.117.217&port=25565&secret=79e344818749bd7ac519130220c25d09) |
| 9 | `t.dorvaz.ir` | `2` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=t.dorvaz.ir&port=2&secret=ddf6cc1cfbb67fd1dafdcca3248e0a3d24) |
| 10 | `srv-npmhgf.fxarzna.shop` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=srv-npmhgf.fxarzna.shop&port=443&secret=eea552cf103e61cc71148a1a06d828b27e646c2e676f6f676c652e636f6d) |
| 11 | `5.222.88.183` | `2` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.88.183&port=2&secret=ddf6cc1cfbb67fd1dafdcca3248e0a3d24) |
| 12 | `194-63.aghaee.54-65-43-p.ir` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=194-63.aghaee.54-65-43-p.ir&port=2020&secret=00000000000000000000000000000000) |
| 13 | `176.117.107.50` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=176.117.107.50&port=443&secret=dd27729feca8dbcd8008c3fa4f12d92793) |
| 14 | `core.proxynet.one` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=core.proxynet.one&port=443&secret=ee4979a9ce2ee71a636dcf3b305825745a636f72652e70726f78796e65742e6f6e65) |
| 15 | `redflag.yazaebalsyadelatproxy.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=redflag.yazaebalsyadelatproxy.com&port=443&secret=ee69e899d89ec68e220ca177557322b27f724564466c41672e79417a416542614c73596144654c615470526f58792e6343) |
| 16 | `79.137.196.223` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=8443&secret=eeeeacd334a255675ccc880cb6b8c9caf07777772e636c6f7564666c6172652e636f6d) |
| 17 | `f79dd6h67fbj.ir.meli-n13.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=f79dd6h67fbj.ir.meli-n13.info&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 18 | `185.126.237.124` | `4455` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=185.126.237.124&port=4455&secret=dd104462821249bd7ac519130220c25d09) |
| 19 | `85.133.219.23` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.23&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 20 | `gem.heronglade.space` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=gem.heronglade.space&port=8443&secret=eea69ae64f46bab452c1cc0792c880af19706574726f766963682e7275) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
