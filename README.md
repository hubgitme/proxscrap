# 📊 نتایج استخراج: (آخرین بروزرسانی: 21:01 28-09-1405)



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
| 1 | `www.mtp-roto.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=www.mtp-roto.info&port=8443&secret=EERighJJvXrFGRMCIMjdCQ) |
| 2 | `hajmohsen.ertasf.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=hajmohsen.ertasf.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 3 | `anchorpolar.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=anchorpolar.brenktech.com&port=8443&secret=ee4221a81a2d7e2b542772a118adcd18e9616e63686f72706f6c61722e6272656e6b746563682e636f6d) |
| 4 | `embercrystal.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=embercrystal.valencaroast.com&port=8443&secret=ee375ea1c51c7006b9c3276f31e9f792b2656d6265726372797374616c2e76616c656e6361726f6173742e636f6d) |
| 5 | `web.esantion.info` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=web.esantion.info&port=443&secret=00000000000000000000000000000000) |
| 6 | `dl.aapks.app` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=dl.aapks.app&port=443&secret=eeb9368cadbd8a756073e33cd2598dbef2646c2e6161706b732e617070) |
| 7 | `198.44.56.46` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=198.44.56.46&port=443&secret=ee623145300dc62f48ed2f253070371de07777772e636c6f7564666c6172652e636f6d) |
| 8 | `62.60.184.120` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.120&port=2053&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 9 | `oasissapphire.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=oasissapphire.brenktech.com&port=8443&secret=ee801b67c6a7ac77c031e32ba25b8381006f6173697373617070686972652e6272656e6b746563682e636f6d) |
| 10 | `fable.heronglade.space` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=fable.heronglade.space&port=8443&secret=eea593bfd0b0ed916bffe6755afa2f85e8786170692e6f7a6f6e2e7275) |
| 11 | `85.133.219.12` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.12&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 12 | `103.242.2.210` | `5071` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=103.242.2.210&port=5071&secret=a5bd2c9d402e9ea748ee49c112d6080a) |
| 13 | `cover.hono.mrdatac.ir` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=cover.hono.mrdatac.ir&port=443&secret=1690010222018701fc030386e36c4bdd) |
| 14 | `nyakawai.shop` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=nyakawai.shop&port=443&secret=eeec15a78c3842e866c302c8526175a68c7975672d6c696e6b2e7275) |
| 15 | `proxy.foriran.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=proxy.foriran.co.uk&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 16 | `achromat.bandoleer.middling.teleseryeepisodes.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=achromat.bandoleer.middling.teleseryeepisodes.com&port=443&secret=ee0fb42049d10ac4fbec237e2e1e464c6d647a656e2e7275) |
| 17 | `www.mtp-roto.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=www.mtp-roto.info&port=8443&secret=104462821249bd7ac519130220c8dd09) |
| 18 | `79.137.196.223` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=443&secret=eeee525b778775d1c3b1e2beb8af08e2017777772e636c6f7564666c6172652e636f6d) |
| 19 | `proxy.vpncitadel.id` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=proxy.vpncitadel.id&port=443&secret=04a421876006fc121651796f14540455) |
| 20 | `85.133.199.88` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.88&port=8443&secret=104462821249bd7ac519130220c25d09) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
