# 📊 نتایج استخراج: (آخرین بروزرسانی: 04:00 23-09-1405)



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
| 1 | `slatebay.ashwren.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=slatebay.ashwren.xyz&port=443&secret=ee4744890f29a9d82cf4673d7fed152ea06f7a6f6e2e7275) |
| 2 | `take.fastprx.co.uk` | `2052` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=take.fastprx.co.uk&port=2052&secret=d504bbceee548bfbd85697159a309b46) |
| 3 | `snowhollow.sorrelbay.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=snowhollow.sorrelbay.xyz&port=8443&secret=eee2c5518fbe2912afd486461741874a54736e6f77686f6c6c6f772e736f7272656c6261792e78797a) |
| 4 | `85.133.200.149` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.149&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 5 | `87.248.144.253` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.253&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 6 | `103.161.35.56` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=103.161.35.56&port=443&secret=dd79e7010200010007f0030386e24c3add) |
| 7 | `85.133.200.238` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.238&port=443&secret=dd104462821249bd7ac519130220c25d09) |
| 8 | `faq.slamawna.info` | `444` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=faq.slamawna.info&port=444&secret=dd41b712fe12019c64e281bcb6aeccded7) |
| 9 | `tide.kelpmoor.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=tide.kelpmoor.xyz&port=443&secret=ee5af56d14a5e30c77bcf240e6bb6975b6706574726f766963682e7275) |
| 10 | `grovelark.heronglade.space` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=grovelark.heronglade.space&port=443&secret=eea593bfd0b0ed916bffe6755afa2f85e8786170692e6f7a6f6e2e7275) |
| 11 | `87.248.144.92` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.92&port=2053&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 12 | `ykima.davay.click` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ykima.davay.click&port=443&secret=ee06dfdbdf271bab18c6b606484c237384796b696d612e64617661792e636c69636b) |
| 13 | `pp1.ir.ir.ir.meli-n12.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=pp1.ir.ir.ir.meli-n12.info&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 14 | `onyx.silkgalaxy.click` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=onyx.silkgalaxy.click&port=8443&secret=ee33533a05e7be2f20824c163f61985faa6f6e79782e73696c6b67616c6178792e636c69636b) |
| 15 | `85.133.200.240` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.240&port=443&secret=dd1603010200010001fc030386e24c3add) |
| 16 | `driftorbit.silkgalaxy.click` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=driftorbit.silkgalaxy.click&port=8443&secret=ee5f530c249f9033b788dfb76b2cdb19f664726966746f726269742e73696c6b67616c6178792e636c69636b) |
| 17 | `termsnal.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=termsnal.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 18 | `85.133.219.36` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.36&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 19 | `185.19.40.108` | `4455` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=185.19.40.108&port=4455&secret=dd104462821249bd7ac519130220c25d09) |
| 20 | `62.60.184.24` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.24&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
