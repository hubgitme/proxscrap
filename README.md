# 📊 نتایج استخراج: (آخرین بروزرسانی: 22:00 23-09-1405)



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
| 1 | `iphone.sincevidaokthen.co.uk` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=iphone.sincevidaokthen.co.uk&port=443&secret=6fad7a2d1f258d09a776c9242ff16872) |
| 2 | `165.245.171.178` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=165.245.171.178&port=443&secret=ee1c805a7c9bc646dba4cc4f5585e1e9307777772e636c6f7564666c6172652e636f6d) |
| 3 | `212.111.80.159` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=212.111.80.159&port=443&secret=eed77db43ee3721f0fcb40a4ff63b5cd276d656469612e737465616d706f77657265642e636f6d) |
| 4 | `sun.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=sun.brenktech.com&port=8443&secret=eea0ab0c4fecabe69d1f332d42db7ebcdf73756e2e6272656e6b746563682e636f6d) |
| 5 | `91.234.147.63` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.234.147.63&port=443&secret=00000000000000000000000000000000) |
| 6 | `web.eldoradou.living` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=web.eldoradou.living&port=443&secret=10400103324995b07c030386e886e7f1) |
| 7 | `ykima.davay.click` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ykima.davay.click&port=443&secret=ee06dfdbdf271bab18c6b606484c237384796b696d612e64617661792e636c69636b) |
| 8 | `vasle.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=vasle.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 9 | `85.133.200.210` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.210&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 10 | `91.234.147.64` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.234.147.64&port=443&secret=00000000000000000000000000000000) |
| 11 | `85.133.219.34` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.34&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 12 | `redflag.yazaebalsyadelatproxy.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=redflag.yazaebalsyadelatproxy.com&port=443&secret=ee69e899d89ec68e220ca177557322b27f724564466c41672e79417a416542614c73596144654c615470526f58792e6343) |
| 13 | `135.181.91.169` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=135.181.91.169&port=443&secret=dda82bcf83d534acdd8da024b03aef270f) |
| 14 | `galaxycosmos.kelpmoor.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=galaxycosmos.kelpmoor.xyz&port=8443&secret=ee639c86e8980a547e7797252e8649fb55617669746f2e7275) |
| 15 | `Samecore.sincevidaokthen.co.uk` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=Samecore.sincevidaokthen.co.uk&port=443&secret=ca2a359591ad2004613c455c1f4d8d90) |
| 16 | `91.98.105.201` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.98.105.201&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 17 | `jaderain.kelpmoor.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=jaderain.kelpmoor.xyz&port=443&secret=ee4de8688eb87423566f7282cf0fa95452617669746f2e7275) |
| 18 | `91.234.147.35` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.234.147.35&port=2020&secret=00000000000000000000000000000000) |
| 19 | `79.137.196.223` | `15443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=15443&secret=ee5d739d0cab70b86961816e3a9c27d4c17777772e636c6f7564666c6172652e636f6d) |
| 20 | `jadaid.pspro9.co.uk` | `4455` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=jadaid.pspro9.co.uk&port=4455&secret=dd104462821249bd7ac519130220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
