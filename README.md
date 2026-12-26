# 📊 نتایج استخراج: (آخرین بروزرسانی: 04:23 05-10-1405)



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
| 1 | `85.133.219.14` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.14&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 2 | `web.my-miner.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=web.my-miner.info&port=8443&secret=104462821249bd7ac519130220c8dd09) |
| 3 | `anchorcoral.heronglade.space` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=anchorcoral.heronglade.space&port=8443&secret=ee251f38427f89013b28f9114a754ee704706574726f766963682e7275) |
| 4 | `cedarbakes.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=cedarbakes.com&port=8443&secret=eebd3a46a0ceff4894e2a14c9b28743dbd6f616b2e74617276656e6c6f6769632e636f6d) |
| 5 | `87.248.144.191` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.191&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 6 | `xxxxxxxxxxxxxx.top` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=xxxxxxxxxxxxxx.top&port=443&secret=ee7878787878787878b66e57cc03438ef678787878787878787878787878782e746f70) |
| 7 | `dewmint.sorrelbay.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=dewmint.sorrelbay.xyz&port=8443&secret=ee375ea1c51c7006b9c3276f31e9f792b2706574726f766963682e7275) |
| 8 | `11gh1fh169.ir.meli-n13.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=11gh1fh169.ir.meli-n13.info&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 9 | `176.117.107.150` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=176.117.107.150&port=8443&secret=ee4afce1a4924c2f00217de07c295ac67c7777772e636c6f7564666c6172652e636f6d) |
| 10 | `62.60.184.116` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.116&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 11 | `narooo.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=narooo.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 12 | `nyakawai.shop` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=nyakawai.shop&port=443&secret=eeec15a78c3842e866c302c8526175a68c7975672d6c696e6b2e7275) |
| 13 | `62.60.184.120` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.120&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 14 | `online.prxtg.top` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=online.prxtg.top&port=443&secret=eeb0e34b2c1bef72ac06b44351571b978e6f6e6c696e652e70727874672e746f70) |
| 15 | `87.248.144.84` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.84&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 16 | `azure.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=azure.valencaroast.com&port=8443&secret=ee375ea1c51c7006b9c3276f31e9f792b2617a7572652e76616c656e6361726f6173742e636f6d) |
| 17 | `62.60.184.232` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.232&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 18 | `tide.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=tide.valencaroast.com&port=8443&secret=ee16c9da495be8fdc1a3b862cca8acd887746964652e76616c656e6361726f6173742e636f6d) |
| 19 | `62.60.184.17` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.17&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 20 | `62.60.184.87` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.87&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
