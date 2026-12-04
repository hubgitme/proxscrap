# 📊 نتایج استخراج: (آخرین بروزرسانی: 15:01 13-09-1405)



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
| 1 | `87.248.144.157` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.157&port=8880&secret=dd1603010200010001fc030386e24c3add) |
| 2 | `87.248.144.254` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.254&port=2053&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 3 | `you.mf.7f.li.6.5nb.ir` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=you.mf.7f.li.6.5nb.ir&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 4 | `85.133.200.154` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.154&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 5 | `radical.pushinero.info` | `5500` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=radical.pushinero.info&port=5500&secret=d88db99ee3721f0fcb40a4ff63b5cd28) |
| 6 | `cloudflare.com.you-you.cv` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=cloudflare.com.you-you.cv&port=443&secret=1603010200010001fc030386e24c3add) |
| 7 | `web-ir.4allbest.shop` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=web-ir.4allbest.shop&port=443&secret=00000000000000000000000000000000) |
| 8 | `79.137.196.223` | `7443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=7443&secret=eeeeb30662ee79541fb143515ad872d2e9dd7777772e636c6f7564666c6172652e636f6d) |
| 9 | `arrivals.fibrogenesis.mescal.pinoywebtv.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=arrivals.fibrogenesis.mescal.pinoywebtv.com&port=443&secret=ee9353377ad19057817fbb0fbb759cb677647a656e2e7275) |
| 10 | `n391810.tidalcache.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=n391810.tidalcache.com&port=443&secret=ee5c89ab20266ce759f96a0745b63d7cdf656467652e746964616c63616368652e636f6d) |
| 11 | `87.248.144.151` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.151&port=8880&secret=dd1603010200010001fc030386e24c3add) |
| 12 | `ving.mozitop.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ving.mozitop.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 13 | `yastatic.co.uk` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=yastatic.co.uk&port=443&secret=ee4d529b445ca1cfa716b340ef99877570727a796d68702e79617374617469632e6e6574) |
| 14 | `cdnmarina.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=cdnmarina.com&port=443&secret=ee1cb0e93889a416870dfa31b58f59f4bd686f66662e7275) |
| 15 | `87.248.144.219` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.219&port=8880&secret=dd1603010200010001fc030386e24c3add) |
| 16 | `87.248.144.152` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.152&port=8880&secret=3RYDAQIAAQAB_AMDhuJMOt0) |
| 17 | `91.107.179.170` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.107.179.170&port=8443&secret=104462821249bd7ac519130220c8dd09) |
| 18 | `212.147.224.48` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=212.147.224.48&port=443&secret=ee3b9a998f2ec77129e5e848ca059edaf8636c6f7564666c6172652e636f6d) |
| 19 | `5.222.24.101` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.24.101&port=8443&secret=1603010200010001fc030386e24c3add) |
| 20 | `87.248.144.212` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.212&port=8880&secret=dd79e344818749bd7ac519130220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
