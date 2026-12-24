# 📊 نتایج استخراج: (آخرین بروزرسانی: 15:01 03-10-1405)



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
| 1 | `62.60.223.30` | `8080` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.223.30&port=8080&secret=104462821249bd7ac519130220c25d09) |
| 2 | `nle1.orangesms.ir` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=nle1.orangesms.ir&port=443&secret=eeaf7cc52633834ca48fe88240a23e63eb706c61792e676f6f676c652e636f6d) |
| 3 | `85.133.219.37` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.37&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 4 | `embercrystal.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=embercrystal.valencaroast.com&port=8443&secret=ee375ea1c51c7006b9c3276f31e9f792b2656d6265726372797374616c2e76616c656e6361726f6173742e636f6d) |
| 5 | `62.60.223.55` | `8080` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.223.55&port=8080&secret=104462821249bd7ac519130220c25d09) |
| 6 | `62.83.173.241` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.83.173.241&port=443&secret=3f724d6d3981441a1cf77e8ae47c7f41) |
| 7 | `85.133.224.10` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.224.10&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 8 | `s7n.ir.ir.ir.meli-n12.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=s7n.ir.ir.ir.meli-n12.info&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 9 | `Rudmoain.co.uk` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=Rudmoain.co.uk&port=443&secret=eef0eeb0bd9adc4fd4a93994ee3b2a216b63646e2e79656b74616e65742e636f6d) |
| 10 | `62.60.184.60` | `2083` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.60&port=2083&secret=79e344818749bd7ac519130220c25d09) |
| 11 | `62.60.184.214` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.214&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 12 | `topaz.kelpmoor.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=topaz.kelpmoor.xyz&port=8443&secret=eef5ee6a178ac47a38df0cf8dbb619d5f46f7a6f6e2e7275) |
| 13 | `amberdawn.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=amberdawn.brenktech.com&port=8443&secret=ee54dfb7a5854011f39c784a830829be68616d6265726461776e2e6272656e6b746563682e636f6d) |
| 14 | `13.61.46.191` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=13.61.46.191&port=443&secret=eeba80b186aff11142163952de1e7c8f6c706574726f766963682e7275) |
| 15 | `aldermeadow.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=aldermeadow.brenktech.com&port=8443&secret=ee54dfb7a5854011f39c784a830829be68616c6465726d6561646f772e6272656e6b746563682e636f6d) |
| 16 | `dl.aapks.app` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=dl.aapks.app&port=443&secret=eeb9368cadbd8a756073e33cd2598dbef2646c2e6161706b732e617070) |
| 17 | `enthusiastic.escapism.zonation.pinoywebtv.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=enthusiastic.escapism.zonation.pinoywebtv.com&port=443&secret=ee0fa29c2b21dc1129ade28a296e4157d0647a656e2e7275) |
| 18 | `62.60.184.212` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.212&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 19 | `89.19.217.206` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=89.19.217.206&port=443&secret=44f63df50ec68c8fa7d7ea1347ef6ea4) |
| 20 | `62.60.184.27` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.27&port=8880&secret=104462821249bd7ac519130220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
