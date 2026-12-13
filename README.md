# 📊 نتایج استخراج: (آخرین بروزرسانی: 15:01 22-09-1405)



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
| 1 | `rain.sorrelbay.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=rain.sorrelbay.xyz&port=443&secret=eeabbf933a938f8daa01aa18c13178fef97261696e2e736f7272656c6261792e78797a) |
| 2 | `194.120.230.120` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=194.120.230.120&port=443&secret=dd79e7010200010007f0030386e24c3add) |
| 3 | `67.159.52.118` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=67.159.52.118&port=443&secret=eea4fe5aa1555a2a037da9a96bb22f1e847777772e676f6f676c652e636f6d) |
| 4 | `87.248.144.222` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.222&port=8880&secret=dd1603010200010001fc030386e24c3add) |
| 5 | `arborlavender.heronglade.space` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=arborlavender.heronglade.space&port=443&secret=ee6fadbef58a18996e50991bf44461d55f706574726f766963682e7275) |
| 6 | `ssd.medisyctl.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ssd.medisyctl.info&port=8443&secret=1603010200010001fc030386e24c3add) |
| 7 | `83.243.86.232` | `7443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=83.243.86.232&port=7443&secret=79e344818749bd7ac519130220c25d09) |
| 8 | `a2.callofdutyc.com` | `2083` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=a2.callofdutyc.com&port=2083&secret=df9cb1eb497ea0e49d3b1af2cb774e6d) |
| 9 | `im.dumaniltd.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=im.dumaniltd.co.uk&port=8443&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 10 | `62.60.184.11` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.11&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 11 | `bo0ji.co.uk` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=bo0ji.co.uk&port=443&secret=ddf0eeb0bd9adc4fd4a93994ee3b2a216b) |
| 12 | `62.60.184.200` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.200&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 13 | `113h1.ir.ir.ir.meli-n12.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=113h1.ir.ir.ir.meli-n12.info&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 14 | `62.60.184.22` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.22&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 15 | `yakarimabad.online` | `4455` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=yakarimabad.online&port=4455&secret=dd104462821249bd7ac519130220c25d09) |
| 16 | `85.133.219.22` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.22&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 17 | `87.248.149.213` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.149.213&port=8880&secret=dd79e344818749bd7ac519130220c25d09) |
| 18 | `87.248.144.253` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.253&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 19 | `91.98.97.225` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.98.97.225&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 20 | `redflag.yazaebalsyadelatproxy.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=redflag.yazaebalsyadelatproxy.com&port=443&secret=ee69e899d89ec68e220ca177557322b27f724564466c41672e79417a416542614c73596144654c615470526f58792e6343) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
