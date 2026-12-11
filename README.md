# 📊 نتایج استخراج: (آخرین بروزرسانی: 12:23 20-09-1405)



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
| 1 | `85.133.196.11` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.11&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 2 | `192.109.10.241` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=192.109.10.241&port=443&secret=ee9b8da45e9bdc4ff98ef523e2b01e5d557570646174652e6d6963726f736f66742e636f6d) |
| 3 | `olive.ashwren.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=olive.ashwren.xyz&port=8443&secret=eeb9478930caeb94cf2d4cc1841cc587bf6f6c6976652e6173687772656e2e78797a) |
| 4 | `165.245.171.178` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=165.245.171.178&port=443&secret=ee1c805a7c9bc646dba4cc4f5585e1e9307777772e636c6f7564666c6172652e636f6d) |
| 5 | `f79dd6h67fbj.ir.meli-n13.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=f79dd6h67fbj.ir.meli-n13.info&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 6 | `87.248.144.92` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.92&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 7 | `185.126.237.143` | `4455` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=185.126.237.143&port=4455&secret=dd104462821249bd7ac519130220c25d09) |
| 8 | `85.133.196.12` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.12&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 9 | `5.222.34.19` | `7443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.34.19&port=7443&secret=79e344818749bd7ac519130220c25d09) |
| 10 | `vasle.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=vasle.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 11 | `50.116.37.226` | `4366` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=50.116.37.226&port=4366&secret=dd79e344818749bd7ac519130220c25d09) |
| 12 | `103.161.35.56` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=103.161.35.56&port=443&secret=dd79e7010200010007f0030386e24c3add) |
| 13 | `support.infinityhalo.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=support.infinityhalo.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 14 | `333333333333333333333333333.com` | `47381` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=333333333333333333333333333.com&port=47381&secret=e7efc030e66ba2424ef4a5ab07f15e04) |
| 15 | `freeconnect.lol` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=freeconnect.lol&port=443&secret=eeec15a78c3842e866c302c8526175a68c7975672d6c696e6b2e7275) |
| 16 | `jhndoes.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=jhndoes.co.uk&port=8443&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 17 | `79.137.196.223` | `12443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=12443&secret=eebc63866dd7a052dbd741a691486a82127777772e636c6f7564666c6172652e636f6d) |
| 18 | `193.23.213.135` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=193.23.213.135&port=8443&secret=ee69ddd419c3b2269c2959013a2265f734786170692e6f7a6f6e2e7275) |
| 19 | `sn.ir.ir.ir.meli-n12.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=sn.ir.ir.ir.meli-n12.info&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 20 | `5.222.51.84` | `7443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.51.84&port=7443&secret=eeNEgYdJvXrFGRMCIMJdCQ) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
