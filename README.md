# 📊 نتایج استخراج: (آخرین بروزرسانی: 21:01 03-10-1405)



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
| 1 | `point.mamadkhatar.com` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=point.mamadkhatar.com&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 2 | `proxtstar.live` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=proxtstar.live&port=443&secret=eeec15a78c3842e866c302c8526175a68c7975672d6c696e6b2e7275) |
| 3 | `85.133.199.135` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.135&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 4 | `enthusiastic.escapism.zonation.pinoywebtv.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=enthusiastic.escapism.zonation.pinoywebtv.com&port=443&secret=ee0fa29c2b21dc1129ade28a296e4157d0647a656e2e7275) |
| 5 | `j4y7nf.ir.meli-n13.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=j4y7nf.ir.meli-n13.info&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 6 | `145.225.89.132` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=145.225.89.132&port=443&secret=ee31ab815a5bbb0544546ea62fd367b636636c6f7564666c6172652e636f6d) |
| 7 | `62.60.223.30` | `8080` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.223.30&port=8080&secret=104462821249bd7ac519130220c25d09) |
| 8 | `2.27.27.142` | `7443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=2.27.27.142&port=7443&secret=ee3b44975bd676eb61cf63fa6a92b81df568692e626573747375726665722e7370616365) |
| 9 | `78.18.40.33` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=78.18.40.33&port=443&secret=ee0c6d42c1302b71df389fac1cd73ed31962696c6c732e6b65726e656c6d616e616765722e636f6d) |
| 10 | `87.248.144.157` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.157&port=8880&secret=dd1603010200010001fc030386e24c3add) |
| 11 | `62.60.184.159` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.159&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 12 | `31.76.43.200` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=31.76.43.200&port=443&secret=ee91d3588c06eb5720dfec98b9b1cbef677368616e676861696175746f2e7275) |
| 13 | `amberdawn.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=amberdawn.brenktech.com&port=8443&secret=ee54dfb7a5854011f39c784a830829be68616d6265726461776e2e6272656e6b746563682e636f6d) |
| 14 | `79.137.196.223` | `16443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=16443&secret=ee64cb94437cedd507cf9c4d83fbc229287777772e636c6f7564666c6172652e636f6d) |
| 15 | `ultraproxy.shop` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ultraproxy.shop&port=443&secret=eeec15a78c3842e866c302c8526175a68c7975672d6c696e6b2e7275) |
| 16 | `bogatyr.kemerovo.online` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=bogatyr.kemerovo.online&port=443&secret=ee111122223333848e2acc2b5f07f9e7e6626f67617479722e6b656d65726f766f2e6f6e6c696e65) |
| 17 | `anchorjade.silkgalaxy.click` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=anchorjade.silkgalaxy.click&port=8443&secret=eec1ab0b1065a44903830154f02147de25616e63686f726a6164652e73696c6b67616c6178792e636c69636b) |
| 18 | `79.137.196.223` | `3443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=3443&secret=eeee33159ebd0ee0dcafef811a9bc7c2ab8d7777772e636c6f7564666c6172652e636f6d) |
| 19 | `85.133.196.85` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.85&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 20 | `melli.sincevidaokthen.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=melli.sincevidaokthen.co.uk&port=8443&secret=838619267a919dacbdef5e65f34a1043) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
